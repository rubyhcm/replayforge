# RelayForge — Kế hoạch triển khai chi tiết

## 1. Mục tiêu của kế hoạch

Kế hoạch này biến thiết kế trong [architecture.md](./architecture.md) thành một MVP có thể chạy local, demo failure, đo performance và giải thích trade-off. Lịch chuẩn là 8 tuần cho một senior backend engineer làm full-time. Nếu có hai engineer, nên chia theo vertical slice/API-contract và delivery-platform, nhưng vẫn giữ một owner cho schema/state machine.

Backlog code-generation dành cho AI agents, với dependency graph và giới hạn tối đa 5 file mỗi task, nằm tại [agent-task-backlog.md](./agent-task-backlog.md). Mọi agent tuân theo [AI agent tooling policy](./ai-agent-tooling.md): RTK giảm command output và GitNexus cung cấp code graph/impact analysis.

Ba nguyên tắc thực thi:

1. Mỗi milestone tạo ra một lát cắt chạy được, không để integration tới cuối.
2. Reliability feature phải có failure test và observability cùng lúc với code.
3. Không thêm Redis/Kubernetes/partitioning trước khi milestone baseline đã đo được.

## 2. Definition of Done chung

Một task chỉ hoàn thành khi:

- Code format/lint pass, không có TODO che giấu hành vi quan trọng.
- Unit/integration test tương ứng pass.
- Error có classification, không chỉ string.
- Context cancellation và timeout được xử lý.
- Metric/log/trace cần thiết đã thêm và không chứa secret/payload.
- API/schema/config change đã cập nhật contract/migration/docs.
- Dependency, protocol hoặc architecture change đã cập nhật ADR/[technology-decisions.md](./technology-decisions.md).
- Happy path và ít nhất một failure path được test.
- `go test ./...`, `go test -race ./...` pass trong phạm vi phù hợp.
- Không có goroutine/response body/DB rows bị leak trong test.
- Acceptance criteria của ticket có bằng chứng: test, screenshot dashboard hoặc benchmark output.
- AI tooling preflight pass; RTK/GitNexus version, index freshness, impact query, `detect_changes` và mọi fallback/raw-output exception được ghi trong handoff.

## 3. Dependency map

```mermaid
flowchart TD
    F0["M0 Decisions & contracts"]
    F1["M1 Foundation"]
    F2["M2 Ingestion"]
    F3["M3 Outbox & queue"]
    F4["M4 Delivery core"]
    F5["M5 Retry, DLQ, replay"]
    F6["M6 Multi-tenancy & protection"]
    F7["M7 Observability & operations"]
    F8["M8 Performance & chaos"]
    F9["M9 Portfolio release"]

    F0 --> F1 --> F2 --> F3 --> F4 --> F5
    F5 --> F6
    F4 --> F7
    F6 --> F8
    F7 --> F8
    F8 --> F9
```

## 4. Milestone và lịch 8 tuần

| Tuần | Milestone | Outcome |
|---|---|---|
| 1 | M0 + M1 | Contract, ADR, repo, Compose, CI, migration |
| 2 | M2 | Ingest idempotent và query API chạy end-to-end |
| 3 | M3 | Transactional outbox publish được tới RabbitMQ quorum queue |
| 4 | M4 | Webhook delivery signed, bounded, persisted |
| 5 | M5 | Retry, DLQ, replay và crash recovery |
| 6 | M6 + M7 | Isolation, rate/circuit, telemetry, runbook |
| 7 | M8 | Load/race/profile/chaos và tuning có số liệu |
| 8 | M9 | Dashboard, docs, demo, release candidate |

Ước lượng bên dưới dùng đơn vị engineer-day (ED), gồm code + test + review nội bộ. Tổng 40–48 ED; scope buffer nằm ở ordered mode, UI và Kubernetes.

## 5. Backlog chi tiết

### M0 — Khóa quyết định và contract (2–3 ED)

#### RF-001 — Xác nhận product semantics

**Công việc**

- Trả lời 10 câu hỏi mở trong architecture.
- Chốt payload tối đa, retention, quota, retry budget.
- Chốt snapshot endpoint tại ingest.
- Chốt `2xx` success và phân loại retry.
- Chốt replay semantics và quyền truy cập response data.

**Deliverable**

- `docs/product-decisions.md`.
- Bảng functional/non-functional requirements có ID.

**Acceptance criteria**

- Không còn câu hỏi schema/API mức blocking.
- Mỗi requirement có owner component và test type.

#### RF-002 — Viết ADR nền tảng

**Công việc**

- ADR-001 đến ADR-010 trong architecture.
- Duy trì [technology-decisions.md](./technology-decisions.md) cho runtime/library/tooling và phương án bị loại.
- Record alternatives và trigger revisit.

**Acceptance criteria**

