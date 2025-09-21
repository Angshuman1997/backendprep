Question: Design a Social Media Comment System

-------------------------------------------------------------------------------------------------------

Mini brief: Users can comment on posts, support nested threads, likes, and notifications.

-------------------------------------------------------------------------------------------------------

System Design topics: Hierarchical data, pagination, caching, async notifications.

-------------------------------------------------------------------------------------------------------

Architecture topics: Microservices for posts/comments, async workers, caching layers.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot REST, JPA hierarchical mapping, Redis caching.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: NestJS/Express APIs, MongoDB nested documents, Redis cache.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Comment Service, Notification Service, Cache
•	Flow: User posts comment → save → push notification → cache hot threads
•	Scaling: Microservices per domain, cache hot comments, DB partitioning

-------------------------------------------------------------------------------------------------------

LLD
DB Schema (SQL):
CREATE TABLE comments (
  id BIGINT PRIMARY KEY,
  post_id BIGINT,
  parent_comment_id BIGINT NULL,
  user_id BIGINT,
  content TEXT,
  created_at TIMESTAMP
);
Java Classes: CommentService, NotificationService
Node/TS Classes: CommentService, NotificationService
API Endpoints:
•	POST /comments → add comment
•	GET /comments/:postId → fetch comments
Design Patterns: Repository, Observer (notifications), Composite (nested comments)

-------------------------------------------------------------------------------------------------------