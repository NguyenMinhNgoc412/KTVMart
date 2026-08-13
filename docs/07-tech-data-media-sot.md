# KTVMart SOT 07 — Data & Media Architecture

**Trạng thái:** SOT kỹ thuật chi tiết  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** PostgreSQL data, migration, import/export, privacy, object storage và media pipeline  
**Liên quan:** `02-ktvmart-architecture-sot.md`, `08-tech-performance-cache-memory-sot.md`, `10-tech-web-stack-sot.md`

---

## 7.1 Mục tiêu

Định nghĩa nguồn sự thật, ownership, mô hình dữ liệu logic, naming, migration, privacy, backup và vòng đời media. Đây là baseline thiết kế; schema vật lý chi tiết được quản lý bằng Laravel migrations và data dictionary versioned.

## 7.2 Nguyên tắc dữ liệu

| ID | Quy tắc |
| --- | --- |
| `DATA-001` | PostgreSQL MUST là source of truth cho dữ liệu business transactional. |
| `DATA-002` | Mỗi bảng/domain MUST có owner; module khác không ghi trực tiếp. |
| `DATA-003` | ID nội bộ MAY là bigint; ID public MUST không tuần tự dễ đoán, ưu tiên UUID/ULID theo quyết định benchmark. |
| `DATA-004` | Money MUST là integer VND (`bigint` khi cần), không float. |
| `DATA-005` | Datetime MUST lưu UTC (`timestamptz`), timezone business lưu riêng khi cần. |
| `DATA-006` | Dữ liệu lịch sử đã tham chiếu MUST snapshot hoặc version; không join ngược để tái dựng sai quá khứ. |
| `DATA-007` | Soft delete chỉ dùng khi có semantics rõ; unique constraint/index phải tính đến record archived. |
| `DATA-008` | JSONB chỉ dùng cho metadata linh hoạt, không thay thế field/query quan trọng. |
| `DATA-009` | Mọi schema change MUST qua migration, review index/lock và recovery plan. |
| `DATA-010` | Production data MUST không được copy thô sang non-production. |

## 7.3 Domain ownership

| Domain | Bảng/aggregate sở hữu | Consumer chính |
| --- | --- | --- |
| Identity | users, roles, permissions, sessions | Admin, Audit |
| Store | branches, opening_hours, store_settings | Catalog, Inventory, Order |
| Catalog | categories, products, variants, units | Storefront, Pricing, Inventory |
| Pricing | prices, price_history/projections | Storefront, Order |
| Inventory | inventory_balances, inventory_movements, stocktakes | Storefront, Order |
| Media | media_assets, media_variants, media_attachments | Catalog, Content |
| Content | pages, banners, campaigns, placements | Storefront |
| Audit | audit_logs | Admin/Security |
| Import/Export | import_batches, import_rows, exports | Admin |
| Order — post-MVP | orders, order_items, reservations, fulfilments, returns | Payment, Admin |
| Payment — post-MVP | payments, attempts, refunds, webhook_receipts, reconciliations | Order, Finance |

## 7.4 Mô hình logic MVP

```mermaid
erDiagram
    BRANCH ||--o{ INVENTORY_BALANCE : has
    CATEGORY ||--o{ PRODUCT : groups
    PRODUCT ||--|{ VARIANT : contains
    VARIANT ||--o{ PRICE : priced_by
    VARIANT ||--o{ INVENTORY_BALANCE : stocked_as
    VARIANT ||--o{ INVENTORY_MOVEMENT : changes
    PRODUCT ||--o{ MEDIA_ATTACHMENT : presents
    MEDIA_ASSET ||--o{ MEDIA_ATTACHMENT : attached_by
    USER ||--o{ AUDIT_LOG : performs
```

## 7.5 Data dictionary tối thiểu

### Catalog/Pricing

| Entity | Field bắt buộc | Constraint chính |
| --- | --- | --- |
| `categories` | id, name, slug, status, sort_order | slug unique trong active scope; chống cycle parent |
| `products` | id, name, slug, category_id, status, version | slug unique; category FK; version ≥ 1 |
| `variants` | id, product_id, sku, sell_unit, status | sku unique; product FK |
| `prices` | id, variant_id, branch_id, amount_vnd, effective_from, status | amount ≥ 0; không overlap active nếu không precedence |
| `product_attributes` | product_id, key, value/typed value | key allow-list/schema theo category |

### Inventory

| Entity | Field bắt buộc | Constraint chính |
| --- | --- | --- |
| `inventory_balances` | branch_id, variant_id, on_hand, reserved, version | unique branch+variant; quantities ≥ 0 theo policy |
| `inventory_movements` | id, branch_id, variant_id, type, quantity, reason, actor_id, occurred_at | append-only; quantity != 0; reference uniqueness khi có |
| `stocktakes` | id, branch_id, status, created_by | state transition; one active policy TBD |
| `stocktake_lines` | stocktake_id, variant_id, expected_qty, counted_qty | unique stocktake+variant |

### Media/Content

