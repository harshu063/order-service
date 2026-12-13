# Order Service

Spring Boot 3 / Java 21 service that owns order creation and customer order reads.

## Table of contents

- [What does this service do?](#what-does-this-service-do)
- [Services in this project](#services-in-this-project)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [How to run](#how-to-run)
- [Verification](#verification)
- [Current scope](#current-scope)
- [Author](#author)

## What does this service do?

Implemented foundation:

- OAuth2 resource-server enforcement (`orders.write` and `orders.read`).
- User- and tenant-scoped orders.
- Idempotent order creation with request-fingerprint conflict detection.
- Authoritative catalog snapshot validation via `GET /products/{id}`.
- MySQL/Flyway persistence and optimistic locking.
- Explicit order state transitions.
- Atomic `order.created.v1` transactional outbox record.

The Kafka payment-outcome consumer is implemented but disabled by default. An order-created outbox record is written atomically, but publishing that outbox is separate work. The service uses the single-tenant fallback `ORDER_DEFAULT_TENANT=default` when the issuer does not provide `tenant_id`.

## Services in this project

| Repository | Responsibility |
| --- | --- |
| [API-GATEWAY](https://github.com/harshu063/API-GATEWAY) | Routing and browser OIDC session. |
| [AuthenticationService](https://github.com/harshu063/AuthenticationService) | Accounts and OIDC issuer. |
| [products-categories-service](https://github.com/harshu063/products-categories-service) | Product/category source of truth. |
| [order-service](https://github.com/harshu063/order-service) | Customer orders and state transitions. |
| [PaymentService](https://github.com/harshu063/PaymentService) | Payment attempts and outcome events. |
| [notification-service](https://github.com/harshu063/notification-service) | Kafka event inbox; channel delivery planned. |
| [service-discovery](https://github.com/harshu063/service-discovery) | Optional Eureka registry. |
| [event-noti-frontend](https://github.com/harshu063/event-noti-frontend) | Browser workspace. |

## Getting started

Install Java 21 and Docker/MySQL. Clone this repository, start the catalog and authentication services, then set the environment from [`.env.example`](.env.example). Create the order database and use a dedicated DB user. The checkout currently contains no standalone database Compose file.

## Configuration

| Setting | Purpose |
| --- | --- |
| `ORDER_DB_URL`, `ORDER_DB_USERNAME`, `ORDER_DB_PASSWORD` | MySQL and Flyway persistence. |
| `ORDER_SERVER_PORT` | HTTP port; default 8083. |
| `AUTH_ISSUER_URI`, `AUTH_JWK_SET_URI`, `AUTH_AUDIENCE` | JWT validation. |
| `CATALOG_SERVICE_URI` | Authoritative catalog lookup; local default 8082. |
| `ORDER_DEFAULT_TENANT` | Local fallback when the token lacks `tenant_id`. |
| `ORDER_PAYMENT_OUTCOMES_KAFKA_ENABLED`, `KAFKA_BOOTSTRAP_SERVERS` | Opt-in Kafka outcome consumer. |

Do not commit real database passwords or bearer tokens.

## How to run

Set the values shown in `.env.example`, start MySQL, then run:

```powershell
.\mvnw.cmd spring-boot:run
```

## Verification

Run tests with:

```powershell
.\mvnw.cmd test
```

The MySQL integration tests use Testcontainers. `POST /orders` requires an `Idempotency-Key` and an authorized bearer token; `GET /orders` and `GET /orders/{orderId}` are scoped to the caller.

## Current scope

Order creation, customer reads, idempotency, catalog snapshot validation and payment-outcome handling exist. The Kafka outcome consumer is opt-in; the order-created outbox still needs a publisher. Do not assume a complete order-to-notification delivery path.

## Author

Harsh Gehlot
