# KTVMart SOT 04 — Business Spec: Web Quản Trị

**Trạng thái:** SOT nghiệp vụ chi tiết  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** Admin MVP, catalog, price, inventory, media, content, user và audit  
**Ghi chú:** File này mô tả hành vi nghiệp vụ quản trị. Không chốt framework, schema vật lý hoặc code pattern.

---

## 4.1 Mục tiêu

Admin là nơi nhân viên có thẩm quyền quản lý dữ liệu KTVMart. Mọi thay đổi phải có validation, authorization, concurrency control phù hợp và audit trail. MVP tập trung catalog, giá, tồn kho, media, nội dung và người dùng; Order/Payment chỉ xuất hiện sau phase tương ứng.

## 4.2 Information architecture

| Menu MVP | Chức năng |
| --- | --- |
| Tổng quan | Chất lượng catalog, tồn kho, nội dung, hoạt động gần đây |
| Sản phẩm | Product, SKU/variant, đơn vị, category, publish |
| Giá bán | Giá hiện hành/lịch hiệu lực, lịch sử thay đổi |
| Kho hàng | Balance, movement, nhập/xuất/điều chỉnh/kiểm kê |
| Media | Upload, crop/variant, alt text, attachment, archive |
| Nội dung & khuyến mãi | Banner, campaign content, trang/chính sách |
| Import/Export | Upload, dry-run, lỗi dòng, commit, export |
| Người dùng & quyền | User, role, permission, session revoke |
| Audit log | Tra cứu thao tác nhạy cảm |
| Cài đặt cửa hàng | Branch, liên hệ, giờ mở cửa, ngưỡng |

Sau MVP bổ sung Đơn hàng, Thanh toán, Khách hàng, Giao hàng, Nhà cung cấp, Báo cáo tài chính theo roadmap.

## 4.3 Role và permission matrix

| Capability | Owner | Manager | Catalog Editor | Warehouse | Content Editor | Viewer |
| --- | --- | --- | --- | --- | --- | --- |
| Xem dashboard | ✓ | ✓ | ✓ hạn chế | ✓ hạn chế | ✓ hạn chế | ✓ |
| Tạo/sửa product | ✓ | ✓ | ✓ | — | — | — |
| Publish/unpublish | ✓ | ✓ | Theo cấp quyền | — | — | — |
| Sửa giá | ✓ | ✓ | Theo cấp quyền | — | — | — |
| Xem giá nhập | ✓ | Theo cấp quyền | — | Theo cấp quyền | — | — |
| Điều chỉnh kho | ✓ | ✓ | — | ✓ | — | — |
| Quản lý media | ✓ | ✓ | ✓ | — | ✓ | — |
| Publish nội dung | ✓ | ✓ | — | — | Theo cấp quyền | — |
| Quản lý user/role | ✓ | Theo cấp quyền | — | — | — | — |
| Xem audit | ✓ | ✓ theo scope | — | — | — | — |
| Export nhạy cảm | ✓ | Theo cấp quyền | — | — | — | — |

`✓` chỉ biểu thị baseline; permission thực tế phải là action-based (`product.update`, `price.publish`, `inventory.adjust`...) và giới hạn theo branch. Owner không được xóa audit hoặc bỏ qua business validation.

## 4.4 Yêu cầu chung admin

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `ADMIN-COMMON-001` | P0 | Mọi endpoint MUST authenticate và authorize ở backend. |
| `ADMIN-COMMON-002` | P1 | List MUST có search/filter/sort/pagination và preserve state khi back. |
| `ADMIN-COMMON-003` | P0 | Form MUST validate client để UX và server để an toàn; lỗi map tới field. |
| `ADMIN-COMMON-004` | P1 | Thao tác phá hoại/nhạy cảm MUST có confirm nêu rõ target và hậu quả. |
| `ADMIN-COMMON-005` | P0 | Update nhạy cảm MUST chống lost update bằng version/ETag. |
| `ADMIN-COMMON-006` | P1 | Action dài MUST chạy async và hiển thị tiến độ/kết quả có thể truy lại. |
| `ADMIN-COMMON-007` | P0 | Giá, kho, publish, quyền, import và cấu hình MUST ghi audit. |
| `ADMIN-COMMON-008` | P1 | UI MUST không expose capability user không có, nhưng backend vẫn là nơi quyết định. |

## 4.5 Quản lý catalog

### Vòng đời

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Active: Publish hợp lệ
    Active --> Inactive: Unpublish
    Inactive --> Active: Publish lại
    Draft --> Archived: Archive
    Inactive --> Archived: Archive
