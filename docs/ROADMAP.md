# KTVMart — Roadmap Tổng Quát Cho Dự Án Solo Dùng AI Agents

**Trạng thái:** Kế hoạch triển khai dẫn xuất từ SOT, không thay thế SOT  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Mô hình thực hiện:** Một solo owner điều phối AI agents  
**Các mốc:** Foundation → MVP Catalog Commerce → Order → Payment → Growth

---

## 1. Nguyên tắc roadmap

- Roadmap sắp theo outcome và gate, không phải danh sách feature rời rạc.
- Thời gian chỉ được cam kết sau khi scope, năng lực thời gian của solo owner và các TBD chặn phase được chốt.
- Không bắt đầu Payment production trước Order core; không bắt đầu Order trước khi catalog/price/inventory đạt data quality gate.
- Mỗi milestone phải có demo, quality metrics, runbook và exit decision.
- Thay đổi roadmap phải cập nhật `CHANGELOG.md` và requirement/SOT liên quan.
- AI agents có thể tăng tốc phân tích và implement nhưng không thay owner quyết định scope, risk hoặc release.
- Không đánh đổi data integrity, authorization, backup/restore hoặc regression để giữ mốc thời gian.

## 2. Tổng quan phase

```mermaid
flowchart TD
    P0["Phase 0 — Discovery & Foundation"] --> P1["Phase 1 — MVP Catalog Commerce"]
    P1 --> P2["Phase 2 — Order"]
    P2 --> P3["Phase 3 — Payment"]
    P3 --> P4["Phase 4 — Growth & Multi-branch"]
```

| Phase | Outcome | Trạng thái | Target date |
| --- | --- | --- | --- |
| 0. Discovery & Foundation | SOT approved, UX/contracts/platform skeleton | Proposed | TBD |
| 1. MVP Catalog Commerce | Storefront + admin vận hành, hand-off Zalo/phone | Proposed | TBD |
| 2. Order | Order/reservation/fulfilment authoritative | Planned after MVP | TBD |
| 3. Payment | COD + phương thức số + đối soát/refund | Planned after Order | TBD |
| 4. Growth | Loyalty, POS, supplier, reports, multi-branch | Explore | TBD |

## 3. Phase 0 — Discovery & Foundation

### Outcomes

- Phê duyệt tầm nhìn, MVP boundary, role và quy trình vận hành.
- Chốt UX information architecture và design tokens KTVMart.
- Chốt architecture, OpenAPI approach, data/media và security baseline.
- Tạo repo, CI, environments, synthetic seed, observability skeleton.

### Deliverables

| Workstream | Deliverable |
| --- | --- |
| Product | SOT 1.1 approved; Open Decisions P0/P1 được giải quyết |
| UX | Sitemap, flows, responsive wireframes, accessibility notes |
| Architecture | ADR, module/data ownership, threat model, API conventions |
| Platform | Repo/CI, local/staging skeleton, secret/config policy |
| QA | Test strategy, traceability matrix, environment/data strategy |

### Exit gate `G0`

- [ ] Solo owner duyệt MVP in/out scope.
- [ ] Architecture/Security review agents cung cấp evidence và solo owner duyệt baseline kỹ thuật.
- [ ] Không còn TBD chặn catalog/admin foundation.
- [ ] CI build/test skeleton đạt; staging có thể triển khai.
- [ ] Backlog MVP có requirement IDs, dependencies và owners.

## 4. Phase 1 — MVP Catalog Commerce

### Milestone M1 — Catalog foundation

- IAM/RBAC/audit baseline.
- Category/product/SKU API và admin CRUD.
- Pricing active periods và public projection.
- Inventory ledger/balance và manual/stocktake flows.
- Media upload/process/attachment.

**Exit:** admin tạo một product public hợp lệ end-to-end; giá/kho/media/audit đúng.

### Milestone M2 — Storefront discovery

- Storefront shell, home, category, search, PDP.
- Public DTO, SEO metadata, sitemap/canonical.
- Responsive images/CDN và error/empty states.
- Content/banner/store information admin.

