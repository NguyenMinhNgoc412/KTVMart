# KTVMart SOT 09 — AI Agent Task Splitting & Execution Guide

**Trạng thái:** Hướng dẫn chính thức để chia và thực thi task  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** MVP, Order sau MVP và Payment sau MVP  
**Mô hình:** Solo owner + AI agents  
**Ghi chú:** File này chỉ quyết định cách chia và kiểm soát task. File này không được dùng để tự thay đổi nghiệp vụ, kiến trúc hoặc scope.

---

## 1. Mục tiêu

Hướng dẫn này giúp solo owner giao việc cho AI agents theo các work package:

- đủ nhỏ để review;
- có dependency và source rõ;
- tạo output chạy/test được;
- không để agent tự mở rộng phạm vi;
- không để nhiều agent đụng cùng choke point;
- có evidence và hand-off đủ để owner quyết định.

Mọi task implement KTVMart phải tuân thủ file này và `README.md`.

---

## 2. Quy tắc bắt buộc trước khi giao task

Mỗi AI agent phải:

1. Đọc `README.md` trước.
2. Đọc `01-ktvmart-business-sot.md` để hiểu scope và rule tổng thể.
3. Đọc `02-ktvmart-architecture-sot.md` để hiểu architecture và module boundary.
4. Đọc file business/technical chi tiết liên quan.
5. Xác nhận phase: `MVP`, `Order` hay `Payment`.
6. Xác nhận task ID, requirement IDs và dependency.
7. Không tự thêm feature, package, service hoặc policy.
8. Không sửa ngoài allowed ownership.
9. Nếu cần thay đổi SOT, dừng và nêu file, lý do, tác động, phương án.
10. Kết thúc task bằng test evidence và hand-off theo mục 15.

Nếu task có UI/UX, agent phải làm thêm:

11. Đọc file business của surface tương ứng.
12. Dùng design token/component convention hiện có trong repo.
13. Không tự tạo design direction mới khi chưa có Design SOT.
14. Verify bằng screenshot ở mobile và desktop; thêm tablet/admin viewport khi liên quan.
15. Ghi rõ viewport, state và reference đã dùng trong hand-off.

Nếu task có data/migration, agent phải làm thêm:

16. Đọc `07-tech-data-media-sot.md`.
17. Ghi lock/data-loss/backfill/index risk.
18. Có migration verification và recovery/rollback plan.
19. Không chạy production migration nếu owner chưa cho phép.

Nếu task có performance/cache/queue, agent phải đọc `08-tech-performance-cache-memory-sot.md` và ghi target/baseline trước khi tối ưu.

---

## 3. Quyền quyết định trong dự án solo

| Quyết định | Agent được làm | Owner phải duyệt |
| --- | --- | --- |
| Làm rõ requirement đã khóa | Phân tích và đề xuất cách test | Khi cách hiểu làm đổi hành vi |
| Code trong task đã Ready | Implement, test, ghi hand-off | Release hoặc risk acceptance |
| Refactor cục bộ | Thực hiện nếu không đổi contract | Refactor cross-module hoặc migration lớn |
| Package/library | Đánh giá và đề xuất | Thêm/đổi dependency production |
| Schema/API | Viết proposal/migration plan | Breaking change, invariant, public contract |
| Production | Chuẩn bị plan/checklist | Deploy, rollback, destructive action |
| Order/Payment | Implement sau phase gate | State/policy/provider/finance rule |

AI agent không tự phê duyệt công việc của chính mình. Task P0/P1 hoặc task chạm auth, money, inventory, Order, Payment, backup/restore phải có review pass độc lập trước owner approval.

---

## 4. Task size guideline

### 4.1. Một task tốt

- có một outcome chính;
- thường hoàn thành trong một context làm việc tập trung;
- đụng một module hoặc một vertical slice có boundary rõ;
- có acceptance đo được;
- có test phù hợp;
- có thể rollback/revert độc lập;
- không yêu cầu agent tự chốt TBD business.

