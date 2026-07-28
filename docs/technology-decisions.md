# RelayForge — Decision policy và lựa chọn công nghệ

| Thuộc tính | Giá trị |
|---|---|
| Trạng thái | Accepted |
| Ngày review | 2026-07-28 |
| Phạm vi | Kiến trúc, protocol, runtime, thư viện, công cụ và phương pháp |
| Tài liệu liên quan | [architecture.md](./architecture.md), [implementation-plan.md](./implementation-plan.md), [ai-agent-tooling.md](./ai-agent-tooling.md) |

## 1. Mục đích

Tài liệu này trả lời bốn câu hỏi cho mọi lựa chọn quan trọng:

1. Chúng ta chọn gì?
2. Vì sao lựa chọn này phù hợp với requirement và constraint hiện tại?
3. Vì sao không chọn các phương án phổ biến khác?
4. Khi nào phải xem xét lại?

Một dependency hoặc pattern không được đưa vào code chỉ vì “phổ biến”, “nhanh” hoặc “best practice”. Quyết định phải gắn với access pattern, failure mode, capacity target, kỹ năng vận hành và bằng chứng test/benchmark của RelayForge.

## 2. Khi nào bắt buộc tạo decision record

Phải tạo ADR mới hoặc cập nhật decision entry trước khi merge nếu thay đổi:

- delivery semantics, consistency, idempotency hoặc ordering;
- transaction/ACK boundary;
- database, broker, cache, external service hoặc network protocol;
- tenant isolation, authentication, encryption hoặc secret handling;
- public API, webhook contract hoặc persisted schema;
- process/module boundary hoặc deployment topology;
- concurrency, retry, rate-limit, circuit-breaker strategy;
- library runtime mới trong `go.mod`;
- code generator, migration, test, build hoặc deployment tool mới;
- retention, partitioning, backup hoặc disaster recovery;
- SLI/SLO hay metric cardinality policy.

Không cần ADR riêng cho:

- patch upgrade không đổi behavior/public API;
- refactor nội bộ không đổi dependency direction hoặc contract;
- test helper nhỏ không thêm runtime dependency;
- bug fix đưa behavior về đúng ADR đã accepted.

Các thay đổi này vẫn phải có lý do trong pull request.

## 3. Cấu trúc bắt buộc của một ADR

Mỗi ADR phải có:

```text
Title
Status: Proposed | Accepted | Superseded | Rejected
Date
Owners

Context
Decision drivers / constraints
Options considered
Decision
Why this option
Why not the alternatives
Positive consequences
Negative consequences / accepted debt
Failure modes and operational impact
Security and tenant-isolation impact
Validation evidence
Rollout and rollback
Revisit triggers
References
```

Không dùng câu “X nhanh hơn” nếu thiếu workload và số đo. Không dùng câu “X scalable hơn” nếu không nói scale theo dimension nào, giới hạn nào và operational cost nào.

## 4. Tiêu chí đánh giá

Mỗi phương án được đánh giá theo thứ tự ưu tiên:

| Tiêu chí | Mức ưu tiên | Câu hỏi |
|---|---:|---|
| Correctness và durability | 5 | Có giữ contract khi crash, timeout, duplicate và partial failure không? |
| Security và isolation | 5 | Có tạo đường leak secret/data hoặc cross-tenant không? |
| Operability | 5 | Có metric, recovery, backup, upgrade và runbook rõ không? |
| Testability | 4 | Có test deterministic và inject failure được không? |
| Simplicity | 4 | Team có thể hiểu, debug và vận hành mà không cần hệ sinh thái quá lớn không? |
| Performance | 3 | Có đạt workload đã công bố với headroom không? |
| Ecosystem/maintenance | 3 | Dự án có maintainer, release policy và security response đáng tin không? |
| Portability | 2 | Chi phí thay thế vendor/protocol là bao nhiêu? |
| Direct cost | 2 | Chi phí hạ tầng và engineering có hợp giai đoạn không? |

Điểm số chỉ hỗ trợ thảo luận; một phương án vi phạm correctness/security không được chọn dù tổng điểm cao.

## 5. Chính sách dependency và version

### 5.1 Chấp nhận dependency

Trước khi thêm dependency cần kiểm tra:

- repository/maintainer chính thức;
- license tương thích;
- stable major version và release cadence;
- Go version/runtime compatibility;
- security history và cách báo lỗ hổng;
- transitive dependency count;
- API có hỗ trợ `context.Context`, timeout và graceful shutdown khi cần;
- concurrency/thread-safety contract;
- observability hook;
- hành vi khi reconnect/partial failure;
- khả năng thay bằng adapter nội bộ;
- benchmark hoặc proof-of-concept nếu nằm trên hot path.

### 5.2 Pin version

- Go runtime pin `go`/`toolchain` directive và container image digest.
- Go module pin qua `go.mod`/`go.sum`; không dùng branch hoặc pseudo-version nếu không có ADR.
- Tool Go pin bằng `go tool` directive khi phù hợp.
- Container pin version + digest trong release; không dùng `latest`.
- CI kiểm tra generated code không drift.
- Upgrade major version cần decision review; patch/minor cần changelog, test và security review.

### 5.3 Chính sách thay thế

