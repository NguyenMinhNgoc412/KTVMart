# KTVMart SOT 10 — Tech Stack

**Trạng thái:** SOT kỹ thuật chi tiết  
**Dự án:** KTVMart  
**Phiên bản:** `1.1.0`  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** Frontend, backend, database, media, testing, CI/CD và deployment  
**Nguyên tắc:** Chốt một stack chính, hạn chế lựa chọn song song để AI agents implement nhất quán.

---

## 10.1 Stack chốt đề xuất

```text
Next.js + TypeScript
Laravel + PHP
PostgreSQL
Tailwind CSS + shadcn/ui
S3-compatible object storage + CDN
Docker + Nginx + CI/CD
Redis/Horizon khi nhu cầu cache/queue chứng minh
```

Kiến trúc là modular monolith; storefront và admin là hai ứng dụng frontend độc lập, dùng chung Laravel API và OpenAPI contract.

## 10.2 Technology matrix

| Lớp | Lựa chọn | Trách nhiệm | Phase |
| --- | --- | --- | --- |
| Storefront | Next.js App Router + TypeScript | SSR/SEO, public UI, cart/handoff | MVP |
| Admin | Next.js App Router + TypeScript | Admin UI, forms/tables/workflows | MVP |
| UI styling | Tailwind CSS + shadcn/ui | Design tokens, accessible primitives | MVP |
| Server state | TanStack Query | Fetch/cache/invalidate client data | MVP |
| Tables | TanStack Table | Admin data grids | MVP |
| Forms | React Hook Form + Zod | UI validation/typing | MVP |
| API client | OpenAPI-generated TypeScript client | Contract backend↔frontend | MVP |
| Backend | PHP + Laravel | REST API, domain, IAM, jobs | MVP |
| ORM/query | Eloquent + Query Builder/SQL | Persistence; query tối ưu khi cần | MVP |
| Auth | Laravel Sanctum | Session cookie/CSRF, API token khi cần | MVP |
| RBAC/audit | Policies/Gates + vetted packages hoặc internal | Permission/audit | MVP |
| Database | PostgreSQL | Transactional system of record | MVP |
| Cache/queue | Redis + Laravel Horizon | Cache, queue, rate/locks | Conditional MVP/post-MVP |
| Realtime | Laravel Reverb/WebSocket | New order/payment updates | Sau MVP; polling trước |
| Media | S3-compatible storage + CDN | Images/files/derivatives | MVP |
| Web server | Nginx hoặc managed edge | TLS/proxy/static/rate limits | MVP |
| Packaging | Docker | Reproducible runtime | MVP |
| CI/CD | GitHub Actions hoặc nền tảng được duyệt | Lint/test/build/scan/deploy | MVP |
| Error monitoring | Sentry hoặc tương đương | Error/performance traces | MVP |
| Metrics/logs | OpenTelemetry-compatible + platform stack | Observability | MVP |
| Testing | Pest/PHPUnit, Vitest, Playwright, Testcontainers khi phù hợp | Unit/integration/E2E | MVP |

## 10.3 Version policy

| ID | Quy tắc |
| --- | --- |
| `STACK-001` | Chọn stable/LTS còn hỗ trợ tại thời điểm kickoff; version exact được pin trong repo/lockfile. |
| `STACK-002` | Không dùng `latest` tag cho production image/dependency. |
| `STACK-003` | Runtime PHP/Node/PostgreSQL phải có lịch EOL và owner nâng cấp. |
| `STACK-004` | Dependency update chạy định kỳ, phân loại patch/minor/major và có test/rollback. |
| `STACK-005` | Package mới phải có owner, license/security/maintenance review và lý do so với built-in. |
| `STACK-006` | Generated API client phải khớp OpenAPI checksum/version trong CI. |

Không ghi cứng số version trong SOT nếu chưa khởi tạo repo. `README` của repo và runtime files là nguồn exact version; SOT quản lý policy và quyết định.

## 10.4 Frontend

### Next.js

- Storefront dùng Server Components/SSR cho catalog/SEO; client hydration chỉ nơi cần.
- Admin dùng route groups/layout riêng, middleware chỉ hỗ trợ UX; authorization vẫn ở API.
- Hai app deploy độc lập để giảm blast radius.
- Shared package chỉ chứa design tokens/primitives/schema/client, không nhúng business logic riêng app.

### TypeScript

- `strict` bật; không dùng `any` để bypass contract trừ boundary có giải thích.
- DTO sinh từ OpenAPI; domain/view model frontend tách khi có lý do.
- Money dùng integer, không format/tính bằng float tùy tiện.

### Tailwind + shadcn/ui

- Tailwind quản lý token/layout responsive; tránh class động không build được.
- shadcn/ui là source-owned components, phải áp dụng theme KTVMart và accessibility test.
- Không copy nhiều variant component gần giống; dùng design system với owner.

