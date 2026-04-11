# Analysis and Design — Business Process Automation Solution

> **Goal**: Analyze a specific business process and design a service-oriented automation solution (SOA/Microservices).
> Scope: 4–6 week assignment — focus on **one business process**, not an entire system.

**References:**
1. *Service-Oriented Architecture: Analysis and Design for Services and Microservices* — Thomas Erl (2nd Edition)
2. *Microservices Patterns: With Examples in Java* — Chris Richardson
3. *Bài tập — Phát triển phần mềm hướng dịch vụ* — Hung Dang (available in Vietnamese)

---

## Part 1 — Analysis Preparation

### 1.1 Business Process Definition

Describe or diagram the high-level Business Process to be automated.

- **Domain**: Thương mại điện tử - Bán hàng trực tuyến
- **Business Process**: Đặt hàng trực tuyến
- **Actors**: Khách hàng, Cổng thanh toán (Hệ thống bên ngoài)
- **Scope**: Một giao dịch đặt hàng của người dùng. Hệ thống nhận thông tin của khách hàng và sản phẩm, kiểm tra yêu cầu đặt hàng, xác minh số lượng sản phẩm trong kho, lưu đơn đặt hàng, cập nhật số lượng hàng tồn kho, xóa sản phẩm khỏi giỏ hàng và gửi email xác nhận thành công.

**Process Diagram:**

*(Insert BPMN, flowchart, or image into `docs/asset/` and reference here)*

### 1.2 Existing Automation Systems

List existing systems, databases, or legacy logic related to this process.

| System Name | Type | Current Role | Interaction Method |
|-------------|------|--------------|-------------------|
|             |      |              |                   |

> If none exist, state: *"None — the process is currently performed manually."*

### 1.3 Non-Functional Requirements

Non-functional requirements serve as input for identifying Utility Service and Microservice Candidates in step 2.7.

| Requirement    | Description |
|----------------|-------------|
| Performance    | Hệ thống đảm bảo thời gian xác nhận đơn hàng thành công nhanh (ví dụ: < 2 giây). |
| Security       | Xác thực người dùng trước khi xác nhận đơn hàng. Xử lý vấn đề double-submit với API đặt đơn |
| Scalability    | Đảm bảo Module Order có thể tự mở rộng (Scale Out) linh hoạt khi lượng đặt lượng tăng cao. |
| Availability   | Đảm bảo thông báo (Email) gửi được đi mà không làm treo hệ thống chính dù dịch vụ thứ ba bị chậm. |

---

## Part 2 — REST/Microservices Modeling

### 2.1 Decompose Business Process & 2.2 Filter Unsuitable Actions

Decompose the process from 1.1 into granular actions. Mark actions unsuitable for service encapsulation.