- ADR không chỉ mô tả lựa chọn; có hậu quả và operational cost.
- Architecture link tới từng ADR.
- Mỗi runtime dependency có maintainer/license/version policy/failure semantics/revisit trigger.

#### RF-003 — OpenAPI skeleton

**Công việc**

- Schema resource và error envelope.
- Auth scheme, idempotency header, cursor pagination.
- CRUD application/endpoint, event ingest/query, delivery query/replay.
- Example request/response và status code.

**Acceptance criteria**

- OpenAPI validate pass.
- Generated/mock server có thể trả example.
- Contract test kiểm tra breaking change trong CI.

### M1 — Foundation và developer experience (3–4 ED)

#### RF-010 — Khởi tạo Go module và package boundaries

**Công việc**

- Tạo `cmd/api`, `cmd/outbox-relay`, `cmd/worker`.
- Tạo domain/module structure.
- Pin Go/tool/library versions theo accepted TDR; không dùng `latest` trong build/release.
- Verify license, compatibility và generated-code checksum của dependency đã chọn.
- Constructor injection; không dùng global mutable dependency.
- Xác nhận agent toolchain theo TDR-020/TDR-021; version được pin và global setup chỉ do owner phê duyệt.

**Acceptance criteria**

- Ba binary build được.
- `go list ./...` và lint pass.
- Dependency direction được kiểm tra hoặc document.

#### RF-011 — Typed configuration

**Công việc**

- Config từ env với validation và safe default.
- Các nhóm `server`, `database`, `rabbitmq`, `worker`, `delivery`, `telemetry`.
- In effective config có redact secret.
- Fail fast khi config invalid.

**Acceptance criteria**

- Unit test default, override, invalid và redaction.
- Không có secret hard-code.

#### RF-012 — Docker Compose local stack

**Công việc**

- PostgreSQL healthcheck.
- RabbitMQ Management với persisted volume, durable exchange và quorum queue topology.
- App profiles và mock webhook.
- Prometheus/Grafana/OTel optional profile.
- Seed script qua command/migration, không sửa DB thủ công.

**Acceptance criteria**

- Một lệnh start, dưới 5 phút từ clean machine sau khi image đã có.
- Smoke command tạo tenant/key và health check thành công.
- Restart containers không mất DB/queue data.

#### RF-013 — Migration framework và schema v1

**Công việc**

- Tạo migrations cho tenant, key, application, endpoint, secret, event, delivery, attempt, outbox, audit.
- FK/unique/check constraints.
- Index từ access pattern.
- Dev seed riêng, không nằm trong production migration.

**Acceptance criteria**

- Migrate up từ empty DB và down trong dev test.
- Integration test constraint cross-tenant và duplicate.
- `EXPLAIN` query nóng dùng index với fixture đủ lớn.

#### RF-014 — CI baseline

**Pipeline**

1. format/check generated files;
2. lint/static analysis;
3. unit tests;
4. integration tests với PostgreSQL/RabbitMQ;
5. race tests;
6. build binaries/container;
7. vulnerability/secret scan;
8. OpenAPI validation.
9. dependency/decision-record policy check.

**Acceptance criteria**

- Branch clean chạy xanh.
- Cache dependency nhưng không cache test result sai.
- Failure log đủ để reproduce local.

### M2 — Ingestion API và query cơ bản (5 ED)

#### RF-020 — Authentication và tenant context

**Công việc**

- Generate API key có prefix.
- Hash/store/verify key; scope middleware.
- Inject immutable tenant/actor vào context.
- Rate-limit auth failure để giảm brute force.

**Acceptance criteria**

- Raw key không xuất hiện DB/log.
- Expired/revoked/wrong scope trả error đúng.
- Timing compare constant-time ở phần secret.

#### RF-021 — Application và endpoint management

**Công việc**

- Create/list/get application.
- Create/patch/disable endpoint.
- URL normalize/validate và SSRF policy.
- Tạo secret một lần; rotate version.
- Optimistic concurrency bằng version/ETag nếu update cạnh tranh.

**Acceptance criteria**

- Không truy cập chéo tenant.
- Secret plaintext chỉ có trong create/rotate response.
- Redirect/private IP test bị chặn theo environment policy.
- Audit log cho mutation.

#### RF-022 — Event ingest transaction

**Công việc**

- Streaming body limit và JSON validation.
- Validate application owner/status.
- Compute fingerprint.
- Insert event + endpoint snapshot deliveries + outbox trong một transaction.
- Return `202` sau commit.

**Acceptance criteria**

- DB lỗi/rollback không tạo partial rows.
- Event accepted có đúng số delivery/outbox.
- Không endpoint vẫn tạo event hợp lệ.
- Latency test local có baseline được ghi lại.

#### RF-023 — Idempotency-Key