### 4.2. Dấu hiệu task quá lớn

- gom schema + API + nhiều màn UI + deployment trong một lần;
- sửa storefront, admin và backend ở nhiều domain không có contract chốt;
- vừa refactor kiến trúc vừa thêm feature;
- vừa tạo Order vừa tích hợp Payment;
- vừa đổi permission model vừa sửa toàn bộ admin;
- không thể mô tả output trong một câu;
- acceptance có nhiều outcome không phụ thuộc nhau.

### 4.3. Cách tách

Ưu tiên tách theo vertical slice hoặc state transition:

```text
Contract/schema
→ backend rule + authorization
→ frontend integration
→ E2E/hardening
```

Không chia máy móc để nhiều agent cùng sửa controller/service/repository của cùng một use case.

---

## 5. WIP và parallelization

Vì đây là dự án solo:

- chỉ một task integration-critical ở trạng thái `in_progress`;
- MAY chạy song song task phân tích/read-only hoặc UI mock độc lập;
- không cho hai agent cùng sửa migration, OpenAPI source, lockfile hoặc root config;
- không cho hai agent cùng sửa một aggregate/domain trong cùng thời điểm;
- contract producer phải merge trước consumer khi có breaking/change risk;
- owner/coordinator quyết định merge order.

### 5.1. Choke-point ownership

| Khu vực | Quy tắc |
| --- | --- |
| `composer.lock`, `pnpm-lock.yaml` | Chỉ dependency task được giao sửa |
| OpenAPI source/generated client | Contract agent sinh; consumer không sửa generated file bằng tay |
| Laravel migrations | Một migration owner tại một thời điểm |
| Shared UI package | API component được review trước khi nhiều app dùng |
| Root CI/Docker/config | DevOps/Foundation task riêng |
| SOT/README/ROADMAP/CHANGELOG | Chỉ sửa khi decision/scope thật sự đổi |

---

## 6. Task lifecycle

```text
Proposed
→ Clarified
→ Ready
→ In progress
→ Review
→ Verified
→ Owner accepted
→ Done
```

| Trạng thái | Điều kiện |
| --- | --- |
| Proposed | Có ý tưởng/outcome sơ bộ |
| Clarified | Đã liên kết SOT và liệt kê TBD/dependency |
| Ready | Đạt checklist mục 7 |
| In progress | Một agent đang thực hiện trong allowed scope |
| Review | Có diff/output và test evidence |
| Verified | QA/security/review pass đạt |
| Owner accepted | Owner chấp nhận hành vi/risk khi cần |
| Done | Merge/hand-off/docs hoàn tất |

Không bỏ qua `Ready` đối với task code. Spike MAY bắt đầu từ Clarified nhưng phải out-of-production và không được tự biến thành implementation release.

---

## 7. Definition of Ready cho task agent

- [ ] Có task ID và title theo outcome.
- [ ] Có phase/release.
- [ ] Có requirement IDs.
- [ ] Có files bắt buộc đọc.
- [ ] Dependency đã Done hoặc contract đã khóa.
- [ ] In-scope và out-of-scope rõ.
- [ ] Allowed/forbidden ownership rõ.
- [ ] Không còn TBD chặn hành vi.
- [ ] Acceptance criteria có thể test.
- [ ] Verify command/manual check rõ.
- [ ] Security/data/performance impact đã phân loại.
- [ ] Human approval gate được ghi nếu cần.

---

## 8. Ma trận tài liệu theo loại task

