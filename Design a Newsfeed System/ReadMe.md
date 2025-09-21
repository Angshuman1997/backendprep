Question: Design a Newsfeed System (Twitter/Instagram)

-------------------------------------------------------------------------------------------------------

Mini brief: Generate personalized feeds, handle billions of reads/writes, real-time updates.

-------------------------------------------------------------------------------------------------------

System Design topics: Fan-out/fan-in, caching, denormalization, ranking algorithms.

-------------------------------------------------------------------------------------------------------

Architecture topics: Microservices, distributed caching, async workers, CQRS.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot, Kafka consumers, Redis cache, ElasticSearch.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Express/NestJS APIs, Kafka, Redis cache, ElasticSearch/Mongo aggregation.

-------------------------------------------------------------------------------------------------------

High-Level Design (HLD)
•	Components: Post Service, Feed Service, Cache, Message Queue
•	Flow:
1.	User posts content → broadcast to followers (fan-out)
2.	Feed service compiles timelines
3.	Cache hot feeds → serve API requests
•	Scaling: Partition by user ID, multiple feed service instances, cache hot feeds

-------------------------------------------------------------------------------------------------------

Low-Level Design (LLD)
DB Schema:
CREATE TABLE posts (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_id BIGINT,
  content TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE feeds (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_id BIGINT,
  post_id BIGINT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Java Classes:
class FeedService {
    void addPostToFeed(Post post);
    List<Post> getUserFeed(Long userId);
}

@Entity
class Post {
    Long id;
    Long userId;
    String content;
    LocalDateTime createdAt;
}
Node/TS Classes:
class FeedService {
    async addPostToFeed(post: Post) {}
    async getUserFeed(userId: number): Promise<Post[]> {}
}

interface Post {
    id: number;
    userId: number;
    content: string;
    createdAt: Date;
}
API Endpoints:
•	POST /posts → create post
•	GET /feed/:userId → get feed
Design Patterns: Fan-out pattern, Repository, Observer for feed updates

-------------------------------------------------------------------------------------------------------