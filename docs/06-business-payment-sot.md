# KTVMart SOT 06 — Business Spec: Thanh Toán Sau MVP

**Trạng thái:** Draft nghiệp vụ chi tiết — chưa thuộc MVP  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** COD, VietQR/chuyển khoản, gateway, webhook, refund và reconciliation  
**Ghi chú:** File này không cho phép agent bật Payment trước khi Order/payable authoritative và owner duyệt provider/Finance policy.

---

## 6.1 Phase gate

Payment chỉ được bật production khi:

- Order domain và tổng tiền authoritative đã ổn định.
- Finance chốt phương thức, tài khoản nhận, settlement, hoàn tiền và đối soát.
- Provider contract/sandbox/webhook được kiểm thử.
- Idempotency, signature verification, replay protection và secret rotation hoàn tất.
- Có dashboard/runbook cho pending, duplicate, mismatch và provider outage.

MVP không thu tiền trong website. Chỉ hiển thị hướng dẫn liên hệ; không được phát QR thanh toán gắn với “danh sách mua” chưa có order.

## 6.2 Phạm vi phương thức

| Phase | Phương thức | Ghi chú |
| --- | --- | --- |
| Payment v1 | COD | Ghi nhận nghĩa vụ, thu và xác nhận khi giao/nhận |
| Payment v1 | Chuyển khoản/VietQR theo order | Unique reference, kiểm tra/đối soát phía server |
| Payment v2 | Gateway như VNPay/MoMo hoặc provider được duyệt | Redirect/deep-link, webhook authoritative |
| Ngoài phạm vi đầu | Lưu thẻ trực tiếp | Không lưu PAN/CVV; chỉ token provider nếu sau này cần |

## 6.3 Phân tách khái niệm

| Entity | Ý nghĩa |
| --- | --- |
| Payment | Nghĩa vụ thanh toán của order, tổng expected/captured/refunded |
| Payment attempt | Một lần thử qua một phương thức/provider |
| Provider transaction | Tham chiếu giao dịch bên ngoài đã xác minh |
| Refund | Yêu cầu hoàn tiền riêng, có state machine |
| Reconciliation item | Kết quả so sánh nội bộ với settlement/provider/bank |

Một order có thể có nhiều attempt nhưng không được capture vượt nghĩa vụ sau điều chỉnh, trừ policy split payment được thiết kế riêng.

## 6.4 Payment state machine

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing: Bắt đầu attempt
    Processing --> Authorized: Provider authorize
    Processing --> Paid: Capture/xác nhận thành công
    Processing --> Failed: Thất bại xác minh
    Processing --> Pending: Chờ kết quả
    Authorized --> Paid: Capture
    Authorized --> Voided: Void
    Paid --> PartiallyRefunded: Hoàn một phần
    Paid --> Refunded: Hoàn toàn bộ
    PartiallyRefunded --> Refunded: Hoàn phần còn lại
