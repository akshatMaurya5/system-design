# Ticketmaster

## Functional requirements

- Search events by keyword, city, date, and category.
- View event details and a seat map showing available and taken seats.
- Select a seat and hold it for 10 minutes.
- Pay for held seats and receive QR-code tickets.
- Release a hold or let it expire so the seat becomes available again.
- View personal tickets and orders.
- Allow administrators to create and update events, pricing, and venues.

## Non-functional requirements

- Prevent double booking; consistency takes priority over availability.
- Keep the seat map fresh; a few seconds of staleness is acceptable.
- Handle a spike of 10 million fans arriving at once.
- Maintain high availability.
- Ensure a payment is charged only once.
- Never lose orders or tickets.

## Back-of-the-envelope estimates

| Area | Estimate |
| --- | --- |
| Normal traffic | 100 million users/month; 5% daily; 20 requests each: `100M / 86,400 = 1.2 requests/s`; peak of about 5,000 requests/s. |
| Tickets per day | 1 million tickets, about 12/s; write volume is small. |
| Hot sale | 10 million fans arrive in one minute: about 170,000 joins/s. The database cannot handle this directly. |
| Seat polling | 1 million watchers × 1 poll / 4 seconds = about 250,000 reads/s; serve from cache, not SQL. |
| Seat state | 50,000 seats × 100 bytes = about 5 MB per event. |
| Availability bitmap | 50,000 seats × 1 bit = about 6 KB per event; cheap to read and publish on every change. |
| Admission rate | About 2,000 fans in checkout at a time, each for about 3 minutes: about 11/s; use a queue. |
| Storage per year | 1 million tickets/day × 365 × 1 KB = about 365 GB. |

## API design

| Method and path | Purpose | Backend |
| --- | --- | --- |
| `GET /events?q=&city=&date=` | Search events | Elasticsearch |
| `GET /events/{id}` | Get event details | SQL, cached in CDN/Redis |
| `GET /events/{id}/availability` | Get taken-seat state | Redis bitmap |
| `POST /events/{id}/queue/join` | Join the waiting room and receive a token | Redis |
| `POST /holds` | Hold seats for 10 minutes; queue requests for hot events | SQL seats table |
| `DELETE /holds/{id}` | Release held seats | SQL seats table |
| `POST /orders` | Pay for a hold and place an order | SQL and payment provider |
| `GET /orders/{id}` | Get order status and tickets | SQL |
| `POST /webhooks/payments` | Process payment updates | SQL orders and payments tables |

### Create a hold

```http
POST /holds
Authorization: Bearer <JWT>
X-QUEUE-TOKEN: <token from the waiting room>
Content-Type: application/json
```

```json
{
  "eventId": "e_42",
  "seatIds": ["a12", "a15", "f12"]
}
```

Successful response:

```json
{
  "holdId": "h_9",
  "expiresAt": "<timestamp>"
}
```

If a seat has already been taken, return `409 Conflict`:

```json
{
  "error": "SEAT_TAKEN",
  "seatIds": ["a12"]
}
```

### Create an order

```http
POST /orders
Idempotency-Key: <unique-key>
Content-Type: application/json
```

```json
{
  "holdId": "h_9",
  "paymentMethodId": "pm123"
}
```

Return `202 Accepted` while payment is pending:

```json
{
  "orderId": "o_5",
  "status": "PENDING"
}
```

## Initial design

![Initial architecture showing the fan, CDN, API gateway, event and booking services, SQL database, and payment provider](image.png)

## Deep dives

### 1. Seat inventory: never sell a seat twice

![Two fans racing to reserve one seat, with the inventory service conditionally updating the SQL seat row](image-1.png)

Fan 2's request runs after Fan 1 has changed the seat status to `HELD`. Its condition fails, so the update affects zero rows. The inventory service returns `409 Conflict` (“just taken”).

### 2. On-sale spike and virtual waiting room

![Virtual waiting room using a Redis sorted set and admission workers before requests reach inventory](image-2.png)

- Step 3 saves each fan's place in the queue and returns a queue number, such as “You are number 55.”
- At step 5, the page polls `GET /queue/{ticket}` every few seconds:
  - If admitted, the response contains a signed JWT.
  - Otherwise, the response contains the fan's current place in the queue.

