# KTVMart SOT 02 — Architecture Overview

**Trạng thái:** Source of Truth chính cho kiến trúc tổng quan  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** Storefront, Admin, Laravel API và hạ tầng liên quan  
**Ghi chú:** File này mô tả architecture tổng quan. Stack chi tiết nằm ở `10-tech-web-stack-sot.md`; data/media ở `07-tech-data-media-sot.md`; performance/cache/memory ở `08-tech-performance-cache-memory-sot.md`.

---

## 2.1 Mục tiêu và drivers

Kiến trúc ưu tiên tốc độ ra MVP, nhất quán dữ liệu và khả năng vận hành bởi solo owner với AI agents. Hệ thống phải mở rộng được sang Order/Payment và nhiều chi nhánh mà không tạo độ phức tạp microservices quá sớm.

| Driver | Mức ưu tiên | Hệ quả kiến trúc |
| --- | --- | --- |
| Ra MVP nhanh | Cao | Modular monolith, managed services khi phù hợp |
| Đúng giá/tồn kho | P0 | PostgreSQL transaction, server-side validation, audit |
| Mobile/SEO | Cao | Next.js SSR/ISR theo dữ liệu |
| Admin an toàn | P0 | Tách app/domain, RBAC backend, session cookie |
| Chi phí vận hành hợp lý | Cao | Không Kubernetes/microservices/search cluster ở MVP |
| Sẵn sàng order/payment | Cao | Module boundaries, idempotency, branch-aware schema |

## 2.2 System context

```mermaid
flowchart TD
    Customer["Khách hàng"] --> Storefront["KTVMart Storefront"]
    Staff["Nhân viên"] --> Admin["KTVMart Admin"]
    Storefront --> API["Laravel API"]
    Admin --> API
    API --> Data["PostgreSQL + Object Storage"]
    Storefront --> Zalo["Zalo / điện thoại"]
```

Sau MVP, API tích hợp payment provider và kênh giao hàng; mọi kết quả bên ngoài phải đi qua adapter và được xác minh phía server.

## 2.3 Container architecture

| Container | Trách nhiệm | Không chịu trách nhiệm |
| --- | --- | --- |
| `storefront` | UI khách, SEO, cart cục bộ, hand-off | Quyết định giá/kho/quyền |
| `admin` | UI quản trị, workflow, báo cáo | Authorize hoặc ghi DB trực tiếp |
| `api` | Business rules, auth, authorization, validation, persistence | Render UI |
| `worker` | Job async: media, import/export, notification | Xử lý request đồng bộ chính |
| `scheduler` | Job định kỳ, cleanup, report | Queue processing dài hạn |
| PostgreSQL | Dữ liệu transactional authoritative | Media binary/cache |
| Redis | Cache, queue, locks/rate limit khi bật | Dữ liệu business lâu dài |
| Object storage + CDN | Ảnh/file, derivative | Metadata authoritative |

```mermaid
flowchart LR
    Web["Storefront / Admin"] --> Edge["CDN / WAF / TLS"]
    Edge --> Next["Next.js apps"]
    Next --> API["Laravel API"]
    API --> PG["PostgreSQL"]
    API --> Redis["Redis"]
    API --> S3["Object Storage"]
    Worker["Queue Worker"] --> PG
    Worker --> Redis
    Worker --> S3
```

## 2.4 Backend modular monolith

| Module | Ownership | Ghi chú phase |
| --- | --- | --- |
| Identity & Access | users, sessions, roles, permissions | MVP |
| Catalog | categories, products, variants, units | MVP |
| Pricing | price list, validity, public price projection | MVP |
| Inventory | balances, movements, stock status | MVP; reservation sau MVP |
| Media | assets, variants, attachment | MVP |
| Content/Promotion | banner, campaign content, SEO | MVP |
| Store/Branch | branch metadata, opening hours | MVP |
| Audit | immutable activity trail | MVP |
| Import/Export | staging, validation, jobs | MVP |
| Order | cart checkout, order state, fulfilment | Sau MVP |
| Payment | attempts, webhook, refund, reconciliation | Sau MVP |
| Customer/Loyalty | profile, consent, points | Sau MVP theo roadmap |

### Quy tắc boundary

| ID | Quy tắc |
| --- | --- |
| `ARCH-001` | Module MUST không ghi trực tiếp vào bảng thuộc module khác; dùng public service/command hoặc domain event. |
| `ARCH-002` | Controller MUST mỏng: parse request, authorize, gọi application service, map response. |
| `ARCH-003` | Business rule MUST nằm ở application/domain layer, không nằm trong Next.js component hoặc SQL trigger tùy tiện. |
| `ARCH-004` | Transaction boundary MUST do application service sở hữu; repository không tự commit. |
| `ARCH-005` | Event nội bộ MUST phát sau commit khi consumer không được thấy dữ liệu rollback. |
| `ARCH-006` | Module mới MUST khai báo owner, API, bảng sở hữu, event phát/nhận và test contract. |

