Question: Design a Distributed Cache / Session Store

-------------------------------------------------------------------------------------------------------

Mini brief: Centralized cache for multiple services, manage sessions or frequently accessed data.

-------------------------------------------------------------------------------------------------------

System Design topics: Consistency, replication, eviction policies, distributed locking.

-------------------------------------------------------------------------------------------------------

Architecture topics: Clustered Redis/Memcached, sharding, failover, horizontal scaling.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Cache, RedisTemplate, Hazelcast / Ehcache.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: ioredis / node-redis, session management, clustering.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Cache cluster, Session service, API gateway integration
•	Flow: Service reads/writes → cache → fallback to DB
•	Scaling: Shard keys, replicate nodes, cache eviction policies

-------------------------------------------------------------------------------------------------------

LLD
Redis Key Example:
•	session:{sessionId} → user info
Java Classes: CacheService, SessionService
Node/TS Classes: CacheService, SessionService
API Endpoints:
•	GET /session/:id → fetch session
•	POST /session → create session
Design Patterns: Singleton (cache client), Repository, Strategy (eviction)

-------------------------------------------------------------------------------------------------------