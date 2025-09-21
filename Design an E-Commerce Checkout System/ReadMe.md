Question: Design an E-Commerce Checkout System

-------------------------------------------------------------------------------------------------------

Mini brief: Handle cart, payment, inventory, order confirmation with strong consistency.

-------------------------------------------------------------------------------------------------------

System Design topics: Transactions, distributed locks, eventual consistency, idempotency.

-------------------------------------------------------------------------------------------------------

Architecture topics: Microservices, Saga pattern, CQRS, DB design.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot microservices, Spring Cloud, @Transactional.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: NestJS/Express microservices, TypeORM/Sequelize, async queues.

-------------------------------------------------------------------------------------------------------

High-Level Design (HLD)
•	Components: Cart Service, Inventory Service, Order Service, Payment Service, Event Queue
•	Flow:
1.	User adds items to cart
2.	Checkout → Order validates inventory
3.	Payment processed asynchronously
4.	Confirmation + inventory updated
•	Scaling: Microservices per domain, async queues decouple services, distributed transactions/Saga

-------------------------------------------------------------------------------------------------------

Low-Level Design (LLD)
DB Schema:
CREATE TABLE orders (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_id BIGINT,
  status VARCHAR(20),
  total_amount DECIMAL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  order_id BIGINT,
  product_id BIGINT,
  quantity INT,
  price DECIMAL
);
Java Classes:
class OrderService {
    void placeOrder(Order order);
    void handlePaymentCallback(Payment payment);
}

@Entity
class Order {
    Long id;
    Long userId;
    BigDecimal totalAmount;
    String status;
    List<OrderItem> items;
}
Node/TS Classes:
class OrderService {
    async placeOrder(order: Order) {}
    async handlePaymentCallback(payment: Payment) {}
}

interface Order {
    id: number;
    userId: number;
    totalAmount: number;
    status: string;
    items: OrderItem[];
}
API Endpoints:
•	POST /checkout → { userId, items[] }
•	POST /payment/callback → process payment
Design Patterns: Saga (distributed transaction), Repository, Observer (async events)

-------------------------------------------------------------------------------------------------------