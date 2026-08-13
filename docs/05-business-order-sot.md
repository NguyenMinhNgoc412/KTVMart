# KTVMart SOT 05 — Business Spec: Đặt Hàng Sau MVP

**Trạng thái:** Draft nghiệp vụ chi tiết — chưa thuộc MVP  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** Checkout, Order, reservation, fulfilment, cancel và return  
**Ghi chú:** File này không cho phép agent kéo Order vào MVP. Chỉ implement khi phase gate và các quyết định blocking được owner duyệt.

---

## 5.1 Phase gate

Không bật checkout/order production cho đến khi các mục sau được phê duyệt:

- Chính sách giao/nhận, vùng phục vụ, phí, SLA, hủy và đổi/trả.
- Order state machine, inventory reservation và pricing snapshot.
- Idempotency, concurrency/load test và runbook oversell.
- Admin order queue, audit và quyền nhân viên.
- Payment contract tối thiểu cho COD; phương thức số theo tài liệu `06`.

## 5.2 Khái niệm và source of truth

- Cart là dữ liệu dự định mua, có thể thay đổi.
- Quote/checkout calculation là kết quả có thời hạn, chưa phải order.
- Order là bản ghi authoritative có mã và snapshot.
- Order item snapshot giữ tên, SKU, đơn vị, quantity, unit price, discount/tax nếu áp dụng tại thời điểm tạo.
- Inventory reservation là quyền giữ tạm hàng cho order, không đồng nghĩa đã bán.

## 5.3 Kênh tạo đơn

| Kênh | Yêu cầu |
| --- | --- |
| Storefront | Khách checkout trực tiếp |
| Admin/CSKH | Nhân viên tạo hộ, bắt buộc ghi source và actor |
| POS | Roadmap riêng; dùng cùng Order API/domain |
| External integration | Chỉ qua versioned API, idempotency và client permission |

## 5.4 Order state machine

```mermaid
stateDiagram-v2
    [*] --> PendingConfirmation
    PendingConfirmation --> Confirmed: Xác nhận
    PendingConfirmation --> Cancelled: Từ chối/hết hạn
    Confirmed --> Preparing: Bắt đầu soạn
    Confirmed --> Cancelled: Hủy hợp lệ
    Preparing --> Ready: Soạn xong
    Preparing --> Cancelled: Hủy có kiểm soát
    Ready --> Delivering: Giao hàng
    Ready --> Completed: Khách nhận tại cửa hàng
    Delivering --> Completed: Giao thành công
    Delivering --> DeliveryFailed: Giao thất bại
    DeliveryFailed --> Delivering: Giao lại
    DeliveryFailed --> Cancelled: Kết thúc thất bại
```

`Returned/PartiallyReturned` là flow hậu hoàn tất và phải gắn với return record, không chuyển ngược order tùy tiện.

## 5.5 Transition matrix

| Từ | Sang | Actor mặc định | Điều kiện/side effect |
| --- | --- | --- | --- |
| — | Pending Confirmation | Customer/Staff/System | Reprice, validate, create snapshot, reserve stock |
| Pending | Confirmed | CSKH/Manager | Xác nhận availability, contact/delivery data hợp lệ |
| Pending | Cancelled | Customer/Staff/System | Reason; release reservation |
| Confirmed | Preparing | Fulfilment staff | Assignment/branch xác định |
| Preparing | Ready | Fulfilment staff | Pick/pack hoàn tất, substitutions resolved |
| Ready | Delivering | Delivery staff | Delivery assignment |
| Ready | Completed | Cashier/Staff | Pickup handed over; payment rule thỏa |
| Delivering | Completed | Delivery staff/System | Proof theo policy; payment rule thỏa |
| Delivering | Delivery Failed | Delivery staff | Reason và next action |
| Bất kỳ eligible | Cancelled | Actor có quyền | Policy, payment/refund, stock compensation |