| Task | File bắt buộc ngoài `README`, `01`, `02`, `09` |
| --- | --- |
| Storefront | `03`, `07`, `08`, `10` |
| Admin catalog/content | `04`, `07`, `10` |
| Pricing/inventory | `04`, `07`, `08`, `10` |
| Media/import/export | `04`, `07`, `08`, `10` |
| IAM/security | `02`, `04`, `07`, `10` |
| Performance/cache/queue | `08`, `10` + feature business file |
| Order | `05`, `07`, `08`, `10` |
| Payment | `05`, `06`, `07`, `08`, `10` |
| CI/deploy/backup | `02`, `07`, `08`, `10`, `ROADMAP` |

---

## 9. Thứ tự implement MVP đề xuất

```text
T-000 Foundation
→ T-001 Contracts & conventions
→ T-002 IAM/Audit
→ T-003 Catalog
→ T-004 Pricing
→ T-005 Inventory
→ T-006 Media
→ T-007 Content/Store settings
→ T-008 Admin integration
→ T-009 Storefront discovery
→ T-010 Shopping list & hand-off
→ T-011 Import/Export
→ T-012 Hardening
→ T-013 UAT/Release
```

Pricing, Inventory và Media MAY được chuẩn bị song song sau khi Catalog contract ổn định, nhưng merge và integration phải theo dependency.

### T-000 — Project foundation

**Đọc:**

- `02-ktvmart-architecture-sot.md`
- `10-tech-web-stack-sot.md`

**Output:**

- monorepo/layout theo SOT;
- Next.js storefront/admin skeleton;
- Laravel API skeleton;
- Docker local dependencies;
- lint, format, typecheck, unit test và CI baseline;
- `.env.example` không có secret;
- health/readiness skeleton.

**Không làm:**

- business feature đầy đủ;
- Order/Payment;
- thêm Redis/Reverb nếu chưa cần;
- deploy production.

**Acceptance/verify:**

- fresh clone chạy được bằng lệnh đã tài liệu hóa;
- ba app build/start;
- CI chạy cùng lệnh local;
- không commit secret;
- production image không dùng tag `latest`.

---

### T-001 — API contract, module và data conventions

**Phụ thuộc:** `T-000`

**Đọc:**

- `02-ktvmart-architecture-sot.md`
- `07-tech-data-media-sot.md`
- `10-tech-web-stack-sot.md`

**Output:**

- module skeleton MVP;
- `/api/v1` conventions;
- error envelope, pagination, ID, datetime và money conventions;
- OpenAPI source + generated TypeScript client pipeline;
- migration/base model conventions;
- synthetic seed strategy.

**Không làm:**

- tự chốt product fields chưa có trong SOT;
- build toàn bộ CRUD;
- viết client API thủ công song song với generated client.

**Acceptance/verify:**

- OpenAPI validate trong CI;
- generated client reproducible;
- sample endpoint/error/pagination contract test đạt;
- module ownership không tạo cross-write tùy tiện.

---

### T-002 — Admin authentication, RBAC và audit baseline

**Phụ thuộc:** `T-001`

**Đọc:**

- `02-ktvmart-architecture-sot.md`
- `04-business-manager-sot.md`
- `07-tech-data-media-sot.md`
- `10-tech-web-stack-sot.md`

**Output:**

- Sanctum session/cookie + CSRF/CORS config;
- user/role/permission baseline;
- policies/gates ở backend;
- login/logout/session revoke;
- audit service/schema và security logging;
- admin route protection UX.

**Không làm:**

- coi ẩn nút UI là authorization;
- tự thêm social login/customer account;
- hard-code role check rải rác trong controller.

**Acceptance/verify:**

- unauthenticated trả đúng 401; unauthorized trả đúng 403;
- gọi API trực tiếp không bypass policy;
- đổi role/khóa user có session behavior và audit;
- cookie/CSRF/CORS test đạt;
- log không chứa password, token hoặc cookie.

---

### T-003 — Catalog core

**Phụ thuộc:** `T-001`, `T-002`

**Đọc:**

- `01-ktvmart-business-sot.md`
- `03-business-shop-sot.md`
- `04-business-manager-sot.md`
- `07-tech-data-media-sot.md`

