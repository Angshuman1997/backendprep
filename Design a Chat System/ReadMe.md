Question: Design a Chat System (WhatsApp/Slack)

-------------------------------------------------------------------------------------------------------

Mini brief: Real-time messaging with persistence, delivery guarantees, group/private chats.

-------------------------------------------------------------------------------------------------------

System Design topics: WebSockets, pub-sub, message queues, delivery semantics.

-------------------------------------------------------------------------------------------------------

Architecture topics: Event-driven, scaling real-time servers, partitioning by user/group.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring WebSocket, Kafka/RabbitMQ, JPA/Hibernate.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Socket.IO, Redis pub-sub, Kafka/RabbitMQ, Mongoose/Sequelize.

-------------------------------------------------------------------------------------------------------

High-Level Design (HLD)
•	Components: WebSocket server, Message Service, Pub/Sub broker, DB for messages
•	Flow:
1.	User connects via WebSocket
2.	Sends message → pub-sub → subscribers
3.	Persist message to DB
•	Scaling: Partition by chat ID, horizontal WebSocket servers, offline message queues

-------------------------------------------------------------------------------------------------------

Low-Level Design (LLD)
DB Schema (SQL):
CREATE TABLE messages (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  chat_id BIGINT,
  sender_id BIGINT,
  content TEXT,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  status VARCHAR(20)
);
Java Classes:
class ChatService {
    void sendMessage(Message msg);
    List<Message> fetchMessages(Long chatId);
}

@Entity
class MessageEntity {
    Long id;
    Long chatId;
    Long senderId;
    String content;
    LocalDateTime timestamp;
    String status;
}
Node/TS Classes:
class ChatService {
    async sendMessage(msg: Message) {}
    async fetchMessages(chatId: number): Promise<Message[]> {}
}

interface Message {
    id: number;
    chatId: number;
    senderId: number;
    content: string;
    timestamp: Date;
    status: string;
}
API Endpoints:
•	WebSocket /chat
•	POST /message → { chatId, senderId, content }
•	GET /messages/:chatId → last N messages
Design Patterns: Observer (WebSocket), Singleton (WebSocketManager), Repository

-------------------------------------------------------------------------------------------------------