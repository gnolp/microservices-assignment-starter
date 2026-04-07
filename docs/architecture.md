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
| API Gateway | Yes | Central entry point for all client requests; handles routing and security. |
| Database per Service| Yes | Ensures loose coupling and allows services to scale independently. |
| Saga | Yes | Manages distributed transactions between Order and Payment services. |
| Event-driven | Yes | Notifies Restaurant and Customer of status changes asynchronously. |
| Circuit Breaker | Yes | Protects Order Service from failures in the Payment gateway (VNPay). |
| Service Registry | Yes | Allows services to discover each other dynamically (Eureka/Consul). |

> Reference: *Microservices Patterns* — Chris Richardson, chapters on decomposition, data management, and communication patterns.

---

## 2. System Components

| Component     | Responsibility | Tech Stack      | Port  |
|---------------|----------------|-----------------|-------|
| **Frontend**  | Web UI for Customers/Merchants | React / Next.js | 3000  |
| **Gateway**   | API Routing & Security | Spring Cloud Gateway | 8080  |
| **Identity Service** | Auth & User Management | Spring Boot | 5001  |
| **Restaurant Service**| Menu & Store Management (Single) | Spring Boot | 5002  |
| **Order Service** | Order Processing | Spring Boot | 5003  |
| **Payment Service** | VNPay Integration | Spring Boot | 5004  |
| **Database**  | Persistent Storage | PostgreSQL | 5432  |
| **Message Broker**| Async Communication | RabbitMQ/Kafka | 5672  |

---

## 3. Communication

### Inter-service Communication Matrix

| From → To     | Gateway | Identity | Restaurant | Order | Payment | Database |
|---------------|---------|----------|------------|-------|---------|----------|
| **Frontend**  | ✔️      |          |            |       |         |          |
| **Gateway**   |         | ✔️       | ✔️         | ✔️    | ✔️      |          |
| **Identity**  |         |          |            |       |         | ✔️       |
| **Restaurant**|         |          |            |       |         | ✔️       |
| **Order**     |         |          | ✔️         |       | ✔️      | ✔️       |
| **Payment**   |         |          |            |       |         | ✔️       |
| **Order (Msg)**|         |          | ✔️ (MQ)    |       |         |          |

---

## 4. Architecture Diagram

> Place diagrams in `docs/asset/` and reference here.

```mermaid
graph TD
    U[User Browser] --> FE[Frontend (React)]
    FE --> GW[API Gateway (Spring Cloud)]
    
    subgraph "Backend Services (Spring Boot)"
        GW --> IS[Identity Service]
        GW --> RS[Restaurant Service (Catalog & Info)]
        GW --> OS[Order Service]
        GW --> PS[Payment Service]
    end
    
    IS --- DB1[(PostgreSQL)]
    RS --- DB2[(PostgreSQL)]
    OS --- DB3[(PostgreSQL)]
    PS --- DB4[(PostgreSQL)]
```
    
    OS -.-> MB[Message Broker]
    MB -.-> RS
    PS -- "External API" --> VNPay[VNPay Gateway]
```

---

## 5. Deployment

- All services containerized with Docker
- Orchestrated via Docker Compose
- Single command: `docker compose up --build`