## 10.5 Backend Laravel

### Vì sao chọn

- Năng suất cao cho validation, auth, policy, migration, queue, event và testing.
- Phù hợp modular monolith và transaction PostgreSQL.
- Hệ sinh thái/nhân lực/hosting thực dụng cho MVP.

### Conventions

| ID | Quy tắc |
| --- | --- |
| `STACK-BE-001` | PHP strict types và static analysis level được cấu hình/chặn CI. |
| `STACK-BE-002` | Controller mỏng; Form Request/DTO validate; Policy authorize; Service điều phối transaction. |
| `STACK-BE-003` | Eloquent cho CRUD/relationship; Query Builder/SQL cho report/hot path có benchmark. |
| `STACK-BE-004` | Không dùng mass assignment không kiểm soát cho field nhạy cảm. |
| `STACK-BE-005` | Domain event/job phải idempotent theo tài liệu Architecture. |
| `STACK-BE-006` | Package permission/audit nếu dùng phải được bọc qua application boundary để dễ thay đổi. |

### Package baseline đề xuất

| Nhu cầu | Lựa chọn | Điều kiện |
| --- | --- | --- |
| API auth | Laravel Sanctum | Cookie/session cùng hệ thống |
| Permission | Policies/Gates; `spatie/laravel-permission` nếu phù hợp | Review cache/branch scope |
| Audit | Internal audit service hoặc `spatie/laravel-activitylog` | Redaction/schema ownership |
| Excel | `maatwebsite/excel` hoặc streaming CSV | Benchmark memory, validate import |
| API docs | OpenAPI generator như Scramble hoặc explicit specs | Contract CI bắt buộc |
| Queue dashboard | Laravel Horizon | Khi Redis queue bật |
| Realtime | Laravel Reverb | Sau MVP nếu polling không đủ |
| Test | Pest + PHPUnit ecosystem | Team convention thống nhất |

Business rule quan trọng về giá, kho, order và payment không được ủy thác mù quáng cho package.

## 10.6 PostgreSQL

- Foreign key/check/unique constraint bảo vệ invariants cơ bản.
- Transaction và lock/version cho giá/kho/order.
- Full-text/trigram search có thể đáp ứng catalog ban đầu; search engine riêng chỉ khi có bằng chứng.
- Dùng migration Laravel, query plan review và backup/PITR.
- Managed PostgreSQL ưu tiên để giảm vận hành, nhưng phải kiểm tra region, backup, monitoring, connection và export/exit plan.

## 10.7 Redis và queue

Redis **không bắt buộc ngày đầu** nếu MVP tải thấp và database queue/cache ứng dụng đủ. Bật Redis/Horizon khi có một trong các điều kiện:

- Cần cache shared và đo được DB/latency benefit.
- Queue cần worker scale độc lập hoặc throughput/retry dashboard.
- Rate limiting/locks/realtime cần shared state.
- Order/payment event cần latency thấp hơn database queue.

Khi bật, cache và queue/session phải có failure/eviction policy không làm mất business data; có thể tách instance theo mức critical.

## 10.8 Object storage và CDN

- S3-compatible API để tránh phụ thuộc sâu provider.
- Bucket/prefix tách environment và public/private.
- Direct upload bằng signed policy; backend giữ metadata/authorization.
- CDN cache immutable derivative URL; thay asset tạo URL/version mới.
- Lifecycle/retention/backup theo tài liệu Data & Media.

## 10.9 Repo layout

```text
ktvmart/
├── apps/
│   ├── storefront/             # Next.js public
│   └── admin/                  # Next.js admin
├── backend/
│   └── api/                    # Laravel modular monolith
├── packages/
│   ├── ui/                     # Shared primitives/tokens
│   ├── api-client/             # Generated from OpenAPI
│   ├── schemas/                # Frontend-only/view validation khi cần
│   └── config/                 # Shared lint/TS config
├── contracts/
│   └── openapi/                # API source/exports
├── infra/
│   ├── docker/
│   └── deployment/
├── docs/
│   └── sot/                    # Bộ tài liệu này
├── compose.yaml
└── README.md
```

PHP và Node có dependency manager riêng; monorepo orchestration chỉ dùng khi đem lại lợi ích rõ. Không ép Laravel vào toolchain JS.

## 10.10 Environments và config

- `.env.example` chỉ chứa tên biến và giá trị giả an toàn.
- Secret production ở secret manager/platform config, không commit.
- Config validate khi boot; thiếu biến critical thì fail fast.
- Feature flags có owner, default an toàn, environment override và expiry date.
- Base URLs/CORS/cookie domain/secure flags tách môi trường.

