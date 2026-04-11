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

- **Domain**: Thương mại điện tử (Ordering & Inventory Management)
- **Business Process**: Quy trình đặt hàng trực tuyến và quản lý tồn kho (Order-to-Fulfillment)
- **Actors**: Khách hàng (Customer), Hệ thống (System), Dịch vụ Email (Email Service)
- **Scope**: Tiếp nhận đơn hàng, xác thực người dùng, kiểm tra tồn kho, cập nhật dữ liệu (Order, Inventory, Cart) và gửi thông báo.

**Process Diagram:**

```mermaid
flowchart TD
    Start([Bắt đầu]) --> Select[Khách hàng chọn sản phẩm]
    Select --> VerifyUser{Kiểm tra người dùng}
    VerifyUser -- Thất bại --> End([Kết thúc])
    VerifyUser -- Thành công --> CollectInfo[Nhận thông tin khách hàng & sản phẩm]
    CollectInfo --> Validate[Kiểm tra tính hợp lệ yêu cầu]
    Validate --> CheckStock{Kiểm tra tồn kho}
    CheckStock -- Không đủ --> NotifyFail[Thông báo dừng quy trình]
    NotifyFail --> End
    CheckStock -- Đủ --> SaveOrder[Lưu đơn đặt hàng vào DB]
    SaveOrder --> UpdateStock[Cập nhật hàng tồn kho]
    UpdateStock --> ClearCart[Xóa sản phẩm khỏi giỏ hàng]
    ClearCart --> SendEmail[Gửi email xác nhận thành công]
    SendEmail --> End
```

### 1.2 Existing Automation Systems

| System Name | Type | Current Role | Interaction Method |
|-------------|------|--------------|-------------------|
|             |      |              |                   |

> If none exist, state: *"None — the process is currently performed manually."*

### 1.3 Non-Functional Requirements

| Requirement    | Description |
|----------------|-------------|
| Performance    | Thời gian phản hồi kiểm tra tồn kho < 100ms. |
| Security       | Chỉ khách hàng đã xác thực mới được thực hiện đặt hàng. |
| Scalability    | Có khả năng mở rộng dịch vụ Inventory khi có khuyến mãi lớn. |
| Availability   | Hệ thống chạy 24/7, chịu được lỗi Notification Service mà không làm hỏng đơn hàng. |

---

## Part 2 — Strategic Domain-Driven Design

### 2.1 Event Storming — Domain Events

List Domain Events in chronological order as they occur in the business process.
Format: past tense (e.g., "OrderPlaced", "PaymentReceived").

| # | Domain Event | Triggered By | Description |
|---|-------------|--------------|-------------|
| 1 | OrderInitiated | Customer | Khách hàng bắt đầu xác nhận mua hàng. |
| 2 | UserVerified | Identity Context | Tài khoản và quyền hạn đã được xác thực thành công. |
| 3 | OrderRequestValidated | Ordering Context | Các tham số đơn hàng (số lượng, địa chỉ) hợp lệ. |
| 4 | StockVerified | Inventory Context | Kho hàng xác nhận đủ số lượng sản phẩm. |
| 5 | OrderPlaced | Ordering Context | Đơn hàng chính thức được lưu vào hệ thống. |
| 6 | StockUpdated | Inventory Context | Hàng tồn kho được trừ đi tương ứng. |
| 7 | CartCleared | Cart Context | Giỏ hàng của khách hàng được làm sạch. |
| 8 | OrderConfirmationSent | Notification Context| Email thông báo đã được gửi đến khách hàng. |

### 2.2 Commands and Actors

What Commands trigger those Domain Events, and who issues them?

| Command | Actor | Triggers Event(s) |
|---------|-------|--------------------|
| PlaceOrder | Customer | OrderInitiated |
| AuthenticateUser | System | UserVerified |
| VerifyStock | System/Inventory | StockVerified |
| CreateOrderRecord | System/Order | OrderPlaced |
| ReduceInventory | System/Inventory | StockUpdated |
| RemoveFromCart | System/Cart | CartCleared |
| DispatchEmail | Notification Service | OrderConfirmationSent |

### 2.3 Aggregates

Group related Commands and Events around the business entities (Aggregates) they operate on.

| Aggregate | Commands | Domain Events | Owned Data |
|-----------|----------|---------------|------------|
| Order | PlaceOrder, CreateOrderRecord | OrderInitiated, OrderPlaced | OrderID, CustomerID, Items, TotalPrice, Status |
| Product/Stock| VerifyStock, ReduceInventory | StockVerified, StockUpdated | ProductID, SKU, StockQuantity, UnitPrice |
| User | AuthenticateUser | UserVerified | UserID, Roles, ProfileInfo |
| Cart | RemoveFromCart | CartCleared | CartID, UserID, SelectedItems |

### 2.4 Bounded Contexts

Draw boundaries around Aggregates that belong to the same business context. Each Bounded Context = one potential service.

| Bounded Context | Aggregates | Responsibility |
|-----------------|------------|----------------|
| Identity Context | User | Quản lý định danh, xác thực và quyền hạn khách hàng. |
| Ordering Context | Order | Quản lý vòng đời đơn hàng và logic đặt hàng. |
| Inventory Context| Product/Stock | Quản lý danh mục sản phẩm và hàng tồn kho. |
| Cart Context | Cart | Quản lý giỏ hàng tạm thời của khách hàng. |
| Notification Context| N/A | Gửi thông báo (Email, SMS) cho khách hàng. |

### 2.5 Context Map

Show relationships between Bounded Contexts.