**Exit:** khách tìm và hiểu sản phẩm/giá/trạng thái hàng trên mobile; performance budget đạt trên dataset baseline.

### Milestone M3 — Shopping list & hand-off

- Cart local có schema version.
- Revalidate giá/availability.
- Zalo/phone/copy fallback và messaging disclaimer.
- Privacy-safe funnel analytics.

**Exit:** hand-off thành công, không tạo order/payment, analytics không chứa PII.

### Milestone M4 — Operations & hardening

- Import/export, data-quality dashboard.
- Security/authz/accessibility/performance regression.
- Backup/restore drill, alerts và runbooks.
- UAT với Owner/Manager/Catalog/Warehouse/Content roles.

### Launch gate `G1`

- [ ] 100% P0/P1 MVP requirements có test/UAT evidence.
- [ ] Không có P0/P1 security/data defect mở.
- [ ] Catalog completeness và freshness đạt target được duyệt.
- [ ] Restore/rollback và incident runbook đã diễn tập.
- [ ] Domain/hosting/contact/legal content chính thức đã chốt.
- [ ] Owner phê duyệt go-live và người trực vận hành.

## 5. Phase 2 — Order

### Milestone O1 — Quote & order core

- Server reprice/quote expiry.
- Idempotent checkout và order snapshot.
- Guest/account decision và contact/address privacy.
- Admin order queue/timeline.

### Milestone O2 — Reservation & fulfilment

- Atomic stock reservation/expiry/release.
- Pick/pack/ready/deliver/pickup states.
- Assignment, notification và exception workflows.
- Cancellation/partial/substitution policy.

### Milestone O3 — Return & operational hardening

- Return/stock disposition/payment compensation contract.
- Concurrency/load/soak/chaos scenarios.
- Order SLA dashboard và incident runbooks.

### Order gate `G2`

- [ ] `TBD-ORDER-*` blocking đã được duyệt.
- [ ] State/invariant/idempotency/concurrency tests đạt.
- [ ] Không oversell/duplicate order trong test profile.
- [ ] CSKH/kho/giao hàng UAT exception paths.
- [ ] Payment interface đã chốt, ít nhất cho COD.

## 6. Phase 3 — Payment

### Milestone P1 — COD/payment core

- Payment/attempt/refund/reconciliation entities.
- COD expected/collected/exception workflow.
- Permission, audit, finance dashboard baseline.

### Milestone P2 — VietQR/chuyển khoản

- Order-bound QR/reference/expiry.
- Server verification hoặc manual maker-checker.
- Daily reconciliation và mismatch workflow.

### Milestone P3 — Gateway & refund

- Provider adapter, redirect/deep link.
- Signed idempotent webhook và status query.
- Refund/void/retry, settlement reconciliation.
- Provider outage/replay/mismatch runbooks.

### Payment gate `G3`

- [ ] Finance/Payment/Security review agents cung cấp evidence; solo owner ký duyệt cuối.
- [ ] Sandbox/contract/replay/reordered webhook test đạt.
- [ ] Reconciliation fixture phân loại đúng.
- [ ] Không lưu/log secret hoặc dữ liệu thẻ bị cấm.
- [ ] Refund/mismatch/provider outage drill đạt.

## 7. Phase 4 — Growth & multi-branch

Ưu tiên chỉ sau khi có dữ liệu sử dụng thực. Các epic ứng viên:

| Epic | Trigger để đầu tư |
| --- | --- |
| Loyalty/membership | Có đủ repeat customers và chính sách điểm rõ |
| POS | Cần unified checkout/inventory tại quầy |
| Multi-branch | Mở chi nhánh thứ hai hoặc tồn/giá khác branch |
| Supplier/procurement | Manual procurement gây sai/lãng phí đo được |
| Advanced promotion | Promotion content không đủ cho chiến lược bán |
| Search engine riêng | PostgreSQL không đạt relevance/latency với catalog thực |
| BI/reporting | Operational dashboard không đủ cho quyết định tài chính |

