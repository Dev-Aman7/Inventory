# User Stories - Inventory Hold Service

---

## US-001: View Current Inventory

**Priority:** High  
**Story Points:** 5  
**Epic:** Inventory Management

### Description

As a **user**,  
I want to **retrieve current inventory levels**,  
So that **I can verify product availability before creating holds**.

### Acceptance Criteria

- [ ] API endpoint `GET /api/inventory` returns all products with available quantities
- [ ] Response includes ProductId, Name, and AvailableQuantity
- [ ] Inventory data is cached in Redis with 60-second TTL
- [ ] Cache is invalidated when inventory is mutated
- [ ] Returns HTTP 200 with valid data
- [ ] Returns HTTP 500 if database is unavailable
- [ ] Swagger/OpenAPI documents `GET /api/inventory` with response schema and 200/500 status codes

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Retrieve inventory from cache | Products exist in DB and cache is warm | GET /api/inventory | Returns cached data within milliseconds |
| Retrieve inventory on cache miss | Products exist in DB but cache is empty | GET /api/inventory | Returns data from DB and populates cache |
| Retrieve inventory after mutation | Inventory has been updated | GET /api/inventory is called after hold creation | Cache is invalidated and fresh data is returned |
| Empty inventory | No products seeded | GET /api/inventory | Returns empty array with HTTP 200 |
| Database unavailable | MongoDB connection fails | GET /api/inventory | Returns HTTP 500 with error message |
| Swagger documentation | Inventory endpoint implemented | View `GET /api/inventory` in Swagger | Shows summary, response schema, example response, and 200/500 status codes |

### Technical Requirements

- Redis caching with 60-second TTL
- MongoDB query optimization for read performance
- Cache key: `inventory:all`
- Idempotent operation
- XML documentation and `ProducesResponseType` attributes for Swagger

### Business Rules

- All available quantities must be non-negative (BR-001)
- Cache should reduce database load

---

## US-002: Create Inventory Hold

**Priority:** Critical  
**Story Points:** 13  
**Epic:** Hold Management

### Description

As a **user**,  
I want to **create a hold for one or more products**,  
So that **inventory is reserved during checkout and prevents overselling**.

### Acceptance Criteria

- [ ] API endpoint `POST /api/holds` accepts request with array of items (ProductId, Quantity)
- [ ] Validates that all requested products exist
- [ ] Validates that requested quantities are positive integers
- [ ] Validates that sufficient inventory is available for all items atomically
- [ ] Creates Hold with status "Active" and expiration time (default: 15 minutes)
- [ ] Atomically reserves inventory in MongoDB
- [ ] Returns HTTP 201 with Hold details (HoldId, Status, CreatedAt, ExpiresAt)
- [ ] Publishes `HoldCreated` event to RabbitMQ
- [ ] Invalidates inventory cache
- [ ] Returns HTTP 400 for invalid input
- [ ] Returns HTTP 409 if insufficient inventory
- [ ] Swagger/OpenAPI documents `POST /api/holds` with request schema, response schema, examples, and 201/400/409/500 status codes

### Request/Response Format

**Request:**
```json
{
  "items": [
    { "productId": "SKU-001", "quantity": 5 },
    { "productId": "SKU-002", "quantity": 2 }
  ]
}
```

**Response (201):**
```json
{
  "holdId": "HOLD-abc123",
  "status": "Active",
  "createdAt": "2026-06-28T10:30:00Z",
  "expiresAt": "2026-06-28T10:45:00Z",
  "items": [
    { "productId": "SKU-001", "quantity": 5 },
    { "productId": "SKU-002", "quantity": 2 }
  ]
}
```

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Create hold with valid items | 10 units of SKU-001 available | POST /api/holds with 5 units of SKU-001 | Hold created with status "Active", HTTP 201 |
| Create hold with multiple items | 10 SKU-001, 20 SKU-002 available | POST /api/holds with 5 SKU-001 and 10 SKU-002 | Both items reserved atomically, hold created |
| Insufficient inventory for one item | 3 units of SKU-001 available | POST /api/holds with 5 units | Returns HTTP 409, no inventory reserved |
| Invalid product ID | SKU-999 doesn't exist | POST /api/holds with SKU-999 | Returns HTTP 400 with error message |
| Negative quantity | - | POST /api/holds with -5 quantity | Returns HTTP 400 with validation error |
| Zero quantity | - | POST /api/holds with 0 quantity | Returns HTTP 400 with validation error |
| Empty items array | - | POST /api/holds with empty items | Returns HTTP 400 with validation error |
| Event published | Hold created successfully | HoldCreated event | Event appears in RabbitMQ within 100ms |
| Cache invalidated | Cache had inventory data | Hold created | Next GET /api/inventory returns fresh data |
| Concurrent hold creation | 10 units available, 2 concurrent requests for 6 units each | Both requests arrive simultaneously | First succeeds, second fails with HTTP 409 |
| Swagger documentation | Create hold endpoint implemented | View `POST /api/holds` in Swagger | Shows item request fields, hold response schema, examples, and all expected error responses |
| Swagger Try-It-Out | Swagger UI loaded | Execute `POST /api/holds` with valid data | Request reaches backend and displays HTTP 201 response |