**Công việc**

- Require/recommend header theo contract.
- Unique tenant key và request fingerprint.
- Handle concurrent duplicate bằng constraint, không check-then-insert.
- Same key/same body trả same event; different body trả 409.

**Acceptance criteria**

- Test 100 request concurrent cùng key chỉ có một event.
- Hai tenant dùng cùng key không xung đột.
- Retry sau simulated lost response trả event cũ.

#### RF-024 — Query event/delivery

**Công việc**

- Get event, list deliveries, get delivery/attempt.
- Cursor pagination và filter status/time/type.
- Response model không leak ciphertext/internal lease.

**Acceptance criteria**

- Stable pagination khi row mới được insert.
- Tenant isolation test cho mỗi route.
- Query plan được ghi trong test/report.

**Exit M2**

- Demo: producer ingest, API trả 202, database có event/delivery/outbox; duplicate request không tạo thêm dữ liệu.

### M3 — Transactional outbox và RabbitMQ (4 ED)

#### RF-030 — RabbitMQ topology provisioning

**Công việc**

- Idempotently declare durable direct exchange, quorum queue shards, bindings, technical DLX/DLQ và alternate unroutable recovery exchange/queue.
- Version routing key, AMQP properties và message envelope.
- Policy cho queue length/bytes, overflow `reject-publish`, delivery limit và dead-letter routing.
- Bật at-least-once dead-letter strategy cho quorum queue technical path.
- Consumer manual ack, per-consumer prefetch và consumer timeout.
- Compatibility test schema envelope.

**Acceptance criteria**

- Restart RabbitMQ/client không cần thao tác tay.
- Queue là durable quorum queue và message là persistent.
- Topology argument không tương thích làm readiness fail rõ ràng.
- Unsupported schema vào technical DLQ.
- Missing ready binding route message vào durable recovery queue; missing cả alternate topology tạo `basic.return` và incident.
- Node failover còn majority không làm mất confirmed message; mất majority làm publish không được mark.

#### RF-031 — Outbox claim/lease

**Công việc**

- `FOR UPDATE SKIP LOCKED` batch claim.
- Lease owner/expiry, retry publish backoff.
- Batch size/concurrency bounded.
- Clock abstraction cho deterministic test.

**Acceptance criteria**

- Hai relay không claim cùng row trong cùng lease.
- Crashed lease được relay khác nhận sau expiry.
- Transaction không giữ trong lúc network publish.

#### RF-032 — Publish và mark

**Công việc**

- Bật publisher confirm; publish persistent message với `mandatory=true`.
- Set AMQP `message_id=outbox_id`, `correlation_id=delivery_id`.
- Correlate asynchronous confirm/return với outbox row, giới hạn số publish in-flight.
- Mark published sau positive confirm vào ready hoặc recovery quorum queue; không giả định thứ tự giữa confirm/return callback.
- Channel close đánh dấu mọi in-flight publish là unknown để retry sau lease.
- Persist last error/publish attempts.
- Trace link và outbox lag metric.

**Acceptance criteria**

- Kill sau publish trước mark tạo duplicate signal nhưng không mất message.
- RabbitMQ down/mất quorum làm outbox tăng; API vẫn accepted trong DB safety capacity.
- Negative confirm/channel close giữ row unpublished; recovery consumer reset/recreate outbox cho unroutable message trước khi ACK.
- Recovery tự drain backlog.

#### RF-033 — Outbox reconciler

**Công việc**

- Detect stuck lease, oldest age, delivery thiếu signal.
- Recreate signal bằng unique invariant.
- CLI/admin dry-run.

**Acceptance criteria**

- Fixture invariant lỗi được phát hiện.
- Repair chạy hai lần không tạo effect khác.

**Exit M3**

- Demo: stop RabbitMQ, ingest event, start RabbitMQ, message được route vào quorum queue và outbox được mark sau publisher confirm.

### M4 — Delivery core (5–6 ED)

#### RF-040 — RabbitMQ consumer và bounded pool

**Công việc**

- Consume qua long-lived RabbitMQ consumer với prefetch theo free capacity.
- Global/per-tenant inflight semaphore.
- Context lifecycle và graceful drain.
- `basic.ack`/`basic.nack`/`basic.reject` policy rõ; business retry không requeue nóng.
- ACK được serialize trên đúng channel/delivery tag; reconnect không tái dùng tag cũ.

**Acceptance criteria**

- Goroutine count ổn định dưới load dài.
- Unacked message không vượt prefetch/pool capacity.
- Channel close làm unacked message redeliver và không gây ACK nhầm delivery tag.
- Shutdown không nhận job mới và không ACK job bị hủy.

#### RF-041 — Atomic delivery claim

**Công việc**