Backend MUST enforce transition; client không được gửi state tùy ý.

## 5.6 Tạo đơn và định giá

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `ORDER-CREATE-001` | P0 | Checkout MUST reprice toàn bộ cart ở server; không tin giá/discount client. |
| `ORDER-CREATE-002` | P0 | Tạo order MUST dùng `Idempotency-Key` scoped theo customer/session/channel. |
| `ORDER-CREATE-003` | P0 | Order, item snapshots, totals và reservation MUST commit atomically. |
| `ORDER-CREATE-004` | P1 | Quote MUST có expiry; order sau expiry phải tính lại và yêu cầu xác nhận nếu tổng đổi. |
| `ORDER-CREATE-005` | P1 | Order code MUST unique, không chứa PII và thân thiện cho CSKH. |
| `ORDER-CREATE-006` | P1 | Guest checkout MAY được phép nhưng contact/consent phải theo privacy policy. |
| `ORDER-CREATE-007` | P0 | Totals MUST có breakdown rõ: subtotal, discount, fee, rounding, grand total. |

## 5.7 Inventory reservation

| ID | Yêu cầu |
| --- | --- |
| `ORDER-INV-001` | Available = on-hand − active reservations − unavailable stock theo rule được duyệt. |
| `ORDER-INV-002` | Reservation MUST gắn order/item/branch/SKU, quantity, expiry và status. |
| `ORDER-INV-003` | Check + reserve MUST dùng row lock/atomic conditional update để tránh oversell. |
| `ORDER-INV-004` | Pending order quá TTL MUST được scheduler hết hạn và release reservation idempotently. |
| `ORDER-INV-005` | Completed fulfilment MUST convert reservation thành inventory sale movement đúng một lần. |
| `ORDER-INV-006` | Cancel/failed line MUST release/compensate đúng số lượng và audit reason. |
| `ORDER-INV-007` | Không cho negative available stock, trừ backorder policy được duyệt rõ. |

## 5.8 Fulfilment và thay thế sản phẩm

- Pick list sắp theo zone/category/location khi dữ liệu có.
- Mỗi line có `requested`, `picked`, `short`, `substituted` quantity.
- Không tự thay SKU nếu khách chưa chọn policy hoặc chưa chấp thuận.
- Substitution phải tạo item adjustment/snapshot bổ sung, tính lại total và payment impact.
- Hàng cân lẻ cần tolerance, final weight và reauthorization/refund flow; nếu chưa thiết kế thì loại khỏi checkout.

| ID | Yêu cầu |
| --- | --- |
| `ORDER-FUL-001` | Assignment và transition MUST theo role/branch. |
| `ORDER-FUL-002` | Partial fulfilment MUST có consent/policy và totals cuối cùng. |
| `ORDER-FUL-003` | Proof of delivery/pickup MUST theo chính sách privacy/retention. |
| `ORDER-FUL-004` | Transition/line adjustment MUST ghi actor, time, reason và before/after. |

## 5.9 Hủy, đổi và trả

| Trường hợp | Quy tắc baseline |
| --- | --- |
| Hủy trước chuẩn bị | Release reservation; xử lý void/refund nếu đã trả |
| Hủy khi đang chuẩn bị | Cần quyền/reason; hoàn stock theo picked condition |
| Giao thất bại | Cho phép retry hoặc cancel theo policy; không tự completed |
| Trả hàng sau completed | Tạo return record, inspect condition, refund/stock disposition riêng |
| Hàng hỏng | Không đưa lại sellable; movement `DAMAGE/UNAVAILABLE` |

`ORDER-RETURN-001`: Không sửa snapshot order lịch sử để biểu diễn đổi/trả; dùng adjustment/return entities liên kết.

## 5.10 Thông tin khách và giao hàng