### Technical Requirements

- MongoDB atomic operations for inventory reservation
- Transactional consistency
- Idempotent HoldId generation (UUID v4)
- Default expiration: 15 minutes (configurable via BR-002)
- RabbitMQ event publishing (async)
- Input validation using FluentValidation or similar
- Circuit breaker for RabbitMQ (non-blocking failure)
- XML documentation, example payloads, and `ProducesResponseType` attributes for Swagger

### Business Rules

- Inventory cannot go negative (BR-001)
- Hold expiration is configurable, default 15 minutes (BR-002)
- Each Hold contains one or more Hold Items (BR-005)

### Dependencies

- MongoDB connection
- Redis connection (for cache invalidation)
- RabbitMQ connection

---

## US-003: Retrieve Hold Details

**Priority:** High  
**Story Points:** 5  
**Epic:** Hold Management

### Description

As a **user**,  
I want to **retrieve details of a specific hold**,  
So that **I can verify hold status and expiration time**.

### Acceptance Criteria

- [ ] API endpoint `GET /api/holds/{id}` returns hold details
- [ ] Detects if hold has expired and returns appropriate status
- [ ] If hold is expired, inventory is automatically restored (side effect)
- [ ] Returns HTTP 200 with hold details (HoldId, Status, Items, CreatedAt, ExpiresAt)
- [ ] Returns HTTP 404 if hold doesn't exist
- [ ] Returns HTTP 410 Gone if hold was already released
- [ ] Swagger/OpenAPI documents `GET /api/holds/{id}` with path parameter, response schema, and 200/404/410/500 status codes

### Response Format

**Response (200 - Active):**
```json
{
  "holdId": "HOLD-abc123",
  "status": "Active",
  "createdAt": "2026-06-28T10:30:00Z",
  "expiresAt": "2026-06-28T10:45:00Z",
  "items": [
    { "productId": "SKU-001", "quantity": 5 }
  ]
}
```

**Response (200 - Expired):**
```json
{
  "holdId": "HOLD-abc123",
  "status": "Expired",
  "createdAt": "2026-06-28T10:30:00Z",
  "expiresAt": "2026-06-28T10:45:00Z",
  "items": [
    { "productId": "SKU-001", "quantity": 5 }
  ]
}
```

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Retrieve active hold | Hold created 2 minutes ago, 15-min expiry | GET /api/holds/{id} | Returns status "Active", HTTP 200 |
| Retrieve expired hold | Hold created 20 minutes ago, expired 5 minutes ago | GET /api/holds/{id} | Returns status "Expired", HTTP 200, inventory restored |
| Hold not found | Hold ID doesn't exist | GET /api/holds/INVALID-ID | Returns HTTP 404 |
| Released hold | Hold was released 10 minutes ago | GET /api/holds/{id} | Returns status "Released", HTTP 200 |
| Expiration side effect | Hold just expired | GET /api/holds/{id} detects expiration | Inventory is restored, status updated to "Expired" |
| Swagger documentation | Retrieve hold endpoint implemented | View `GET /api/holds/{id}` in Swagger | Shows required `id` path parameter, hold response schema, and 404/410 error responses |

### Technical Requirements

- Timestamp comparison for expiration detection
- Atomic inventory restoration on expiration detection
- Minimal query performance (index on HoldId)
- XML documentation and `ProducesResponseType` attributes for Swagger

### Business Rules

- Expired Holds cannot be manually released (BR-004)

---

## US-004: Release Hold Manually

**Priority:** High  
**Story Points:** 8  
**Epic:** Hold Management

### Description

As a **user**,  
I want to **manually release a hold and restore inventory**,  
So that **inventory becomes available again when checkout is cancelled or completed**.

### Acceptance Criteria