Package domain chỉ phụ thuộc interface do phía tiêu thụ định nghĩa. Adapter PostgreSQL, RabbitMQ, clock, crypto/KMS và telemetry nằm ngoài domain. Mục tiêu không phải “broker/database agnostic” tuyệt đối; mục tiêu là cô lập failure/API của dependency để thay thế có boundary rõ.

## 6. Decision catalog tổng quan

| ID | Quyết định | Trạng thái | Nơi giải thích chính |
|---|---|---|---|
| ADR-001 | Modular monolith, ba process deployable | Accepted | Architecture §4 |
| ADR-002 | PostgreSQL source of truth + transactional outbox | Accepted | Architecture §5.1–5.2 |
| ADR-003 | At-least-once, không tuyên bố exactly-once HTTP | Accepted | Architecture §6 |
| ADR-004 | RabbitMQ quorum queues thay vì Kafka/NATS | Accepted | Architecture §3.1, §10 |
| ADR-005 | Database-backed delayed retry | Accepted | Architecture §5.4 |
| ADR-006 | Unordered mặc định, ordered per endpoint opt-in | Proposed | Architecture §11 |
| ADR-007 | Retry taxonomy + business DLQ trong PostgreSQL | Accepted | Architecture §8, §10.3 |
| ADR-008 | Shared schema multi-tenancy với tenant-aware constraints | Accepted | Architecture §9.2 |
| ADR-009 | Immutable webhook body + HMAC-SHA256 | Accepted | Architecture §6.3, §14 |
| ADR-010 | Secret version snapshot và envelope encryption | Accepted | Architecture §5.6 |
| ADR-011 | Partition attempts theo tháng khi metric kích hoạt | Proposed | Architecture §9, §19 |
| ADR-012 | HTTPS + SSRF-aware dialer, no redirect | Accepted | Architecture §14.2 |
| TDR-001 | Go 1.26, current supported patch | Accepted | §7.1 |
| TDR-002 | PostgreSQL 18 | Accepted | §7.2 |
| TDR-003 | `net/http` ServeMux | Accepted | §7.3 |
| TDR-004 | `oapi-codegen/v2` | Accepted | §7.4 |
| TDR-005 | `pgx/v5` + `pgxpool` | Accepted | §7.5 |
| TDR-006 | `sqlc` cho static SQL | Accepted | §7.6 |
| TDR-007 | `goose/v3` cho migration | Accepted | §7.7 |
| TDR-008 | `rabbitmq/amqp091-go` | Accepted with mitigation | §7.8 |
| TDR-009 | UUIDv7 + `google/uuid` | Accepted | §7.9 |
| TDR-010 | Standard `encoding/json` | Accepted | §7.10 |
| TDR-011 | Standard `log/slog` | Accepted | §7.11 |
| TDR-012 | OpenTelemetry trace + metrics qua OTLP | Accepted | §7.12 |
| TDR-013 | `x/time/rate` cho limiter local | Accepted for MVP | §7.13 |
| TDR-014 | Retry/circuit breaker tự triển khai | Accepted | §7.14 |
| TDR-015 | Standard crypto + KMS adapter | Accepted | §7.15 |
| TDR-016 | Constructor injection, không DI framework | Accepted | §7.16 |
| TDR-017 | Explicit typed env config | Accepted | §7.17 |
| TDR-018 | Standard test + real dependencies + k6 | Accepted | §7.18 |
| TDR-019 | `gofmt`/`go vet`/`golangci-lint`/`govulncheck` | Accepted | §7.19 |
| TDR-020 | RTK cho command-output compression của AI agent | Accepted with guardrails | §7.20 |
| TDR-021 | GitNexus cho code graph/context/impact của AI agent | Accepted for noncommercial work; commercial license gate | §7.21 |

## 7. Lựa chọn runtime và thư viện

### 7.1 TDR-001 — Go 1.26, current patch

**Chọn**

- Go `1.26.x`; tại thời điểm review là Go `1.26.5`.
- `go` directive khóa language version; `toolchain` và CI/container pin patch release.

**Lý do**

- Đây là stable release hiện tại và đang nhận security fix.
- Dự án cần concurrency, race detector, fuzzing, profiling và strong standard library.
- Go tạo static binary, startup nhanh và memory profile phù hợp API/worker I/O-bound.
- Chọn current patch tránh giữ các lỗi bảo mật đã được sửa trong `net/http`, `crypto/tls` hoặc runtime.

**Không chọn**

- Go cũ hơn: không có lợi ích compatibility vì project mới.
- Rust: kiểm soát memory tốt hơn nhưng tăng thời gian delivery và độ phức tạp async/runtime cho portfolio này.
- Java/Kotlin: ecosystem mạnh nhưng không phục vụ mục tiêu thể hiện senior Go.

**Chi phí chấp nhận**

- GC vẫn cần đo dưới payload/concurrency cao.
- Upgrade minor Go có thể đổi performance/runtime behavior; phải chạy race, benchmark và soak test.

**Revisit khi**

- Một dependency chính chưa hỗ trợ Go release mới.
- Regression compiler/runtime được chứng minh bằng benchmark/reproducer.