### 3. Seat map and fast availability reads

Split the seat map into two parts:

- The drawing (seat positions, rows, and price tiers) rarely changes and is served by the CDN.
- The frequently changing available/taken state comes from a small bitmap in Redis. SQL is consulted only when the fan selects a seat.

![Seat-map drawing served by the CDN and seat availability served from a Redis bitmap updated through Kafka](image-3.png)

- When the inventory service changes a seat in SQL to `HELD` or `SOLD`, it writes an outbox row in the same transaction.
- The relay publishes the outbox event to Kafka as `seats.changed`.
- The bitmap updater reads the event and runs `SETBIT avail:e_42 <seat index> 1` (or `0` when the seat is released). The delay is well under one second.
- The fan's page polls the availability API every few seconds to get the latest seat map. The page can use SSE for hot events.

### 4. Checkout and payments

Payments can be slow, so the order is:

1. Hold the seat.
2. Ask the bank to authorize the payment (set the money aside).
3. Mark the seat `SOLD` in one database transaction.
4. Capture the money only after that.

![Checkout flow showing seat holds, payment authorization, order confirmation, capture, ticket issuance, and notification](image-4.png)

- The fan taps a seat and the app sends `POST /holds`. Inventory changes the seat from available to held and creates a `holds` row.
- Inventory replies with `201 Created` and `{ "holdId": "<id>", "expiresAt": "<timestamp>" }`.
- The app shows a 10-minute countdown.
- The fan enters card details and taps Pay. The app sends `POST /orders` with the hold ID, payment method ID, and an idempotency key.

### 5. Search

Searching text and filters is separate from booking seats. A separate copy of event data is kept in Elasticsearch; searches do not use the booking database.

![Event search flow from the API gateway through the search service to Elasticsearch, with event updates indexed asynchronously](image-5.png)

### 6. Database tables

Use PostgreSQL, sharded by `event_id`.

| Table | Known fields | Relationship or purpose |
| --- | --- | --- |
| `venues` | Not specified | Venue data. |
| `events` | Not specified | An event has many seats. |
| `seats` | `event_id`, `seat_id`, `status` (`AVL`, `HELD`, `SOLD`), `hold_id`, `hold_expires_at` | Seats for an event. |
| `holds` | `hold_id` | Temporary seat holds. |
| `orders` | `id`, `hold_id`, `status` (`CREATED`, `CONFIRMED`, `FAILED`, `CANCELLED`) | Orders are associated with holds. |
| `tickets` | `order_id` | An order has many tickets. |
| `payments` | `order_id` | Payments are associated with orders. |
| `outbox` | Event contents not specified | Events are written with the related database change and relayed to Kafka. |

### 13. Scaling and hot spots

- **10 million fans arrive at once:** The CDN serves the status page, and the waiting room absorbs the spike.
- **250,000 seat-map reads/s:** Use a Redis bitmap, a 2-second micro-cache, and the CDN for the drawing.
- **One hot event overloads its shard:** Shard by `event_id`; place a hot event on its own shard or a larger machine. Queue admission limits concurrent writes.

## Final design

![Final design showing event search, queue admission, inventory, order and payment services, SQL, Redis, Kafka, ticketing, and notifications](image-6.png)

### Flow

1. The fan opens the app and searches for an event.
2. The event is searched in Elasticsearch; event details are then retrieved from SQL and served through the CDN.
3. If the event is on a hot sale, the fan joins the waiting room and gets a place in the queue. Redis serves the queue.
4. Admission workers let fans in one round at a time.
5. The fan receives a signed token valid for 15 minutes.
6. The seat map loads: the drawing comes from the CDN, and the available/taken colors come from the bitmap.
7. The fan picks seats.
8. The gateway verifies the token.
9. Inventory conditionally updates the seats from available to held for 10 minutes.
10. The seat change is written to the outbox.
11. The change is published to Kafka.
12. The bitmap updater sets the bit so other fans see the seats as gray.
13. The fan page creates an order with an idempotency key and asks the bank to authorize the payment.
14. In one transaction, the seats are set to sold, the order is confirmed, tickets are created, and an outbox row is written.
15. The `order.confirm` topic reaches the payment service, which captures the money idempotently.
16. The ticket service creates QR codes and PDFs; notifications send email and push messages.