- [ ] API endpoint `DELETE /api/holds/{id}` releases the hold
- [ ] Inventory is atomically restored
- [ ] Hold status changes to "Released"
- [ ] Publishes `HoldReleased` event to RabbitMQ
- [ ] Invalidates inventory cache
- [ ] Returns HTTP 204 No Content on success
- [ ] Returns HTTP 404 if hold doesn't exist
- [ ] Returns HTTP 410 if hold already released (BR-003)
- [ ] Returns HTTP 410 if hold already expired (BR-004)
- [ ] Returns HTTP 409 if hold expired during request processing
- [ ] Swagger/OpenAPI documents `DELETE /api/holds/{id}` with path parameter and 204/404/409/410/500 status codes

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Release active hold | Hold is active with 5 SKU-001 reserved | DELETE /api/holds/{id} | Inventory restored, status "Released", HTTP 204 |
| Release already released hold | Hold status is "Released" | DELETE /api/holds/{id} | Returns HTTP 410, no change |
| Release expired hold | Hold status is "Expired" | DELETE /api/holds/{id} | Returns HTTP 410, no change (BR-004) |
| Hold not found | Hold ID doesn't exist | DELETE /api/holds/{id} | Returns HTTP 404 |
| Event published | Hold released successfully | HoldReleased event | Event appears in RabbitMQ within 100ms |
| Cache invalidated | Cache had inventory data | Hold released | Next GET /api/inventory returns fresh data |
| Race condition: expiration during release | Hold is about to expire when release is called | DELETE /api/holds/{id} just as hold expires | Returns HTTP 409 Conflict |
| Swagger documentation | Release hold endpoint implemented | View `DELETE /api/holds/{id}` in Swagger | Shows required `id` path parameter, no-content success response, and all expected error responses |

### Technical Requirements

- MongoDB atomic operations
- Transactional consistency
- RabbitMQ event publishing (async)
- Idempotency: releasing already released hold should return same status
- XML documentation and `ProducesResponseType` attributes for Swagger

### Business Rules

- Released Holds cannot be released again (BR-003)
- Expired Holds cannot be manually released (BR-004)

---

## US-005: Automatic Hold Expiration

**Priority:** Critical  
**Story Points:** 13  
**Epic:** Background Processing

### Description

As a **system**,  
I want to **automatically detect and expire holds**,  
So that **inventory is restored when holds expire and prevents indefinite reservations**.

### Acceptance Criteria

- [ ] Background service runs periodically to detect expired holds
- [ ] Checks for holds with ExpiresAt < current time and status "Active"
- [ ] Atomically restores inventory for expired holds
- [ ] Updates hold status to "Expired"
- [ ] Publishes `HoldExpired` event to RabbitMQ for each expired hold
- [ ] Invalidates inventory cache after processing
- [ ] Logs expired holds processed (audit trail)
- [ ] Handles database unavailability gracefully (retries)
- [ ] Runs at least every 60 seconds (configurable)
- [ ] Supports concurrent execution without double-processing

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Single expired hold detected | 1 expired hold exists | Background service runs | Hold marked "Expired", inventory restored, event published |
| Multiple expired holds processed | 5 expired holds exist | Background service runs | All 5 processed atomically, events published for each |
| No expired holds | All holds are active | Background service runs | No changes, no events published |
| Partial processing on DB error | 3 expired holds, DB becomes unavailable mid-process | Background service processes | Already processed holds remain "Expired", others retry next cycle |
| Cache invalidation | Cache is warm with inventory | Background service processes expired hold | Cache invalidated, next read returns fresh data |
| Audit logging | Expired holds processed | Background service completes | Log entry created for each hold (timestamp, holdId, items restored) |
| Concurrent background executions | 2 instances of background service running | Both detect same expired hold | Only one processes, other skips (distributed lock) |

### Technical Requirements

- Background service (HostedService in ASP.NET Core)
- Configurable execution interval (default: 60 seconds)
- Distributed lock mechanism (MongoDB, Redis, or database-level)
- Batch processing for performance
- Error handling and retry logic
- Comprehensive logging and audit trail
- Atomic MongoDB operations

### Business Rules

- Hold expiration is configurable, default 15 minutes (BR-002)

---

## US-006: Initialize Inventory with Seed Data

**Priority:** High  
**Story Points:** 5  
**Epic:** System Setup

### Description

As a **system**,  
I want to **seed at least five products during startup**,  
So that **inventory is available for testing and operations without manual data entry**.