```

| ID | Yêu cầu |
| --- | --- |
| `ADMIN-CAT-001` | Product MUST có name, slug, category, unit/variant strategy, status và owner. |
| `ADMIN-CAT-002` | SKU MUST có code unique, sell unit, conversion/weight rule nếu áp dụng. |
| `ADMIN-CAT-003` | Publish MUST chạy preflight: field bắt buộc, category active, giá, ảnh và validation SEO. |
| `ADMIN-CAT-004` | Unpublish product MUST invalidate public cache và loại khỏi search/sitemap trong SLA. |
| `ADMIN-CAT-005` | Product/SKU đã được tham chiếu MUST archive thay vì hard delete. |
| `ADMIN-CAT-006` | Bulk edit MUST preview phạm vi, yêu cầu confirm và audit từng target hoặc batch manifest. |

## 4.6 Quản lý giá

| ID | Yêu cầu |
| --- | --- |
| `ADMIN-PRICE-001` | Giá bán MUST là số nguyên VND không âm; giá `0` không mặc định đồng nghĩa miễn phí. |
| `ADMIN-PRICE-002` | Giá MUST gắn SKU, branch/phạm vi và `effective_from`; `effective_to` MAY trống. |
| `ADMIN-PRICE-003` | Hệ thống MUST ngăn khoảng hiệu lực chồng lấp không có precedence rule. |
| `ADMIN-PRICE-004` | Sửa giá active MUST yêu cầu reason và audit before/after. |
| `ADMIN-PRICE-005` | Giá nhập và margin là dữ liệu restricted, không xuất qua public API. |
| `ADMIN-PRICE-006` | Publish giá MUST invalidate cache product/listing có liên quan. |

## 4.7 Quản lý tồn kho

### Loại movement MVP

| Code | Ý nghĩa | Tác động on-hand |
| --- | --- | --- |
| `RECEIPT` | Nhập hàng | Tăng |
| `MANUAL_ISSUE` | Xuất ngoài order | Giảm |
| `ADJUSTMENT_IN` | Điều chỉnh tăng sau kiểm kê | Tăng |
| `ADJUSTMENT_OUT` | Điều chỉnh giảm | Giảm |
| `DAMAGE` | Hỏng/thất thoát | Giảm/đưa unavailable theo thiết kế |
| `TRANSFER_IN/OUT` | Chuyển branch | Sau khi đa chi nhánh bật |

| ID | Yêu cầu |
| --- | --- |
| `ADMIN-INV-001` | Mọi thay đổi on-hand MUST tạo movement append-only; không cho sửa balance trực tiếp. |
| `ADMIN-INV-002` | Movement MUST có branch, SKU, qty signed/typed, reason, actor, timestamp và reference. |
| `ADMIN-INV-003` | Điều chỉnh âm hoặc làm tồn âm MUST bị chặn trừ khi policy đặc biệt được duyệt và audit. |
| `ADMIN-INV-004` | Cập nhật đồng thời MUST lock/version row balance để tránh mất dữ liệu. |
| `ADMIN-INV-005` | Kiểm kê MUST hỗ trợ draft count → review variance → approve/post. |
| `ADMIN-INV-006` | Cảnh báo low stock dựa trên ngưỡng theo SKU/branch hoặc default. |
| `ADMIN-INV-007` | Tồn hiển thị public MUST được cập nhật/invalidate trong SLA sau commit. |

## 4.8 Media và nội dung

| ID | Yêu cầu |
| --- | --- |
| `ADMIN-MEDIA-001` | Upload MUST dùng signed/direct flow hoặc endpoint kiểm soát, không ghi binary vào PostgreSQL. |
| `ADMIN-MEDIA-002` | Asset chỉ attach sau khi scan/validate/process thành công. |
| `ADMIN-MEDIA-003` | Ảnh public MUST có alt text hoặc cờ decorative hợp lệ. |
| `ADMIN-MEDIA-004` | Không xóa object đang được tham chiếu; archive và garbage collect sau retention. |
| `ADMIN-CONTENT-001` | Banner/page/campaign MUST có Draft/Published/Archived và lịch publish. |
| `ADMIN-CONTENT-002` | Preview MUST phân biệt rõ với nội dung production và không index. |
| `ADMIN-CONTENT-003` | External link MUST validate scheme/domain theo policy. |

Chi tiết kỹ thuật ở [07-tech-data-media-sot.md](./07-tech-data-media-sot.md).

## 4.9 Import/Export

```mermaid
flowchart LR
    U["Upload"] --> V["Validate"]
    V --> P["Dry-run preview"]
    P --> A["Approve"]
    A --> C["Commit batch"]
    C --> R["Result report"]