```

`Expired` có thể áp dụng cho attempt/QR; không dùng để thay thế trạng thái payment tổng nếu vẫn có attempt khác.

## 6.5 Quy tắc toàn vẹn

| ID | Pri | Yêu cầu |
| --- | --- | --- |
| `PAY-INV-001` | P0 | `paid_amount - refunded_amount` MUST không âm và không vượt order payable ngoài sai số/rounding rule được duyệt. |
| `PAY-INV-002` | P0 | Mọi amount MUST là integer VND; currency bắt buộc và immutable sau khi tạo attempt. |
| `PAY-INV-003` | P0 | Client redirect/success page không bao giờ là bằng chứng thanh toán; backend verification/webhook mới authoritative. |
| `PAY-INV-004` | P0 | Provider transaction ID MUST unique trong phạm vi provider/mode. |
| `PAY-INV-005` | P0 | Webhook/event MUST idempotent; duplicate/reordered event không tạo capture/refund lặp. |
| `PAY-INV-006` | P0 | Payment transition MUST ghi audit, actor/source và raw reference an toàn. |
| `PAY-INV-007` | P1 | Mismatch MUST không tự động đánh dấu order hoàn tất; đưa vào reconciliation exception. |

## 6.6 COD

| ID | Yêu cầu |
| --- | --- |
| `PAY-COD-001` | COD payment khởi tạo `Pending`, expected amount bằng order payable hiện hành. |
| `PAY-COD-002` | Chỉ actor có quyền mới xác nhận đã thu; action có timestamp, method detail và receipt/reference nếu cần. |
| `PAY-COD-003` | Order không được `Completed` nếu COD bắt buộc mà chưa `Paid`, trừ policy công nợ được duyệt. |
| `PAY-COD-004` | Giao thất bại/hủy phải đóng/void nghĩa vụ COD chưa thu, không tạo refund giả. |
| `PAY-COD-005` | Tiền thực thu lệch expected phải bị chặn hoặc vào exception workflow có reason/approval. |

## 6.7 Chuyển khoản/VietQR

- QR MUST tạo từ order authoritative, amount và unique reference.
- QR/attempt có expiry; hết hạn không tự hủy order nếu order policy khác.
- Nội dung chuyển khoản không chứa dữ liệu nhạy cảm; dùng order/payment reference ngắn.
- Nếu không có API bank/provider xác minh, xác nhận thủ công cần permission, bằng chứng và 4-eyes approval theo ngưỡng TBD.

| ID | Yêu cầu |
| --- | --- |
| `PAY-QR-001` | QR payload MUST được tạo server-side từ cấu hình beneficiary protected. |
| `PAY-QR-002` | Reference MUST map một-một tới payment/attempt và chống trùng. |
| `PAY-QR-003` | Amount/reference mismatch MUST đi reconciliation exception, không auto-paid. |
| `PAY-QR-004` | Screenshot khách gửi không phải bằng chứng authoritative duy nhất. |
| `PAY-QR-005` | Tài khoản nhận/QR config change MUST cần quyền cao, re-auth và audit. |

## 6.8 Gateway/webhook

### Bắt đầu attempt

1. Backend kiểm tra order/payable và permission/session.
2. Tạo attempt với idempotency key và expiry.
3. Gọi provider qua adapter có timeout/retry policy.
4. Trả redirect/deep link không chứa secret.

### Nhận webhook

1. Đọc raw body theo yêu cầu signature.
2. Xác minh signature, timestamp/nonce và environment/provider.
3. Deduplicate event ID hoặc hash an toàn.
4. Map external status qua allow-list.
5. Trong transaction, lock attempt/payment, kiểm tra amount/currency/reference và apply transition.
6. Ghi audit/event receipt; trả response theo provider SLA.
7. Side effect order/notification chạy sau commit.

| ID | Yêu cầu |
| --- | --- |
| `PAY-WEBHOOK-001` | Webhook endpoint MUST không phụ thuộc browser session. |
| `PAY-WEBHOOK-002` | Signature verification MUST fail closed và dùng secret theo environment. |
| `PAY-WEBHOOK-003` | Unknown/invalid event MUST được lưu metadata an toàn, alert theo mức độ và không đổi payment. |
| `PAY-WEBHOOK-004` | Retry/reordered events MUST dẫn đến cùng trạng thái cuối hợp lệ. |
| `PAY-WEBHOOK-005` | Provider API call MUST có idempotency key nếu provider hỗ trợ. |

## 6.9 Refund

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Approved: Duyệt
    Requested --> Rejected: Từ chối
    Approved --> Processing: Gửi provider/thực hiện
    Processing --> Succeeded: Xác nhận
    Processing --> Failed: Lỗi
    Failed --> Processing: Retry có kiểm soát
```

| ID | Yêu cầu |
| --- | --- |
| `PAY-REF-001` | Refund MUST tham chiếu payment capture và return/cancellation reason. |
| `PAY-REF-002` | Tổng refund succeeded + pending MUST không vượt refundable amount. |
| `PAY-REF-003` | Refund lớn/nhạy cảm SHOULD cần maker-checker theo ngưỡng Finance chốt. |
| `PAY-REF-004` | Retry MUST dùng cùng idempotency reference hoặc kiểm tra provider trước khi gửi lại. |
| `PAY-REF-005` | Order, payment và inventory compensation là các bước phối hợp có trạng thái; không giả định atomic với provider. |

## 6.10 Reconciliation

