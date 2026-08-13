# KTVMart SOT 08 — Performance, Cache, Queue & Memory

**Trạng thái:** SOT kỹ thuật chi tiết  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** Web/API performance, cache, queue, database, memory, load test và degradation  
**Liên quan:** `02-ktvmart-architecture-sot.md`, `07-tech-data-media-sot.md`, `10-tech-web-stack-sot.md`

---

## 8.1 Mục tiêu

Đặt budget và quy tắc có thể kiểm thử cho tốc độ, khả năng chịu tải, cache, memory và degradation. Các con số là baseline kỹ thuật đề xuất cho MVP; phải xác nhận bằng traffic forecast và load test trước go-live.

## 8.2 Workload assumptions

| Tham số | Giá trị ban đầu |
| --- | --- |
| Số cửa hàng | 1 |
| SKU active | TBD; test baseline 10.000 |
| Concurrent admin users | TBD; test baseline 20 |
| Public peak requests/sec | TBD; test baseline 50 RPS mixed |
| Admin write peak | TBD; test baseline 5 RPS |
| Image assets | TBD; test baseline 5 ảnh/product |
| Order/payment | Không thuộc MVP; profile riêng trước phase |

Con số test baseline không phải dự báo kinh doanh. DevOps phải thay bằng forecast được duyệt và kiểm thử ít nhất 2× peak kỳ vọng cho critical path nếu chi phí cho phép.

## 8.3 SLO và performance budget

### Storefront field/lab target

| ID | Chỉ số | Target baseline |
| --- | --- | --- |
| `PERF-WEB-001` | LCP p75 mobile | ≤ 2,5 giây |
| `PERF-WEB-002` | INP p75 | ≤ 200 ms |
| `PERF-WEB-003` | CLS p75 | ≤ 0,1 |
| `PERF-WEB-004` | Initial JS cho route public chính | ≤ 200 KB gzip, không tính framework/runtime cần xác nhận |
| `PERF-WEB-005` | Product card image | ≤ 100 KB mục tiêu; responsive/lazy loading |

### API target tại tải baseline

| ID | Loại request | p95 | Error rate |
| --- | --- | --- | --- |
| `PERF-API-001` | Public cached read | ≤ 200 ms server latency | < 0,5% |
| `PERF-API-002` | Public uncached read | ≤ 500 ms | < 0,5% |
| `PERF-API-003` | Admin list/detail | ≤ 500 ms | < 1% |
| `PERF-API-004` | Admin write sync | ≤ 800 ms, không gồm async job | < 1% |
| `PERF-API-005` | Health/readiness | ≤ 100 ms | < 0,1% |

Target phải đo từ boundary đã định nghĩa, loại trừ lỗi 4xx do input khi tính reliability nhưng vẫn theo dõi riêng.

## 8.4 Availability và capacity

- Availability production target chính thức: TBD theo ngân sách và giờ kinh doanh.
- Error budget phải map tới alert; không alert mọi request đơn lẻ.
- Mỗi service có CPU, memory, connection và queue saturation threshold.
- Autoscaling chỉ dựa metric phù hợp và có min/max; không dùng để che memory leak hoặc query xấu.
- Capacity review diễn ra trước campaign hoặc nhập catalog lớn.

## 8.5 Cache layers

```mermaid
flowchart TD
    Browser["Browser cache"] --> CDN["CDN / edge"]
    CDN --> Next["Next.js data/output cache"]
    Next --> API["Laravel API"]
    API --> Redis["Redis cache"]
    API --> PG["PostgreSQL"]
```

Không phải route nào cũng dùng mọi lớp. Chỉ cache khi ownership, key, TTL, invalidation và fallback được định nghĩa.

## 8.6 Cache policy matrix

| Dữ liệu | Lớp | TTL baseline | Invalidation | Stale cho phép |
| --- | --- | --- | --- | --- |
| Category public | CDN/Next/Redis | 5–30 phút | Publish/unpublish/category update | Có, ngắn |
| Product detail public | CDN/Next/Redis | 1–5 phút | Product/price/stock/media update | Có cho nội dung; giá/kho phải revalidate trước hand-off |
| Search result | Redis/HTTP ngắn | 30–120 giây | Version namespace/category/product change | Có, ngắn |
| Store info/policy | CDN/Next | 5–60 phút | Content publish | Có |
| Admin data | Browser query cache ngắn | 0–30 giây | Mutation refetch/invalidate | Hạn chế |
| Permission/session | Server cache rất ngắn nếu cần | ≤ 60 giây | Role/user change + session revoke | Fail closed cho action nhạy cảm |
| Inventory exact | Không CDN public exact; Redis ngắn tùy use case | 5–30 giây | Movement commit | Không cho transactional check |
| Order/payment | Không shared-cache | Per request/client query | Domain event/refetch | Không cho quyết định write |

