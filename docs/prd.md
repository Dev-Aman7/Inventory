# Product Requirements Document (PRD)

# Inventory Hold Service

**Version:** 1.0
**Author:** Aman
**Status:** Draft

---

# 1. Overview

## Purpose

The Inventory Hold Service provides the ability to temporarily reserve inventory during a customer's checkout session. When a customer initiates checkout, inventory is reserved for a configurable duration, preventing overselling while the purchase is completed.

If the customer completes or cancels the checkout—or the reservation expires—the inventory becomes available again.

The service is designed as an independent backend service following Domain-Driven Design (DDD) principles with Clean Architecture.

---

# 2. Objectives

The system must:

* Prevent overselling of inventory.
* Support temporary inventory reservations.
* Automatically release expired holds.
* Publish lifecycle events for downstream systems.
* Provide fast inventory reads using Redis.
* Support concurrent requests safely using MongoDB atomic operations.
* Be fully containerized using Docker Compose.

---

# 3. Scope

## In Scope

### Backend

* Inventory management
* Inventory reservation (Hold)
* Hold expiration
* Hold release
* Redis caching
* RabbitMQ event publishing
* MongoDB persistence
* REST API
* Unit Tests

### Frontend

* Inventory dashboard
* Create Hold
* Active Holds
* Release Hold

---

## Out of Scope

* Authentication
* Authorization
* Payment processing
* Order Management
* Product Management
* User Management
* Notifications
* Reporting

---

# 4. Users

Primary user:

* Checkout System

Secondary user:

* Operations / Developer (via Frontend UI)

---

# 5. Functional Requirements

## Inventory

The system shall:

* Maintain available inventory quantities.
* Seed at least five products during startup.
* Prevent inventory from becoming negative.

---

## Hold Creation

The system shall:

* Accept one or more inventory items.
* Validate requested quantities.
* Verify inventory availability.
* Atomically reserve inventory.
* Create a Hold.
* Assign expiration time.
* Publish HoldCreated event.
* Return Hold details.

---

## Hold Retrieval

The system shall:

* Retrieve Hold by Id.
* Detect expired Holds.
* Return appropriate HTTP status.

---

## Hold Release

The system shall:

* Restore reserved inventory.
* Mark Hold as Released.
* Publish HoldReleased event.

---

## Hold Expiration

The system shall:

* Automatically detect expired Holds.
* Restore inventory.
* Mark Hold as Expired.
* Publish HoldExpired event.

---

# 6. Non-Functional Requirements

## Performance

Inventory read operations should be served from Redis whenever possible.

---

## Reliability

Inventory updates shall be performed atomically.

---

## Scalability

Business events shall be published asynchronously through RabbitMQ.

---

## Maintainability

The solution shall follow:

* Clean Architecture
* Domain Driven Design
* Dependency Injection
* SOLID Principles

---

# 7. Business Rules

BR-001

Inventory cannot become negative.

BR-002

Hold expiration is configurable.

Default:

15 minutes.

BR-003

Released Holds cannot be released again.

BR-004

Expired Holds cannot be manually released.

BR-005

Each Hold contains one or more Hold Items.

---

# 8. API Endpoints

POST /api/holds

Creates a new Hold.

---

GET /api/holds/{id}

Returns Hold details.

---

DELETE /api/holds/{id}

Releases Hold.

---

GET /api/inventory

Returns current inventory.

---

# 9. Domain Model

## Product

* ProductId
* Name
* AvailableQuantity

---

## Hold

* HoldId
* Status
* CreatedAt
* ExpiresAt

---

## HoldItem

* ProductId
* Quantity

---

# 10. Hold Lifecycle

Requested

↓

Inventory Reserved

↓

Hold Created

↓

Active

↓

Released

OR

Expired

---

# 11. Event Publishing

The system shall publish:

HoldCreated

HoldReleased

HoldExpired

RabbitMQ acts as an integration mechanism for downstream consumers and is not part of the synchronous business transaction.

---

# 12. Caching Strategy

Cache:

GET /inventory

TTL:

60 seconds

Cache shall be invalidated after inventory mutations.

---

# 13. Background Processing

A BackgroundService shall periodically:

* Detect expired Holds.
* Restore inventory.
* Publish HoldExpired.
* Update Hold status.

---

# 14. Error Handling

Meaningful HTTP status codes shall be returned.

Examples:

400 Bad Request

404 Not Found

409 Conflict

500 Internal Server Error

---

# 15. Testing

Minimum coverage:

* Hold Creation
* Hold Release
* Hold Expiration
* Validation
* Inventory Availability
* Concurrency Scenario
* Cache Invalidation
* Event Publishing

---

# 16. Technical Stack

Backend

* .NET 10
* ASP.NET Core
* MongoDB
* Redis
* RabbitMQ

Frontend

* React
* TypeScript
* Vite
* Redux Toolkit Query

Testing

* xUnit
* Moq

Deployment

* Docker
* Docker Compose

---

# 17. Future Enhancements

* Outbox Pattern
* Distributed Tracing
* Metrics
* OpenTelemetry
* Dead Letter Queues
* Retry Policies
* Inventory Audit Trail
* API Versioning
* Authentication
