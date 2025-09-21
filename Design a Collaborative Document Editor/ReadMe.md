Question: Design a Collaborative Document Editor (Google Docs)

-------------------------------------------------------------------------------------------------------

Mini brief: Multiple users edit a document in real-time, with conflict resolution.

-------------------------------------------------------------------------------------------------------

System Design topics: CRDT/Operational transform, real-time sync, versioning.

-------------------------------------------------------------------------------------------------------

Architecture topics: WebSockets, collaboration service, distributed state.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring WebSocket, Kafka events, JPA/NoSQL for document state.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Socket.IO, Redis pub-sub, MongoDB or CRDT libraries.

-------------------------------------------------------------------------------------------------------

HLD
•	Components: WebSocket server, Collaboration service, Document DB, Pub/Sub
•	Flow: User edits → broadcast via WebSocket → update DB → resolve conflicts
•	Scaling: Partition by document, horizontal WebSocket servers

-------------------------------------------------------------------------------------------------------

LLD
DB Schema (NoSQL):
{
  "_id": "docId",
  "content": "current content",
  "version": 123,
  "users_editing": ["user1", "user2"]
}
Java Classes: DocumentService, CollaborationService
Node/TS Classes: DocumentService, CollaborationService
API Endpoints:
•	WebSocket /docs/:id/edit → real-time edits
•	GET /docs/:id → fetch current document
Design Patterns: Observer (realtime updates), Singleton (WebSocket manager)

-------------------------------------------------------------------------------------------------------