### Acceptance Criteria

- [ ] Application startup initializes database with at least 5 products
- [ ] Each product has ProductId, Name, and AvailableQuantity
- [ ] Idempotent: running multiple times doesn't create duplicates
- [ ] Seeds only if products don't already exist
- [ ] Default quantities are reasonable (e.g., 100+ units per product)
- [ ] Products include realistic names (e.g., "Laptop", "Monitor", "Keyboard")
- [ ] Seeding completes before application is fully ready

### Seed Data

| ProductId | Name | Initial Quantity |
|-----------|------|------------------|
| SKU-001 | Laptop | 50 |
| SKU-002 | Monitor | 100 |
| SKU-003 | Keyboard | 200 |
| SKU-004 | Mouse | 300 |
| SKU-005 | Headphones | 150 |

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| First startup | Empty database | Application starts | 5 products created with correct data |
| Second startup | 5 products already exist | Application restarts | No duplicates, same 5 products exist |
| Partial data | 2 products exist | Application starts | Only missing 3 products are created |
| Database unavailable | MongoDB connection fails | Application startup | Startup fails with clear error message |
| Verify via API | Products seeded | GET /api/inventory | All 5 products returned |

### Technical Requirements

- Startup initialization logic (IHostedService or similar)
- Idempotency: check existence before insert
- Database transaction for atomicity

---

## US-007: Display Inventory Dashboard

**Priority:** Medium  
**Story Points:** 8  
**Epic:** Frontend UI

### Description

As a **user**,  
I want to **view a real-time dashboard of current inventory levels**,  
So that **I can monitor stock availability and make decisions**.

### Acceptance Criteria

- [ ] Dashboard displays all products with current available quantities
- [ ] Quantities update automatically every 5-10 seconds (polling or WebSocket)
- [ ] Shows ProductId, Name, and AvailableQuantity in a table or list
- [ ] Displays "Loading..." state while fetching data
- [ ] Displays error message if inventory service is unavailable
- [ ] UI is responsive and works on desktop/tablet
- [ ] No authentication required for MVP

### UI Requirements

- Table with columns: ProductId, Name, AvailableQuantity
- Auto-refresh indicator (visual feedback)
- Error notification component
- Loading spinner
- Last updated timestamp

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Dashboard loads | Inventory service returns data | Dashboard renders | All products displayed with quantities |
| Auto-refresh works | Dashboard is open, inventory changes | 10 seconds pass | New quantities displayed |
| Service unavailable | Inventory service is down | Dashboard attempts to load | Error message displayed, UI stable |
| Quantity change visible | Hold is released, 5 units restored | Dashboard refreshes | Updated quantity appears |

### Technical Requirements

- React component with TypeScript
- Vite for build tooling
- Redux Toolkit Query for data fetching
- Polling mechanism (setInterval) or WebSocket
- Error boundary component

---

## US-008: Create Hold via Dashboard

**Priority:** Medium  
**Story Points:** 8  
**Epic:** Frontend UI

### Description

As a **user**,  
I want to **create a hold directly from the dashboard**,  
So that **I can reserve inventory for manual operations**.

### Acceptance Criteria

- [ ] Dashboard has a "Create Hold" button or form
- [ ] Form allows selecting products and quantities
- [ ] Form validates quantities are positive integers
- [ ] Submit creates hold via `POST /api/holds`
- [ ] Success message displays with Hold ID and expiration time
- [ ] Error message displays if hold creation fails (e.g., insufficient inventory)
- [ ] Form clears after successful submission
- [ ] Inventory dashboard updates automatically after successful creation

### Form Fields

- Product selector (dropdown or multi-select)
- Quantity input field (number, min 1)
- Submit button
- Cancel button

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Create hold with valid data | Dashboard open, 10 SKU-001 available | Select SKU-001, enter 5, click Submit | Success message with Hold ID displayed |
| Create hold with insufficient inventory | 3 SKU-001 available | Select SKU-001, enter 5, click Submit | Error message: "Insufficient inventory" |
| Invalid quantity | - | Enter -5 or 0 quantity | Form validation error before submit |
| Multiple items | 10 SKU-001, 20 SKU-002 available | Select both products, enter quantities, submit | Hold created with both items |
| Service error | Backend returns 500 | Submit form | Error message displayed, form remains open |
| Auto-refresh inventory | Hold created successfully | Dashboard re-fetches | Inventory quantities updated |

### Technical Requirements