```

| ID | Yêu cầu |
| --- | --- |
| `ADMIN-IMP-001` | Template MUST có version và data dictionary. |
| `ADMIN-IMP-002` | Import MUST không ghi dữ liệu ở bước validate/dry-run. |
| `ADMIN-IMP-003` | Lỗi MUST chỉ rõ dòng, cột, code và cách sửa; giới hạn số lỗi hiển thị nhưng giữ file report. |
| `ADMIN-IMP-004` | Commit MUST idempotent theo batch key và không tạo duplicate khi retry. |
| `ADMIN-IMP-005` | Import lớn MUST chạy queue, có progress, cancel trước commit và audit. |
| `ADMIN-EXP-001` | Export MUST kiểm tra permission, lọc field và có expiry; không để link public lâu dài. |

## 4.10 User, role và session

| ID | Yêu cầu |
| --- | --- |
| `ADMIN-IAM-001` | Chỉ người có `user.manage` mới mời, khóa hoặc đổi role. |
| `ADMIN-IAM-002` | Không được khóa/xóa Owner cuối cùng. |
| `ADMIN-IAM-003` | Đổi role/khóa user MUST revoke session theo policy và ghi audit. |
| `ADMIN-IAM-004` | Permission escalation MUST yêu cầu re-authentication hoặc MFA khi triển khai. |
| `ADMIN-IAM-005` | Admin SHOULD hiển thị lần đăng nhập gần nhất và session active cho Owner. |

## 4.11 Dashboard và báo cáo MVP

Dashboard MVP là operational, không phải sổ kế toán.

- Số product/SKU theo trạng thái.
- SKU thiếu giá/ảnh/category hoặc dữ liệu lỗi.
- SKU low/out of stock và inventory freshness.
- Campaign đang/chuẩn bị/hết hạn.
- Import gần đây và failed jobs có quyền xem.
- Hoạt động nhạy cảm gần đây.
- Handoff analytics ở mức aggregate nếu tracking bật.

`ADMIN-DASH-001`: Mỗi widget MUST nêu thời điểm cập nhật, filter branch/time và định nghĩa chỉ số.

## 4.12 Audit log

| Trường | Yêu cầu |
| --- | --- |
| actor | user/service ID; snapshot role nếu cần |
| action | code ổn định như `price.updated` |
| target | type + ID |
| timestamp | UTC |
| request | request_id, IP/device metadata theo privacy policy |
| change | field allow-list before/after; redact secret/PII |
| reason | Bắt buộc cho action được chỉ định |
| result | success/failure; failure log không chứa secret |

Audit UI chỉ đọc, không có nút sửa/xóa. Retention theo [07-tech-data-media-sot.md](./07-tech-data-media-sot.md).

## 4.13 Acceptance scenarios

### `ADMIN-AC-001` — publish bị chặn

```gherkin
Given product draft thiếu giá active hoặc ảnh bắt buộc
When Catalog Editor chọn Publish
Then API từ chối với lỗi theo từng điều kiện
And product vẫn là Draft
```

### `ADMIN-AC-002` — điều chỉnh kho có cạnh tranh

```gherkin
Given hai người mở cùng một inventory version
When người thứ nhất post adjustment thành công
And người thứ hai post dựa trên version cũ
Then API từ chối conflict hoặc yêu cầu tải lại
And không mất movement của người thứ nhất
```

### `ADMIN-AC-003` — bypass UI

```gherkin
Given Content Editor không có price.update
When gọi trực tiếp endpoint sửa giá
Then API trả 403
And không đổi giá
And security event được ghi phù hợp
```

### `ADMIN-AC-004` — import retry

```gherkin
Given một import batch đã commit
When client retry cùng idempotency key
Then hệ thống trả kết quả batch cũ
And không tạo sản phẩm/movement trùng
```

## 4.14 Definition of Done admin

- Permission matrix được test cả UI và API.
- Bulk/import có dry-run, idempotency, progress và result report.
- Price/inventory/publish/user actions có audit hợp lệ.
- Concurrency test đạt cho price/inventory và resource có version.
- Export không lộ field restricted; link hết hạn theo policy.
- Keyboard/accessibility smoke test cho table, form, dialog và error summary.

## 4.15 Open decisions

| ID | Câu hỏi | Owner |
| --- | --- | --- |
| `TBD-ADMIN-001` | Ai có quyền publish và có cần 4-eyes approval | Solo owner |
| `TBD-ADMIN-002` | Có quản lý lot/hạn dùng ngay MVP | Operations |
| `TBD-ADMIN-003` | Template import ban đầu và cột bắt buộc | Operations/Data Agent đề xuất → solo owner duyệt |
| `TBD-ADMIN-004` | Retention audit/export và quyền tải | Security Agent đề xuất → solo owner duyệt |

