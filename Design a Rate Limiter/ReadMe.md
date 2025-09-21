Question: Design a Rate Limiter / API Gateway

-------------------------------------------------------------------------------------------------------

Mini brief: Protect APIs, enforce limits per user/IP in distributed systems.

-------------------------------------------------------------------------------------------------------

System Design topics: Token bucket, sliding window, distributed counters, throttling.

-------------------------------------------------------------------------------------------------------

Architecture topics: API Gateway, distributed cache, scaling, fault tolerance.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Cloud Gateway, Redis counters, Bucket4j.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Express middleware, Redis counters, NGINX/Kong.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: API Gateway, Rate Limiter service, Redis cluster
•	Flow: Request → Gateway → Check limit → Allow/Reject
•	Scaling: Shard counters, distributed cache, horizontal gateway instances

-------------------------------------------------------------------------------------------------------

LLD
•	Redis key: user:{id}:requests with TTL
•	Java: Middleware interceptors, Bucket4j
•	Node: Express middleware with ioredis
API Endpoints: Apply to all routes through middleware

-------------------------------------------------------------------------------------------------------