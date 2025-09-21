
Question: Design a Feature Flag System

-------------------------------------------------------------------------------------------------------

Mini brief: Enable/disable features dynamically for subsets of users.

-------------------------------------------------------------------------------------------------------

System Design topics: Config storage, caching, rollout strategies, targeting rules.

-------------------------------------------------------------------------------------------------------

Architecture topics: Distributed config, cache invalidation, microservice integration.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Cloud Config, Redis cache, JPA for feature rules.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: NestJS/Express APIs, Redis cache, TypeORM/Mongoose for config.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Feature Service, Config Store, Cache, API gateway integration
•	Flow: Service queries feature → cache lookup → fallback to DB → apply flag
•	Scaling: Multiple service instances, cache hot features, update propagation

-------------------------------------------------------------------------------------------------------

LLD
DB Schema:
CREATE TABLE feature_flags (
  id BIGINT PRIMARY KEY,
  feature_name VARCHAR(255),
  is_enabled BOOLEAN,
  rollout_percentage INT,
  created_at TIMESTAMP
);
Java Classes: FeatureFlagService, CacheManager
Node/TS Classes: FeatureFlagService, CacheManager
API Endpoints:
•	GET /feature/:name → check if feature enabled
Design Patterns: Repository, Singleton (cache), Strategy (rollout logic)

-------------------------------------------------------------------------------------------------------