- Conditional transition tới `in_flight`.
- Lease dài hơn timeout + persist budget.
- Terminal/stale/not-due message handling.
- Recovery lease expired.

**Acceptance criteria**

- Hai worker chỉ một worker gọi HTTP cho cùng active lease.
- Duplicate broker message cho terminal delivery chỉ ACK.
- Expired lease được reclaim.

#### RF-042 — HTTP transport an toàn

**Công việc**

- Shared transport, granular timeout, connection limits.
- No redirect, response cap, close/drain rules.
- SSRF-aware dialer.
- Error classification.

**Acceptance criteria**

- Test timeout/DNS/reset/TLS/oversized body.
- `httptest` chứng minh connection reuse.
- Private/metadata address bị chặn.
- Không leak response body/goroutine.

#### RF-043 — HMAC signing

**Công việc**

- Canonical bytes và header parser.
- Secret decrypt cache có TTL nhỏ/redaction.
- Stable payload bytes/delivery ID.
- Example verifier SDK/snippet.

**Acceptance criteria**

- Golden vectors Go và language thứ hai nếu có.
- Constant-time verify.
- Fuzz parser không panic.
- Rotation/version test pass.

#### RF-044 — Persist attempt và transition

**Công việc**

- Reserve attempt number và insert row `started` trong transaction ngay trước HTTP.
- Finalize attempt + update delivery + delayed outbox trong transaction sau HTTP.
- Recovery chuyển attempt thuộc lease hết hạn thành `unknown`.
- Unique attempt number, không tái sử dụng sau crash.
- Truncate/redact target response.
- ACK chỉ sau commit.

**Acceptance criteria**

- DB fail sau HTTP không ACK; redelivery hoạt động.
- Crash sau reserve có attempt `unknown` và attempt kế tiếp dùng số mới.
- Crash boundary tests documented.
- Success `2xx` terminal, permanent `4xx` failed.

**Exit M4**

- Demo end-to-end: ingest → outbox → queue → signed webhook → delivery/attempt `succeeded`.

### M5 — Retry, DLQ và replay (5 ED)

#### RF-050 — Retry policy engine

**Công việc**

- Table-driven classification.
- Exponential schedule + full jitter.
- Parse HTTP-date và delta `Retry-After`, clamp.
- Retry budget configurable và deterministic random/clock trong test.

**Acceptance criteria**

- Unit test toàn bộ status class/error.
- No retry cho permanent `4xx`.
- Fuzz `Retry-After` không panic/overflow.

#### RF-051 — Database-backed delayed retry

**Công việc**

- Attempt failure cập nhật `next_attempt_at` và delayed outbox cùng transaction.
- Relay chỉ claim due row.
- Duplicate/early signal kiểm tra DB time.

**Acceptance criteria**

- Không gửi trước due time ngoài tolerance.
- Restart mọi process vẫn giữ schedule.
- Concurrent signal không tăng attempt sai.

#### RF-052 — Business và technical DLQ

**Công việc**

- `dead` khi hết budget.
- Technical DLQ cho invalid envelope/invariant.
- Query/filter/count và alert.
- Không chứa secret/raw payload ngoài policy.

**Acceptance criteria**

- Attempt cuối tạo đúng terminal timestamp/error.
- Poison message không loop vô hạn.
- DLQ metric khớp database.

#### RF-053 — Single replay

**Công việc**

- Tạo delivery generation mới, link `replay_of`.
- Idempotent command và authorization.
- Require `force` cho success.
- Dùng endpoint config/secret active hiện tại.

**Acceptance criteria**

- Lịch sử cũ immutable.
- Double click/retry không tạo hai replay.
- Disabled endpoint trả conflict rõ.

#### RF-054 — Batch replay job

**Công việc**

- Filter time/status/endpoint/event type.
- Dry-run count, hard maximum, cursor checkpoint.
- Async status/progress/cancel.
- Per-tenant concurrency và audit.

**Acceptance criteria**

- Resume sau process restart.
- Không replay ngoài tenant/filter.
- Batch lớn không giữ transaction dài.

**Exit M5**

- Demo: target trả 500 rồi 200; thấy schedule/attempt. Target luôn lỗi đi `dead`, sau đó replay thành công.

### M6 — Protection và production behavior (4–5 ED)

#### RF-060 — Tenant ingest quota

- Token bucket + monthly counter policy.
- `429`, `Retry-After`, quota headers.
- Policy interface cho in-memory MVP và distributed adapter sau.

**Acceptance criteria**

- Burst đúng giới hạn.
- Tenant A không ảnh hưởng quota tenant B.
- Clock/race test pass.

#### RF-061 — Endpoint delivery rate limit

- Per-endpoint bucket.
- Wait không chiếm HTTP slot lâu và không tính attempt.
- Bounded limiter entry/cache eviction.

**Acceptance criteria**