- React form component with validation
- TypeScript types for request/response
- Error handling and user feedback
- Redux Toolkit Query mutation
- Form reset after success

---

## US-009: View Active Holds

**Priority:** Medium  
**Story Points:** 5  
**Epic:** Frontend UI

### Description

As a **user**,  
I want to **view all active holds**,  
So that **I can monitor reservations and understand current hold status**.

### Acceptance Criteria

- [ ] Dashboard displays list of active holds
- [ ] Each hold shows: HoldId, Status, CreatedAt, ExpiresAt, Items
- [ ] Holds are sorted by expiration time (closest expiring first)
- [ ] Displays countdown timer for time remaining
- [ ] Updates automatically every 5 seconds
- [ ] Shows "No active holds" message if empty
- [ ] Displays error if service unavailable

### Display Information

- HoldId
- Status (Active, Expired, Released)
- Created time
- Expiration time
- Items (ProductId, Quantity)
- Time remaining (countdown)
- Release button (for Active holds)

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Display active holds | 3 active holds exist | Dashboard renders | All 3 holds displayed with details |
| Sort by expiration | Holds expire at 10:45, 10:50, 10:40 | Dashboard renders | Sorted by expiration: 10:40, 10:45, 10:50 |
| Countdown updates | Hold expires in 5 minutes | Dashboard updates | Countdown decreases each second |
| No holds | No holds exist | Dashboard renders | "No active holds" message displayed |
| Hold expires during view | Hold has 10 seconds remaining | User watches dashboard | Hold status changes to "Expired", removed from active list |
| Service error | Backend returns error | Dashboard loads holds | Error message displayed |

### Technical Requirements

- React table/list component
- Real-time countdown timer
- Redux Toolkit Query for data fetching
- Polling mechanism

---

## US-010: Release Hold via Dashboard

**Priority:** Medium  
**Story Points:** 5  
**Epic:** Frontend UI

### Description

As a **user**,  
I want to **release a hold from the dashboard**,  
So that **I can manually restore inventory when needed**.

### Acceptance Criteria

- [ ] Each active hold in the list has a "Release" button
- [ ] Clicking "Release" confirms action with a modal dialog
- [ ] Sends `DELETE /api/holds/{id}` request
- [ ] Success message displays with confirmation
- [ ] Hold is removed from the active holds list
- [ ] Inventory is immediately updated
- [ ] Error message displays if release fails
- [ ] Disabled/grayed out for expired or released holds

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Release active hold | Active hold displayed | Click Release, confirm | Hold removed from list, success message shown |
| Confirm before release | Release button clicked | Confirmation modal appears | User can confirm or cancel |
| Hold released successfully | User confirmed release | Backend processes request | "Hold released" message, inventory updates |
| Release fails | Backend returns error | User clicks Release | Error message displayed, hold remains |
| Expired hold has no release button | Hold is expired | Dashboard displays hold | Release button is disabled/hidden |

### Technical Requirements

- Confirmation modal component
- Redux Toolkit Query mutation
- Error handling and notifications
- Auto-refresh inventory after success

---

## US-011: Event Publishing to RabbitMQ

**Priority:** High  
**Story Points:** 8  
**Epic:** Integration

### Description

As a **user**,  
I want to **receive inventory hold events**,  
So that **I can react to inventory state changes and maintain data consistency**.

### Acceptance Criteria

- [ ] `HoldCreated` event published when hold is created
- [ ] `HoldReleased` event published when hold is released
- [ ] `HoldExpired` event published when hold expires
- [ ] Events contain: EventId, EventType, HoldId, Timestamp, Items, AggregateId
- [ ] Events published to RabbitMQ asynchronously (non-blocking)
- [ ] Publishing failure doesn't block hold creation/release (circuit breaker)
- [ ] Events can be consumed by external systems
- [ ] Events are JSON serialized

### Event Schemas

**HoldCreated:**
```json
{
  "eventId": "EVENT-abc123",
  "eventType": "HoldCreated",
  "aggregateId": "HOLD-abc123",
  "timestamp": "2026-06-28T10:30:00Z",
  "holdId": "HOLD-abc123",
  "items": [
    { "productId": "SKU-001", "quantity": 5 }
  ],
  "expiresAt": "2026-06-28T10:45:00Z"
}
```

**HoldReleased:**
```json
{
  "eventId": "EVENT-def456",
  "eventType": "HoldReleased",
  "aggregateId": "HOLD-abc123",
  "timestamp": "2026-06-28T10:40:00Z",
  "holdId": "HOLD-abc123"
}
```