| Tần suất | Đối tượng | Kết quả |
| --- | --- | --- |
| Near-real-time | Webhook vs payment attempt | Update/exception |
| Hằng ngày | Internal captures/refunds vs provider/bank | Matched, missing, amount mismatch, duplicate |
| Theo settlement | Gross, fees, net, settlement date | Finance report/exception |

`PAY-REC-001`: Reconciliation job MUST idempotent, giữ source file/reference, không tự sửa lịch sử transaction. Mọi resolution phải có actor, reason và link bằng chứng.

## 6.11 Bảo mật và compliance

- Không lưu PAN, CVV, PIN, mật khẩu ngân hàng hoặc secret provider trong DB/log.
- Dùng hosted/redirect/tokenized flow để giảm phạm vi PCI nếu gateway thẻ được thêm.
- Secret ở secret manager; rotation và dual-secret window theo provider.
- Public response chỉ có reference an toàn và trạng thái cần thiết.
- Finance export có permission, encryption/expiry và audit.
- Retention raw webhook/settlement/PII phải được Legal/Finance/Security duyệt.

## 6.12 Failure matrix

| Sự cố | Hành vi |
| --- | --- |
| User đóng trang sau trả tiền | Webhook/query provider cập nhật; UI poll theo reference |
| Webhook đến trước redirect | Payment cập nhật bình thường; redirect page đọc server state |
| Webhook trùng | Deduplicate; trả success an toàn; không double capture |
| Provider timeout khi tạo | Attempt `Pending/Unknown`; query status trước retry |
| Amount sai | Không auto-paid; exception + alert |
| Refund timeout | `Processing/Unknown`; query provider trước retry |
| Provider outage | Hiển thị phương thức khác/COD theo policy; circuit breaker |

## 6.13 Acceptance scenarios

### `PAY-AC-001` — redirect giả

```gherkin
Given payment chưa có kết quả xác minh server-side
When browser mở success URL với query tự tạo
Then UI vẫn hiển thị Pending/đang xác minh
And order không chuyển Paid/Completed
```

### `PAY-AC-002` — webhook duplicate

```gherkin
Given một provider event hợp lệ đã được xử lý
When cùng event được gửi lại nhiều lần
Then paid amount chỉ tăng một lần
And hệ thống trả response idempotent
```

### `PAY-AC-003` — webhook sai chữ ký

```gherkin
Given raw webhook có signature không hợp lệ
When endpoint nhận request
Then payment không đổi
And security event được ghi/alert theo policy
And response không lộ chi tiết xác minh
```

### `PAY-AC-004` — refund cạnh tranh

```gherkin
Given refundable amount là 100000 VND
When hai refund 80000 VND đến đồng thời
Then tối đa một request được approve/process
And tổng pending+succeeded không vượt 100000 VND
```

## 6.14 Metrics/alerts

- Attempt success/failure/pending theo provider/method.
- Webhook invalid/duplicate/latency và event age.
- Payment-order mismatch, unknown transaction và reconciliation exceptions.
- Refund pending age/failure.
- Settlement mismatch/late settlement.
- Tỷ lệ COD thất bại/thu lệch.

Alert phải có runbook, severity và owner; không chứa PII/payment secret.

## 6.15 Exit criteria

- Payment/Finance/Security/Architecture agents cung cấp review evidence; solo owner phê duyệt flow.
- Contract test sandbox + idempotency/reordering/replay test đạt.
- Reconciliation dry-run với fixture đầy đủ đạt 100% expected classification.
- Refund/void/mismatch/provider outage runbook được diễn tập.
- Không có P0/P1 security/data issue mở.

## 6.16 Open decisions

| ID | Câu hỏi | Owner |
| --- | --- | --- |
| `TBD-PAY-002` | Provider VietQR/gateway nào, SLA và phí | Payment/Architecture Agent đề xuất → solo owner duyệt |
| `TBD-PAY-003` | COD được áp dụng theo vùng/giá trị nào | Solo owner |
| `TBD-PAY-004` | Maker-checker threshold cho xác nhận/refund | Finance |
| `TBD-PAY-005` | Settlement/reconciliation schedule và file format | Finance |
| `TBD-PAY-006` | Order timeout khi payment Pending | Product/Payment Agent đề xuất → solo owner duyệt |

