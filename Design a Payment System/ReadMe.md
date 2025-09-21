Question: Design a Payment System (Stripe / UPI)

-------------------------------------------------------------------------------------------------------

Mini brief: Process payments securely, handle retries, refunds, and fraud detection.

-------------------------------------------------------------------------------------------------------

System Design topics: ACID vs eventual consistency, idempotency, async events, retries.

-------------------------------------------------------------------------------------------------------

Architecture topics: Event-driven microservices, PCI compliance, async workflows.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot, Spring Security, Kafka events, @Transactional.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Express/NestJS, Stripe/UPI SDK, JWT auth, Kafka/RabbitMQ.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Payment Service, Order Service, Event Queue, Fraud detection
•	Flow: Checkout → Payment gateway → Event processed → Update order → Notify
•	Scaling: Microservices, distributed transactions, retries for failures

-------------------------------------------------------------------------------------------------------

LLD
DB Schema:
CREATE TABLE payments (
  id BIGINT PRIMARY KEY,
  order_id BIGINT,
  status VARCHAR(20),
  amount DECIMAL,
  created_at TIMESTAMP
);
Java Classes: PaymentService, OrderService
Node/TS Classes: PaymentService, OrderService
API Endpoints:
•	POST /payment → initiate
•	POST /payment/callback → handle confirmation
Design Patterns: Saga, Repository, Observer (async events)

-------------------------------------------------------------------------------------------------------