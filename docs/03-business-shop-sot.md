# KTVMart SOT 03 — Business Spec: Website Bán Hàng

**Trạng thái:** SOT nghiệp vụ chi tiết  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** Storefront MVP, shopping list và hand-off Zalo/điện thoại  
**Ghi chú:** File này mô tả hành vi nghiệp vụ. Không mô tả framework, database, cache implementation hoặc code.

---

## 3.1 Mục tiêu

Storefront giúp khách tìm món thiết yếu nhanh, hiểu đúng giá/trạng thái hàng, gom danh sách cần mua và liên hệ KTVMart qua Zalo/điện thoại. Trong MVP, storefront **không tạo đơn hàng xác nhận và không thu tiền**.

## 3.2 Nguyên tắc trải nghiệm

- Mobile-first, thao tác chính dùng được bằng một tay.
- Giá, tên, quy cách và trạng thái hàng phải dễ quét.
- Không tạo cảm giác “đã mua thành công” sau hand-off.
- Không bắt đăng nhập để xem hàng hoặc tạo danh sách mua.
- Trạng thái tải, rỗng, lỗi và mất mạng phải có hành vi rõ.
- Accessibility cơ bản: bàn phím, focus, label, contrast và alt text.

## 3.3 Funnel MVP

```mermaid
flowchart LR
    D["Khám phá"] --> S["Tìm / lọc"]
    S --> P["Xem sản phẩm"]
    P --> C["Danh sách mua"]
    C --> H["Zalo / gọi điện"]
    H --> X["Cửa hàng xác nhận ngoài hệ thống"]
```

| Bước | Mục tiêu | Chỉ số |
| --- | --- | --- |
| Khám phá | Khách thấy đúng danh mục/ưu đãi | Homepage → listing CTR |
| Tìm/lọc | Nhanh đến sản phẩm phù hợp | Search success, zero-result rate |
| Chi tiết | Hiểu rõ giá, quy cách, hàng | Add-to-list rate |
| Danh sách mua | Gom đúng SKU/số lượng | Cart completion |
| Hand-off | Kết nối với cửa hàng | Handoff click rate |

## 3.4 Sitemap MVP

| Route đề xuất | Trang | SEO |
| --- | --- | --- |
| `/` | Trang chủ | Index |
| `/danh-muc/[slug]` | Danh sách theo danh mục | Index nếu có nội dung hữu ích |
| `/san-pham/[slug]` | Chi tiết sản phẩm | Index |
| `/tim-kiem` | Kết quả tìm kiếm | Noindex mặc định |
| `/khuyen-mai` | Nội dung khuyến mãi | Index theo chiến dịch |
| `/danh-sach-mua` | Giỏ/danh sách mua | Noindex |
| `/cua-hang` | Địa chỉ, giờ mở cửa, liên hệ | Index |
| `/chinh-sach/[slug]` | Chính sách công khai | Index |

## 3.5 Yêu cầu chức năng

### Trang chủ

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `SALE-HOME-001` | P1 | MUST hiển thị header, tìm kiếm, danh mục chính, sản phẩm nổi bật, nội dung khuyến mãi và thông tin tin cậy. |
| `SALE-HOME-002` | P1 | Banner MUST có thời gian publish, destination hợp lệ và ảnh responsive. |
| `SALE-HOME-003` | P1 | Section sản phẩm MUST có fallback khi danh sách rỗng, không làm hỏng layout. |
| `SALE-HOME-004` | P2 | MAY có mục “Hôm nay ăn gì?” khi có owner nội dung và dữ liệu sản phẩm liên kết. |

### Danh mục và tìm kiếm

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `SALE-CAT-001` | P1 | MUST chỉ hiển thị product/SKU public theo quy tắc `BUS-006`. |
| `SALE-CAT-002` | P1 | MUST hỗ trợ phân trang hoặc cursor; không tải toàn catalog một lần. |
| `SALE-CAT-003` | P1 | MUST lọc ít nhất theo category và trạng thái còn hàng; sort allow-list. |
| `SALE-CAT-004` | P1 | Search MUST chuẩn hóa chữ hoa/thường, khoảng trắng và dấu tiếng Việt phù hợp. |
| `SALE-CAT-005` | P1 | Zero-result MUST gợi ý sửa từ khóa, danh mục phổ biến và liên hệ cửa hàng. |
| `SALE-CAT-006` | P2 | Search SHOULD ưu tiên exact SKU/barcode/name trước mô tả. |
| `SALE-CAT-007` | P2 | Filter state SHOULD có trong URL để chia sẻ/back-forward đúng. |