- Measured request rate nằm trong tolerance.
- 10.000 endpoint inactive không gây memory tăng vô hạn.

#### RF-062 — Fair scheduling

- Per-tenant inflight.
- Weighted round-robin/queue sharding strategy.
- Metric throttled/delayed.

**Acceptance criteria**

- Load tenant noisy gấp 100 lần vẫn giữ latency SLO mục tiêu cho tenant nhỏ trong profile công bố.

#### RF-063 — Circuit breaker

- Closed/open/half-open.
- Endpoint scope, threshold/cooldown config.
- Không tính lỗi permanent payload vào breaker.

**Acceptance criteria**

- Timeout storm không chiếm hết connection.
- Half-open chỉ cho số probe định trước.
- State loss/restart không làm sai delivery state.

#### RF-064 — Ordered per endpoint (stretch trước RC)

- Sequence assignment theo ingest commit.
- Advisory lock hoặc shard executor.
- Head-of-line visibility và cancel/replay rule.

**Acceptance criteria**

- Endpoint ordered không có concurrent request.
- Retry event N chặn N+1.
- Endpoint unordered vẫn song song.

Nếu timeline rủi ro, giữ schema/API flag nhưng trả `ORDERING_MODE_NOT_AVAILABLE` và chuyển task sang post-MVP; không giả vờ đã đảm bảo ordering.

### M7 — Observability và operations (4 ED, làm song song M4–M6)

#### RF-070 — Structured logging

- JSON logs, consistent fields và error class.
- Request/trace/event/delivery correlation.
- Redaction tests.

#### RF-071 — OpenTelemetry

- HTTP/DB/RabbitMQ/client spans.
- Propagate hoặc span-link qua outbox.
- Sampling config; error trace ưu tiên.
- Collector local.

#### RF-072 — Prometheus metrics + dashboard

Dashboard tối thiểu:

1. ingest rate/error/p95/p99;
2. outbox pending/oldest;
3. queue ready/unacked/redelivery/publisher confirm/return;
4. delivery success/error/latency;
5. retry/DLQ;
6. worker inflight/rate/circuit;
7. DB pool/latency.

**Acceptance criteria**

- Metric names/labels review cardinality.
- Dashboard có link/filter tới log/trace nếu stack hỗ trợ.
- Smoke/load demo làm graph thay đổi đúng.

#### RF-073 — Health và graceful shutdown

- `/health/live`, `/health/ready`.
- Dependency semantics theo architecture.
- SIGTERM tests cho ba process.

#### RF-074 — Alerts và runbook

- SLO burn-rate, outbox lag, queue lag, DLQ growth, DB saturation.
- Runbook: symptom, impact, check, mitigate, recover, verify, escalate.
- Rebuild queue từ DB và DB restore drill.

**Exit M7**

- Một delivery có thể đi từ API trace/log tới attempt; dashboard cho thấy lag và lỗi; runbook xử lý được RabbitMQ/DB/target failure.

### M8 — Verification, performance và chaos (5 ED)

#### RF-080 — Test matrix hoàn chỉnh

| Layer | Nội dung |
|---|---|
| Unit | retry, signing, transition, quota, circuit, ID/fingerprint |
| Repository integration | transaction, constraints, leases, SKIP LOCKED, pagination |
| Broker integration | publisher confirm/mandatory return/manual ack/redelivery/durable restart/invalid schema |
| Contract | OpenAPI và webhook header/signature golden vectors |
| Race | limiter, worker pool, breaker, caches, shutdown |
| Fuzz | signature/header, JSON input, Retry-After, message envelope |
| E2E | ingest đến success/retry/dead/replay |

#### RF-081 — Load test suite

Profiles:

1. steady ingest 60 events/s, fan-out 3;
2. peak 500 events/s trong 10 phút;
3. slow target 2 giây;
4. 10% target 500;
5. noisy tenant 100×;
6. recovery drain sau RabbitMQ outage;
7. high fan-out 100 endpoint/event.
8. RabbitMQ node failover còn quorum và mất-quorum có kiểm soát.
9. recovery backlog với envelope nhỏ ở các mức 100 nghìn/1 triệu signal.

Thu thập:

- throughput accepted/delivered;
- p50/p95/p99 ingest và first-attempt latency;
- queue/outbox lag;
- CPU/RSS/goroutine/GC;
- DB TPS, connection wait, slow query;
- RabbitMQ confirm latency, ready/unacked, consumer utilization, disk I/O và leader election;
- outbound connection;
- duplicate observed;
- time drain backlog.

#### RF-082 — Profiling và tuning

Quy trình:

1. ghi baseline và hardware/container limits;
2. capture CPU/heap/block/mutex/goroutine profile;
3. chọn bottleneck lớn nhất;
4. thay đúng một nhóm biến;
5. chạy lại cùng profile;
6. ghi trade-off và regression test.

