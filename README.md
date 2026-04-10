# Event-driven Order Processing Showcase

Meta-repository for a multi-repo Java backend portfolio project.

## Goal
Demonstrate practical skills in Java 17, Spring Boot 3, event-driven architecture, microservices, messaging reliability, observability, and CI/CD.

## Repositories
- [order-api](https://github.com/Yaman96/order-api)
- [inventory-service](https://github.com/Yaman96/inventory-service)
- [payment-service](https://github.com/Yaman96/payment-service)
- [shipping-service](https://github.com/Yaman96/shipping-service)
- [notification-service](https://github.com/Yaman96/notification-service)
- [api-gateway](https://github.com/Yaman96/api-gateway)
- [platform-infra](https://github.com/Yaman96/platform-infra)
- [platform-contracts](https://github.com/Yaman96/platform-contracts)

## High-level architecture
```mermaid
flowchart LR
  client[Client]
  gateway[ApiGateway]
  orderApi[OrderApi]
  kafka[(Kafka)]
  inventory[InventoryService]
  payment[PaymentService]
  shipping[ShippingService]
  rabbit[(RabbitMQ)]
  notification[NotificationService]

  client --> gateway --> orderApi
  orderApi -->|"OrderCreated"| kafka
  kafka --> inventory
  kafka --> payment
  inventory -->|"InventoryReserved"| kafka
  payment -->|"PaymentAuthorized"| kafka
  kafka --> shipping
  shipping -->|"NotificationRequested"| rabbit
  rabbit --> notification
```

## Reliability scope
- Outbox pattern in publishers
- Idempotent consumers
- Retry with DLQ
- Correlation ID propagation
- Event contract versioning

## Progress
Track implementation details in each repository TODO and in this repository project board.
