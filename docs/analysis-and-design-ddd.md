# Analysis and Design — Domain-Driven Design Approach

> **Alternative to**: [`analysis-and-design.md`](analysis-and-design.md) (SOA/Erl approach).
> Choose **one** approach, not both. Use this if your team prefers discovering service boundaries through domain events rather than process decomposition.

**References:**
1. *Domain-Driven Design: Tackling Complexity in the Heart of Software* — Eric Evans
2. *Microservices Patterns: With Examples in Java* — Chris Richardson
3. *Bài tập — Phát triển phần mềm hướng dịch vụ* — Hung Dang (available in Vietnamese)

---

## Part 1 — Domain Discovery

### 1.1 Business Process Definition

Describe or diagram the high-level Business Process to be automated.

- **Domain**: Single Restaurant Food Ordering
- **Business Process**: The process starts when a Customer browses the **Restaurant's Menu**. After selecting items, the Customer places an Order. The system calculates the total price, and the Customer proceeds to Payment via VNPay. Once payment is confirmed, the Restaurant receives the Order and begins preparation. When the food is ready (`READY`), it's shipped or picked up. The process ends when the Customer confirms receiving the order (`COMPLETED`).
- **Actors**:
    - **Customer**: Browses the menu, places orders, and makes payments.
    - **Merchant (Restaurant Manager)**: Manages store status and prepares orders.
- **Scope**: User authentication (Identity), Menu browsing (Restaurant Catalog), Order lifecycle management (Order), and Payment integration with VNPay (Payment).

**Process Diagram:**

*(Insert BPMN or flowchart into `docs/asset/` and reference here)*

None — the process is currently performed manually.

### 1.2 Existing Automation Systems

| System Name | Type | Current Role | Interaction Method |
|-------------|------|--------------|-------------------|
|             |      |              |                   |

> If none exist, state: *"None — the process is currently performed manually."*

### 1.3 Non-Functional Requirements

| Requirement    | Description |
|----------------|-------------|
| Performance    | Response time < 500ms for menu browsing and order placement. |
| Security       | JWT-based authentication; authorization for Customer, Merchant|
| Scalability    | Horizontal scaling for Order and Restaurant services during peak hours. |
| Availability   | 99.9% uptime for Order and Payment services. |

---

## Part 2 — Strategic Domain-Driven Design

### 2.1 Event Storming — Domain Events

List Domain Events in chronological order as they occur in the business process.
Format: past tense (e.g., "OrderPlaced", "PaymentReceived").

| # | Domain Event | Triggered By | Description |
|---|-------------|--------------|-------------|
| 1 | OrderPlaced | Customer | A new order is created in "Pending" status. |
| 2 | PaymentInitiated | Order Service | A payment request is sent to VNPay. |
| 3 | PaymentSucceeded| VNPay | Payment is confirmed as successful. |
| 4 | OrderAccepted | Merchant | Restaurant confirms they are preparing the food. |
| 5 | OrderReady | Merchant | Food is ready to be delivered. |
| 6 | OrderCompleted | Customer | Food has been to be delivered. |
| 7 | OrderCancelled | Customer/Merchant | Order is terminated due to failure or request. |

### 2.2 Commands and Actors

What Commands trigger those Domain Events, and who issues them?

| # | Command | Actor | Triggers Event(s) |
|---|---------|-------|--------------------|
| 1 | PlaceOrder | Customer | OrderPlaced |
| 2 | PayOrder | Customer | PaymentInitiated, PaymentSucceeded |
| 3 | AcceptOrder | Merchant | OrderAccepted |
| 4 | MarkOrderReady | Merchant | OrderReady |
| 5 | ConfirmDelivery| Customer | OrderCompleted |
| 6 | CancelOrder| Customer/Merchant | OrderCancelled |

### 2.3 Aggregates

Group related Commands and Events around the business entities (Aggregates) they operate on.