### Chi tiết sản phẩm

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `SALE-PDP-001` | P1 | MUST hiển thị tên, SKU/variant, giá VND, đơn vị, trạng thái hàng, ảnh và thời điểm dữ liệu phù hợp. |
| `SALE-PDP-002` | P1 | Giá gạch ngang chỉ hiển thị khi có giá tham chiếu hợp lệ và chính sách được duyệt. |
| `SALE-PDP-003` | P1 | MUST hiển thị quy cách, xuất xứ/hạn dùng khi dữ liệu có và disclaimer phù hợp. |
| `SALE-PDP-004` | P1 | Nút thêm danh sách MUST bị vô hiệu với SKU unavailable; lý do phải rõ. |
| `SALE-PDP-005` | P2 | SHOULD có sản phẩm liên quan/mua kèm do rule cấu hình, không tự suy diễn claim. |
| `SALE-PDP-006` | P1 | Structured data/metadata MUST khớp nội dung nhìn thấy và không đánh dấu dữ liệu không có thật. |

### Danh sách mua

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `SALE-CART-001` | P1 | MUST lưu SKU, quantity và giá tham khảo; không lưu product object dư thừa. |
| `SALE-CART-002` | P1 | Quantity MUST là số dương, có max hợp lý theo cấu hình và bước tăng theo unit. |
| `SALE-CART-003` | P1 | Khi mở danh sách, client MUST revalidate public price/availability trước khi hand-off. |
| `SALE-CART-004` | P1 | Tổng tiền MUST ghi “tạm tính/tham khảo”; cửa hàng xác nhận giá và hàng cuối cùng. |
| `SALE-CART-005` | P1 | Danh sách MUST xử lý SKU bị unpublish/hết hàng bằng cảnh báo và không âm thầm thay thế. |
| `SALE-CART-006` | P2 | Cart SHOULD tồn tại qua reload bằng local storage có schema version và migration/clear fallback. |
| `SALE-CART-007` | P1 | MVP MUST không gọi danh sách mua là “đơn hàng đã đặt”. |

### Hand-off Zalo/điện thoại

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `SALE-HANDOFF-001` | P1 | MUST tạo nội dung gồm mã phiên ngắn, SKU/tên, quy cách, số lượng và tổng tham khảo. |
| `SALE-HANDOFF-002` | P1 | MUST có câu “KTVMart sẽ xác nhận lại hàng, giá và giao/nhận”. |
| `SALE-HANDOFF-003` | P1 | Nếu deep link thất bại, MUST cho phép copy danh sách và hiển thị hotline. |
| `SALE-HANDOFF-004` | P1 | Tracking MUST chỉ ghi channel, session/ref ID và summary; không ghi nội dung tin nhắn hoặc PII. |
| `SALE-HANDOFF-005` | P2 | MAY tạo inquiry record không chứa PII để đo funnel; inquiry không phải order. |

### Khuyến mãi và nội dung

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `SALE-PROMO-001` | P1 | MVP chỉ hiển thị promotion content đã publish trong thời gian hiệu lực. |
| `SALE-PROMO-002` | P1 | Nội dung MUST nêu điều kiện chính, thời gian, phạm vi và disclaimer nếu cần. |
| `SALE-PROMO-003` | P1 | Giá promo hiển thị MUST đến từ Pricing domain, không hard-code trong banner/UI. |
| `SALE-PROMO-004` | P1 | Khi campaign hết hạn, content MUST tự ẩn hoặc chuyển trạng thái theo scheduler/query time. |
| `SALE-PROMO-005` | P2 | Promotion engine “mua X tặng Y/giảm theo giỏ” là sau MVP. |

## 3.6 Quy tắc giá và tồn hiển thị

- Giá public lấy theo branch mặc định, SKU và thời điểm hiện tại.
- Nếu không có giá active hợp lệ, SKU không được phép thêm vào danh sách; có thể hiển thị “Liên hệ” nếu solo owner duyệt.
- MVP mặc định hiển thị nhãn `Còn hàng`, `Sắp hết`, `Hết hàng`; ngưỡng `Sắp hết` do Operations cấu hình.
- Không hiển thị số lượng tồn chính xác nếu `TBD-BUS-004` chưa được duyệt.
- Cache có thể làm dữ liệu trễ trong window kỹ thuật được công bố; trước hand-off phải revalidate.