| Entity | Field bắt buộc | Constraint chính |
| --- | --- | --- |
| `media_assets` | id, storage_key, mime_type, byte_size, checksum, status | storage_key/checksum indexed; status state machine |
| `media_variants` | asset_id, kind, width, height, storage_key | unique asset+kind |
| `media_attachments` | asset_id, attachable_type/id, role, sort_order | FK/logical integrity; unique primary role policy |
| `banners/pages/campaigns` | title, status, publish_from/to, content | valid range; content sanitized |

### Order/Payment — sau MVP

| Entity | Field quan trọng | Invariant |
| --- | --- | --- |
| `orders` | code, branch, state, totals, contact/address snapshot, version | code unique; totals reconcile |
| `order_items` | sku snapshot, qty, unit price, discount, total | line arithmetic valid |
| `inventory_reservations` | order/item, branch, SKU, qty, expiry, status | active qty counted once |
| `payments` | order, currency, expected, paid, refunded, state | amounts valid |
| `payment_attempts` | payment, provider, method, idempotency key, state | key/provider transaction unique |
| `webhook_receipts` | provider, event key, received_at, verification status | event key unique |

## 7.6 Naming và kiểu dữ liệu

- Table/column: `snake_case`, tên số nhiều cho table theo convention dự án.
- Foreign key: `<entity>_id`; timestamp: `created_at`, `updated_at`, `archived_at`.
- State/code dùng enum ở application + DB check constraint khi ổn định; migration phải xử lý backward compatibility.
- Quantity đơn vị rời dùng integer. Hàng cân lẻ dùng decimal fixed precision và unit conversion đã duyệt; không float.
- Phone/email lưu normalized + display khi thực sự cần; search/hash/encryption policy theo sensitivity.
- Text user/admin nhập phải giới hạn độ dài; rich text phải sanitize theo allow-list.

## 7.7 Inventory ledger và projection

`inventory_movements` là lịch sử bất biến; `inventory_balances` là projection phục vụ đọc nhanh.

| ID | Yêu cầu |
| --- | --- |
| `DATA-INV-001` | Movement và balance update MUST cùng transaction. |
| `DATA-INV-002` | Không cho UPDATE/DELETE movement qua ứng dụng; correction dùng compensating movement. |
| `DATA-INV-003` | Mỗi external/business reference gây movement MUST có uniqueness/idempotency rule. |
| `DATA-INV-004` | Có job/reconcile để so projection với ledger theo cửa sổ khả thi. |
| `DATA-INV-005` | Reservation sau MVP không được ghi giả thành movement bán cho tới fulfilment. |

## 7.8 Media pipeline

```mermaid
stateDiagram-v2
    [*] --> PendingUpload
    PendingUpload --> Uploaded
    Uploaded --> Processing
    Processing --> Ready
    Processing --> Rejected
    Ready --> Archived
    Archived --> Deleted: Sau retention và không còn reference
```

### Yêu cầu upload

| ID | Yêu cầu |
| --- | --- |
| `MEDIA-001` | Client MUST không tự quyết storage key public; server cấp key/policy. |
| `MEDIA-002` | Validate MIME từ bytes, extension, kích thước, dimensions và file count. |
| `MEDIA-003` | EXIF/GPS và metadata nhạy cảm SHOULD bị strip khỏi ảnh public. |
| `MEDIA-004` | File processing MUST idempotent theo checksum/asset ID. |
| `MEDIA-005` | Asset chỉ chuyển `Ready` khi object gốc và variants bắt buộc tồn tại. |
| `MEDIA-006` | Object key MUST immutable/content-addressed hoặc versioned; thay ảnh tạo asset/version mới. |
| `MEDIA-007` | URL public SHOULD qua CDN; private export dùng signed URL ngắn hạn. |
| `MEDIA-008` | Garbage collection MUST kiểm tra reference và retention; dry-run trước delete. |

### Profile ảnh đề xuất

| Kind | Format | Mục đích | Budget ban đầu |
| --- | --- | --- | --- |
| Original | Giữ format được duyệt | Nguồn xử lý, private | Tối đa TBD MB/dimensions |
| Thumbnail | WebP/AVIF + fallback khi cần | Admin/list nhỏ | ≤ 40 KB mục tiêu |
| Card | WebP/AVIF | Product card | ≤ 100 KB mục tiêu |
| Detail | WebP/AVIF | PDP | ≤ 250 KB mục tiêu |
| Social | JPEG/PNG/WebP theo platform | Open Graph | ≤ 300 KB mục tiêu |

Budget phải kiểm thử với chất lượng ảnh thực và cập nhật trong tài liệu Performance.

## 7.9 Data classification và privacy

| Class | Ví dụ | Kiểm soát |
| --- | --- | --- |
| Public | Tên/ảnh/mô tả/giá public | CDN/cache cho phép |
| Internal | Giá nhập, supplier, stock exact, audit metadata | Auth + role + log hạn chế |
| Confidential/PII | Điện thoại, địa chỉ, user identity | Least privilege, encryption, masking, retention |
| Secret | Password hash, token, provider key | Secret manager/strong protection; không export/log |

