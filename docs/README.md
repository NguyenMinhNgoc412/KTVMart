# KTVMart SOT — README

**Trạng thái:** Source of Truth chính của dự án  
**Dự án:** KTVMart  
**Phiên bản bộ SOT:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** Website bán hàng + web quản trị MVP; Order và Payment sau MVP  
**Mô hình thực hiện:** Solo owner + AI agents  
**Ngôn ngữ:** Tiếng Việt

---

## 1. Mục đích

Bộ tài liệu này là nguồn tham chiếu chính thức để thiết kế sản phẩm, chia task, implement, kiểm thử và vận hành KTVMart.

KTVMart gồm:

- website bán hàng dành cho khách;
- web quản trị dành cho chủ cửa hàng và nhân viên;
- Laravel API dùng chung;
- PostgreSQL làm nguồn dữ liệu chính;
- object storage cho ảnh và file;
- Order và Payment được tách thành phase sau MVP.

README này là **file phải đọc đầu tiên** trước mọi task của người hoặc AI agent.

README chỉ định cách dùng bộ SOT. Chi tiết nghiệp vụ và kỹ thuật nằm trong các file chuyên trách; không duplicate nội dung chi tiết vào README.

---

## 2. Mô hình dự án solo + AI agents

### 2.1. Solo owner

Chủ dự án KTVMart là người duy nhất:

- sở hữu sản phẩm, source code, dữ liệu, tài khoản và ngân sách;
- chốt scope, chính sách, ưu tiên và release;
- phê duyệt thay đổi nghiệp vụ, kiến trúc và dữ liệu;
- cho phép deploy production hoặc thao tác dữ liệu thật;
- chấp nhận hoặc từ chối rủi ro còn lại.

### 2.2. AI agents

AI agents hỗ trợ theo các vai trò:

| Vai trò agent | Trách nhiệm |
| --- | --- |
| Coordinator | Chọn tài liệu cần đọc, chia task, quản lý dependency và tổng hợp hand-off |
| Product/BA | Làm rõ luồng, rule, acceptance criteria và open decision |
| Architecture | Module boundary, contract, ADR, security và NFR |
| Frontend | Storefront, admin UI, accessibility và API integration |
| Backend | Laravel module, business rule, authorization, transaction và test |
| Data/Media | Schema, migration, import/export, media và data quality |
| QA | Test plan, traceability, regression và evidence |
| Security | Threat review, permission, secret, privacy và abuse case |
| DevOps | CI/CD, environment, observability, backup, deploy và rollback |

Tên vai trò là **mũ trách nhiệm**, không mặc định là nhiều người hoặc nhiều agent chạy đồng thời. Một agent có thể đảm nhiệm nhiều vai trò ở các task khác nhau.

### 2.3. Giới hạn quyền của agent

AI agent không phải owner và không tự phê duyệt công việc của chính mình.

Agent phải dừng và xin owner quyết định trước khi:

- thêm feature hoặc thay đổi scope đã khóa;
- thay đổi giá, tồn kho, Order, Payment hoặc permission rule;
- sửa state machine, data invariant hoặc public API theo hướng breaking;
- chạy migration/destructive action trên dữ liệu thật;
- deploy/rollback production;
- dùng credential hoặc tạo chi phí bên ngoài đáng kể;
- chấp nhận P0/P1 defect, data-loss, oversell, double-charge hoặc security risk.

---

## 3. Quy tắc đọc tài liệu

### 3.1. Khi bắt đầu một task bất kỳ

Đọc theo thứ tự:

1. `README.md`
2. `01-ktvmart-business-sot.md`
3. `02-ktvmart-architecture-sot.md`
4. File chi tiết liên quan trực tiếp tới task
5. `09-agent-task-splitting-sot.md`
6. `CHANGELOG.md` nếu cần hiểu quyết định gần đây

Không cần đọc mọi file trong mọi task. Agent phải đọc đủ source có quyền quyết định đối với phần mình sửa.

### 3.2. Khi làm task nghiệp vụ MVP

Đọc thêm:

