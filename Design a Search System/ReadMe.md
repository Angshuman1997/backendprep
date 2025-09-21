Question: Design a Search System (Google/ElasticSearch)

-------------------------------------------------------------------------------------------------------

Mini brief: Full-text search with ranking, autocomplete, and high-performance queries.

-------------------------------------------------------------------------------------------------------

System Design topics: Inverted index, indexing, ranking, caching, sharding.

-------------------------------------------------------------------------------------------------------

Architecture topics: Distributed indexing, search nodes, query routing, cache layers.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot + ElasticSearch client, Lucene integration.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: ElasticSearch JS client, Redis caching, Mongo search integration.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Search API, Indexing service, Cache, ElasticSearch cluster
•	Flow: Index → Query → Cache lookup → Return results
•	Scaling: Shard index, replicate nodes, load-balanced search API

-------------------------------------------------------------------------------------------------------

LLD
DB Schema (ElasticSearch/Mongo): Index documents with fields: id, title, content, created_at
Java Classes:
class SearchService {
    List<Document> search(String query);
}
Node/TS Classes:
class SearchService {
    async search(query: string): Promise<Document[]> {}
}
API Endpoints:
•	GET /search?q=query
Design Patterns: Repository, Singleton (Elastic client)

-------------------------------------------------------------------------------------------------------