| # | Action | Actor | Description | Suitable? |
|---|--------|-------|-------------|-----------|
| 1 | Đặt đơn hàng mới| Người dùng | Click nút "Thanh toán" từ màn hình Giỏ hàng | ❌ |
| 2 | Tải thông tin đơn hàng | Hệ thống | Lấy chi tiết giỏ hàng và danh sách sản phẩm | ✅ |
| 3 | Hiển thị form Checkout | Giao diện client | Render form điền địa chỉ, hiển thị danh sách SP cần mua | ❌ |
| 4 | Người dùng điền thông tin và xác nhận đặt hàng | Người dùng | Nhập form (tên, SĐT, địa chỉ) và click nút "Xác nhận" | ❌ |
| 5 | Nhận yêu cầu đặt hàng | Hệ thống | Nhận request HTTP POST /orders kèm payload (products, address) | ✅ |
| 6 | Kiểm tra xác nhận người dùng | Hệ thống | Kiểm tra JWT Token (Từ chối HTTP 401 nếu lỗi) | ✅ |
| 7 | Nhận thông tin khách hàng | Hệ thống | Lấy profile và lưu thông tin nhận hàng từ DB của Customer | ✅ |
| 8 | Nhận chi tiết thông tin sản phẩm | Hệ thống | Lấy dữ liệu tên, giá cả từ bảng Product để đối chiếu tính toàn vẹn | ✅ |
| 9 | Kiểm tra tính hợp lệ của yêu cầu | Hệ thống | Validate dữ liệu ràng buộc đầu vào  | ✅ |
| 10| Lấy dữ liệu tồn kho thực tế | Hệ thống | Lấy số lượng hàng khả dụng từ hệ thống quản lý Inventory | ✅ |
| 11| Dừng đặt đơn nếu thiếu hàng | Hệ thống | Trả về lỗi HTTP 400 / Out of Stock nếu số lượng không đủ | ✅ |
| 12| Báo lỗi thiếu mặt hàng ra hiển thị | Giao diện client | Render màn hình thông báo Pop-up hết mặt hàng | ❌ |
| 13| Lưu lại bản ghi thực tế đơn hàng | Hệ thống | Thực thi INSERT bản ghi vào table Order với trạng thái CREATED | ✅ |
| 14| Cập nhật số lượng tồn kho | Hệ thống | Thực thi UPDATE inventory trừ đi đúng lượng khách vừa order | ✅ |
| 15| Xóa bỏ mặt hàng khỏi Giỏ hàng | Hệ thống | Thực thi DELETE item ID trong bảng CartItem | ✅ |
| 16| Trả kết quả tạo thành công | Hệ thống | Phản hồi lại Request hiện tại mã HTTP 201 Created | ✅ |
| 17| Thông báo đặt hàng thành công qua Email | Hệ thống | Async — Tiến trình ngầm gọi đến EmailNotification để bắn thư | ✅ |
| 18| Hiển thị thông báo thành công | Giao diện client | Điều hướng sang màn trang màn hình mới "Xác nhận đơn thành công!"| ❌ |

### 2.3 Entity Service Candidates

Identify business entities and group reusable (agnostic) actions into Entity Service Candidates.

| Entity | Service Candidate | Agnostic Actions |
|--------|-------------------|------------------|
| Customer, Address, UserProfile | Customer Service | Nhận thông tin khách hàng, tải profile và thông tin nhận hàng, kiểm tra xác nhận người dùng |
| Product, Category | Product Service | Nhận thông tin sản phẩm, lấy dữ liệu chi tiết sản phẩm từ cơ sở dữ liệu |
| InventoryItem | Inventory Service | Cập nhật số lượng tồn kho (trừ lượng khách order), dừng đặt đơn nếu thiếu hàng |
| Order, OrderDetail | Order Service | Lưu bản ghi đơn hàng, cập nhật trạng thái đơn hàng |

### 2.4 Task Service Candidate

Group process-specific (non-agnostic) actions into a Task Service Candidate.

| Non-agnostic Action | Task Service Candidate |
|---------------------|------------------------|
| Điều phối toàn bộ luồng đặt hàng (kiểm tra người dùng → lấy dữ liệu SP → kiểm tra tồn kho → tạo đơn hàng) | OrderProcessService |
| Quyết định: từ chối và dừng quy trình nếu số lượng tồn kho không khả dụng | OrderProcessService |
| Quyết định: khi đơn hàng được tạo thành công → kích hoạt xóa sản phẩm khỏi giỏ hàng + gửi email thông báo | OrderProcessService |

### 2.5 Identify Resources

Map entities/processes to REST URI Resources.

