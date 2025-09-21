Question: Design a Search Autocomplete System

-------------------------------------------------------------------------------------------------------

Mini brief: Suggest query completions as users type, with low latency.

-------------------------------------------------------------------------------------------------------

System Design topics: Trie/prefix tree, caching, ranking, hot-key optimization.

-------------------------------------------------------------------------------------------------------

Architecture topics: Distributed cache, search service, pre-computed suggestions.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot, Trie structures, Redis cache, ElasticSearch integration.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Node/Express, Trie libraries, Redis cache, ElasticSearch client.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Autocomplete API, Trie index, Cache, DB/ElasticSearch
•	Flow: User types → query cache → fallback to Trie/DB → return suggestions

-------------------------------------------------------------------------------------------------------

LLD
DB Schema: autocomplete_terms(term, frequency)
Java Classes: AutocompleteService, TrieNode
Node/TS Classes: AutocompleteService, TrieNode
API Endpoints:
•	GET /autocomplete?q=query
Design Patterns: Trie, Repository, Singleton (cache)

-------------------------------------------------------------------------------------------------------