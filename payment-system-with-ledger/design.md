# Payment system with ledger

Design a payment system for a platform like Stripe or Razorpay. Merchants (online shops) ask Kettu to charge customers' cards. The system talks to card networks and banks through a payment service provider (PSP). The PSP records the movement of money in a ledger. The system tells the merchant the result and later pays the merchant out. The main rule: money must be exactly right. A customer is never charged twice, a payment is never lost, and the books always balance.

## Functional requirements

- Create a payment for a merchant (authorize and capture).
- Support safe retries: the same request never charges twice.
- Get the status of a payment.
- Refund a payment, fully or partially.
- Record every movement of money in a ledger.
- Notify merchants of results.
- Pay merchants out.
- Reconcile with the PSP and fix differences.

## Non-functional requirements

- **Correctness:** No double-charging, no lost payments, and the ledger is always balanced.
- **Consistency:** Strong CP for payments and the ledger.
- **Durability:** Every accepted payment and ledger entry survives crashes.
- **Auditability:** Maintain a complete history of who did what and when.
- **Availability:** 99.9% for creating payments.
- **Latency:** p99 under 3 seconds.
- **Resilience:** Survive PSP, network, and bank failures.
- **Security:** Do not store card numbers; use signed webhooks, encryption, and access control.

## Back-of-the-envelope estimation

- Payments: `500M/day ÷ 86,400 = 580/s` average and `~3,000/s` at peak—a modest rate for a sharded SQL database.
- SQL writes per payment: a payment, an attempt, two updates, three ledger entries, and an outbox entry—`10 rows per payment`, or `~30K row writes/s` at peak. This is fine for a few dozen shards, and each write is small.
- Ledger entries: `~3 per payment × 50M = ~150M entries/day`, or `~15 GB/day`—`~5.5 TB/year`. Keep a year online and archive older data to S3.
- Payment data: `50M × ~2 KB = ~100 GB/day`, or `~36 TB/year`. Shard by `merchant_id` and archive old rows.
- Idempotency keys: `50M/day`, kept for 30 days, means `1.5B rows`. Partition by day and drop old partitions.
- Inbound and outbound webhooks: `~3/payment`, or `~1,700/s` average. Queue them and retry with backoff.
- Settlement files: One file per PSP per day, `~50M files` and `~10 GB/day`; use a batch job that reads from S3.

## API design

![Payment API endpoints, request and response examples, and amount-format guidance](image.png)

`paymentMethodToken` is a stand-in for card details. It represents the customer's card, but it is not the card number and cannot be used to reconstruct it.

1. The customer types in their card number in the browser.
2. The card details are sent directly to the PSP through an iframe or SDK, not through the merchant.
3. The PSP returns a token, such as `t42`.
4. The token is sent to the merchant server.
5. The merchant server calls `POST /payments` with the payment token, which is sent to our payment API.

## Initial design

![Initial payment system design with a merchant server, payment server, PSP/bank, and SQL database](image-1.png)

## Deep dives

### 1. Idempotency: Never charge twice

- Stored in the SQL table `idempotency_keys`.
- Primary key: `merchant_id + key`; fields include `request_hash`, `status`, and the saved response.
- The payment row is created in the same transaction.

![Idempotency flow for claiming a key, creating a payment, and returning the saved response](image-3.png)

2. **Claim the key:**

   ```sql
   INSERT INTO idempotency_keys (merchant_id, key, request_hash, status)
   VALUES (..., 'IN_PROGRESS')
   ON CONFLICT DO NOTHING;
   ```

   One row is inserted, so this request is the first. If two identical requests race, the database lets only one `INSERT` win.

3. Create the payment row (`status = CREATED`) in the same transaction.

### 2. Payment state machine and unknown outcomes

A payment is a state machine. It only moves forward through known states. We always write the new state to SQL before doing the risky thing, so after a crash we know where we were. A timeout is not a "no": it is a state of its own (`UNKNOWN`), which we resolve by asking the bank, never by guessing.

