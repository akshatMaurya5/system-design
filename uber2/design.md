# Ride-Hailing System Design

## 1. Overview

Design a ride-hailing platform that lets riders find and book nearby drivers, and lets drivers receive offers and manage trips. The system must support real-time driver locations, low-latency matching, trip tracking, and reliable payments.

## 2. Scale and Assumptions

- 100 million monthly active users
- 20 million rides per day
- Up to 1.5 million drivers online at peak
- Drivers send a location update every 4 seconds
- Riders receive real-time driver and trip updates

## 3. Requirements

### 3.1 Functional Requirements

**Riders can:**

- See nearby available cars on a map.
- Get fare and pickup ETA estimates for a pickup and drop-off.
- Request or cancel a ride.
- Track the assigned driver and real-time trip status.
- Choose a payment option.

**Drivers can:**

- Go online or offline.
- Stream their location while online.
- Receive ride offers and accept or decline within a time limit.
- Start and end a trip, and navigate to pickup and drop-off points.
- View their earnings.

### 3.2 Non-Functional Requirements

- **Consistent assignment:** A driver must not be assigned to more than one active ride at a time.
- **Location freshness:** Eventual consistency is acceptable for location data; a few seconds of staleness is tolerable.
- **Matching latency:** Assign a driver within 10 seconds of a ride request.
- **Nearby search latency:** Target approximately 100 ms.
- **Availability and scale:** Handle approximately 400,000 location writes per second and 1,000 ride requests per second at peak.
- **Payment safety:** Make payment operations idempotent to prevent duplicate charges.
- **Durability:** Do not lose trip or payment records.

## 4. Capacity Estimates

| Workload | Estimate |
| --- | --- |
| Average ride requests | 20 million rides/day ÷ 86,400 seconds/day ≈ 230 requests/second |
| Peak ride requests | At 3–4× average: approximately 700–1,000 requests/second |
| Driver location writes | 1.5 million online drivers ÷ 4 seconds ≈ 375,000 writes/second |

The design target rounds location traffic up to approximately 400,000 writes per second.

## 5. API Design

### 5.1 Rider APIs

| Operation | Endpoint | Purpose |
| --- | --- | --- |
| Find nearby drivers | `GET /v1/nearby-drivers?lat={lat}&lng={lng}` | Return available cars for the map. |
| Get an estimate | `POST /v1/estimates` | Accept pickup and drop-off; return fare, ETA, surge multiplier, and expiration time. |
| Request a ride | `POST /v1/rides` | Accept pickup, drop-off, and estimate ID. Require an `Idempotency-Key` header. |
| Get ride status | `GET /v1/rides/{rideId}` | Return status, assigned driver, and ETA. |
| Cancel a ride | `POST /v1/rides/{rideId}/cancel` | Cancel a ride. |

### 5.2 Driver APIs

| Operation | Endpoint | Purpose |
| --- | --- | --- |
| Set availability | `POST /v1/drivers/status` | Set the driver to `online` or `offline`. |
| Stream events | `WS /v1/driver/stream` | Send location updates and receive ride offers. |
| Respond to an offer | `POST /v1/rides/{rideId}/accept` or `POST /v1/rides/{rideId}/decline` | Accept or decline a ride offer. |
| Start or end a trip | `POST /v1/rides/{rideId}/start` or `POST /v1/rides/{rideId}/end` | Update the trip lifecycle. |

### 5.3 Rider Updates

Push ride status and driver location updates to the rider over a WebSocket connection or push notification. An update can include:

```json
{
  "rideId": "ride-id",
  "status": "DRIVER_ASSIGNED",
  "driver": {},
  "eta": 300,
  "location": {
    "lat": 12.97,
    "lng": 77.59
  }
}
```

## 6. High-Level Architecture

![High-level architecture showing the rider and driver clients, API gateway, ride service, matching service, location service, SQL database, and Redis location database](image.png)

The API gateway handles authentication, rate limiting, routing, TLS termination, and real-time connections. The ride service manages fare estimates and trip state. The matching service finds nearby drivers using the location service and live location index. Ride and driver records are stored in the primary SQL database; current driver locations are held in Redis.

## 7. Driver Location and Nearby Search

![Driver location tracking and nearby search flow, including the real-time gateway, location service, Redis, Kafka, surge processing, route history, and trip tracking](image-1.png)

### 7.1 Location Ingestion