TTL cụ thể phải cấu hình theo environment và đo freshness; không rải magic number trong code.

## 8.7 Quy tắc cache

| ID | Yêu cầu |
| --- | --- |
| `CACHE-001` | Mọi cache entry MUST có owner, key schema, TTL, invalidation trigger và fallback. |
| `CACHE-002` | Key MUST có environment, version namespace, branch/locale/filter canonical và resource version khi phù hợp. |
| `CACHE-003` | Không cache secret, raw PII, session response hoặc admin response trong shared/public cache. |
| `CACHE-004` | Mutation MUST commit DB trước rồi mới invalidate/refresh cache. |
| `CACHE-005` | Cache miss stampede SHOULD dùng request coalescing/lock có timeout hoặc probabilistic early refresh. |
| `CACHE-006` | Negative cache chỉ dùng TTL ngắn; publish mới phải invalidate 404/empty result. |
| `CACHE-007` | Redis down MUST không làm mất dữ liệu authoritative; fallback có rate/circuit guard. |
| `CACHE-008` | Key cardinality MUST được review; không đưa raw search text/PII không giới hạn vào key. |
| `CACHE-009` | Cache hit ratio không phải mục tiêu duy nhất; phải theo dõi freshness và DB load. |

### Key mẫu

```text
ktv:{env}:v1:catalog:branch:{branch_id}:product:{product_id}:{version}
ktv:{env}:v1:search:branch:{branch_id}:q:{query_hash}:f:{filter_hash}:p:{page}
```

## 8.8 Invalidation strategy

1. Admin/API transaction commit dữ liệu.
2. Ghi outbox/event nếu invalidation không thể mất.
3. Worker/publisher xóa hoặc bump namespace/tag liên quan.
4. Next.js/CDN purge/revalidate theo route/tag.
5. Metrics đo invalidation latency và failure.

`CACHE-INV-001`: Giá/unpublish/tồn kho commit phải visible trên public surface trong SLA TBD; pre-handoff revalidation là chốt an toàn, không phải lý do bỏ invalidation.

## 8.9 Database performance

| ID | Yêu cầu |
| --- | --- |
| `PERF-DB-001` | Query list MUST pagination; page size có hard max. |
| `PERF-DB-002` | Endpoint MUST tránh N+1; có query-count test cho critical paths. |
| `PERF-DB-003` | Index dựa trên query/filter/order thực; không index mọi cột. |
| `PERF-DB-004` | Slow query threshold/statement timeout MUST cấu hình theo workload. |
| `PERF-DB-005` | Connection pool tổng của mọi replica/worker MUST dưới DB max với headroom. |
| `PERF-DB-006` | Transaction SHOULD ngắn; không gọi external service khi giữ DB lock. |
| `PERF-DB-007` | Report/export nặng MUST chạy async/read replica hoặc query tối ưu khi có nhu cầu. |

Baseline review query: `EXPLAIN (ANALYZE, BUFFERS)` trên staging-like data, nhưng không chạy `ANALYZE` destructive/expensive tùy tiện ở production.

## 8.10 Memory budgets

| Component | Budget/kiểm soát ban đầu |
| --- | --- |
| Next.js process | Container limit TBD; alert sustained > 75%, restart không che leak |
| Laravel web worker | `memory_limit` và max requests theo benchmark; response không load collection lớn |
| Queue worker | Memory/time limit theo queue; recycle worker; job chunk/stream |
| Redis | `maxmemory`, eviction policy chỉ cho cache; queue/session tách policy/instance khi cần |
| Browser | Không giữ full catalog/cart object/ảnh blob; virtualize bảng lớn |
| Import/export | Stream/chunk, không đọc cả file/dataset vào RAM |

| ID | Yêu cầu |
| --- | --- |
| `MEM-001` | Mỗi container/job MUST có memory limit và đo peak/RSS theo workload. |
| `MEM-002` | Worker MUST recycle có kiểm soát và graceful shutdown; job dở không bị mất. |
| `MEM-003` | File/image processing MUST giới hạn pixel count và concurrency, không chỉ byte size. |
| `MEM-004` | API list/export MUST stream hoặc chunk khi dữ liệu vượt threshold. |
| `MEM-005` | Memory growth test MUST chạy cho route/job lặp nhiều lần trước go-live. |
| `MEM-006` | OOM/restart rate MUST có alert; runbook xác định leak, spike hay capacity thiếu. |

