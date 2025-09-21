Question: Design a File Storage System (Google Drive / Dropbox)

-------------------------------------------------------------------------------------------------------

Mini brief: Upload, store, share, and sync large files efficiently.

-------------------------------------------------------------------------------------------------------

System Design topics: Blob vs metadata storage, replication, consistency, versioning.

-------------------------------------------------------------------------------------------------------

Architecture topics: Distributed storage, chunking, metadata DB, stateless upload services.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot, S3/MinIO integration, JPA for metadata.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Express/NestJS, GridFS/Mongo, S3 SDK, chunked uploads.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Upload service, Storage service, Metadata service, CDN/Cache
•	Flow: Upload → Chunk → Store → Update metadata → Serve download

-------------------------------------------------------------------------------------------------------

LLD
DB Schema:
CREATE TABLE files (
  id BIGINT PRIMARY KEY,
  user_id BIGINT,
  file_name VARCHAR(255),
  path TEXT,
  size BIGINT,
  created_at TIMESTAMP
);
Java Classes: FileService, ChunkService
Node/TS Classes: FileService, ChunkHandler
API Endpoints:
•	POST /files/upload
•	GET /files/:id/download
Design Patterns: Repository, Singleton (Storage client), Observer (upload events)

-------------------------------------------------------------------------------------------------------