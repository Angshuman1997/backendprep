Question: Design a Leaderboard System (Gaming / Fitness App)

-------------------------------------------------------------------------------------------------------

Mini brief: Maintain top users based on scores, support frequent updates and queries.

-------------------------------------------------------------------------------------------------------

System Design topics: Sorted data structures, caching, high read/write ratio.

-------------------------------------------------------------------------------------------------------

Architecture topics: Redis Sorted Sets, database sharding, caching layers.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot, Redis SortedSet, JPA for persistence.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Node Redis client, MongoDB, async score updates.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Score Service, Cache, DB, API
•	Flow: Update score → update Redis sorted set → DB persist asynchronously → query top N
•	Scaling: Partition by game/region, cache top scores

-------------------------------------------------------------------------------------------------------

LLD
DB Schema:
CREATE TABLE scores (
  user_id BIGINT PRIMARY KEY,
  score INT,
  last_updated TIMESTAMP
);
Java Classes: LeaderboardService, ScoreUpdater
Node/TS Classes: LeaderboardService, ScoreUpdater
API Endpoints:
•	POST /score → update score
•	GET /leaderboard/:gameId → fetch top N
Design Patterns: Singleton (Redis client), Repository

-------------------------------------------------------------------------------------------------------