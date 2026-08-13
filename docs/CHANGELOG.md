# KTVMart SOT — CHANGELOG

Tất cả thay đổi quan trọng của bộ Source of Truth được ghi tại file này.

Format dùng theo [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) và [Semantic Versioning](https://semver.org/spec/v2.0.0.html), gồm:

- ngày và version tài liệu;
- nhóm thay đổi;
- file bị ảnh hưởng;
- lý do thay đổi.

Changelog ghi thay đổi của **tài liệu và quyết định**, không thay thế SOT hiện hành hoặc release notes của source code.

## [Unreleased]

### Added

- Chưa có.

### Changed

- Giữ nguyên tên 10 tài liệu SOT trong thư mục `docs`.
- Cập nhật các tên file được tham chiếu trong `README.md`, `ROADMAP.md` và các tài liệu liên quan để khớp với tên thực tế.

### Deprecated

- Chưa có.

### Removed

- Chưa có.

### Fixed

- Chưa có.

### Security

- Chưa có.

## [1.1.0] — 2026-08-13

### Changed

- Viết lại `README.md` theo chuẩn entry point của bộ SOT: thứ tự đọc, document map, business/technical boundary, precedence, locked decisions, update rules và Definition of Ready/Done.
- Viết lại `09-agent-task-splitting-sot.md` thành execution guide đầy đủ cho solo owner + AI agents.
- Bổ sung task lifecycle, WIP/choke-point rules, document matrix, task packet, prompt template, review protocol, hand-off và stop-condition format.
- Bổ sung implementation sequence cụ thể `T-000` đến `T-013` cho MVP; `T-100A`–`T-100H` cho Order; `T-200A`–`T-200H` cho Payment.
- Chuẩn hóa metadata/header và ghi chú ranh giới business/technical cho các file `01`–`08` và `10`.
- Cập nhật `ROADMAP.md` theo mô hình solo owner điều phối AI agents, WIP limit và owner approval gates.

### Added

- `DEC-006`: solo owner là người phê duyệt cuối; AI agents là lực lượng phân tích, implement và review.
- Open decision `TBD-UI-001` cho Design SOT/screenshot reference và `TBD-OPS-001` cho hosting/RPO/RTO/budget.
- Human approval gates cho production, destructive data action, breaking schema/API, money/inventory/Order/Payment và P0/P1 risk.

### Security

- Bắt buộc review pass độc lập cho auth, giá/kho, migration/backup, Order, Payment và production.
- Agent phải dừng khi có nguy cơ data loss, oversell, double charge, PII/secret exposure hoặc thiếu authority.

### Affected files

- `README.md`
- `01-ktvmart-business-sot.md`
- `02-ktvmart-architecture-sot.md`
- `03-business-shop-sot.md`
- `04-business-manager-sot.md`
- `05-business-order-sot.md`
- `06-business-payment-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`
- `09-agent-task-splitting-sot.md`
- `10-tech-web-stack-sot.md`
- `ROADMAP.md`
- `CHANGELOG.md`

### Reason

Owner cung cấp bộ KidEdu làm chuẩn và yêu cầu KTVMart áp dụng cùng cách tổ chức, đặc biệt đối với README và Agent task splitting, đồng thời giữ đúng mô hình dự án solo sử dụng AI agents.

## [1.0.1] — 2026-08-13

### Changed

- `README.md`: xác định KTVMart là dự án solo với một chủ dự án và AI agents đảm nhiệm các vai trò chuyên môn.
- Bổ sung quyền quyết định, role matrix, chu trình làm việc, human approval gates và cách đọc tài liệu theo tác vụ agent.
- Điều chỉnh governance, Definition of Ready/Done, Decision Log và Open Decisions để chủ dự án là người phê duyệt cuối.

### Security

- Làm rõ AI agents không được tự thực hiện thay đổi production, destructive data operation, tích hợp bên ngoài hoặc chấp nhận rủi ro P0/P1 nếu chưa có phê duyệt của chủ dự án.

## [1.0.0] — 2026-08-13

### Added

- `README.md`: mục lục, baseline MVP/hậu MVP, governance, requirement IDs, Definition of Ready/Done, Decision Log và Open Decisions.
- `01-ktvmart-business-sot.md`: tầm nhìn, mục tiêu, actor, domain, quy tắc toàn hệ thống, metrics và acceptance.
- `02-ktvmart-architecture-sot.md`: system/container architecture, modular monolith, API/security/data/async/deployment/observability và ADR.
- `03-business-shop-sot.md`: storefront MVP, catalog/search/PDP/cart hand-off, SEO, analytics và acceptance scenarios.
- `04-business-manager-sot.md`: admin IA, RBAC, catalog/price/inventory/media/content/import/audit và acceptance scenarios.
- `05-business-order-sot.md`: order state machine, pricing snapshot, reservation, fulfilment, cancel/return và phase gate.
- `06-business-payment-sot.md`: payment/refund state machines, COD, VietQR, gateway/webhook, reconciliation và security gate.
- `07-tech-data-media-sot.md`: data ownership/dictionary, inventory ledger, media pipeline, privacy, migration, backup và data quality.
- `08-tech-performance-cache-memory-sot.md`: SLO/budget, cache/invalidation, database/browser/queue/memory, load test và degradation.
- `09-agent-task-splitting-sot.md`: workstream, task packet, dependency graph, ownership, review, hand-off và stop conditions.
- `10-tech-web-stack-sot.md`: Next.js + Laravel + PostgreSQL stack, version policy, repo/CI/deploy/testing và alternatives.
- `ROADMAP.md`: phase 0–4, milestone, dependencies, gate, risks và release governance.
- `CHANGELOG.md`: lịch sử thay đổi theo SemVer.

### Decisions proposed

- MVP là catalog commerce với shopping list và hand-off Zalo/điện thoại; chưa tạo order/payment authoritative.
- Backend dùng Laravel/PHP, frontend dùng Next.js/TypeScript, dữ liệu chính ở PostgreSQL.
- Kiến trúc modular monolith; Redis/Horizon bật theo nhu cầu chứng minh.
- Order và Payment là hai phase sau MVP với gate độc lập.

## Quy tắc cập nhật

1. Thay đổi chưa release ghi vào `[Unreleased]` đúng nhóm.
2. Khi phê duyệt release tài liệu, chuyển nội dung sang version mới và ghi ngày `YYYY-MM-DD`.
3. Ghi requirement/decision ID bị ảnh hưởng và migration/compatibility note nếu có.
4. Tăng `MAJOR` khi thay đổi không tương thích; `MINOR` khi thêm quy tắc/feature tương thích; `PATCH` khi chỉ làm rõ/sửa lỗi.
5. Không xóa lịch sử cũ; nếu tài liệu bị thay thế, ghi `Deprecated/Removed` và link bản mới.

## Mẫu entry

```markdown
## [1.1.0] — YYYY-MM-DD

### Changed

- `ORDER-INV-004`: đổi reservation TTL từ TBD thành 15 phút sau phê duyệt `DEC-xxx`.
- Compatibility: pending order cũ giữ TTL trước đó; order mới dùng policy version 2.
```