| Environment | URL đề xuất |
| --- | --- |
| Storefront production | `https://ktvmart.vn` |
| Admin production | `https://admin.ktvmart.vn` |
| API production | `https://api.ktvmart.vn` |
| Staging | Subdomain/zone tách biệt, không index |

Domain chính thức là TBD; bảng chỉ là convention đề xuất.

## 10.11 CI pipeline

```mermaid
flowchart LR
    L["Lint + format"] --> T["Unit + static analysis"]
    T --> I["Integration + contract"]
    I --> B["Build + scan"]
    B --> E["E2E smoke"]
    E --> A["Artifact publish"]
```

| Gate | Frontend | Backend/Platform |
| --- | --- | --- |
| Static | ESLint, TypeScript | Pint/formatter, PHPStan/Larastan |
| Unit | Vitest | Pest/PHPUnit |
| Contract | Generated client diff | OpenAPI validation/backward compatibility |
| Integration | MSW/API test khi phù hợp | PostgreSQL/Redis/object storage test containers |
| E2E | Playwright critical flows | Seed synthetic + API |
| Security | npm audit/scanner theo policy | Composer audit, image/SAST/secret scan |
| Build | Next production build | Optimized Laravel/container build |

## 10.12 Deployment

- Build một lần, promote immutable image/artifact.
- Migration chạy job riêng với lock/timeout/recovery, không ngầm chạy trên mọi web replica.
- Health: liveness không phụ thuộc external sâu; readiness kiểm tra dependency cần thiết hợp lý.
- Worker/scheduler là process/container riêng với graceful shutdown.
- Deploy canary/rolling/blue-green theo platform và rollback image nhanh.
- CDN/Next cache revalidation là bước rollout có kiểm soát.

## 10.13 Testing stack

| Layer | Công cụ | Mục đích |
| --- | --- | --- |
| PHP unit/domain | Pest/PHPUnit | Business rules/state transitions |
| API integration | Laravel HTTP tests + PostgreSQL | Authz, transaction, errors |
| Frontend unit | Vitest + Testing Library | Component/view logic |
| Contract | OpenAPI validator/generator | FE/BE compatibility |
| E2E | Playwright | Storefront/admin critical path |
| Load | k6/Locust hoặc công cụ được duyệt | SLO/concurrency/soak |
| Security | SAST/DAST/dependency/secret scan | Release gate |

Không dùng snapshot test thay cho assertion business quan trọng.

## 10.14 Alternatives và lý do chưa chọn

| Alternative | Chưa chọn vì | Khi xem lại |
| --- | --- | --- |
| Spring Boot | Chi phí/độ nặng MVP cao hơn nếu team không có lợi thế Java | Team Java mạnh hoặc enterprise integration yêu cầu |
| React + Vite admin | Có thể đơn giản hơn, nhưng hai frontend stack tăng convention | Next.js admin không đem lại lợi ích/chi phí rõ |
| MySQL | PostgreSQL phù hợp search/constraint/transaction roadmap | Chỉ khi platform/team constraint mạnh |
| Elasticsearch/OpenSearch | Vận hành thừa cho catalog MVP | Search relevance/scale không đạt với PostgreSQL |
| Microservices | Distributed complexity, transaction/audit khó | Team/domain/scale cần deploy độc lập có số liệu |
| Kubernetes | Overhead vận hành | Nhiều service/traffic/platform team đủ năng lực |
| Firebase/NoSQL primary | Quan hệ/invariant/order/inventory không phù hợp làm nguồn chính | Use case bổ trợ realtime riêng biệt |

## 10.15 Tech stack acceptance

- `STACK-AC-001`: Repo mới clone có thể chạy local bằng documented commands và synthetic seed.
- `STACK-AC-002`: CI pin version, reproducible build và fail khi OpenAPI client lệch.
- `STACK-AC-003`: Production artifact không chứa dev dependency/secret/source map nhạy cảm.
- `STACK-AC-004`: Security, migration, backup và performance gates trong các tài liệu liên quan đạt.
- `STACK-AC-005`: Mỗi dependency critical có owner và upgrade/EOL plan.

## 10.16 Open decisions

| ID | Câu hỏi | Owner |
| --- | --- | --- |
| `TBD-STACK-001` | Hosting/provider và region cụ thể | Product + DevOps |
| `TBD-STACK-002` | Exact runtime/framework versions tại kickoff | Architecture Agent đề xuất → solo owner duyệt |
| `TBD-STACK-003` | OpenAPI source-of-truth: code-first hay spec-first | Architecture Agent đề xuất → solo owner duyệt |
| `TBD-STACK-004` | Observability stack và retention | DevOps + Security |
| `TBD-STACK-005` | Redis ngay MVP hay activation trigger | Architecture/DevOps Agent đề xuất → solo owner duyệt |

