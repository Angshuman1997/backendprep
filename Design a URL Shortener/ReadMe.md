Question: Design a URL Shortener (TinyURL/Bit.ly)

-------------------------------------------------------------------------------------------------------

Mini brief: Convert long URLs into short codes, handle redirection, prevent collisions, and scale to billions of URLs.

-------------------------------------------------------------------------------------------------------

System Design topics: Hashing, DB schema, caching, read-heavy optimization, analytics.

-------------------------------------------------------------------------------------------------------

Architecture topics: Stateless services, load balancers, DB sharding, caching layers.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot REST APIs, JPA/Hibernate, Redis integration.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Express routes, MongoDB/Postgres with Mongoose/Sequelize, Redis client.

-------------------------------------------------------------------------------------------------------

High-Level Design (HLD)
•	Components: API Gateway, URL Service, Database, Redis cache
•	Flow:
1.	POST /shorten → generate short code → save to DB + cache
2.	GET /{shortCode} → check cache → DB if miss → redirect
•	Scaling: Load balancer, DB sharding by hash prefix, cache layer for hot URLs

-------------------------------------------------------------------------------------------------------

Low-Level Design (LLD)
DB Schema (SQL):
CREATE TABLE urls (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  short_code VARCHAR(10) UNIQUE,
  long_url TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Java Classes:
class UrlService {
    String shortenUrl(String longUrl);
    String getOriginalUrl(String shortCode);
}

@Component
class HashGenerator {
    String generateShortCode(String longUrl);
}

@Repository
interface UrlRepository extends JpaRepository<UrlEntity, Long> {}
Node/TS Classes:
class UrlService {
    async shortenUrl(longUrl: string): Promise<string> {}
    async getOriginalUrl(shortCode: string): Promise<string> {}
}

class HashGenerator {
    generateShortCode(longUrl: string): string {}
}
API Endpoints:
•	POST /shorten → { longUrl } → { shortUrl }
•	GET /{shortCode} → redirect
Design Patterns: Factory (HashGenerator), Repository, Singleton (service instance)

-------------------------------------------------------------------------------------------------------