**Nên tách:**

1. `T-003A` — category/product/variant schema + migration;
2. `T-003B` — admin CRUD + validation/authz/audit;
3. `T-003C` — publish preflight + public DTO/API;
4. `T-003D` — contract/integration tests.

**Output:**

- category, product, variant/SKU, unit và lifecycle;
- archive thay hard delete khi đã tham chiếu;
- public projection không lộ field nội bộ;
- slug/SKU uniqueness và optimistic version.

**Không làm:**

- price/inventory logic trong Catalog;
- Order/cart transaction;
- full search engine riêng.

**Acceptance/verify:**

- publish bị chặn khi không đạt preflight;
- public API chỉ trả active/public DTO;
- SKU/slug duplicate bị chặn;
- stale version tạo conflict, không lost update;
- CRUD/authz/audit tests đạt.

---

### T-004 — Pricing

**Phụ thuộc:** `T-003A`

**Đọc:**

- `03-business-shop-sot.md`
- `04-business-manager-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`

**Output:**

- price schema/service theo SKU/branch/effective period;
- admin price workflow;
- public active price projection;
- audit reason và cache invalidation event;
- overlap/concurrency tests.

**Không làm:**

- promotion engine hoặc cart discount;
- dùng float;
- expose cost price qua public API.

**Acceptance/verify:**

- money là integer VND;
- active period overlap bị chặn theo SOT;
- public price đổi trong freshness SLA test;
- price update unauthorized bị từ chối;
- audit before/after không lộ field restricted.

---

### T-005 — Inventory ledger và stocktake

**Phụ thuộc:** `T-003A`, `T-002`

**Đọc:**

- `04-business-manager-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`

**Nên tách:**

1. `T-005A` — balance + append-only movement schema;
2. `T-005B` — receipt/issue/adjustment service;
3. `T-005C` — stocktake draft/review/post;
4. `T-005D` — admin UI + low-stock view;
5. `T-005E` — contention/reconciliation tests.

**Không làm:**

- reservation/order sale movement;
- sửa balance trực tiếp;
- cho tồn âm nếu policy chưa duyệt.

**Acceptance/verify:**

- movement và balance commit atomically;
- retry không tạo movement trùng;
- cạnh tranh cùng SKU không lost update;
- correction dùng compensating movement;
- public stock status cập nhật/invalidate đúng.

---

### T-006 — Media pipeline

**Phụ thuộc:** `T-003A`, object storage foundation

**Đọc:**

- `04-business-manager-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`

**Nên tách:**

1. `T-006A` — asset metadata/state machine;
2. `T-006B` — signed/direct upload + validation;
3. `T-006C` — processing/derivatives/worker;
4. `T-006D` — attachment/admin UX;
5. `T-006E` — orphan/archive cleanup.

**Không làm:**

- lưu binary vào PostgreSQL;
- trust extension/MIME client;
- xóa object đang được tham chiếu;
- publish asset chưa `Ready`.

**Acceptance/verify:**

- sai MIME/quá size/pixel budget bị từ chối;
- processing idempotent;
- asset Ready có đủ variants bắt buộc;
- ảnh lỗi có placeholder;
- cleanup có dry-run/reference/retention guard.

---

### T-007 — Content, promotion display và store settings

**Phụ thuộc:** `T-002`, `T-006`

**Đọc:**

- `03-business-shop-sot.md`
- `04-business-manager-sot.md`

**Output:**

- page/banner/campaign content lifecycle;
- publish schedule;
- store address, hours, contact và policy content;
- preview noindex;
- safe link/rich-text handling.

**Không làm:**

- promotion calculation engine;
- hard-code giá promo trong banner;
- tự điền thông tin liên hệ còn TBD.

**Acceptance/verify:**

- content chỉ public đúng thời gian/trạng thái;
- campaign hết hạn tự ẩn;
- preview không index;
- external link/content được validate/sanitize;
- publish/unpublish có audit và cache invalidation.