**HoldExpired:**
```json
{
  "eventId": "EVENT-ghi789",
  "eventType": "HoldExpired",
  "aggregateId": "HOLD-abc123",
  "timestamp": "2026-06-28T10:50:00Z",
  "holdId": "HOLD-abc123",
  "items": [
    { "productId": "SKU-001", "quantity": 5 }
  ]
}
```

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| HoldCreated published | Hold created successfully | Event published | RabbitMQ receives event with correct schema |
| HoldReleased published | Hold released | Event published | RabbitMQ receives HoldReleased event |
| HoldExpired published | Hold expires via background service | Event published | RabbitMQ receives HoldExpired event |
| Event contains correct data | Hold created with specific items | Event published | Event contains accurate HoldId, items, timestamp |
| Publishing doesn't block creation | RabbitMQ is slow | POST /api/holds completes | Response returns before RabbitMQ acknowledges (async) |
| Publishing failure handled | RabbitMQ is unavailable | Hold creation attempted | Hold still created, event queued for retry (circuit breaker) |

### Technical Requirements

- RabbitMQ connection management
- Event serialization (System.Text.Json)
- Circuit breaker pattern for failed publishes
- Async event publishing
- Unique EventId generation (GUID)
- Configurable RabbitMQ settings

---

## US-012: Cache Invalidation on Inventory Mutation

**Priority:** High  
**Story Points:** 5  
**Epic:** Performance

### Description

As a **system**,  
I want to **invalidate inventory cache when inventory is mutated**,  
So that **subsequent reads return fresh data and prevent stale information**.

### Acceptance Criteria

- [ ] Cache invalidated immediately after hold creation
- [ ] Cache invalidated immediately after hold release
- [ ] Cache invalidated after automatic hold expiration
- [ ] Cache invalidation doesn't block the mutation operation
- [ ] Next `GET /api/inventory` returns fresh data from database
- [ ] No duplicate cache keys
- [ ] Invalidation works across distributed instances (Redis)

### Test Cases

| Scenario | Given | When | Then |
|----------|-------|------|------|
| Hold creation invalidates cache | Inventory cached with 10 SKU-001 | Hold created (5 SKU-001 reserved) | Cache key deleted, next read queries DB |
| Hold release invalidates cache | Cache contains old quantities | Hold released (5 SKU-001 restored) | Cache key deleted, next read gets fresh data |
| Expiration invalidates cache | Cache is warm | Background service expires hold | Cache invalidated, next read queries DB |
| Subsequent read is fresh | Cache invalidated | GET /api/inventory called | Returns updated quantities from DB |
| No premature expiration | Cache set with 60-second TTL | 30 seconds pass | Cache still valid |

### Technical Requirements

- Redis DELETE operation on cache key
- Non-blocking invalidation (async/fire-and-forget)
- Consistent cache key naming: `inventory:all`
- Distributed cache support

---

## Testing Strategy Summary

### Unit Tests

- **Hold Creation Logic:** Validation, inventory reservation, event publishing
- **Hold Release Logic:** Status checks, inventory restoration
- **Expiration Detection:** Timestamp comparison, batch processing
- **Inventory Management:** Quantity calculations, negative prevention
- **Event Publishing:** Serialization, error handling

### Integration Tests

- **Inventory Reservation:** MongoDB atomic operations
- **Cache Invalidation:** Redis cache behavior
- **Event Publishing:** RabbitMQ message delivery
- **Background Service:** Periodic expiration processing

### Concurrency Tests

- **Concurrent Holds:** Multiple requests for same inventory
- **Hold Release Race:** Release vs. expiration timing
- **Distributed Expiration:** Multiple background service instances

### System Tests

- **End-to-End Flows:** Create → Retrieve → Release
- **Dashboard Operations:** UI → API → Database
- **Event Consumption:** Events published and correctly formatted

### Test Tools

- xUnit for unit tests
- Moq for mocking dependencies
- Docker Compose for integration test infrastructure
- TestContainers for isolated database instances

---

## Definition of Done

Each user story is complete when:

- [ ] All acceptance criteria met
- [ ] Unit tests written and passing (>80% coverage)
- [ ] Integration tests written and passing
- [ ] Code reviewed and approved
- [ ] No console errors or warnings
- [ ] Logging implemented for debugging
- [ ] Documentation updated
- [ ] Performance verified (e.g., no N+1 queries)
- [ ] Error handling implemented
- [ ] Deployed to staging environment