- `03-business-shop-sot.md` khi làm website khách, catalog, search, PDP, shopping list hoặc hand-off;
- `04-business-manager-sot.md` khi làm admin, catalog, pricing, inventory, content, import/export, user hoặc audit.

### 3.3. Khi làm Order sau MVP

Đọc thêm theo thứ tự:

1. `05-business-order-sot.md`
2. `07-tech-data-media-sot.md`
3. `08-tech-performance-cache-memory-sot.md`
4. `06-business-payment-sot.md` nếu task chạm payment contract

Order không được kéo vào MVP chỉ vì schema hoặc UI đã chuẩn bị sẵn.

### 3.4. Khi làm Payment sau MVP

Đọc thêm theo thứ tự:

1. `05-business-order-sot.md`
2. `06-business-payment-sot.md`
3. `07-tech-data-media-sot.md`
4. `08-tech-performance-cache-memory-sot.md`
5. `10-tech-web-stack-sot.md`

Không implement Payment production khi Order/payable chưa authoritative hoặc các phase gate chưa đạt.

### 3.5. Khi làm task kỹ thuật

Đọc thêm:

- `07-tech-data-media-sot.md` khi làm schema, migration, media, import/export, backup, retention hoặc privacy;
- `08-tech-performance-cache-memory-sot.md` khi làm query, cache, queue, memory, load test hoặc performance;
- `10-tech-web-stack-sot.md` khi setup repo, dependency, runtime, CI/CD hoặc đổi library;
- `02-ktvmart-architecture-sot.md` khi thay module boundary, API, auth, async flow hoặc deployment topology.

### 3.6. Khi giao task cho AI agent

Phải đọc:

- `09-agent-task-splitting-sot.md`

File `09` chỉ dùng để chia việc và kiểm soát execution. Nó không được dùng để tự thay đổi business hoặc architecture.

### 3.7. Khi làm task UI/UX

Hiện bộ SOT chưa có file design system hoặc screenshot reference riêng.

Agent UI phải:

1. đọc file business của surface tương ứng;
2. dùng token/component conventions đã có trong repo nếu repo tồn tại;
3. không tự tạo brand direction mới ngoài định hướng xanh lá, sạch, gần gũi, mobile-first đã được owner chốt;
4. tạo screenshot kiểm chứng ở các viewport mục tiêu;
5. báo owner nếu cần khóa design system hoặc reference mới.

Khi bổ sung design SOT hoặc screenshot reference, phải cập nhật README và `CHANGELOG.md` trước khi coi chúng là nguồn bắt buộc.

---

## 4. Danh sách tài liệu SOT

| File | Vai trò | Khi nào cần đọc |
| --- | --- | --- |
| `README.md` | Entry point, quy tắc đọc, precedence và quyết định đã khóa | Luôn đọc đầu tiên |
| `01-ktvmart-business-sot.md` | Tầm nhìn, actor, scope, rule và thuật ngữ business | Mọi feature |
| `02-ktvmart-architecture-sot.md` | Kiến trúc tổng quan, module, API, security và deployment | Setup hoặc đổi kiến trúc |
| `03-business-shop-sot.md` | Nghiệp vụ storefront MVP | Website khách |
| `04-business-manager-sot.md` | Nghiệp vụ admin MVP | Web quản trị |
| `05-business-order-sot.md` | Nghiệp vụ Order, reservation và fulfilment | Phase Order |
| `06-business-payment-sot.md` | Nghiệp vụ Payment, refund và reconciliation | Phase Payment |
| `07-tech-data-media-sot.md` | Data ownership, schema, migration, media và backup | Data/media task |
| `08-tech-performance-cache-memory-sot.md` | Performance, cache, queue, memory và load test | NFR/hardening task |
| `09-agent-task-splitting-sot.md` | Execution plan và prompt contract cho AI agents | Mỗi đợt implement |
| `10-tech-web-stack-sot.md` | Stack đã chốt, dependency policy, CI/CD và deployment | Setup/đổi stack |
| `ROADMAP.md` | Kế hoạch theo phase và release gate | Lập kế hoạch, không thay SOT |
| `CHANGELOG.md` | Lịch sử thay đổi SOT | Kiểm tra tài liệu đã đổi gì |

---