- Thu thập tối thiểu: tên nhận, số liên hệ, phương thức nhận và địa chỉ khi giao.
- Địa chỉ có snapshot trong order vì hồ sơ khách có thể đổi.
- Delivery zone/fee/SLA tính ở server từ rule có version.
- Không log địa chỉ/số điện thoại ở application log; chỉ ID/redacted value.
- Consent marketing tách khỏi consent cần thiết để xử lý order.

## 5.11 Admin order operations

| Capability | Yêu cầu |
| --- | --- |
| Queue đơn mới | Filter branch/SLA/source/payment; realtime hoặc polling |
| Order detail | Timeline, items, totals, contact protected, payment/stock summary |
| Transition | Chỉ action hợp lệ, reason khi cần, idempotent |
| Assignment | Người/branch phù hợp; audit |
| Print | Pick list/receipt versioned, không lộ thừa PII |
| Cancel/return | Permission mạnh, confirm và compensation preview |
| Export | Permission + scope + expiry + audit |

## 5.12 Notification

Notification phát từ domain event sau commit. Mỗi template có version, locale, channel và fallback. Retry không được gửi trùng không kiểm soát; chứa link/token có expiry. Thất bại notification không rollback order đã commit nhưng phải visible và retryable.

## 5.13 Acceptance scenarios

### `ORDER-AC-001` — retry tạo đơn

```gherkin
Given cart hợp lệ và idempotency key K
When hai request checkout cùng K đến gần đồng thời
Then chỉ một order và một bộ reservation được tạo
And cả hai response tham chiếu cùng order
```

### `ORDER-AC-002` — tranh sản phẩm cuối

```gherkin
Given chỉ còn 1 đơn vị available
When hai checkout khác nhau đồng thời đặt mỗi bên 1
Then chỉ một checkout reserve thành công
And checkout còn lại nhận lỗi hết hàng có thể xử lý
And available không âm
```

### `ORDER-AC-003` — hủy release đúng một lần

```gherkin
Given order Pending có reservation active
When cancel được retry nhiều lần
Then order kết thúc Cancelled
And reservation chỉ release một lần
And inventory không tăng lặp
```

### `ORDER-AC-004` — transition trái phép

```gherkin
Given order đang Preparing
When client yêu cầu chuyển trực tiếp Completed hoặc actor thiếu quyền
Then API từ chối
And state/tồn kho/payment không đổi
```

## 5.14 Metrics và SLO nghiệp vụ

- Checkout success/error theo error code.
- Order confirmation latency và SLA breach.
- Cancellation, stockout-after-checkout, substitution và delivery failure rate.
- Reservation expiry/release failure.
- Order/payment mismatch và order/inventory invariant violation.

Target cụ thể là TBD và phải được đo baseline trước khi cam kết.

## 5.15 Phase exit criteria

- State transition table được Product + Operations phê duyệt.
- Concurrency/idempotency/compensation test đạt.
- Không có P0 invariant violation trong load/chaos scenario mục tiêu.
- CSKH/kho/giao hàng hoàn tất UAT cho happy/exception paths.
- Runbook oversell, stuck order, duplicate request và release reservation có owner.
- Payment integration chỉ bật theo gate trong tài liệu `06`.

## 5.16 Open decisions

| ID | Câu hỏi | Owner |
| --- | --- | --- |
| `TBD-ORDER-002` | Guest checkout hay bắt buộc tài khoản | Solo owner |
| `TBD-ORDER-003` | Reservation TTL và SLA xác nhận | Operations |
| `TBD-ORDER-004` | Phí/vùng/thời gian giao và nhận tại cửa hàng | Solo owner |
| `TBD-ORDER-005` | Partial fulfilment/substitution policy | Operations |
| `TBD-ORDER-006` | Hàng cân lẻ và tolerance | Operations/Architecture Agent đề xuất → solo owner duyệt |
| `TBD-ORDER-007` | Chính sách hủy/return/refund | Product/Payment Agent đề xuất → solo owner duyệt |