Stored in the SQL table `payments`.

![Payment state machine, including the UNKNOWN state and possible transitions](image-4.png)

#### When the bank does not answer

![Payment authorization flow when the bank does not answer](image-5.png)

1. Write the intent first: save the current state, `AUTHORIZING`, and a new attempt ID in SQL before calling out.
2. Call through the PSP gateway, using the attempt ID.
3. The gateway sends a charge request to the PSP with the temporary ID as the PSP's idempotency key. There is no answer within the timeout.
4. Mark the payment `UNKNOWN`, not failed. The merchant gets `202 Processing`; the customer sees that it is processing.
5. Ask the PSP what happened to the attempt ID. Repeat the inquiry with exponential backoff.
6. Resolve the outcome:
   - If approved, set the state to `AUTHORIZED`, then continue.
   - If not found, the charge never happened, so retry with the same `attempt_id` (safe) or mark it failed.
7. If it is still unknown after hours, leave it `UNKNOWN`. The daily reconciliation step will settle it.

### 3. The double-entry ledger (and refunds and payouts)

- Never store a balance as "a number you change." Store `entries`: small facts such as 100.00 came in, 97.00 is owed to the merchant, and 3.00 is our fee.

Each business event writes entries that add up to zero: debits equal credits. A balance is just the sum of an account's entries, like a bank statement. You do not override existing lines; you add new ones.

Stored in the SQL ledger tables `ledger_accounts`, `ledger_transactions`, and `ledger_entries` (append-only). Only the ledger service writes to them.

![Double-entry ledger with PSP clearing, merchant payable, and platform fee accounts](image-6.png)

### 4. Keeping payment, ledger, and PSP consistent

We cannot make "call the bank," "update the payment," and "write the ledger" one transaction because the bank is outside our database. So we use a saga: a sequence of steps where each step can be repeated safely (idempotently), and every step is saved so a restart can continue. Reconciliation catches anything that still slips through.

Stored in:

- SQL, payments side: payment status and outbox.
- SQL, ledger side: entries with a unique source ID.
- Kafka: events.
- The PSP: the real money movement.

The capture saga, step by step:

1. Save the intent: payment status `AUTHORIZED`, attempt status `CAPTURING` (SQL).
2. Capture at the PSP with the `attempt_id` (idempotent).
3. Post to the ledger with source `(PAYMENT_CAPTURED, payment_id)`. If it times out, call again; the unique source ID makes a repeat harmless.
4. Mark the payment `CAPTURED` with a conditional update, and write an outbox row in the same SQL transaction.
5. The relay publishes `payment.captured` to Kafka. The webhook service tells the merchant.

#### The same flow in simpler terms

The problem: one payment has to change three separate things, and no single database transaction can cover all three:

| Thing | Who owns it |
|---|---|
| The money at the bank | The PSP and the bank (outside us) |
| The payment's status | Our payments database |
| The ledger entries (money in, fee, owed to the merchant) | The ledger database |

If the server crashes between changes, the three can disagree. For example, the bank took `Rs 350`, but our ledger has no record. That is money lost on paper.

The idea: do not try to do all three at once. Do one after another, make each step safe to repeat, and save progress after each one. If something crashes, a recovery job looks at the saved progress and repeats the next step until all are done.