| Aggregate | Commands | Domain Events | Owned Data |
|-----------|----------|---------------|------------|
| User | Login | UserLoggedIn | `id`, `username`, `password`, `email`, `role`, `fullName`, `phoneNumber`, `address` |
| Local Restaurant | - | - | `id`, `name`, `address`, `isOpen`, `openingTime`, `closingTime`, `menuItems` (id, name, price, description, isAvailable) |
V| Order | PlaceOrder, AcceptOrder, MarkOrderReady, ConfirmDelivery | OrderPlaced, OrderAccepted, OrderReady, OrderCompleted | `id`, `customerId`, `totalAmount`, `status`, `deliveryAddress`, `paymentId`, `createdAt`. <br> **Entities inside**: `OrderItem` (id, orderId, itemId, name, priceAtOrder, quantity) |
| Payment | PayOrder | PaymentInitiated, PaymentSucceeded | `id`, `orderId`, `transactionId`, `amount`, `status`, `vnpayResponse` |

### 2.4 Bounded Contexts

Draw boundaries around Aggregates that belong to the same business context. Each Bounded Context = one potential service.

| Bounded Context | Aggregates | Responsibility |
|-----------------|------------|----------------|
| Identity Context | User | Handles Authentication, Authorization, and User profiles. |
| Restaurant Context | Restaurant | Manages Menu, Store operating status, and Restaurant info. |
| Order Context | Order | Handles order placement, status updates, and pricing. |
| Payment Context | Payment | Integrates with VNPay for secure transactions and refunds. |

### 2.5 Context Map

Show relationships between Bounded Contexts.

```mermaid
graph LR
    Identity[Identity Service] -- "Authorizes" --> Order[Order Service]
    Order -- "Fetches Catalog" --> Restaurant[Restaurant Service]
    Order -- "Requests Payment" --> Payment[Payment Service]
    Payment -- "Notifies Status" --> Order
```

**Relationship types:** Upstream/Downstream, Customer/Supplier, Conformist, Anti-Corruption Layer (ACL), Shared Kernel, Open Host Service (OHS), Published Language.

| Upstream | Downstream | Relationship Type |
|----------|------------|-------------------|
| Identity | Order | Open Host Service (OHS) |
| Restaurant | Order | Customer/Supplier |
| Payment | Order | Upstream/Downstream (ACL) |

---

## Part 3 — Service-Oriented Design

### 3.1 Uniform Contract Design

Service Contract specification for each Bounded Context / service.
Full OpenAPI specs:
- [`docs/api-specs/service-a.yaml`](api-specs/service-a.yaml)
- [`docs/api-specs/service-b.yaml`](api-specs/service-b.yaml)

**Identity Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/auth/register` | POST | `application/json` | 201, 400, 409 |
| `/api/v1/auth/login` | POST | `application/json` | 200, 401 |
| `/api/v1/users/profile` | GET | `application/json` | 200, 401 |

**Restaurant Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/restaurants` | GET | `application/json` | 200 |
| `/api/v1/restaurants/{id}/menu` | GET | `application/json` | 200, 404 |
| `/api/v1/restaurants/{id}/status` | PATCH | `application/json` | 200, 403 |

**Order Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/orders` | POST | `application/json` | 201, 400 |
| `/api/v1/orders/{id}` | GET | `application/json` | 200, 404 |
| `/api/v1/orders/{id}/status` | PATCH | `application/json` | 200, 400 |

**Payment Service (VNPay):**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/payments/create` | POST | `application/json` | 200, 400 |
| `/api/v1/payments/vnpay-callback` | GET | `application/json` | 200, 400 |

### 3.2 Service Logic Design

Internal processing flow for each service.

**Order Placement Flow (Order Service):**

```mermaid
flowchart TD
    A[Customer Places Order] --> B{Validate Items & Restaurant}
    B -->|Invalid| C[Return 400 Bad Request]
    B -->|Valid| D[Create Order - Pending]
    D --> E[Call Payment Service to generate VNPay URL]
    E --> F[Return VNPay URL to Customer]
```

**Payment Callback Flow (Payment Service):**

```mermaid
flowchart TD
    A[Receive VNPay Callback] --> B{Verify Signature}
    B -->|Invalid| C[Return Error]
    B -->|Valid| D{Check Transaction Status}
    D -->|Success| E[Update Payment status - Succeeded]
    D -->|Fail| F[Update Payment status - Failed]
    E --> G[Notify Order Service via Event/Message]
    F --> G
```