## 5. Ranh giới nghiệp vụ và kỹ thuật

### 5.1. File business mô tả

- mục tiêu và người dùng;
- hành vi mong muốn;
- luồng sử dụng;
- rule và trạng thái theo ngôn ngữ nghiệp vụ;
- scope/in-scope/out-of-scope;
- acceptance criteria ở mức hành vi.

File business không chốt framework, database, folder structure, cache implementation hoặc code pattern.

### 5.2. File technical mô tả

- architecture, module và contract;
- tech stack;
- data/media implementation constraints;
- performance, cache, queue và memory;
- testing, deployment và observability.

File technical không tự thêm feature hoặc thay đổi policy ngoài business SOT.

### 5.3. Roadmap và Agent Task

- `ROADMAP.md` sắp xếp thời điểm và gate, không thay đổi scope.
- `09-agent-task-splitting-sot.md` chia output implement, không tạo quyết định sản phẩm.
- `CHANGELOG.md` ghi lịch sử, không thay nội dung SOT hiện hành.

---

## 6. Quy tắc ưu tiên khi tài liệu mâu thuẫn

1. Owner decision được ghi thành quyết định Approved mới nhất.
2. `01-ktvmart-business-sot.md` quyết định KTVMart làm gì và không làm gì.
3. `03`–`06` quyết định hành vi chi tiết trong domain của mình.
4. `02-ktvmart-architecture-sot.md` quyết định kiến trúc và module boundary.
5. `07`, `08`, `10` quyết định chi tiết kỹ thuật trong phạm vi của mình.
6. `README.md` quyết định cách đọc, ranh giới và bản đồ tài liệu.
7. `ROADMAP.md` chỉ quyết định thứ tự đề xuất sau khi SOT đã khóa scope.
8. `09-agent-task-splitting-sot.md` chỉ quyết định cách chia task.
9. `CHANGELOG.md` chỉ ghi lịch sử.

Nếu business detail mâu thuẫn với architecture/tech, agent không tự chọn bên thuận tiện để code. Agent phải dừng, nêu rõ các đoạn mâu thuẫn và xin owner duyệt thay đổi SOT.

---

## 7. Quyết định sản phẩm và kỹ thuật đã khóa

1. KTVMart là dự án **solo owner + AI agents**.
2. MVP gồm website khách và web quản trị dùng chung dữ liệu.
3. MVP storefront là **catalog commerce**: tìm kiếm, xem sản phẩm, shopping list và hand-off Zalo/điện thoại.
4. Shopping list MVP không phải Order và không giữ/trừ tồn kho.
5. MVP không thu tiền trực tuyến.
6. Order là phase sau MVP và phải có idempotency, reservation và state machine.
7. Payment là phase sau Order và phải có server verification, webhook idempotency và reconciliation.
8. Frontend dùng Next.js + TypeScript.
9. Backend dùng Laravel + PHP.
10. PostgreSQL là source of truth; object storage giữ binary media.
11. Kiến trúc là modular monolith; không dùng microservices/Kubernetes ở MVP.
12. MVP vận hành một cửa hàng nhưng schema cốt lõi sẵn sàng cho `branch_id`.
13. Money dùng integer VND; thời gian lưu UTC và hiển thị theo timezone cửa hàng.
14. Redis/Horizon chỉ bật khi cache/queue có nhu cầu được chứng minh.
15. Mọi thao tác nhạy cảm phải authorize ở backend và ghi audit.

---

## 8. Quy tắc requirement và trạng thái

### 8.1. Từ khóa normative

- **MUST:** bắt buộc để nghiệm thu.
- **SHOULD:** mặc định phải làm; bỏ qua cần ghi lý do và owner chấp thuận.
- **MAY:** tùy chọn, không phải điều kiện release.

### 8.2. Requirement ID

| Prefix | Domain |
| --- | --- |
| `BUS-*` | Business tổng thể |
| `ARCH-*` | Architecture/API/security |
| `SALE-*` | Storefront |
| `ADMIN-*` | Admin |
| `ORDER-*` | Order sau MVP |
| `PAY-*` | Payment sau MVP |
| `DATA-*`, `MEDIA-*` | Data và media |
| `PERF-*`, `CACHE-*`, `MEM-*` | NFR |
| `AGENT-*` | Task execution |
| `STACK-*` | Tech stack |