## 2.5 Request và data flow MVP

### Public read

1. Client gọi storefront route.
2. Next.js lấy dữ liệu public từ Laravel API bằng server-side fetch hoặc client query phù hợp.
3. API đọc cache; miss thì query PostgreSQL.
4. Response chỉ trả public DTO, không expose giá nhập, internal notes hoặc soft-deleted data.
5. CDN/browser cache theo policy ở tài liệu Performance.

### Admin write

1. Admin gửi request có CSRF/session hợp lệ.
2. Laravel authenticate, rate-limit, validate và authorize permission trên resource/branch.
3. Application service chạy transaction.
4. Ghi dữ liệu + audit/outbox cần thiết.
5. Sau commit, phát job invalidate cache/ xử lý media.
6. Trả resource version mới; UI refetch hoặc optimistic update có rollback.

## 2.6 API standards

| ID | Quy tắc |
| --- | --- |
| `ARCH-API-001` | API MUST version theo prefix, bắt đầu `/api/v1`. |
| `ARCH-API-002` | Contract MUST được mô tả bằng OpenAPI và dùng để sinh client TypeScript. |
| `ARCH-API-003` | Error MUST có `code`, `message`, `details`, `request_id`; không lộ stack trace. |
| `ARCH-API-004` | List endpoint MUST hỗ trợ pagination giới hạn, filter/sort allow-list. |
| `ARCH-API-005` | Write request quan trọng SHOULD hỗ trợ `Idempotency-Key`; bắt buộc cho checkout/payment sau MVP. |
| `ARCH-API-006` | Datetime là ISO 8601 UTC; money là integer VND; ID public không tuần tự dễ đoán. |
| `ARCH-API-007` | Breaking API change MUST tạo version mới hoặc có migration window được duyệt. |
| `ARCH-API-008` | API MUST trả `ETag` hoặc `version` cho resource có nguy cơ lost update. |

Ví dụ error envelope:

```json
{
  "error": {
    "code": "INVENTORY_VERSION_CONFLICT",
    "message": "Dữ liệu đã thay đổi, vui lòng tải lại.",
    "details": {"resource": "inventory"},
    "request_id": "req_..."
  }
}
```

## 2.7 Authentication và authorization

- Storefront public không yêu cầu đăng nhập ở MVP.
- Admin dùng Laravel Sanctum với secure HttpOnly session cookie, CSRF protection và same-site policy phù hợp.
- Admin SHOULD ở `admin.ktvmart.vn`; API ở `api.ktvmart.vn`; CORS allow-list rõ ràng.
- MFA SHOULD bắt buộc cho Owner và Admin trước production hoặc ở release gần nhất được duyệt.
- Permission kiểm tra tại policy/gate backend cho từng hành động và branch.
- Session có idle timeout, absolute timeout và revoke khi user bị khóa/thay quyền.

| ID | Yêu cầu bảo mật |
| --- | --- |
| `ARCH-SEC-001` | TLS MUST được bắt buộc toàn bộ; secret chỉ ở secret manager/env protected. |
| `ARCH-SEC-002` | Password MUST được hash bằng thuật toán do framework hỗ trợ an toàn và cấu hình cost phù hợp. |
| `ARCH-SEC-003` | Upload MUST kiểm tra loại thật, kích thước, tên, quyền và quét malware nếu rủi ro yêu cầu. |
| `ARCH-SEC-004` | Security header, CSP, CORS và rate limit MUST có cấu hình production. |
| `ARCH-SEC-005` | Log MUST redact password, token, cookie, OTP, full payment data và PII không cần thiết. |
| `ARCH-SEC-006` | Dependency/security scan MUST chạy trong CI; lỗi critical/high có tiêu chí chặn release. |

## 2.8 Data consistency và concurrency

- PostgreSQL là system of record.
- Tồn kho dùng movement ledger + balance projection; điều chỉnh phải có reason.
- Price có khoảng hiệu lực; tại một branch/SKU không được có hai giá active chồng lấp trừ khi có priority rule được phê duyệt.
- Update nhạy cảm dùng optimistic concurrency (`version`) hoặc row lock khi cần.
- Cache không bao giờ là nguồn sự thật; stale cache phải có đường hồi phục.
- Sau MVP, order + reservation + item snapshot nằm trong một DB transaction; payment webhook tách transaction nhưng idempotent.

## 2.9 Async processing

Job phù hợp cho import, resize ảnh, xuất file, gửi thông báo, aggregate report và webhook retry.

| ID | Quy tắc |
| --- | --- |
| `ARCH-ASYNC-001` | Job MUST idempotent hoặc có deduplication key. |
| `ARCH-ASYNC-002` | Job MUST có retry hữu hạn với exponential backoff và dead-letter/failed jobs. |
| `ARCH-ASYNC-003` | Payload SHOULD chứa ID, không chứa object lớn/secret. |
| `ARCH-ASYNC-004` | Side effect ra ngoài MUST có timeout, correlation ID và audit thích hợp. |
| `ARCH-ASYNC-005` | Queue lag, failure rate và poison job MUST được giám sát. |