---

### T-008 — Admin application integration

**Phụ thuộc:** `T-002`–`T-007`

**Đọc:**

- `04-business-manager-sot.md`
- `08-tech-performance-cache-memory-sot.md`
- `10-tech-web-stack-sot.md`

**Output:**

- admin shell/navigation;
- dashboard vận hành;
- catalog, pricing, inventory, media, content, users và audit screens;
- list/filter/sort/pagination;
- loading/empty/error/conflict states;
- permission-aware actions.

**Không làm:**

- duplicate business rule ở frontend;
- dashboard tài chính/Order chưa thuộc MVP;
- tự tạo design system mới.

**Acceptance/verify:**

- keyboard/accessibility smoke cho form/table/dialog;
- API authorization vẫn chặn khi bypass UI;
- stale edit hiển thị conflict, không overwrite im lặng;
- list không load unbounded;
- screenshot mobile/tablet/desktop có owner review.

---

### T-009 — Storefront discovery

**Phụ thuộc:** public Catalog, Pricing, Inventory, Media, Content APIs

**Đọc:**

- `03-business-shop-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`
- `10-tech-web-stack-sot.md`

**Nên tách:**

1. `T-009A` — app shell/home/store info;
2. `T-009B` — category/list/filter/pagination;
3. `T-009C` — search/zero-result;
4. `T-009D` — product detail;
5. `T-009E` — SEO/sitemap/canonical/structured data;
6. `T-009F` — accessibility/performance pass.

**Không làm:**

- checkout/order/payment;
- expose exact stock/cost data khi chưa duyệt;
- client-side authoritative pricing.

**Acceptance/verify:**

- public DTO không lộ internal fields;
- SEO metadata khớp nội dung nhìn thấy;
- loading/empty/error/404 states đầy đủ;
- product/list responsive và keyboard accessible;
- Web Vitals/performance budget đạt baseline.

---

### T-010 — Shopping list, revalidation và hand-off

**Phụ thuộc:** `T-009`, contact data được owner chốt

**Đọc:**

- `03-business-shop-sot.md`
- `08-tech-performance-cache-memory-sot.md`

**Output:**

- local shopping list schema version;
- add/update/remove quantity;
- revalidate price/availability trước hand-off;
- Zalo/phone/copy fallback;
- disclaimer đây chưa phải Order;
- privacy-safe analytics.

**Không làm:**

- tạo Order authoritative;
- giữ/trừ tồn kho;
- thu tiền hoặc phát QR;
- gửi PII/nội dung message vào analytics.

**Acceptance/verify:**

- reload vẫn giữ cart hợp lệ;
- SKU đổi giá/hết hàng được đánh dấu trước hand-off;
- deep link lỗi có copy + hotline fallback;
- message có mã tham chiếu, line items, tổng tham khảo và xác nhận lại;
- DB không có order/payment record do flow MVP.

---

### T-011 — Import và export

**Phụ thuộc:** Catalog/Pricing/Inventory ổn định

**Đọc:**

- `04-business-manager-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`

**Nên tách:**

1. `T-011A` — template/data dictionary version;
2. `T-011B` — upload/validate/dry-run;
3. `T-011C` — idempotent commit batch;
4. `T-011D` — export permission/stream/expiry;
5. `T-011E` — load/error/retry tests.

**Không làm:**

- bypass domain validation;
- commit ở bước dry-run;
- load toàn file lớn vào memory;
- tạo public export link dài hạn.

**Acceptance/verify:**

- lỗi có row/column/code;
- retry cùng key không duplicate;
- batch progress/result truy lại được;
- export lọc field theo quyền;
- import lớn không làm nghẽn public critical path.

---

### T-012 — Security, observability, performance và recovery hardening

**Phụ thuộc:** Feature MVP integration complete

**Đọc:**