### 8.3. Trạng thái tài liệu

| Trạng thái | Ý nghĩa |
| --- | --- |
| Draft | Đang soạn, chưa được dùng để tự mở rộng scope |
| In review | Đang chờ owner xem xét |
| Approved | Baseline để implement và nghiệm thu |
| Superseded | Đã có quyết định/tài liệu mới thay thế |

---

## 9. Quy tắc update SOT

Khi thay đổi bộ SOT:

1. Chỉ sửa file đúng phạm vi.
2. Không thêm feature/tech decision mới nếu owner chưa duyệt.
3. Nếu thêm, xóa hoặc đổi tên file, cập nhật `README.md`.
4. Nếu thay đổi business, architecture, stack, performance baseline hoặc cách chia task, cập nhật `CHANGELOG.md`.
5. Nếu thay đổi phase/order ưu tiên, cập nhật `ROADMAP.md` sau khi SOT liên quan đã đổi.
6. Không duplicate đặc tả chi tiết giữa nhiều file; dùng liên kết chéo.
7. Tăng version:
   - `MAJOR` cho thay đổi không tương thích;
   - `MINOR` cho capability/rule mới tương thích;
   - `PATCH` cho làm rõ không đổi hành vi.

---

## 10. Definition of Ready và Done

### 10.1. Ready

Một task chỉ Ready khi:

- có task ID, requirement ID và outcome;
- có file bắt buộc đọc;
- có dependency đã đạt;
- có in-scope, out-of-scope và allowed ownership;
- không còn TBD chặn hành vi;
- có acceptance và verify plan;
- có human approval gate nếu task nhạy cảm.

### 10.2. Done

Một task chỉ Done khi:

- output và acceptance đều đạt;
- test phù hợp đã chạy và có kết quả;
- authorization, validation, error state và audit đã được kiểm tra khi liên quan;
- migration có recovery/rollback note;
- UI task có screenshot/visual check;
- performance/security impact đã được kiểm tra;
- SOT/OpenAPI/runbook/changelog được cập nhật nếu quyết định thay đổi;
- agent hand-off nêu rõ file sửa, cách verify và rủi ro còn lại;
- owner chấp nhận nếu task nằm ở approval gate.

---

## 11. Quy tắc cho AI agents

1. Đọc đúng source theo mục 3 trước khi làm.
2. Không dùng implementation hiện tại để tự suy ngược và thay đổi requirement.
3. Không tự thêm business idea, package, service hoặc infrastructure ngoài task.
4. Chỉ sửa file/module trong allowed ownership.
5. Một task phải nhỏ, test được và có một outcome chính.
6. Với task rủi ro cao, tách implementation pass và review pass.
7. Không tuyên bố Done nếu test không chạy; phải nói rõ test nào chưa chạy và rủi ro.
8. Không log/commit secret, token hoặc dữ liệu production.
9. Không thực hiện production/destructive/external action khi chưa có owner approval rõ ràng.
10. Kết thúc task bằng hand-off format trong `09-agent-task-splitting-sot.md`.

---

## 12. Open decisions cấp dự án

| ID | Cần owner chốt | Chặn |
| --- | --- | --- |
| `TBD-BUS-001` | Địa chỉ, giờ mở cửa, hotline và Zalo chính thức | Nội dung MVP |
| `TBD-BUS-002` | Khu vực phục vụ và SLA phản hồi | Storefront hand-off |
| `TBD-DATA-001` | Bộ dữ liệu sản phẩm ban đầu và quy tắc làm sạch | Catalog import |
| `TBD-UI-001` | Design system và screenshot reference chính thức | UI visual baseline |
| `TBD-ORDER-001` | Phí giao, vùng giao, hủy và đổi/trả | Order phase |
| `TBD-PAY-001` | Provider VietQR/gateway và quy trình đối soát | Payment phase |
| `TBD-OPS-001` | Hosting, region, RPO/RTO và budget | Production readiness |

Các TBD trên không được agent tự biến thành policy mặc định.