1. A driver sends a GPS update approximately every 4 seconds over the real-time gateway.
2. The location service updates the driver's latest position and availability in Redis.
3. The location service publishes location events to Kafka for downstream consumers, including surge processing, route-history storage, and rider trip tracking.

Redis stores the latest position and indexes drivers by H3 cell. The location entry has a short TTL (approximately 15 seconds) so a driver who stops reporting is no longer treated as available.

Example Redis commands:

```text
ZADD cell:{h3} 179889 D42
HSET driver:D42 lat 12.97 lng 77.59 status AVAILABLE ts 179889
EXPIRE driver:D42 15
```

`ZADD` adds a driver to the sorted set for a cell, scored by the location update timestamp. `HSET` stores the driver's latest location and status. The TTL expires stale driver data if updates stop.

Expiring the driver hash does not automatically remove its member from the cell's sorted set. Nearby searches must filter by a recent timestamp and clean up stale members; location updates must also remove the driver from the previous cell when the driver moves.

### 7.2 H3-Based Nearby Search

Use H3, a hierarchical hexagonal spatial index, to group drivers into geographic cells. To search, query the rider's cell and expand to surrounding cells using a `kRing` operation.

**Benefits:**

- Neighboring cells are at comparable distances, making ring-based expansion straightforward.
- The cell index can also support aggregating local rider and driver supply for surge pricing.

**Trade-off:** The system needs an H3 library and must account for cell boundaries when searching.

### 7.3 Location Data Flow

- **Redis:** Live location index and latest driver positions.
- **Kafka:** Stream of driver location updates for asynchronous consumers.
- **Route history:** Persist location history to Cassandra or object storage such as S3.
- **Trip tracker:** Consume driver locations and push relevant updates to riders.
- **Surge processing:** A Flink job can aggregate supply and demand by cell.

## 8. Matching and Ride Lifecycle

![Final system design showing ride and location services, SQL and Redis storage, driver offer locks, and notifications](image-3.png)

1. The rider requests a ride. The ride service stores the request in SQL before matching.
2. The matching service searches nearby H3 cells in Redis for eligible drivers.
3. The service offers the ride to one driver at a time. A Redis lock (for example, `SET ... NX PX 15s`) prevents concurrent offers from assigning the same driver to multiple rides during the offer window.
4. The driver accepts or declines. On acceptance, persist the assignment and ride state in SQL; on decline or timeout, continue with another candidate.
5. Notify the driver and rider, then deliver trip status and location updates as the ride progresses.
6. Expire live location records when driver updates stop, and filter or remove stale sorted-set entries so stale drivers are excluded from matching.

The assignment operation must enforce the one-driver-to-one-active-ride invariant, including when requests race or a driver response arrives near the offer timeout.

## 9. Pricing

Surge pricing can be based on the ratio of riders to available drivers in a cell. A baseline fare formula is:

```text
fare = (base fare
      + per-kilometer rate × distance
      + per-minute rate × duration
      + booking fee)
      × surge multiplier
```

## 10. Data Model

The primary SQL database is partitioned or shared by `cityId`.

### Driver

| Field | Description |
| --- | --- |
| `id` | Driver identifier |
| `cityId` | City identifier |
| `status` | `offline`, `available`, or `busy` |
| `currentRideId` | Active ride, if any |
| `vehicleId` | Vehicle identifier |
| `rating` | Driver rating |

### Ride

| Field | Description |
| --- | --- |
| `id` | Ride identifier |
| `cityId` | City identifier |
| `riderId` | Rider identifier |
| `driverId` | Assigned driver; null until assigned |
| `src` | Pickup coordinates |
| `dest` | Drop-off coordinates |
| `fareEstimated` | Estimated fare |
| `fareFinal` | Final fare |
| `status` | `requested`, `matching`, `driver_assigned`, `driver_arrived`, `in_progress`, `completed`, `cancelled`, or `no_drivers_available` |
| `idempotencyKey` | Key used to deduplicate ride requests |
| `requestedAt` | Request timestamp |
| `completedAt` | Completion timestamp |

## 11. Reliability and Open Design Considerations

- Keep ride and payment records durable in the primary database.
- Use idempotency keys for ride requests and payment operations.
- Treat live location as ephemeral and eventually consistent; use its TTL to discard stale entries.
- Enforce driver assignment atomically so concurrent matching attempts cannot assign one driver to multiple rides.
- The detailed payment workflow and payment data model are not specified in this design.