Không công bố con số thiếu workload, payload, fan-out, duration, concurrency và phần cứng.

#### RF-083 — Failure/chaos scenarios

| Scenario | Expected |
|---|---|
| Kill worker sau target call trước ACK | có thể duplicate; cuối cùng terminal, không mất |
| Restart RabbitMQ lúc relay publish/đợi confirm | outbox giữ record, recovery publish; duplicate được xử lý idempotent |
| PostgreSQL unavailable | API not ready, worker không ACK |
| Target 429 + Retry-After | retry không sớm hơn policy |
| Target timeout 30s | bounded timeout, circuit mở |
| Tenant 100× traffic | quota/fairness bảo vệ tenant khác |
| SIGTERM còn inflight | drain trong grace; phần còn lại redeliver |
| Duplicate outbox publish | một logical transition an toàn |
| Rotate secret còn retry cũ | retry dùng secret snapshot |
| DB disk pressure giả lập | alert và stop accepting an toàn |

Mỗi scenario có script, expected timeline, metric/log cần xem và cleanup.

#### RF-084 — Security verification

- Cross-tenant test toàn API/repository.
- SSRF test IP/DNS/redirect.
- API key/secret redaction.
- Dependency/container/secret scan.
- Payload/response retention test.
- Threat model review.

**Exit M8**

- Performance report có baseline và ít nhất một optimization có số liệu.
- Tất cả failure scenario pass hoặc có known limitation rõ.
- Không có race/critical security finding mở.

### M9 — Release và portfolio polish (3–4 ED)

#### RF-090 — README

Trong 2 màn hình đầu phải có:

- bài toán;
- architecture diagram;
- quickstart < 5 phút;
- delivery guarantee;
- sample curl và webhook verification;
- link dashboard/demo;
- benchmark summary có hardware;
- trade-off/non-goals.

#### RF-091 — Demo dashboard nghiệp vụ

Scope read-only:

- event list/detail;
- delivery timeline/attempt;
- filter failed/dead;
- replay action có confirm;
- trạng thái endpoint.

Không để UI làm trễ reliability core; có thể dùng server-rendered page tối giản.

#### RF-092 — Release candidate

- Semantic version `v0.1.0`.
- Reproducible container image/SBOM.
- Migration compatibility test.
- Clean environment install test.
- Changelog và known limitations.

#### RF-093 — Video/demo script 3–5 phút

Flow:

1. start stack;
2. ingest signed event;
3. chứng minh idempotency;
4. target fail → retry → success;
5. target dead → replay;
6. RabbitMQ outage → outbox recovery;
7. dashboard/trace;
8. delivery semantics/trade-off.

## 6. Test plan theo requirement

### 6.1 Traceability từ requirement tới implementation

| Requirement sản phẩm | Thành phần chính | Ticket | Bằng chứng nghiệm thu |
|---|---|---|---|
| Nhận nhanh, không chờ delivery | API transaction + outbox | RF-022, RF-023 | API trả 202 trước HTTP target; latency report |
| Không mất event khi server/broker lỗi | PostgreSQL + outbox + reconciler | RF-031–033 | RabbitMQ outage/kill relay test |
| Retry `5xx`, `429`, timeout | retry engine + delayed outbox | RF-050, RF-051 | policy table + E2E retry |
| Không retry phần lớn `4xx` | classifier/state machine | RF-044, RF-050 | table-driven tests |
| Replay thủ công | replay generation/job | RF-053, RF-054 | immutable history + idempotency test |
| Limit từng endpoint | endpoint token bucket | RF-061 | measured rate test |
| HMAC signature | stored stable body + signing | RF-043 | golden vector + contract test |
| Xem lịch sử và nguyên nhân | event/delivery/attempt query | RF-024, RF-044 | API/E2E query |
| Cô lập tenant/quota | tenant context/FK/quota/fairness | RF-020, RF-060, RF-062 | cross-tenant + noisy-neighbor test |
| Dashboard latency/error/lag | OTel/Prometheus/Grafana | RF-070–074 | dashboard screenshot/smoke |

### 6.2 State transition test table

| From | Input | To | Attempt tăng? | Outbox mới? |
|---|---|---|---:|---:|
| pending | claim | in_flight | không | không |
| in_flight | reserve HTTP attempt | in_flight | có, tạo `started` | không |
| in_flight | 2xx | succeeded | không, finalize `finished` | không |
| in_flight | permanent 4xx | failed | không, finalize `finished` | không |
| in_flight | retryable, còn budget | retry_scheduled | không, finalize `finished` | có, delayed |
| in_flight | retryable, hết budget | dead | không, finalize `finished` | không |
| retry_scheduled | due claim | in_flight | không | không |
| in_flight | lease expired | retry_scheduled/reclaim | attempt `started` thành `unknown` | có/re-signal |
| terminal | replay | new pending delivery | reset ở record mới | có |