How it works (for example, capturing Swiggy's `Rs 450`):

- Save intent: payment status = `CAPTURED` (our database, saved).
- Capture: tell the PSP, "Capture `attempt_77`" (safe to repeat: the PSP remembers `attempt_77`).
- Post to the ledger: post entries with source = `payment p_77` (safe to repeat: the unique source ID makes a second post harmless).
- Finish: status = captured + outbox row (one transaction).
- Tell Swiggy: the outbox relay sends the webhook.

Why each step is safe to repeat:

- Step 2: The PSP treats `attempt_77` as an idempotency key. A second call returns the same result and does not charge again.
- Step 3: `ledger_transactions` has `UNIQUE (source_type, source_id)`. Posting payment `p_77` twice is rejected, so entries are never duplicated.
- Step 4: The update is conditional (`WHERE status = 'CAPTURING'`), so repeating it changes nothing.

What happens if we crash?

- Crash after step 2 (the bank captured the payment, but there are no ledger entries):
  - Recovery sees status `CAPTURING` and asks the PSP whether it captured the payment. If yes, recovery repeats step 3 (posts the ledger entries), then step 4, and finishes.
- Crash after step 3 (the entry exists, but the payment status has not yet been updated):
  - Recovery repeats step 3. The unique source ID says "already posted," so nothing happens; then recovery performs step 4.

### 5. Webhooks (from the PSP and to the merchant)

A webhook is a call that arrives on its own. We cannot control when it comes, how many times it comes, or in what order. For inbound webhooks, check who sent them, skip duplicates, and apply them only if they move the payment forward. For outbound webhooks to the merchant, we do the mirror image: keep trying until the merchant confirms.

Stored in:

- SQL: `psp_events` (primary key `event_id` for deduplication) and `payments`.
- Kafka: outbound events such as `payment.captured`. The outbox makes sure no event is lost.

#### a. Inbound (PSP to us)

- The PSP sends `POST /webhooks/psp` with a signature header.
- Verify the signature's HMAC with a shared secret. Reject anything unsigned or with an invalid signature.
- Deduplicate: `INSERT INTO psp_events (event_id) ON CONFLICT DO NOTHING`. If the event is already there, answer `200` and stop.
- Apply it with the same conditional updates everywhere: move the state only if the event is a valid next step.
- Answer `200` quickly, or the PSP will resend.

#### b. Outbox (us to the merchant)

- The state change and an outbox row are written in one SQL transaction.
- A relay publishes the event to Kafka. The webhook service consumes it.
- It calls the merchant URL with a signed body that includes a unique event ID.
- If the merchant does not answer with `2xx`, retry with exponential backoff for up to 3 days, then park the event and show it on a dashboard.
- The merchant deduplicates by event ID because we guarantee at-least-once delivery, not exactly-once delivery.

### 6. Reconciliation

Reconciliation is a daily check: do our books match the bank's books? The PSP sends a settlement file listing every payment it processed. We compare it line by line with what we recorded, and any differences are written down and fixed. It is a safety net under all the other safety nets.

Stored in:

- S3: `settlement/{psp}/{date}.csv`
- SQL: payments and ledger (our records)
- SQL: `reconciliation_items` (one row per difference, status `OPEN` or `FIXED`)

![Daily reconciliation comparing our payments and ledger with the PSP settlement file](image-7.png)

## Database and schema

![Database schema showing payment-side and ledger-side tables, keys, and relationships](image-8.png)

## Final design

![Final payment system design with payment, PSP gateway, ledger, webhook, payout, and reconciliation services](image-9.png)

### Payout service

When a customer pays, the money does not go to Swiggy immediately. The PSP settles it to our bank account a day or two later. Swiggy's share remains in the ledger as merchant payable—the money we owe to Swiggy. The payout service actually sends money to the merchant's bank account.

How it works:

1. A daily scheduled job finds merchants whose merchant payable balance is above a minimum and whose funds have already been settled to us by the PSP. We cannot pay out money we have not received.
2. Create a payout record in `payouts` with a unique payout ID and status `CREATED`. The ID is the idempotency key.
3. Send the transfer to the bank with the `payout_id`. If we retry, the bank recognizes the ID and does not pay twice.
4. On success, post the ledger entries (debit merchant payable, credit bank) with the source equal to `payout_id`, and mark the payout `PAID`.
5. Tell the merchant via a webhook on the `payout.done` topic, plus a statement.
6. On failure (for example, a wrong account or bank outage), mark the payout `FAILED`. The ledger remains unchanged, so the merchant's balance stays intact and the job can retry later.