- `02-ktvmart-architecture-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`
- `10-tech-web-stack-sot.md`
- `ROADMAP.md`

**Output:**

- structured logs/metrics/traces/alerts;
- CSP/CORS/CSRF/rate-limit/security headers;
- dependency/image/secret scans;
- cache failure/invalidation tests;
- load/soak/memory tests;
- database/object backup và restore drill;
- incident/rollback runbooks.

**Không làm:**

- thêm Redis chỉ để “có đủ stack”;
- che query/memory leak bằng autoscale/restart;
- chạy destructive recovery trên production chưa được phép.

**Acceptance/verify:**

- P0/P1 security findings đóng hoặc owner từ chối release;
- SLO/budget đạt trên profile đã ghi;
- Redis/object storage/worker failure degrade an toàn;
- restore drill ghi RPO/RTO thực đo;
- alert có owner và runbook.

---

### T-013 — E2E, UAT và MVP release candidate

**Phụ thuộc:** `T-000`–`T-012`

**Đọc:**

- toàn bộ file MVP liên quan;
- `ROADMAP.md`;
- `CHANGELOG.md`.

**Output:**

- traceability requirement → test;
- E2E critical flows storefront/admin;
- role/authz matrix tests;
- accessibility/SEO/performance regression;
- synthetic production-like seed;
- release/rollback checklist;
- known issues và owner acceptance record.

**E2E tối thiểu:**

```text
Admin login
→ tạo category/product/SKU
→ gắn media
→ tạo price
→ nhập/điều chỉnh stock
→ publish
→ storefront tìm/xem/thêm shopping list
→ revalidate
→ hand-off Zalo/copy fallback
```

**Acceptance/verify:**

- 100% P0/P1 MVP requirements có evidence;
- không còn P0/P1 data/security defect;
- backup/restore/rollback drill đạt;
- production config/secrets/domain/contact content được owner chốt;
- owner phê duyệt go-live riêng; task không tự deploy production.

---

## 10. Task splitting cho Order sau MVP

Không bắt đầu nhóm `T-100` trước khi gate `G1` MVP đạt và `TBD-ORDER-*` blocking được owner duyệt.

### T-100 — Order core rework package

Không gom toàn bộ Order vào một task. Chia theo thứ tự:

1. `T-100A` — owner duyệt state/transition/fee/cancel/substitution policy;
2. `T-100B` — quote/reprice contract và quote expiry;
3. `T-100C` — order/item snapshot + idempotent create;
4. `T-100D` — inventory reservation/expiry/release;
5. `T-100E` — admin order queue, transition và assignment;
6. `T-100F` — pick/pack/ready/deliver/pickup;
7. `T-100G` — cancel/partial/substitution/return entities;
8. `T-100H` — concurrency/load/compensation/recovery hardening.

**Đọc:**

- `05-business-order-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`
- `10-tech-web-stack-sot.md`

**Acceptance chung:**

- client price/state không authoritative;
- retry không tạo duplicate order/reservation;
- hai checkout tranh SKU cuối chỉ một bên reserve thành công;
- cancel/expiry release đúng một lần;
- state transition trái phép bị backend từ chối;
- không có negative available stock;
- Order không tự coi Payment redirect là Paid;
- có admin/CSKH/kho UAT cho exception paths.

---

## 11. Task splitting cho Payment sau MVP

Không bắt đầu nhóm `T-200` trước khi Order/payable authoritative và Finance/owner duyệt provider/policy.

### T-200 — Payment package

Chia theo thứ tự:

1. `T-200A` — payment/attempt/refund/reconciliation schema + invariant;
2. `T-200B` — COD collect/exception workflow;
3. `T-200C` — order-bound VietQR/reference/expiry;
4. `T-200D` — provider adapter + create/query attempt;
5. `T-200E` — raw-body signature + idempotent webhook;
6. `T-200F` — refund/void/retry;
7. `T-200G` — daily reconciliation/settlement exception;
8. `T-200H` — replay/reordering/outage/security/load hardening.