| ID | Yêu cầu |
| --- | --- |
| `DATA-PRIV-001` | Mỗi field PII MUST có purpose, lawful/consent basis phù hợp, owner và retention. |
| `DATA-PRIV-002` | API/admin list SHOULD mask PII; xem đầy đủ cần permission và audit khi phù hợp. |
| `DATA-PRIV-003` | Log/analytics MUST redact hoặc loại PII. |
| `DATA-PRIV-004` | Delete/anonymize request phải giữ dữ liệu bắt buộc pháp lý nhưng giảm định danh theo policy. |
| `DATA-PRIV-005` | Non-production chỉ dùng synthetic hoặc anonymized dataset đã kiểm tra. |

## 7.10 Retention baseline

Các thời gian dưới đây phải được owner pháp lý/nghiệp vụ duyệt; trước đó là `TBD`, không phải cam kết.

| Dữ liệu | Retention | Owner |
| --- | --- | --- |
| Product/price history | TBD; tối thiểu đủ audit/kinh doanh | Product + Finance |
| Inventory movements | TBD; không xóa trực tiếp | Operations + Finance |
| Audit logs | TBD theo risk/compliance | Security |
| Import source/error files | TBD, ngắn hơn business records | Operations |
| Archived unused media | Grace period TBD rồi GC | Content Owner |
| Inquiry analytics MVP | Aggregate/anonymize sớm; raw TBD | Product |
| Order/payment/settlement | Theo pháp lý/kế toán TBD | Payment/Compliance Agent đề xuất → solo owner duyệt |

## 7.11 Migration strategy

| ID | Yêu cầu |
| --- | --- |
| `DATA-MIG-001` | Migration production MUST chạy non-interactive, versioned và trong CI/staging rehearsal. |
| `DATA-MIG-002` | Dùng expand → backfill → switch → contract cho thay đổi không tương thích. |
| `DATA-MIG-003` | Backfill lớn MUST chunk, resumable, observable và không giữ lock dài. |
| `DATA-MIG-004` | Add index lớn MUST xem xét concurrent/online strategy của PostgreSQL/platform. |
| `DATA-MIG-005` | Không sửa migration đã chạy production; tạo migration mới. |
| `DATA-MIG-006` | Mỗi migration có data risk, lock risk, duration estimate, rollback/recovery và verification query. |

## 7.12 Import, seed và test data

- Seed production chỉ chứa reference/config đã duyệt, idempotent.
- Demo/test data không được chạy production.
- Import catalog đi qua staging table/batch; không bypass validation/domain service.
- Dữ liệu lỗi không commit một phần nếu batch policy là atomic; nếu partial, kết quả từng dòng phải rõ và retry an toàn.
- Fixture test phải bao phủ tiếng Việt có dấu, slug, currency, timezone, boundary quantity, duplicate barcode và media lỗi.

## 7.13 Backup và disaster recovery

| ID | Yêu cầu |
| --- | --- |
| `DATA-BACKUP-001` | PostgreSQL MUST có automated backup và point-in-time recovery nếu platform hỗ trợ. |
| `DATA-BACKUP-002` | Object storage SHOULD có versioning/lifecycle phù hợp; metadata DB và object phải recover tương thích. |
| `DATA-BACKUP-003` | Backup MUST mã hóa, giới hạn quyền, giám sát thất bại và tách failure domain hợp lý. |
| `DATA-BACKUP-004` | Restore drill MUST diễn ra trước go-live và định kỳ; ghi RPO/RTO thực đo. |
| `DATA-BACKUP-005` | RPO/RTO business là TBD và phải được Product/Tech phê duyệt trước production. |

## 7.14 Data quality checks

- Orphan FK/logical attachment.
- Duplicate SKU/barcode/slug/reference.
- Active product thiếu active price/media/category.
- Overlapping price periods.
- Negative/invalid inventory và ledger/balance mismatch.
- Media Ready nhưng thiếu object/variant.
- Order totals/reservation/payment invariants sau MVP.

Job kiểm tra phải tạo metric/report và alert theo severity, không tự sửa destructive nếu chưa có rule.

## 7.15 Definition of Done data/media

- Data owner, classification, constraint và index được review.
- Migration + recovery + verification được test trên staging-like volume.
- API serialization không lộ field restricted.
- Upload độc hại/sai loại/quá cỡ và orphan cleanup được test.
- Backup restore drill đạt RPO/RTO đã duyệt.
- Data quality checks có owner/runbook.

## 7.16 Open decisions

| ID | Câu hỏi | Owner |
| --- | --- | --- |
| `TBD-DATA-002` | UUID hay ULID cho public IDs | Architecture Agent đề xuất → solo owner duyệt |
| `TBD-DATA-003` | Lot/expiry/weighted items có trong MVP | Operations |
| `TBD-DATA-004` | RPO/RTO và retention cụ thể | Data/DevOps Agent đề xuất → solo owner duyệt |
| `TBD-MEDIA-001` | Kích thước/format upload gốc và profile derivative | UI/Data Agent đề xuất → solo owner duyệt |
| `TBD-DATA-005` | Encryption cấp field cho PII nào | Security/Legal |

