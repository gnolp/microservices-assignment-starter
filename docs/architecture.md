# System Architecture

> This document is completed **after** [Analysis and Design](analysis-and-design.md).
> Based on the Service Candidates and Non-Functional Requirements identified there, select appropriate architecture patterns and design the deployment architecture.

**References:**
1. *Service-Oriented Architecture: Analysis and Design for Services and Microservices* — Thomas Erl (2nd Edition)
2. *Microservices Patterns: With Examples in Java* — Chris Richardson
3. *Bài tập — Phát triển phần mềm hướng dịch vụ* — Hung Dang (available in Vietnamese)

---

## 1. Pattern Selection

Select patterns based on business/technical justifications from your analysis.

| Pattern | Selected? | Business/Technical Justification |
|---------|-----------|----------------------------------|
| API Gateway | ✅ | Cung cấp điểm vào duy nhất bảo vệ hệ thống nội bộ. Xác thực JWT tại Gateway (Edge Security) tải trách nhiệm cho các dịch vụ bên trong. |
| Database per Service | ✅ | Đảm bảo tính đóng gói (Encapsulation) cao nhất của Microservices. Mỗi Entity Service tự quản lý DBMS của riêng nó (Product DB, Order DB, Inventory DB). |
| Shared Database | ❌ | Chống mô hình thắt cổ chai, giảm rủi ro cập nhật schema chéo nhau. Hệ thống này không dùng Shared DB. |
| Saga | ✅ | Pattern `Saga Orchestration` được sử dụng trong luồng Đặt hàng. `OrderProcessService` đóng vai trò Nhà Điều phối (Orchestrator) gọi kiểm tra, trừ kho, gọi ghi hóa đơn. |
| Event-driven / Message Queue | ✅ | Áp dụng cho luồng gửi tín hiệu đến `EmailNotification Service`. Dùng kiến trúc Fire-and-Forget để tách rời (decouple) luồng giao dịch chính, giúp hệ thống không bị chờ đợi xử lý gửi Email chậm chạp. |
| CQRS | ❌ | Chưa cần thiết do luồng đọc và ghi chưa phức tạp chênh lệch lớn ở mức yêu cầu hiện tại. Có thể cân nhắc cho tương lai. |
| Circuit Breaker | ✅ | Phòng chống lỗi dây chuyền từ `ProductService` hoặc `InventoryService` để `OrderProcessService` có thể fallback, không làm treo toàn bộ luồng checkout. |
| Service Registry / Discovery | ✅ | Cần thiết để các services nội bộ (như OrderProcess gọi vòng qua Inventory, Product) tự động tìm thấy IP của nhau mà không cần cấu hình cứng. (VD: Eureka) |

> Reference: *Microservices Patterns* — Chris Richardson, chapters on decomposition, data management, and communication patterns.

---

## 2. System Components

| Component     | Responsibility | Tech Stack      | Port  |
|---------------|----------------|-----------------|-------|
| **Frontend**  | Hiển thị giao diện người dùng, quản lý giỏ hàng tại Client | ReactJS / VueJS | 3000  |
| **API Gateway** | Định tuyến, giải mã Token JWT, truyền thông tin User vào Header | Spring Cloud Gateway / Kong | 8080  |
| **Customer Service** | Đăng nhập cấp Token, tra cứu Profile, địa chỉ giao hàng | Node.js / Java Spring | 5003  |
| **Product Service** | Quản lý danh mục Sản phẩm, cung cấp giá tiền chuẩn | Node.js / Java Spring | 5002  |
| **Inventory Service** | Quản lý lô hàng trong kho, kiểm tra + trừ số lượng (Atomic) | Node.js / Java Spring | 5004  |
| **Order Service**   | Entity quản lý rập khuôn các hóa đơn Đặt hàng DB | Node.js / Java Spring | 5005  |
| **Cart Service**    | Quản lý giỏ hàng tạm thời đang chờ thanh toán | Redis + Node/Spring | 5007  |
| **EmailNotification Service** | Async Worker lắng nghe Queue và bắn thư cho Khách hàng | Python / Node.js | 5006  |
| **OrderProcess Service** | Task Service: Trái tim điều phối toàn bộ chu trình Đặt hàng | Node.js / Java Spring | 5008  |

---

## 3. Communication

### Inter-service Communication Matrix

| From → To     | Customer | Product | Inventory | Order | Cart | Email | OrderProcess |
|---------------|----------|---------|-----------|-------|------|-------|--------------|
| **API Gateway**   | `REST` | `REST`  | `REST`    | `REST` | `REST`| -     | `REST`       |
| **OrderProcess**  | `REST` | `REST`  | `REST`    | `REST` | `REST`| `AMQP`| -            |

**Chú thích phương thức gọi:**
- `REST`: Giao tiếp Đồng bộ (Synchronous).
- `AMQP`: Giao tiếp Bất đồng bộ (Asynchronous) thông qua Message Broker (VD: RabbitMQ/Kafka)

*(Lưu ý: Frontend chỉ được phép giao tiếp với API Gateway, hoàn toàn không được quyền gọi trực tiếp bất kỳ Service nội bộ nào).*

---

## 4. Architecture Diagram

> Place diagrams in `docs/asset/` and reference here.

```mermaid
graph TD
    %% Khách Hàng và Cổng Mạng
    U([Client / Frontend]) -->|HTTPS / REST| GW[API Gateway & Auth Edge]
    
    %% Gateway Định tuyến
    GW -->|Routing| CS[Customer Service]
    GW -->|Routing| PS[Product Service]
    GW -->|Routing| CartS[Cart Service]
    GW -->|Routing| OS[Order Process Service DTOs]
    
    %% Chuỗi Task Orchestration từ OrderProcess
    OS -.->|GET Customer| CS
    OS -.->|GET Product Price| PS
    OS -.->|POST Deduct Stock| IS[Inventory Service]
    OS -.->|POST Create Order| OrdS[Order Service]
    OS -.->|DELETE Items| CartS
    OS -.->|Publish Event Async| MQ((Message Queue Kafka/RabbitMQ))
    
    %% Email Worker
    MQ -.->|Consume Event| ES[EmailNotification Service]
    
    %% Databases Riêng Lẻ
    CS --> DB1[(Customer DB)]
    PS --> DB2[(Product DB)]
    IS --> DB3[(Inventory DB)]
    OrdS --> DB4[(Order DB)]
    CartS --> DB5[(Redis Cache)]
```

---

## 5. Deployment

- All services containerized with Docker (Dockerfile per service)
- Orchestrated via Docker Compose for local environment
- Infrastructure containers (PostgreSQL, RabbitMQ, Redis, Eureka) included in `docker-compose.yml`
- Single command: `docker compose up --build`