## 3.7 SEO và chia sẻ

| ID | Yêu cầu |
| --- | --- |
| `SALE-SEO-001` | Mỗi product/category public MUST có canonical URL ổn định và slug unique. |
| `SALE-SEO-002` | Title, description, Open Graph và image MUST có fallback chuẩn. |
| `SALE-SEO-003` | Sitemap chỉ chứa URL public; unpublish MUST được loại khỏi sitemap trong SLA cache. |
| `SALE-SEO-004` | 404/410 policy MUST rõ cho product bị xóa/archive. |
| `SALE-SEO-005` | Robots/canonical MUST tránh index search, cart và URL filter trùng lặp. |

## 3.8 Empty/error/offline states

| Tình huống | Hành vi |
| --- | --- |
| API catalog lỗi | Thông báo thân thiện, retry; có thể dùng cache stale trong policy |
| Ảnh lỗi | Placeholder có alt phù hợp, không đổi layout |
| Cart data cũ | Revalidate, đánh dấu item thay đổi, yêu cầu khách xác nhận |
| Zalo không mở | Copy text + hotline |
| Không có kết quả | Gợi ý khác, danh mục phổ biến, liên hệ |
| Mất mạng | Giữ cart local; không tuyên bố hand-off thành công |

## 3.9 Analytics events

| Event | Khi phát | Thuộc tính cho phép |
| --- | --- | --- |
| `home_section_viewed` | Section vào viewport | section_id, position |
| `search_performed` | Server trả kết quả | normalized_query, count |
| `product_viewed` | PDP render thành công | product_id, sku_id, source |
| `cart_item_changed` | Add/update/remove | sku_id, action, qty |
| `cart_revalidated` | Revalidate hoàn tất | changed_count, unavailable_count |
| `handoff_clicked` | Người dùng chọn kênh | channel, item_count, ref_id |

Không gửi tên/số điện thoại, nội dung Zalo, địa chỉ, cookie auth hoặc giá nhập vào analytics.

## 3.10 Acceptance scenarios

### `SALE-AC-001` — thêm sản phẩm hợp lệ

```gherkin
Given SKU đang public, có giá active và còn hàng
When khách chọn số lượng hợp lệ và nhấn "Thêm vào danh sách"
Then danh sách mua tăng đúng SKU/số lượng
And tổng tạm tính dùng giá public hiện hành
```

### `SALE-AC-002` — thay đổi trước hand-off

```gherkin
Given danh sách mua có SKU đã đổi giá hoặc hết hàng
When khách mở danh sách để liên hệ
Then hệ thống revalidate và đánh dấu từng thay đổi
And không gửi item unavailable nếu khách chưa xử lý cảnh báo
```

### `SALE-AC-003` — hand-off không phải order

```gherkin
Given danh sách mua hợp lệ
When khách chọn Zalo
Then nội dung có danh sách, mã tham chiếu và tổng tham khảo
And UI nói rõ cửa hàng sẽ xác nhận
And hệ thống không tạo order/payment authoritative
```

### `SALE-AC-004` — bảo vệ dữ liệu nội bộ

```gherkin
Given một khách không đăng nhập
When gọi public product API
Then response không chứa cost price, supplier, internal note hoặc soft-delete metadata
```

## 3.11 Definition of Done cho storefront

- Responsive tại viewport mobile/tablet/desktop mục tiêu.
- Keyboard navigation và screen reader smoke test cho tìm kiếm, PDP, cart, hand-off.
- SEO metadata, sitemap, canonical và structured data được kiểm thử.
- Contract test với OpenAPI; loading/empty/error states đầy đủ.
- Không có P0/P1 lỗi giá, trạng thái hàng, privacy hoặc accessibility.
- Performance budget trong tài liệu `08` đạt trên thiết bị/mạng test đã thống nhất.

## 3.12 Open decisions

| ID | Câu hỏi | Owner |
| --- | --- | --- |
| `TBD-SALE-001` | Zalo OA/deep link chính thức và giới hạn độ dài message | Solo owner |
| `TBD-SALE-002` | Ngưỡng “sắp hết” và có hiển thị badge hay không | Operations |
| `TBD-SALE-003` | Cart tối đa bao nhiêu dòng/số lượng | Product/Architecture Agent đề xuất → solo owner duyệt |
| `TBD-SALE-004` | Có hiển thị giá “Liên hệ” cho SKU thiếu giá | Solo owner |