MVP MAY dùng database queue nếu tải thấp; Redis + Horizon được bật khi có nhu cầu cache/queue ổn định hoặc worker scale độc lập.

## 2.10 Deployment topology và môi trường

| Môi trường | Dữ liệu | Mục đích |
| --- | --- | --- |
| Local | Seed synthetic | Phát triển |
| CI | Ephemeral synthetic | Test tự động |
| Staging | Synthetic/anonymized | UAT, migration rehearsal, load smoke |
| Production | Real | Khách hàng/vận hành |

Nguyên tắc:

- Docker image immutable; cùng artifact đi qua staging → production.
- Database, object storage và secret tách theo môi trường.
- Deploy hỗ trợ rolling/blue-green tùy nền tảng; migration theo backward-compatible expand/migrate/contract.
- Production ở region gần Việt Nam và đáp ứng yêu cầu pháp lý/kinh doanh được duyệt.
- Rollback ứng dụng không được giả định database có thể rollback tự động; mỗi migration cần recovery plan.

## 2.11 Observability

| Pillar | Tối thiểu |
| --- | --- |
| Logs | JSON structured, request_id, actor_id nội bộ, module, outcome, latency; redact dữ liệu nhạy cảm |
| Metrics | request rate/error/latency, DB pool, queue lag, cache hit, storage errors, business counters |
| Traces | Request → API → DB/Redis/external cho flow quan trọng |
| Alerts | Error budget burn, 5xx, DB saturation, failed jobs, backup failure, payment mismatch sau MVP |
| Audit | Actor, action, target, before/after an toàn, reason, IP/device metadata có retention |

## 2.12 Resilience và failure modes

| Sự cố | Hành vi mong đợi |
| --- | --- |
| Redis down | Public read fallback DB có circuit/rate guard; write authoritative vẫn dựa DB; queue policy theo cấu hình |
| Object storage down | Catalog vẫn hiển thị placeholder; upload báo lỗi retryable, không tạo attachment hỏng |
| Zalo deep link lỗi | Hiện số điện thoại/copy danh sách mua |
| PostgreSQL unavailable | Fail closed cho write; trang public có thể dùng cache stale trong window được duyệt |
| Worker down | Request đồng bộ không mất dữ liệu; job tồn trong queue và có alert |
| Deploy lỗi | Health check chặn traffic; rollback image; thực hiện DB recovery plan nếu liên quan |

## 2.13 Architecture Decision Records

| ADR | Quyết định | Lý do | Khi xem lại |
| --- | --- | --- | --- |
| `ADR-001` | Modular monolith Laravel | Nhanh, transaction đơn giản, phù hợp dự án solo | Boundary gây nghẽn độc lập rõ ràng |
| `ADR-002` | Hai app Next.js riêng | Deploy/quyền/SEO độc lập, vẫn chia sẻ package | Chi phí vận hành vượt lợi ích |
| `ADR-003` | REST + OpenAPI | Đơn giản, tool tốt, generate client | Use case realtime/query phức tạp có bằng chứng |
| `ADR-004` | PostgreSQL system of record | Quan hệ/transaction/concurrency | Không dự kiến thay ở giai đoạn gần |
| `ADR-005` | S3-compatible media | Scale và CDN, tách binary khỏi app | Provider/ràng buộc pháp lý đổi |
| `ADR-006` | Redis là optional ở MVP | Tránh vận hành sớm; bật theo tải/queue | Có SLO/cache/queue cần thiết |

## 2.14 Architecture quality gates

- `ARCH-QG-001`: Không merge endpoint write nếu thiếu authz test và validation test.
- `ARCH-QG-002`: Không merge schema change nếu thiếu migration, index assessment và rollback/recovery note.
- `ARCH-QG-003`: Không thêm external integration nếu thiếu timeout, retry/idempotency và secret handling.
- `ARCH-QG-004`: Không phát hành nếu health/readiness check, backup và observability chưa hoạt động.
- `ARCH-QG-005`: Load test phải chứng minh các target trong [08-tech-performance-cache-memory-sot.md](./08-tech-performance-cache-memory-sot.md) ở tải dự kiến hoặc có waiver.

## 2.15 Không chọn ở MVP

- Microservices và distributed transaction.
- Kubernetes nếu chưa có yêu cầu scale/organizational fit rõ ràng.
- Elasticsearch/OpenSearch khi PostgreSQL search đáp ứng catalog hiện tại.
- Event sourcing đầy đủ; audit/movement ledger chỉ dùng tại domain cần thiết.
- GraphQL nếu REST/OpenAPI chưa tạo pain point đo được.