**Đọc:**

- `05-business-order-sot.md`
- `06-business-payment-sot.md`
- `07-tech-data-media-sot.md`
- `08-tech-performance-cache-memory-sot.md`
- `10-tech-web-stack-sot.md`

**Acceptance chung:**

- không lưu/log PAN, CVV, PIN hoặc provider secret;
- browser success URL không đổi payment state;
- duplicate/reordered webhook không double capture;
- signature sai không đổi dữ liệu;
- amount/reference mismatch đi exception, không auto-paid;
- concurrent refund không vượt refundable amount;
- reconciliation phân loại matched/missing/mismatch/duplicate;
- provider outage có safe fallback/runbook.

---

## 12. Task packet chuẩn

```markdown
# [TASK-ID] Outcome ngắn

## Phase
MVP | Order | Payment

## Role
Coordinator | Product/BA | Architecture | Frontend | Backend | Data | QA | Security | DevOps

## SOT inputs
- README.md
- 01-ktvmart-business-sot.md
- 02-ktvmart-architecture-sot.md
- <file chi tiết>

## Requirement IDs
- ...

## Dependencies
- ...

## Outcome
Một câu mô tả kết quả quan sát được.

## In scope
- ...

## Out of scope
- ...

## Allowed ownership
- path/module được phép sửa

## Forbidden without owner approval
- schema/API/state/lockfile/production action...

## Acceptance criteria
- Given/When/Then hoặc checklist đo được

## Tests / verify
- command/test/manual evidence

## Security, data, performance
- authz/audit/privacy/migration/SLO impact

## Human approval gate
- Không | Có — mô tả quyết định owner phải chốt

## Hand-off required
- file sửa, test, evidence, risk, follow-up
```

---

## 13. Prompt template cho AI coding agent

```text
Bạn đang thực hiện [TASK-ID] cho KTVMart, dự án solo dùng AI agents.
Trả lời và hand-off bằng tiếng Việt.

Đọc trước khi làm:
- README.md
- 01-ktvmart-business-sot.md
- 02-ktvmart-architecture-sot.md
- 09-agent-task-splitting-sot.md
- <file business/technical liên quan>

Phase: <MVP | Order | Payment>
Requirement IDs: <...>
Dependencies: <...>

Outcome:
<một kết quả cụ thể>

In scope:
- ...

Out of scope:
- ...

Allowed ownership:
- ...

Yêu cầu:
- Không thêm feature hoặc đổi SOT ngoài task.
- Không sửa file/module ngoài allowed ownership.
- Không đổi schema/API/state machine/package nếu chưa được cho phép.
- Nếu gặp TBD hoặc mâu thuẫn SOT, dừng và báo blocker.
- Implement nhỏ gọn, có validation, authorization, error state và audit khi liên quan.
- Chạy test/verify đã yêu cầu.
- Không dùng secret hoặc dữ liệu production.
- Không thực hiện production/destructive/external action nếu chưa có owner approval.

Khi hoàn thành, dùng mẫu Hand-off trong file 09.
```

---

## 14. Review protocol

### 14.1. Review pass độc lập bắt buộc

Áp dụng cho:

- auth/RBAC/session;
- price/inventory transaction;
- migration/backfill/backup/restore;
- Order/reservation/state transition;
- Payment/webhook/refund/reconciliation;
- production config/deploy/rollback;
- task có P0/P1 risk.

Reviewer agent phải:

1. đọc requirement và diff/output;
2. không tin summary của implementer nếu chưa đối chiếu evidence;
3. kiểm tra happy path, edge case, authz và failure/rollback;
4. liệt kê issue theo severity;
5. không tự chấp nhận risk thay owner.

### 14.2. Review matrix