Mỗi epic cần business case, privacy/security review, data migration và architecture review riêng.

## 8. Cross-phase dependencies

| Capability | Phụ thuộc bắt buộc |
| --- | --- |
| Storefront public | Catalog + price + inventory public projection |
| Cart hand-off | Product API + revalidation + official contact |
| Order | Stable price/inventory + contact/privacy policy |
| Payment | Authoritative order/payable + Finance rules |
| Loyalty | Customer identity/consent + order completion |
| Multi-branch | Branch-scoped price/inventory/permissions |

## 9. Release governance

| Trạng thái | Điều kiện |
| --- | --- |
| Proposed | Outcome/scope đang xem xét |
| Ready | Requirement/AC/dependency/owner/TBD blockers đã chốt |
| In progress | Capacity đã cấp, task đang thực hiện |
| UAT | Feature complete và technical gates đạt |
| Released | Go-live + monitoring/runbook |
| Measured | Sau release review có số liệu outcome |

Release không được đánh dấu “Measured” nếu chỉ báo cáo output; phải có số liệu funnel/data quality/operations phù hợp.

## 10. Risks và mitigations

| Risk | Phase | Mitigation |
| --- | --- | --- |
| Dữ liệu catalog đầu vào kém | 0–1 | Template, dry-run, completeness owner |
| Giá/tồn stale | 1 | Audit, invalidation, freshness metric, pre-handoff revalidate |
| Scope creep sang checkout | 1 | MVP boundary + feature gate + separate Order phase |
| Oversell | 2 | Atomic reservation, concurrency/load test |
| Double charge/mismatch | 3 | Idempotency, signed webhook, reconciliation |
| Vận hành quá phức tạp | Tất cả | Managed services, modular monolith, phase gates |

## 11. Roadmap open decisions

| ID | Câu hỏi | Owner |
| --- | --- | --- |
| `TBD-ROADMAP-001` | Số giờ/tuần solo owner có thể review, test và release | Solo owner |
| `TBD-ROADMAP-002` | Target date từng gate sau task breakdown | Solo owner |
| `TBD-ROADMAP-003` | KPI/target sau launch MVP | Solo owner |
| `TBD-ROADMAP-004` | Thứ tự Growth epics theo dữ liệu thực | Solo owner |

## 12. Cách vận hành phù hợp dự án solo + AI agents

### WIP limit

- Chỉ một task integration-critical ở trạng thái `in_progress`.
- Agent phân tích/review MAY chạy song song nếu không sửa cùng file/module.
- Không đồng thời thay schema, public API và UI consumer khi contract chưa khóa.
- Không kéo task Order/Payment vào sprint MVP.

### Nhịp thực hiện

```text
Owner chọn một outcome
→ Coordinator Agent tạo task packet
→ Implementation Agent code + test
→ QA/Security Agent review độc lập khi cần
→ Owner chấp nhận
→ Merge/release theo gate
```

Mỗi chu kỳ phải tạo output demo/verify được. “Agent đã viết code” không phải outcome nếu chưa có test evidence và hand-off.

### Phân bổ thời gian tham chiếu

- 45% implement/fix với agents;
- 30% review, QA, security và regression;
- 15% data/content/catalog preparation;
- 10% SOT, runbook và release work.

Solo owner phải giữ capacity chưa cam kết cho regression và integration. AI agents không làm giảm nhu cầu review ở các domain giá, kho, Order và Payment.

### Definition of Done roadmap

Một milestone chỉ Done khi:

- task acceptance đạt;
- test/visual/performance/security evidence phù hợp;
- owner quyết định các risk còn lại;
- SOT và changelog khớp hành vi;
- runbook/rollback có thể thực hiện;
- release artifact đến từ đúng commit/config đã verify.

## 13. Tài liệu nguồn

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
- `CHANGELOG.md`

Roadmap chỉ sắp thứ tự thực hiện. Nếu roadmap và SOT mâu thuẫn, agent phải theo precedence trong `README.md` và báo owner.