Mỗi transition test cả happy, duplicate command, stale `state_version` và DB rollback.

### 6.3 Idempotency test matrix

| Trường hợp | Kết quả |
|---|---|
| cùng tenant/key/body tuần tự | cùng event ID |
| cùng tenant/key/body concurrent | một event |
| cùng tenant/key, body khác | 409 |
| tenant khác, key giống | hai event |
| duplicate outbox message | không double terminal transition |
| duplicate queue delivery khi in-flight | chỉ active lease gọi HTTP |
| replay request lặp cùng key | một replay generation |

### 6.4 Performance gates cho RC

Gates được áp trên môi trường benchmark đã mô tả, không biến design target thành tuyên bố không đo:

- p99 ingest < 200 ms tại workload baseline.
- ≥95% first attempt start < 3 s khi target nhanh/dependencies healthy.
- Error ingest ngoài injected failure < 0,1%.
- Không mất accepted event sau test restart/kill.
- RSS/goroutine không tăng tuyến tính trong soak test 60 phút.
- Noisy tenant không làm tenant chuẩn vượt latency threshold đã chốt.
- Backlog sau outage 10 phút drain trong target recovery window đã chốt.

## 7. CI/CD và môi trường

### 7.1 Pull request

- AI-agent preflight: RTK available; GitNexus index fresh; graph impact evidence có trong handoff;
- format/lint;
- unit + short race suite;
- PostgreSQL/RabbitMQ integration;
- OpenAPI diff;
- generated code và dependency/decision-log diff;
- migration up/down/up;
- security scan;
- container build.

### 7.2 Nightly

- full race;
- fuzz với time budget;
- E2E/chaos subset;
- dependency scan;
- benchmark trend, chỉ cảnh báo regression có ý nghĩa thống kê.

### 7.3 Release

1. tag immutable;
2. build/sign image và SBOM;
3. migration compatibility;
4. deploy staging;
5. smoke + canary load;
6. deploy production canary;
7. monitor SLO/error/lag;
8. progressive rollout;
9. verify và annotate release.

### 7.4 Migration policy

- Expand/contract; app version N và N-1 cùng chạy được trong rolling window.
- Thêm nullable/default-safe column trước; backfill bounded batch; enforce constraint sau.
- Không rename/drop column cùng release code ngừng dùng.
- Index lớn tạo concurrent ở production.
- Mỗi destructive retention action có dry-run/backup/metric.

## 8. Work breakdown theo file/deliverable

```text
relayforge/
├── AGENTS.md
├── .gitnexusrc
├── cmd/{api,outbox-relay,worker}/
├── internal/
│   ├── auth/
│   ├── tenant/
│   ├── application/
│   ├── endpoint/
│   ├── event/
│   ├── delivery/
│   ├── outbox/
│   ├── queue/
│   ├── signing/
│   ├── retry/
│   ├── ratelimit/
│   ├── circuitbreaker/
│   ├── httpclient/
│   ├── observability/
│   └── platform/
├── api/openapi.yaml
├── migrations/
├── deploy/
│   ├── docker-compose.yaml
│   └── kubernetes/             # sau MVP core
├── docs/
│   ├── architecture.md
│   ├── implementation-plan.md
│   ├── agent-task-backlog.md
│   ├── ai-agent-tooling.md
│   ├── technology-decisions.md
│   ├── product-decisions.md
│   ├── delivery-semantics.md
│   ├── capacity-planning.md
│   ├── failure-modes.md
│   ├── performance-report.md
│   ├── threat-model.md
│   ├── runbook.md
│   └── adr/
├── tests/
│   ├── integration/
│   ├── e2e/
│   ├── chaos/
│   └── load/
├── dashboards/
├── scripts/                    # repeatable smoke/chaos only
├── Makefile
└── README.md
```

## 9. Rủi ro và phương án giảm thiểu