| Thay đổi | Review role tối thiểu |
| --- | --- |
| Business behavior | Product/BA review + owner |
| Architecture/API | Architecture review |
| UI | Frontend/QA visual + accessibility |
| Migration/data | Data/Backend review |
| Auth/payment/PII | Security review |
| CI/deploy/backup | DevOps + Architecture review |

---

## 15. Hand-off chuẩn

```markdown
## Hand-off [TASK-ID]

- Outcome: ...
- Phase: ...
- Requirement IDs: ...
- Files/modules changed: ...
- API/schema/config changes: ...
- Tests run: ...
- Result/evidence: ...
- UI screenshots/viewport: ...
- Authorization/security/privacy: ...
- Performance/observability: ...
- Migration/rollout/rollback: ...
- SOT/CHANGELOG impact: ...
- Known limitations/risks: ...
- Blockers/open decisions: ...
- Recommended next task: ...
```

Không viết “done” nếu test không chạy. Ghi rõ:

- test nào không chạy;
- vì sao;
- rủi ro;
- cách owner/agent kế tiếp verify.

---

## 16. Stop conditions

Agent MUST dừng khi:

1. Requirement mâu thuẫn với SOT.
2. Hai SOT có quyền quyết định tương đương nhưng mâu thuẫn.
3. TBD làm thay đổi hành vi, policy hoặc schema.
4. Cần sửa ngoài allowed ownership.
5. Cần thêm/đổi dependency production chưa được duyệt.
6. Cần breaking API/schema/state transition.
7. Có nguy cơ data loss, oversell, double charge hoặc lộ PII/secret.
8. Cần credential/quyền/chi phí ngoài phạm vi đã ủy quyền.
9. Cần production/deletion/destructive action chưa được phép.
10. Test cho thấy invariant hoặc rollback không an toàn.

Khi dừng, agent báo theo format:

```markdown
## Blocker [TASK-ID]

- SOT/requirement liên quan: ...
- Phát hiện: ...
- Vì sao không thể tự quyết: ...
- Phương án A: tác động/rủi ro...
- Phương án B: tác động/rủi ro...
- Đề xuất của agent: ...
- Owner cần chốt: ...
```

---

## 17. Quy tắc update SOT sau task

| Loại thay đổi đã được owner duyệt | File cần cập nhật |
| --- | --- |
| Business tổng thể | `01` |
| Storefront | `03` và `01` nếu scope tổng đổi |
| Admin | `04` và `01` nếu scope tổng đổi |
| Order | `05` |
| Payment | `06` |
| Architecture/API/security | `02` |
| Data/schema/media/backup | `07` |
| Performance/cache/memory/queue | `08` |
| Task splitting/prompt protocol | `09` |
| Tech stack/dependency | `10` |
| Phase/milestone/gate | `ROADMAP.md` sau khi SOT đổi |
| Mọi quyết định đáng chú ý | `CHANGELOG.md` |
| Thêm/xóa/đổi tên file | `README.md` + `CHANGELOG.md` |

Không cập nhật tài liệu nếu code chỉ thực hiện đúng quyết định đã có và không làm thay đổi SOT. Không dùng changelog để thay thế việc sửa source SOT chính.

---

## 18. Definition of Done cho agent task

- [ ] Outcome đạt.
- [ ] Acceptance đạt.
- [ ] Không sửa ngoài scope.
- [ ] Unit/integration/E2E tương ứng đạt.
- [ ] Authz/validation/error/audit đạt khi liên quan.
- [ ] Không có unbounded list/query/job/cache key.
- [ ] Migration/recovery/rollback được kiểm tra khi liên quan.
- [ ] UI có visual/accessibility evidence khi liên quan.
- [ ] Security/privacy/secret review đạt khi liên quan.
- [ ] SOT/OpenAPI/runbook/changelog được cập nhật đúng.
- [ ] Hand-off đầy đủ.
- [ ] Owner approval đã có nếu task thuộc approval gate.