```mermaid
graph LR
    Identity[Identity Context] -- "User Info" --> Ordering[Ordering Context]
    Inventory[Inventory Context] -- "Stock Availability" --> Ordering
    Inventory -- "Product Details" --> Cart[Cart Context]
    Cart -- "Cart Items" --> Ordering
    Ordering -- "Update Stock" --> Inventory
    Ordering -- "Clear Success" --> Cart
    Ordering -- "Trigger Notify" --> Notify[Notification Context]
```

**Relationship types:** Upstream/Downstream, Customer/Supplier, Conformist, Anti-Corruption Layer (ACL), Shared Kernel, Open Host Service (OHS), Published Language.

| Upstream (Provider) | Downstream (Consumer) | Relationship Type |
|-----------------|------------|-------------------|
| Identity Context | Ordering Context | Upstream (OHS) - Downstream (ACL) |
| Inventory Context | Ordering Context | Upstream (OHS) - Downstream (ACL) |
| Inventory Context | Cart Context | Upstream (OHS) - Downstream (ACL) |
| Cart Context | Ordering Context | Upstream (OHS) - Downstream (ACL) |
| Ordering Context | Inventory Context | Customer - Supplier (Trừ kho) |
| Ordering Context | Cart Context | Customer - Supplier (Xóa giỏ hàng) |
| Ordering Context | Notification Context | Customer - Supplier (Gửi mail) |

---

## Part 3 — Service-Oriented Design

### 3.1 Uniform Contract Design

Service Contract specification for each Bounded Context / service.
Full OpenAPI specs:
- [`docs/api-specs/identity-service.yaml`](api-specs/identity-service.yaml)
- [`docs/api-specs/order-service.yaml`](api-specs/order-service.yaml)
- [`docs/api-specs/inventory-service.yaml`](api-specs/inventory-service.yaml)
- [`docs/api-specs/cart-service.yaml`](api-specs/cart-service.yaml)
- [`docs/api-specs/notification-service.yaml`](api-specs/notification-service.yaml)

**1. Identity Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/users/authenticate` | POST | `application/json` | 200, 401 |
| `/api/v1/users/{id}` | GET | `application/json` | 200, 404 |
| `/health` | GET | `application/json` | 200 |

**2. Order Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/orders` | POST | `application/json` | 201 (Created), 400 |
| `/api/v1/orders/{id}` | GET | `application/json` | 200, 404 |
| `/health` | GET | `application/json` | 200 |

**3. Inventory Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/products` | GET | `application/json` | 200 (OK) |
| `/api/v1/products/{id}` | GET | `application/json` | 200, 404 |
| `/api/v1/products/{id}/stock` | GET | `application/json` | 200, 404 |
| `/api/v1/inventory/deduct` | POST | `application/json` | 200, 400 |
| `/health` | GET | `application/json` | 200 |

**4. Cart Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/carts/{userId}` | GET | `application/json` | 200 |
| `/api/v1/carts/{userId}/items` | DELETE | `application/json` | 204 (No Content) |
| `/health` | GET | `application/json` | 200 |

**5. Notification Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/notifications/email` | POST | `application/json` | 202 (Accepted) |
| `/health` | GET | `application/json` | 200 |

### 3.2 Service Logic Design

Internal processing flow for each service.

**1. Identity Service Logic:**
```mermaid
flowchart TD
    A[Nhận yêu cầu xác thực] --> B{Kiểm tra DB?}
    B -->|Hợp lệ| C[Trả về thông tin User & Quyền]
    B -->|Không hợp lệ| D[Trả về lỗi 401]
```

**2. Order Service Logic:**
```mermaid
flowchart TD
    A["Nhận Order Request"] --> B["Xác thực User"]
    B --> C{"Xác thực hợp lệ?"}
    C -->|Thành công| D["Gọi Cart Service: Lấy danh sách sản phẩm"]
    C -->|Thất bại| E["Trả về lỗi 403"]
    D --> F["Gọi Inventory Service: Trừ kho"]
    F --> G{"Trừ kho thành công?"}
    G -->|Có| H["Save Order & Gọi Cart Service: Xóa giỏ hàng"]
    G -->|Không| I["Trả về lỗi Hết hàng"]
    H --> J["Gửi Email thông báo"]
    J --> K["Trả về 201 Created"]
```

**3. Inventory Service Logic:**
```mermaid
flowchart TD
    A[Nhận yêu cầu Trừ kho] --> B{Kiểm tra tồn kho?}
    B -->|Đủ hàng| C[Cập nhật số lượng mới & Lưu DB]
    B -->|Hết hàng| D[Trả về lỗi 400]
    C --> E[Trả về 200 OK]
```

**4. Cart Service Logic (GET Cart):**
```mermaid
flowchart TD
    A["Nhận yêu cầu GET /carts/{userId}"] --> B["Truy vấn danh sách productId từ DB"]
    B --> C["Gọi Inventory Service: GET /products?ids=..."]
    C --> D["Nhận thông tin: Tên, Giá, Ảnh..."]
    D --> E["Gộp dữ liệu sản phẩm vào Item trong giỏ hàng"]
    E --> F["Trả về thông tin giỏ hàng đầy đủ"]
```

**Cart Service Logic (Clean Cart - Sau khi đặt hàng):**
```mermaid
flowchart TD
    A[Nhận lệnh xóa giỏ hàng] --> B[Xác định các sản phẩm đã đặt]
    B --> C[Xóa khỏi DB giỏ hàng]
    C --> D[Trả về trạng thái 204]
```

**5. Notification Service Logic:**
```mermaid
flowchart TD
    A[Nhận Event/Request gửi email] --> B[Render Template Email]
    B --> C[Gọi SMTP Server / SES]
    C --> D[Ghi log gửi mail]
    D --> E[Hoàn tất]
```