Tham chiếu: [Go release history](https://go.dev/doc/devel/release).

### 7.2 TDR-002 — PostgreSQL 18

**Chọn**

- PostgreSQL 18, luôn chạy current minor; tại thời điểm review là 18.4.
- Một primary source of truth cho tenant/application/event/delivery/attempt/outbox/audit.

**Lý do**

- ACID transaction cho event + deliveries + outbox là invariant trung tâm.
- `FOR UPDATE SKIP LOCKED`, partial index, JSONB, native UUID, declarative partitioning và PITR phù hợp access pattern.
- Version 18 còn support dài và có native UUIDv7.
- Một database giảm distributed transaction và operational surface.

**Không chọn**

- MongoDB/DynamoDB: không mang lợi ích đủ lớn để đổi lấy transaction/query/index complexity.
- Cassandra/Scylla: write throughput lớn nhưng không phù hợp transaction và query operational ở MVP.
- Redis làm source of truth: durability/query/audit không phù hợp.

**Chi phí chấp nhận**

- Fan-out transaction và attempt volume có thể tạo write bottleneck.
- Cần vacuum, partition/retention, pool budgeting và backup restore drill.

**Revisit khi**

- Sustained write/load test vượt capacity vertical/partitioned Postgres.
- Tenant lớn cần isolation/shard vật lý.

Tham chiếu: [PostgreSQL versioning policy](https://www.postgresql.org/support/versioning/), [PostgreSQL partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html).

### 7.3 TDR-003 — Standard `net/http` và `http.ServeMux`

**Chọn**

- `net/http` server/client và Go 1.22+ method-aware routing patterns.
- Middleware là `func(http.Handler) http.Handler`.

**Lý do**

- API surface nhỏ, không cần framework MVC.
- Ít dependency, behavior timeout/cancellation/transport rõ và dễ profile.
- Cùng abstraction cho inbound API, webhook client, health và test `httptest`.
- OpenAPI generator đã hỗ trợ `std-http-server`.

**Không chọn**

- Gin/Echo/Fiber: thêm framework types và middleware ecosystem nhưng không giải quyết requirement cốt lõi.
- Chi: tốt và nhẹ, nhưng ServeMux hiện đáp ứng route pattern cần thiết; chỉ thêm Chi nếu grouping/middleware ergonomics thực sự gây maintenance cost.

**Chi phí chấp nhận**

- Phải tự chuẩn hóa error middleware, request ID, recovery và response writer.
- Không có validation/auth tự động.

**Revisit khi**

- Route count/middleware composition trở nên khó đọc hoặc generator std-http thiếu feature blocking.

Tham chiếu: [Go 1.22 routing changes](https://go.dev/doc/go1.22), [`net/http`](https://pkg.go.dev/net/http).

### 7.4 TDR-004 — OpenAPI 3.0 + `oapi-codegen/v2`

**Chọn**

- Contract-first `api/openapi.yaml`.
- `github.com/oapi-codegen/oapi-codegen/v2` với `std-http-server`, `strict-server`, models và pinned generator.
- Request validation middleware; domain validation vẫn nằm ở use case/domain.

**Lý do**

- Compile-time request/response types giảm drift giữa docs và handler.
- Strict interface buộc handler trả status/body đã mô hình hóa.
- Generated code tương đối idiomatic và không chiếm domain layer.
- Generator hỗ trợ standard `net/http`.

**Không chọn**

- Handwritten DTO/router: dễ drift và thiếu breaking-change gate.
- Swagger annotations từ code: contract bị phân tán trong implementation.
- Full framework generator: tạo abstraction/code quá lớn.

**Chi phí chấp nhận**

- OpenAPI 3.1 chưa phải đường stable của tool; chọn 3.0.
- Generated code phải pin và kiểm tra diff; security validation không tự sinh hoàn chỉnh.

**Revisit khi**

- Cần OpenAPI 3.1 feature blocking hoặc generator tạo breaking/incorrect code.

Tham chiếu: [`oapi-codegen`](https://github.com/oapi-codegen/oapi-codegen).

### 7.5 TDR-005 — `pgx/v5` + `pgxpool`

**Chọn**

- Native `github.com/jackc/pgx/v5` API và `pgxpool`.
- Không đi qua `database/sql` trừ khi một integration bắt buộc.

**Lý do**

- RelayForge chỉ hỗ trợ PostgreSQL.
- pgx expose PostgreSQL-specific type, batch, COPY, tracing và pool trực tiếp.
- Transaction, `SKIP LOCKED`, batch fan-out và typed UUID/JSON phù hợp pgx.
- Stable major v5 và support policy bám các Go/PostgreSQL version đang support.

**Không chọn**

- `lib/pq`: maintenance mode và thiếu pgx feature.
- ORM như GORM/Ent: hidden query/N+1 và abstraction khó kiểm soát ở lease/outbox/state transition.
- `database/sql`: portability không có giá trị khi schema/query dùng PostgreSQL feature.

**Chi phí chấp nhận**

- Repository bị PostgreSQL-specific.
- Phải quản lý pool budget theo tổng replica và hiểu prepared statement/PgBouncer mode.

**Revisit khi**

- Một library bắt buộc `database/sql` hoặc hạ tầng chuyển database.

Tham chiếu: [`pgx`](https://github.com/jackc/pgx).

### 7.6 TDR-006 — `sqlc` cho static SQL, handwritten pgx cho query động có kiểm soát

**Chọn**

- `sqlc` generate typed Go cho CRUD, claim, transition và fixed report query.
- Dynamic filter query hiếm dùng handwritten pgx trong repository, với allowlisted clause; không nối raw user input.

**Lý do**

- SQL vẫn nhìn thấy và review được.
- Compile-time type mapping giảm scan/argument error.
- Hỗ trợ `pgx/v5`.
- Không che transaction boundary như ORM.

**Không chọn**

- ORM: không phù hợp query lease/partial index/partition.
- Chỉ handwritten SQL: linh hoạt nhưng tăng lỗi scan/type và duplicate boilerplate.
- Query builder cho mọi query: mất tính minh bạch mà vẫn không có compile-time schema check.

**Chi phí chấp nhận**

- Generated code và schema/query cần regenerate trong CI.
- Dynamic query vẫn cần integration test/EXPLAIN.
- Không expose generated types ra domain/API.

**Revisit khi**

- sqlc không biểu diễn được phần lớn query quan trọng hoặc generated code làm transaction orchestration khó hơn.

Tham chiếu: [sqlc với pgx/v5](https://docs.sqlc.dev/en/latest/howto/generate.html).

### 7.7 TDR-007 — `goose/v3` và SQL-first migrations

**Chọn**

- `github.com/pressly/goose/v3`.
- Migration ưu tiên SQL, chạy bằng job/command riêng trước rollout.
- Expand/contract; app không tự migrate khi nhiều replica start.

**Lý do**

- CLI và library nhỏ, hỗ trợ transactional SQL migration và validation.
- SQL migration dễ review cùng schema PostgreSQL.
- Có thể embed để tạo migration binary nhưng quyền chạy vẫn tách khỏi app.

**Không chọn**

- Auto-migrate của ORM: khó kiểm soát lock/destructive change.
- Flyway/Liquibase: tốt nhưng thêm JVM/toolchain không cần thiết.
- Raw shell `psql`: thiếu version ledger/validation chuẩn.

**Chi phí chấp nhận**

- PostgreSQL operation không hỗ trợ transaction phải annotate và có runbook riêng.
- Down migration production không phải luôn an toàn; rollback chính là forward corrective migration.

**Revisit khi**

- Quy mô team cần schema change platform/approval workflow chuyên dụng.

Tham chiếu: [`goose`](https://github.com/pressly/goose).

### 7.8 TDR-008 — `rabbitmq/amqp091-go`

**Chọn**

- `github.com/rabbitmq/amqp091-go`, stable v1 line, cho AMQP 0-9-1.
- Wrapper nội bộ quản lý connection/channel, topology, confirm, return, consumer ACK và reconnect.

**Lý do**

- Được RabbitMQ core team maintain.
- API bám trực tiếp AMQP 0-9-1 và hỗ trợ publisher confirm, mandatory return, QoS, manual ack.
- Mature codebase và tương thích hai Go release series gần nhất.

**Không chọn**

- `streadway/amqp`: upstream cũ đã chuyển sang client do RabbitMQ team maintain.
- AMQP 1.0 Go client: protocol/client mới hơn nhưng ecosystem và example cho RabbitMQ work queue hiện ít mature hơn.
- Community reconnect wrapper: che failure semantics; RelayForge cần explicit reconnect/readiness/unknown publish handling.

**Giới hạn bắt buộc xử lý**

- Library không tự hứa automatic recovery; connection supervisor thuộc RelayForge.
- Delivery tag scoped theo channel; ACK phải qua đúng channel owner.
- Library dùng Go channel riêng cho `basic.return` và publisher confirm nên không đảm bảo thứ tự quan sát giữa hai event, dù broker protocol có ordering.
- Không được mark outbox chỉ dựa vào socket write.

**Mitigation return/confirm**

- Topology có alternate unroutable exchange/queue durable để mọi publish được route tới ready queue hoặc recovery queue.
- Vẫn bật `mandatory` và thu `basic.return` làm incident signal.
- Positive confirm cho biết broker đã nhận message vào queue route; recovery consumer/reconciler xử lý alternate queue.
- Confirm/return/channel close được correlate với publish sequence và outbox ID; late return sau confirm tạo alert + reconciliation, không làm mất logical delivery vì PostgreSQL là source of truth.
- Integration test bắt buộc cover missing binding, channel close và reconnect.

**Revisit khi**

- AMQP 1.0 client đạt maturity/feature parity cần thiết.
- Return/confirm limitation tạo production incident không thể giảm bằng topology/reconciler.

Tham chiếu: [`rabbitmq/amqp091-go`](https://github.com/rabbitmq/amqp091-go), [RabbitMQ publisher confirms](https://www.rabbitmq.com/docs/confirms).

### 7.9 TDR-009 — UUIDv7 + `google/uuid`

**Chọn**

- UUIDv7 lưu native PostgreSQL `uuid`.
- Application tạo ID bằng `github.com/google/uuid.NewV7()` trước transaction.
- Public resource dùng typed prefix, ví dụ `evt_<uuid>`, `dlv_<uuid>`; prefix không lưu trong DB.

**Lý do**

- Time-ordered giúp B-tree locality tốt hơn UUIDv4.
- ID có thể tạo trước insert để tạo immutable webhook body/outbox.
- PostgreSQL native UUID 16 byte và version 18 hỗ trợ UUIDv7.
- Prefix chống nhầm resource type ở API/log.

**Không chọn**

- Auto-increment: dễ enumeration, khó tạo trước transaction và khó shard.
- UUIDv4: đơn giản nhưng random index locality kém hơn.
- ULID text: đẹp/ngắn hơn nhưng native PostgreSQL UUID/index/driver integration tốt hơn.

**Chi phí chấp nhận**

- UUIDv7 chứa timestamp gần đúng; ID không được xem là secret.
- Public string dài hơn ULID-prefixed example.
- Auth luôn kiểm tra tenant; không dựa vào tính khó đoán của ID.

**Revisit khi**

- Benchmark chứng minh UUID index không phải vấn đề hoặc product yêu cầu compact ID.

Tham chiếu: [PostgreSQL UUID type/functions](https://www.postgresql.org/docs/current/functions-uuid.html), [`google/uuid`](https://pkg.go.dev/github.com/google/uuid).

### 7.10 TDR-010 — Standard `encoding/json`

**Chọn**

- `encoding/json` cho API/envelope.
- Giữ `json.RawMessage` của `data`, tạo webhook body một lần và lưu `bytea`.

**Lý do**

- Standard behavior, ít dependency, tích hợp OpenAPI-generated structs.
- JSON encoding chưa được chứng minh là bottleneck.
- Correctness và byte stability quan trọng hơn microbenchmark.

**Không chọn**

- sonic/jsoniter/bytedance JSON: có thể nhanh hơn nhưng thêm compatibility/security risk; chưa có profile chứng minh nhu cầu.
- Re-marshal `jsonb` mỗi attempt: có thể thay byte/signature.

**Chi phí chấp nhận**

- Allocation/throughput có thể kém thư viện specialized.

**Revisit khi**

- CPU profile cho thấy JSON chiếm tỷ trọng đáng kể và candidate pass compatibility/fuzz/golden tests.

### 7.11 TDR-011 — Standard `log/slog`

**Chọn**

- `log/slog` JSON handler với wrapper redaction/correlation nhỏ.
- Log records có trace/request/tenant/event/delivery IDs; không log payload/secret mặc định.

**Lý do**

- Structured logging trong standard library, context-aware và có handler abstraction.
- Giảm dependency và tránh nhiều logging facade.
- Đủ performance cho workload ban đầu; benchmark hot log path nếu cần.

**Không chọn**

- Zap/Zerolog: rất tốt cho throughput, nhưng chưa có requirement/profile bắt buộc.
- OpenTelemetry logs: Go logs signal chưa stable bằng trace/metrics.

**Chi phí chấp nhận**

- Cần custom handler/wrapper cho redaction và trace correlation.

**Revisit khi**

- Logging CPU/allocation vượt budget hoặc backend cần handler feature không thể thêm nhỏ gọn.

Tham chiếu: [Go structured logging with `slog`](https://go.dev/blog/slog).

### 7.12 TDR-012 — OpenTelemetry trace và metrics qua OTLP

**Chọn**

- OpenTelemetry Go API/SDK.
- `otelhttp` cho inbound/outbound HTTP; custom span cho outbox/RabbitMQ/state transition.
- OTLP exporter tới OTel Collector; Collector export Prometheus-compatible metrics/traces backend.
- Application log dùng `slog`, chèn trace ID; chưa dùng OTel logs SDK trong core.

**Lý do**

- Trace và metrics của OTel Go stable và vendor-neutral.
- Collector tách backend credential/retry/export khỏi app.
- Span links phù hợp asynchronous outbox/retry hơn một span kéo dài.

**Không chọn**

- Vendor SDK trực tiếp: lock-in và trộn config backend vào app.
- Prometheus client cho toàn bộ metric + separate trace API: khả thi nhưng tạo hai instrumentation model.
- OTel logs ngay: maturity thấp hơn trace/metrics.

**Chi phí chấp nhận**

- Collector là dependency vận hành.
- Cần cardinality policy và sampling; auto-instrumentation không thay custom domain telemetry.

**Revisit khi**

- OTel metrics exporter/backends gây reliability/performance issue hoặc logs signal đạt stable và mang lợi ích rõ.

Tham chiếu: [OpenTelemetry Go status](https://opentelemetry.io/docs/languages/go/), [Go instrumentation libraries](https://opentelemetry.io/docs/languages/go/libraries/).

### 7.13 TDR-013 — `golang.org/x/time/rate` cho limiter local

**Chọn**

- `x/time/rate.Limiter` token bucket cho tenant/endpoint ở single-worker MVP.
- Bounded registry với TTL/size eviction; clock/policy wrapper thuộc RelayForge.

**Lý do**

- Package chính thức x/Go, concurrency-safe và biểu diễn rate + burst đúng nhu cầu.
- Không cần tự viết toán token bucket.
- Wrapper cho phép thay distributed adapter.

**Không chọn**

- Redis ngay từ đầu: thêm network/dependency/partial failure khi chưa scale multi-worker.
- Custom token bucket: tăng nguy cơ race/time arithmetic bug.

**Chi phí chấp nhận**

- State không chia sẻ giữa replica; tổng rate có thể nhân theo replica.
- Restart reset bucket.

**Revisit bắt buộc khi**

- Worker replica > 1 mà không có sticky endpoint ownership.
- Product yêu cầu global quota chính xác.

Tham chiếu: [`x/time/rate`](https://pkg.go.dev/golang.org/x/time/rate).

### 7.14 TDR-014 — Retry policy và circuit breaker tự triển khai

**Chọn**

- Pure functions/domain state machine có injected clock/random.
- Không dùng retry/circuit library ở MVP.

**Lý do**

- Policy có semantics đặc thù: HTTP status taxonomy, `Retry-After`, jitter, attempt reservation, delayed outbox, permanent/business/internal error.
- Circuit breaker tính failure theo endpoint và không tính mọi `4xx`; state cần expose metric/audit.
- Code nhỏ hơn cost adapter quanh general-purpose library và dễ deterministic test.

**Không chọn**

- Generic exponential retry library: thường retry inline và giữ goroutine; trái delayed outbox.
- `gobreaker`: tốt cho synchronous call nhưng dynamic endpoint registry/distributed ownership vẫn phải tự giải quyết.

**Chi phí chấp nhận**

- Team sở hữu correctness của state machine.
- Phải fuzz/table/race test và review kỹ.

**Revisit khi**

- Custom implementation vượt complexity budget hoặc library đáp ứng chính xác persistence/metrics/clock hooks.

### 7.15 TDR-015 — Standard crypto và KMS adapter

**Chọn**

- HMAC-SHA256: `crypto/hmac`, `crypto/sha256`, `crypto/subtle`.
- Local encryption: AES-256-GCM từ `crypto/aes`/`cipher`.
- Production: `KeyEncryptor` interface tới cloud KMS/secret manager; ciphertext và key ID ở DB.
- API key generated 256-bit; lookup prefix + HMAC-SHA256 keyed hash với server pepper.

**Lý do**

- Standard primitives được review rộng và tránh tự thiết kế crypto.
- Generated high-entropy API key không cần password hashing chậm như Argon2.
- Envelope encryption hỗ trợ rotate master key mà không expose plaintext.

**Không chọn**

- Plain SHA-256 API key không pepper: DB leak cho phép offline verification.
- Argon2 cho generated 256-bit key: tăng CPU mà không tăng đáng kể security.
- Lưu raw secret/API key: không chấp nhận.

**Chi phí chấp nhận**

- Pepper/KMS outage ảnh hưởng auth/signing; cần cache TTL ngắn, readiness và runbook.
- AES-GCM nonce uniqueness bắt buộc; encryption envelope phải versioned.

**Revisit khi**

- Compliance yêu cầu HSM/FIPS mode hoặc end-user-chosen low-entropy credential.

### 7.16 TDR-016 — Constructor injection, không DI framework

**Chọn**

- Composition root trong từng `cmd/*`.
- Constructor nhận interface/value cần thiết; interface đặt ở consumer package.

**Lý do**

- Dependency graph nhỏ, explicit và compile-time.
- Dễ test bằng focused fake.
- Tránh runtime container/reflection và hidden lifecycle.

**Không chọn**

- Uber Fx/Dig/Wire ở MVP: chưa có graph complexity chứng minh lợi ích.
- Global singleton: khó test, shutdown và race.

**Chi phí chấp nhận**

- Composition code dài hơn và cần thứ tự shutdown rõ.

**Revisit khi**

- Wiring lặp/lỗi trở thành maintenance issue đo được; codegen DI có thể được xem xét trước runtime DI.

### 7.17 TDR-017 — Explicit typed environment config

**Chọn**

- `Config` structs và loader nhỏ dùng `os.LookupEnv`, `strconv`, `time.ParseDuration`, `net/url`.
- Validate toàn bộ rồi fail fast; effective config log đã redact.

**Lý do**

- Nguồn config duy nhất trong container là environment.
- Ít format/precedence magic, không thêm dependency.
- Validation/error message hoàn toàn kiểm soát.

**Không chọn**

- Viper/Koanf: hữu ích khi có nhiều source/hot reload, nhưng quá rộng cho env-only config.
- `.env` runtime production: dễ nhầm secret/source precedence; chỉ dev tooling có thể load.

**Chi phí chấp nhận**

- Phải viết parser/test cho type mới.

**Revisit khi**

- Cần dynamic config, remote config hoặc nhiều source có precedence chính thức.

### 7.18 TDR-018 — Test stack và load tooling

**Chọn**

- Standard `testing`, `httptest`, fuzz/race/benchmark.
- `google/go-cmp` chỉ cho deep comparison rõ diff.
- Integration test nhận `TEST_DATABASE_URL`/`TEST_AMQP_URL`; Make/Compose khởi động PostgreSQL/RabbitMQ thật.
- k6 cho HTTP/load scenario; Go helper/mock target cho protocol/failure control.

**Lý do**

- Test correctness broker/DB cần dependency thật; mock không mô phỏng lock/confirm/requeue đúng.
- Standard test chạy nhanh, dễ profile và ít framework magic.
- k6 script versioned, threshold và output phù hợp load test API.

**Không chọn**

- Mock PostgreSQL/RabbitMQ cho integration: false confidence.
- Testcontainers ngay: tốt nhưng thêm orchestration dependency; Compose đã là local stack và CI service.
- Testify suite cho mọi test: hidden lifecycle/shared state; table-driven standard tests rõ hơn.
- JMeter: nặng và khó review hơn script k6.

**Chi phí chấp nhận**

- Integration test cần Docker/service và có startup cost.
- Parallel test cần schema/vhost isolation.

**Revisit khi**

- CI parallelism/isolation khiến Compose harness phức tạp; lúc đó đánh giá Testcontainers.

### 7.19 TDR-019 — Formatting, lint và vulnerability tooling

**Chọn**

- `gofmt`/`goimports` cho format/import.
- `go vet` và `go test -race`.
- `golangci-lint` v2 được pin, chỉ bật bộ rule có owner và rationale.
- `govulncheck` cho Go vulnerability reachability.

**Lý do**

- Standard tools phát hiện format, vet và race với ít false positive.
- golangci-lint gom static analyzers, cache và CI reporting trong một config versioned.
- govulncheck phân tích dependency vulnerability theo call graph thay vì chỉ so version thô.

**Không chọn**

- Enable-all linter: rule thay đổi theo release và tạo noise/churn.
- Chỉ dùng linter IDE: không tạo merge gate reproducible.
- Chỉ dùng generic container scanner: không thay call-level Go vulnerability analysis.

**Chi phí chấp nhận**

- golangci-lint là tool lớn và minor upgrade có thể thêm warning.
- False positive phải được suppress ở dòng hẹp với comment lý do; không disable global tùy tiện.

**Revisit khi**

- Tool không hỗ trợ Go version hiện tại hoặc thời gian CI vượt budget.

Tham chiếu: [`golangci-lint`](https://github.com/golangci/golangci-lint), [Go race detector](https://go.dev/doc/articles/race_detector).

### 7.20 TDR-020 — RTK cho command-output compression của AI agent

**Chọn**

- Mọi AI coding agent dùng [RTK](https://github.com/rtk-ai/rtk) cho command được hỗ trợ có output đáng kể.
- Dùng explicit `rtk ...`; hook Codex là tùy chọn vì không bao phủ mọi built-in tool.
- Pin approved release/checksum trong bootstrap; không dùng `curl | sh` hoặc unpinned build trong CI.
- Đặt `RTK_TELEMETRY_DISABLED=1` trong môi trường project/CI; chỉ owner được opt-in sau privacy review.
- CI giữ raw logs/artifacts; RTK tối ưu phần output agent đọc, không thay đổi merge gate.

**Lý do**

- `git diff`, `go test`, lint và container logs thường có nhiều success/progress/boilerplate nhưng agent chỉ cần failure và vị trí liên quan.
- RTK nhóm, truncate và deduplicate output trước context, giảm token tích lũy qua 140 task.
- Một binary độc lập, overhead công bố nhỏ và không trở thành runtime dependency của RelayForge.
- `rtk gain`/`session` tạo chỉ báo xu hướng để kiểm tra tool có đem lại lợi ích thực tế.

**Không chọn**

- Raw command cho mọi bước: fidelity tối đa nhưng lãng phí context và dễ đẩy thông tin quan trọng ra khỏi cửa sổ hội thoại.
- Tự viết shell filter bằng `head`, `tail`, `grep`: khó nhất quán, dễ nuốt exit code/lỗi và phải maintain theo từng tool.
- Chỉ dựa hook tự động: built-in read/search và một số agent surface có thể bypass hook.

**Chi phí và guardrail**

- Output bị nén có thể bỏ mất warning/context; raw rerun bắt buộc cho exact output, security, destructive target, benchmark và nghi ngờ truncation.
- Con số RTK là giảm Bash output và token ước lượng `bytes / 4`, không phải tổng token/cost.
- Không dùng output RTK làm bằng chứng correctness duy nhất; exit code, test artifact và source vẫn là chuẩn.
- Agent không tự sửa global config; onboarding cần owner approval.

**Revisit khi**

- RTK đổi command/exit semantics, làm mất diagnostic có ý nghĩa, overhead đo được vượt lợi ích hoặc dự án không còn được maintain.

### 7.21 TDR-021 — GitNexus cho code graph/context/impact của AI agent

**Chọn**

- Dùng [GitNexus](https://github.com/abhigyanpatwari/GitNexus) CLI + MCP local cho discovery, symbol context, call path, blast radius và diff impact.
- Bắt buộc `status`/refresh index trước task; `query`/`context`/`impact` trước cross-file/public contract change; `detect_changes` sau thay đổi.
- MCP chạy `GITNEXUS_MCP_READ_ONLY=1`, repository allowlist và default response budget 4.000 token.
- Commit `.gitnexusrc` ở `indexOnly`, không embeddings cho baseline; không commit `.gitnexus/`.
- Chỉ dùng theo PolyForm Noncommercial 1.0.0 cho portfolio/noncommercial work; tổ chức phải có commercial license hoặc legal approval trước commercial use.

**Lý do**

- Text search không mô hình hóa đầy đủ caller/callee, process membership và downstream blast radius.
- Precomputed graph giúp agent định vị ít file hơn, phù hợp giới hạn 5 file/task và giảm chuỗi query/read.
- `maxTokens` tạo hard budget cho response MCP; local index giảm rủi ro gửi source ra dịch vụ ngoài.
- `detect_changes` tạo một lớp review scope độc lập trước compiler/test.

**Không chọn**

- Chỉ `rg`/LSP: cần thiết để verify nhưng đòi hỏi nhiều lượt query và agent tự ghép graph.
- Embeddings mặc định: tăng download, storage/RAM và thời gian index trước khi có bằng chứng lexical/graph recall không đủ.
- GitNexus Web UI làm workflow chính: browser mode phù hợp khám phá, còn CLI/MCP reproducible hơn cho agent automation.
- Mutation MCP tools: có thể tạo diff ngoài allowlist; read-only giữ quyền sửa file ở agent/tooling chuẩn.
- Generated agent skills/context mặc định: làm churn `AGENTS.md`/skill folders và phá file budget; bật lại qua task riêng nếu đo được lợi ích.

**Chi phí và guardrail**

- Index có thể stale hoặc parser bỏ sót reflection/generated/dynamic edge.
- Graph là advisory, không phải source of truth; phải xác minh bằng source, `rg`, compiler và test.
- `analyze` dùng CPU/RAM/disk; embeddings/PDG chỉ bật sau benchmark và task chấp thuận.
- Global MCP/setup thay đổi user config; agent không tự thực hiện.
- License hiện tại không phải permissive OSS license cho commercial use; đây là adoption gate bắt buộc, không chỉ là notice.

**Revisit khi**

- Project chuyển sang commercial use mà chưa có license, Go parsing/call graph có false-negative đáng kể, index cost vượt budget, MCP gây rò rỉ scope repository, hoặc một giải pháp LSP/static graph khác cho evidence tốt hơn với chi phí thấp hơn.

Chi tiết execution, fallback và handoff: [ai-agent-tooling.md](./ai-agent-tooling.md).

## 8. Các quyết định chủ động không thêm công nghệ

### 8.1 Không Redis trong MVP

PostgreSQL và in-memory limiter đủ cho single-worker baseline. Redis chỉ được thêm khi multi-replica cần distributed limiter/circuit state hoặc benchmark chứng minh DB/cache need. Thêm Redis sớm tạo thêm failure mode và consistency semantics chưa cần.

### 8.2 Không Kafka trong MVP

PostgreSQL là event history/replay source; RabbitMQ phù hợp competing work consumers. Kafka được xem lại khi có nhiều downstream subscriber độc lập, broker retention/replay dài hoặc backlog rất lớn là bình thường.

### 8.3 Không Kubernetes trước vertical slice

Docker Compose đủ để chứng minh correctness local. Kubernetes manifest chỉ có giá trị sau khi resource, readiness, shutdown, scaling signal và SLO đã đo.

### 8.4 Không ORM

RelayForge có nhiều query concurrency-specific (`SKIP LOCKED`, conditional state transition, partial index, partition). Explicit SQL + sqlc/pgx giúp review transaction/lock/query plan.

### 8.5 Không delayed-message plugin RabbitMQ

Retry schedule phải commit atomic với attempt state. Database-backed delayed outbox giữ recovery/query/audit ở source of truth và tránh plugin dependency hoặc TTL/DLX queue explosion.

### 8.6 Không “exactly-once”

Không broker hoặc transaction nội bộ nào biết chắc HTTP target đã xử lý request nếu response mất. Contract at-least-once + stable delivery ID là mô tả trung thực.

## 9. Pull request checklist cho decision

Mọi PR thêm dependency hoặc thay architecture phải trả lời:

- [ ] Requirement/constraint nào thúc đẩy thay đổi?
- [ ] Có dùng standard library hoặc code hiện tại được không?
- [ ] Đã liệt kê ít nhất hai alternative hợp lý?
- [ ] Failure/timeout/reconnect/cancellation behavior là gì?
- [ ] Security và tenant isolation thay đổi thế nào?
- [ ] Metric/log/trace nào chứng minh behavior?
- [ ] Test/benchmark nào chứng minh quyết định?
- [ ] License, maintainer và version policy đã kiểm tra?
- [ ] Runtime/transitive dependencies tăng bao nhiêu?
- [ ] Rollback hoặc adapter boundary là gì?
- [ ] Trigger nào yêu cầu xem xét lại?
- [ ] ADR/decision catalog/OpenAPI/schema/runbook đã cập nhật?

Nếu không trả lời được, quyết định chưa sẵn sàng merge.

## 10. Quy tắc audit định kỳ

- Mỗi release: review dependency vulnerability/license và stale decision.
- Mỗi major dependency upgrade: review ADR/TDR tương ứng.
- Mỗi performance report: đối chiếu assumption với benchmark.
- Mỗi incident: xác định ADR có assumption sai hay thiếu failure mode.
- Mỗi quý hoặc trước production launch: review `Proposed`, `Accepted with mitigation` và revisit trigger đã xảy ra chưa.
