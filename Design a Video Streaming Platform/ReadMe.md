Question: Design a Video Streaming Platform (Netflix/YouTube)

-------------------------------------------------------------------------------------------------------

Mini brief: Store, transcode, and stream videos globally with minimal latency.

-------------------------------------------------------------------------------------------------------

System Design topics: CDN, adaptive bitrate, chunking, storage optimization, streaming.

-------------------------------------------------------------------------------------------------------

Architecture topics: Edge caching, microservices for upload/transcoding, stateless streaming endpoints.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot, S3/HDFS integration, async streaming endpoints.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Node streams, Express upload/stream endpoints, AWS SDK, CDN integration.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: Upload service, Transcoding service, Storage service, Streaming service, CDN
•	Flow: Upload → Transcode → Store → Serve via CDN
•	Scaling: Stateless services, horizontal scaling, caching hot videos

-------------------------------------------------------------------------------------------------------

LLD
DB Schema:
CREATE TABLE videos (
  id BIGINT PRIMARY KEY,
  user_id BIGINT,
  title VARCHAR(255),
  path TEXT,
  status VARCHAR(20),
  created_at TIMESTAMP
);
Java Classes:
class VideoService {
    void uploadVideo(MultipartFile file);
    Video getVideo(Long videoId);
}
Node/TS Classes:
class VideoService {
    async uploadVideo(file: Express.Multer.File) {}
    async getVideo(videoId: number) {}
}
API Endpoints:
•	POST /videos/upload
•	GET /videos/:id/stream
Design Patterns: Repository, Factory (transcoder), Singleton (CDN client)

-------------------------------------------------------------------------------------------------------