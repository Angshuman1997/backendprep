Question: Design a Notification System (Email/SMS/Push)

-------------------------------------------------------------------------------------------------------

Mini brief: Send notifications reliably and at scale, support retries and batching.

-------------------------------------------------------------------------------------------------------

System Design topics: Message queues, delivery guarantees, batching, retry policies.

-------------------------------------------------------------------------------------------------------

Architecture topics: Event-driven, async workers, microservice separation.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot + Kafka, JavaMail API, async scheduling.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: NodeMailer, BullMQ/Redis queues, Kafka integration.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Notification Service, Event Queue, Worker Service, Delivery service (Email/SMS/Push)
•	Flow: App triggers event → queued → worker picks up → send notification → retry on failure
•	Scaling: Multiple workers, partition queues, monitor delivery failures

-------------------------------------------------------------------------------------------------------

LLD
DB Schema:
CREATE TABLE notifications (
  id BIGINT PRIMARY KEY,
  user_id BIGINT,
  type VARCHAR(20),
  payload TEXT,
  status VARCHAR(20),
  created_at TIMESTAMP
);
Java Classes: NotificationService, Worker
Node/TS Classes: NotificationService, Worker
API Endpoints:
•	POST /notify → send notification
•	GET /notify/:id/status → check delivery status
Design Patterns: Observer (event-driven), Repository, Singleton (queue client)

-------------------------------------------------------------------------------------------------------