## 8.11 Frontend performance

- Server Component mặc định cho public content; Client Component chỉ khi có tương tác thực.
- Dynamic import cho admin editor/chart và widget nặng.
- Image component/responsive sizes, explicit dimensions, lazy load dưới fold; preload chỉ hero chính.
- Font subset/self-host hoặc provider có chiến lược; giới hạn weight.
- Không hydrate toàn product list chỉ để click link/add đơn giản nếu có phương án nhẹ.
- TanStack Query cache theo route/use case, tránh duplicate fetch và refetch storm.
- Third-party script phải có owner, performance/privacy review và kill switch.

## 8.12 Queue và backpressure

| Queue | Job | Priority/guard |
| --- | --- | --- |
| `critical` | Post-commit event quan trọng, payment sau MVP | Concurrency riêng, alert chặt |
| `default` | Notification, invalidation | Retry/backoff |
| `media` | Resize/scan | CPU/memory concurrency limit |
| `import_export` | Batch file/report | Chunk, rate limit, cancel |

- API không enqueue vô hạn; validate size/count và rate limit.
- Queue lag có SLO theo queue; worker autoscale theo lag + resource.
- Failed job có retention, ownership và replay runbook; replay phải idempotent.

## 8.13 Rate limiting

| Surface | Key baseline | Hành vi |
| --- | --- | --- |
| Public search | IP/session + normalized route | 429 + retry hint, chống bot |
| Admin login | IP + account fingerprint | Progressive delay/lock policy |
| Admin writes | user + action + branch | Burst hợp lý, audit abuse |
| Upload/import | user + bytes/jobs | Hard quota/concurrency |
| Webhook | provider/IP khi khả dụng + signature | Không thay signature verification |

Rate limit number là cấu hình TBD qua traffic test; không hard-code trong UI.

## 8.14 Load test plan

| Scenario | Mix | Invariant |
| --- | --- | --- |
| Browse/search spike | home/category/search/PDP | SLO, cache freshness, DB pool |
| Admin catalog write | create/update/publish | audit/invalidation đúng |
| Inventory contention | cùng SKU/branch | không lost update/negative |
| Media burst | upload + process | memory/queue ổn định |
| Import batch | validate/commit | idempotent, không làm nghẽn public |
| Order race — post-MVP | checkout sản phẩm cuối | một reservation thành công |
| Payment replay — post-MVP | duplicate/reordered webhook | không double capture |

Test phải có warm/cold cache, steady state, spike, soak và recovery. Kết quả lưu artifact cùng version commit/config/data scale.

## 8.15 Metrics và alerts

- Web vitals theo route/device/network class.
- API RED: rate, errors, duration; breakdown endpoint/status.
- DB: connections, locks, slow queries, buffer/cache, replication nếu có.
- Redis: memory, evictions, hit/miss, latency, connection, key cardinality.
- Queue: depth, lag, throughput, retry/fail, job duration.
- Runtime: CPU, RSS/heap, OOM, restarts, event loop/worker saturation.
- Business freshness: time từ admin commit đến public visible.

## 8.16 Degradation và runbook

| Condition | Degrade safely |
| --- | --- |
| Search quá tải | Giảm feature/fuzzy, dùng category/bestseller cache, rate limit |
| Redis lỗi | Fallback DB có circuit/rate guard; tắt feature cache-dependent không critical |
| Image processing backlog | Giữ placeholder/Uploaded; không publish asset chưa Ready |
| DB pressure | Throttle export/import/report; bảo vệ public critical read và admin write |
| Third-party analytics lỗi | Drop/buffer giới hạn; không chặn mua/hand-off |

## 8.17 Definition of Done performance

- Traffic/data assumptions được Product/Tech xác nhận.
- Budget được test trong CI hoặc staging cho critical routes.
- Không có unbounded list/query/cache key/job payload.
- Cache invalidation/failure và Redis outage được diễn tập.
- Soak test không có memory growth ngoài threshold được duyệt.
- Dashboard/alert/runbook có owner và link.

## 8.18 Open decisions

| ID | Câu hỏi | Owner |
| --- | --- | --- |
| `TBD-PERF-001` | Traffic peak, campaign multiplier và data volume 12 tháng | Product + Tech |
| `TBD-PERF-002` | Availability/error budget chính thức | Product + Tech |
| `TBD-PERF-003` | TTL/freshness SLA cho giá và tồn | Operations + Tech |
| `TBD-MEM-001` | Container limits và worker concurrency theo hosting | DevOps |
| `TBD-PERF-004` | Công cụ load test/observability chuẩn | DevOps/Architecture Agent đề xuất → solo owner duyệt |