| Entity / Process | Resource URI |
|------------------|--------------|
| Danh sách sản phẩm | `GET /api/v1/products` |
| Chi tiết sản phẩm | `GET /api/v1/products/{id}` |
| Chi tiết khách hàng | `GET /api/v1/customers/{id}` |
| Trừ điểm tồn kho | `POST /api/v1/inventories/deduct` |
| Tra cứu giỏ hàng | `GET /api/v1/carts/{id}` |
| Xóa mặt hàng khỏi giỏ | `DELETE /api/v1/carts/{cartId}/items/{productId}` |
| Quản lý bản ghi đơn hàng | `POST /api/v1/orders` |
| Điều phối luồng đặt đơn (Checkout) | `POST /api/v1/order-process/checkout` |
| Đẩy thông báo Email | `POST /api/v1/notifications/email` |

### 2.6 Associate Capabilities with Resources and Methods

| Service Candidate | Capability | Resource | HTTP Method |
|-------------------|------------|----------|-------------|
| Product Service | Tải danh sách sản phẩm hiển thị | `/api/v1/products` | GET |
| Product Service | Tải chi tiết sản phẩm | `/api/v1/products/{id}` | GET |
| Customer Service | Lấy thông tin user profile | `/api/v1/customers/{id}` | GET |
| Inventory Service | Thực hiện lệnh trừ kho | `/api/v1/inventories/deduct` | POST |
| Cart Service | Tải thông tin list sản phẩm trong giỏ | `/api/v1/carts/{id}` | GET |
| Cart Service | Xóa item khỏi giỏ hàng | `/api/v1/carts/{cartId}/items/{productId}` | DELETE |
| Order Service | Lưu và cập nhật bản ghi đơn hàng | `/api/v1/orders` | POST |
| OrderProcess Service | Điều phối toàn bộ quy trình Checkout | `/api/v1/order-process/checkout` | POST |
| EmailNotification Service| Nhận tín hiệu chờ báo cáo (Async)| `/api/v1/notifications/email` | POST |

### 2.7 Utility Service & Microservice Candidates

Based on Non-Functional Requirements (1.3) and Processing Requirements, identify cross-cutting utility logic or logic requiring high autonomy/performance.

| Candidate | Type (Utility / Microservice) | Justification |
|-----------|-------------------------------|---------------|
| Cart Service | Utility Service | Quản lý giỏ hàng là logic phụ trợ, lưu trữ trạng thái người dùng tạm thời. Đóng vai trò độc lập, không trực tiếp ảnh hưởng đến trạng thái đơn nhưng cần tái sử dụng ở nhiều nơi. |
| EmailNotification Service | Microservice | Công đoạn gửi email có độ trễ hệ thống, chịu trách nhiệm liên lạc độc lập (Async). Tách riêng giúp không block luồng Checkout và dễ scale khi số lượng đơn gửi lớn. |

### 2.8 Service Composition Candidates

Interaction diagram showing how Service Candidates collaborate to fulfill the business process.

```mermaid
sequenceDiagram
    participant Client
    participant ProcessService as OrderProcess Service (Task)
    participant CustomerService as Customer Service (Entity)
    participant ProductService as Product Service (Entity)
    participant InventoryService as Inventory Service (Entity)
    participant OrderService as Order Service (Entity)
    participant CartService as Cart Service (Utility)
    participant EmailService as EmailNotification Service (Micro)

    Client->>ProcessService: Bắt đầu đặt hàng (POST /api/v1/order-process/checkout)
    ProcessService->>CustomerService: Xác minh & Nhận TT (GET /api/v1/customers/{id})
    CustomerService-->>ProcessService: Trả về TT khách hàng (Hợp lệ)
    ProcessService->>ProductService: Truy vấn chi tiết SP (GET /api/v1/products/{id})
    ProductService-->>ProcessService: Trả về thông tin và giá SP
    ProcessService->>InventoryService: Cập nhật trừ tồn kho (POST /api/v1/inventories/deduct)
    
    alt Không đủ tồn kho
        InventoryService-->>ProcessService: Trả lỗi HTTP 400 (Thiếu hàng)
        ProcessService-->>Client: Dừng tiến trình, báo lỗi "Không đủ mặt hàng"
    else Đủ tồn kho & Đã trừ
        InventoryService-->>ProcessService: HTTP 200 (Thành công)
        ProcessService->>OrderService: Yêu cầu lưu đơn hàng (POST /api/v1/orders)
        OrderService-->>ProcessService: Trả về order_id
        ProcessService->>CartService: Thực thi xóa SP khỏi giỏ (DELETE /api/v1/carts/.../items/...)
        CartService-->>ProcessService: HTTP 204 (Đã xóa)
        ProcessService-)EmailService: Gửi tín hiệu Async báo Email (POST /api/v1/notifications/email)
        ProcessService-->>Client: HTTP 201 Created (Đặt đơn thành công!)
    end
```