| Rủi ro | Khả năng | Tác động | Giảm thiểu | Trigger |
|---|---|---|---|---|
| Scope UI/K8s làm trễ reliability | cao | cao | core milestones trước, stretch rõ | M4 trễ > 3 ngày |
| Delivery attempt table tăng quá nhanh | cao | cao | retention, partition, load data | >20% DB growth budget |
| DB thành bottleneck do fan-out transaction | vừa | cao | batch insert, payload single-copy, measure | p99 transaction > target |
| Duplicate gây hiểu nhầm product | cao | cao | contract/header/docs/demo | support issue duplicate |
| Slow endpoint làm cạn worker | cao | cao | timeout, bounded pool, per-host limit/circuit | inflight >80% kéo dài |
| Tenant noisy phá SLO | vừa | cao | quota, per-tenant inflight/fair queue | latency tenant nhỏ tăng |
| Rate limit memory sai khi nhiều replica | cao | vừa | ghi rõ single-node; sticky/Redis trước HA | deploy worker >1 |
| Secret/payload leak log | vừa | rất cao | deny-by-default log, tests/scans | security test fail |
| SSRF qua endpoint URL | vừa | rất cao | scheme/IP/DNS/redirect/egress guard | private IP connect test |
| Ordered mode head-of-line | cao | vừa | opt-in, visibility, cancel/replay rule | blocked age > SLO |
| Outbox scan/index degradation | vừa | cao | partial index, batch, archive published rows | outbox query p95 tăng |
| Retry storm sau outage | cao | cao | full jitter, circuit, recovery ramp | recovery outbound spike |
| RTK truncation che diagnostic | thấp | vừa | raw rerun có mục tiêu, artifact CI đầy đủ | output bị cắt ở vùng lỗi |
| GitNexus index stale/thiếu edge | vừa | vừa | status/analyze + source/rg/compiler/test verify | graph và build/test mâu thuẫn |
| AI tool setup sửa global config hoặc sinh file ngoài scope | vừa | cao | owner approval, read-only MCP, `indexOnly`, 5-file gate | unexpected workspace diff |
| GitNexus bị dùng trong commercial context thiếu license | vừa | rất cao | PolyForm noncommercial gate; legal/commercial license trước onboarding | project chuyển khỏi portfolio/noncommercial |

## 10. Scope cut nếu thiếu thời gian

Giữ bằng mọi giá:

- ingest transaction + idempotency;
- outbox + RabbitMQ publisher confirms/quorum queues;
- bounded worker + HTTP signing;
- retry/DLQ/replay;
- tenant isolation;
- metrics/log + failure demo;
- test race/integration/load baseline.

Cắt theo thứ tự:

1. Kubernetes manifests production-grade.
2. UI phong phú.
3. Distributed limiter bằng Redis; giữ single-worker/sticky limitation.
4. `ordered_per_endpoint`; document là post-MVP.
5. Automatic monthly partition management nếu benchmark chưa cần.
6. Batch replay UI; giữ API/job.

Không được cắt bằng cách thay durability/idempotency bằng in-memory shortcut.

## 11. Checklist release `v0.1.0`

### Product/API

- [ ] OpenAPI validate và example chạy được.
- [ ] Auth/scope/idempotency/pagination nhất quán.
- [ ] Replay có audit và guard.
- [ ] Limit/retention/semantics hiển thị rõ.

### Reliability

- [ ] Accepted event sống qua API/RabbitMQ/worker restart.
- [ ] Duplicate boundary test pass.
- [ ] Retry/Retry-After/DLQ pass.
- [ ] Reconciler dry-run và repair pass.
- [ ] Graceful shutdown pass.

### Security

- [ ] Cross-tenant suite pass.
- [ ] SSRF suite pass.
- [ ] API key/secret/payload redaction pass.
- [ ] Secret rotation pass.
- [ ] No critical scan finding.

### Operations

- [ ] Dashboard import được.
- [ ] Alert rule validate.
- [ ] Runbook RabbitMQ/DB/endpoint/DLQ.
- [ ] Backup restore/rebuild queue được diễn tập.
- [ ] SLO và error budget query hoạt động.

### Performance

- [ ] Workload/hardware/config ghi rõ.
- [ ] Baseline và tuned result reproducible.
- [ ] Soak không leak.
- [ ] Race/fuzz/chaos suite có report.

### Portfolio

- [ ] Quickstart sạch dưới 5 phút.
- [ ] Diagram và ADR link đúng.
- [ ] Mọi thư viện/runtime/kiến trúc chính có rationale, alternatives và revisit trigger.
- [ ] AI-agent workflow chứng minh RTK/GitNexus preflight, context budget, impact check và fallback.
- [ ] Video/demo script không phụ thuộc thao tác ẩn.
- [ ] Known limitations trung thực.

## 12. Công việc ngay tiếp theo

Thứ tự bắt đầu đề xuất:

1. Review và approve architecture.
2. Trả lời product questions; tạo `product-decisions.md`.
3. Viết ADR-001, 002, 003, 009 trước vì chúng khóa schema/semantics.
4. Viết OpenAPI skeleton và migration v1 song song.
5. Scaffold ba binary + Compose + CI.
6. Hoàn thành vertical slice ingest trước khi thêm queue.

Checkpoint đầu tiên sau 5 ngày phải chứng minh được: clean checkout → start stack → migrate → tạo tenant/key/application/endpoint → ingest idempotent → query event/delivery/outbox. Nếu checkpoint này chưa đạt, không bắt đầu Redis, Kubernetes, dashboard UI hoặc ordered mode.