---

## Part 3 — Service-Oriented Design

### 3.1 Uniform Contract Design

Service Contract specification for each service. Full OpenAPI specs:
- [`docs/api-specs/order-service.yaml`](api-specs/order-service.yaml)
- [`docs/api-specs/inventory-service.yaml`](api-specs/inventory-service.yaml)

**OrderProcess Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/order-process/checkout` | POST | `application/json` | `201 Created`, `400 Bad Request` |

**Order Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/orders` | POST | `application/json` | `201 Created`, `400 Bad Request` |

**Inventory Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/inventories/deduct` | POST | `application/json` | `200 OK`, `400 Insufficient Stock` |

**Customer Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/customers/{id}` | GET | `application/json` | `200 OK`, `401 Unauthorized`, `404 Not Found` |

**Product Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/products` | GET | `application/json` | `200 OK` |
| `/api/v1/products/{id}` | GET | `application/json` | `200 OK`, `404 Not Found` |

**Cart Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/carts/{id}` | GET | `application/json` | `200 OK`, `404 Not Found` |
| `/api/v1/carts/{cartId}/items/{productId}` | DELETE | `application/json` | `204 No Content`, `404 Not Found` |

**EmailNotification Service:**

| Endpoint | Method | Media Type | Response Codes |
|----------|--------|------------|----------------|
| `/api/v1/notifications/email` | POST | `application/json` | `202 Accepted`, `400 Bad Request` |

### 3.2 Service Logic Design

Internal processing flow for each service.

**OrderProcess Service:**

```mermaid
flowchart TD
    A[Nhận Y/C /order-process/checkout] --> B[Gọi Customer Service kiểm tra tính hợp lệ User]
    B --> C{User Hợp lệ?}
    C -->|No| D[Kết thúc quy trình & Báo Lỗi 401]
    C -->|Yes| E[Đọc payload và gọi Product Service để đối chiếu SP]
    E --> F[Gọi Inventory Service kiểm tra và trừ tồn kho]
    F --> G{Kho trả HTTP 200?}
    G -->|No| H[Break lỗi 400: Out of Stock]
    G -->|Yes| I[Gọi Order Service lưu đơn hàng]
    I --> J[Gửi Y/C DELETE tới Cart Service]
    J --> K[Gửi Job báo email sang EmailNotification Service]
    K --> L[Phản hồi 201 cùng Order ID cho Client kết thúc]
```

**Order Service:**

```mermaid
flowchart TD
    A[Nhận Y/C POST /orders] --> B{Dữ liệu hợp lệ?}
    B -->|No| C[Trả lỗi 400]
    B -->|Yes| D[(Thực thi INSERT đơn hàng vào DB)]
    D --> E[Trả về Order ID]
```

**Inventory Service:**

```mermaid
flowchart TD
    A[Nhận Y/C Trừ số lượng tồn] --> B[(Kiểm tra thông số Available_Qty từ DB)]
    B --> C{Available_Qty >= Yêu cầu?}
    C -->|No| D[Trà về HTTP 400 - Từ chối thiếu hàng]
    C -->|Yes| E[(Thực thi UPDATE trừ đi Available_Qty)]
    E --> F[Trả về HTTP 200 - Kết nối thành công]
```
