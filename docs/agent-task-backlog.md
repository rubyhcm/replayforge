# RelayForge — Backlog triển khai cho AI coding agents

| Thuộc tính | Giá trị |
|---|---|
| Trạng thái | Proposed execution backlog |
| Nguồn | [requirements.md](../requirements.md), [architecture.md](./architecture.md), [technology-decisions.md](./technology-decisions.md), [ai-agent-tooling.md](./ai-agent-tooling.md) |
| Đơn vị | Một task = một reviewable change |
| File budget | Tối đa 5 file được tạo/sửa/xóa trong mỗi task |
| Runtime target | Go 1.26.x, PostgreSQL 18, RabbitMQ quorum queues |

## 1. Quy tắc bắt buộc cho mọi agent

### 1.1 Trước khi code

Agent phải đọc, ở chế độ read-only:

1. `requirements.md`;
2. `docs/architecture.md`;
3. `docs/technology-decisions.md`;
4. `docs/ai-agent-tooling.md`;
5. task này và các file được task phụ thuộc tạo ra;
6. ADR liên quan nếu task thay đổi architecture/security/consistency.

Agent phải xác nhận dependency tasks đã hoàn thành bằng cách kiểm tra file/behavior, không chỉ tin vào trạng thái backlog.

### 1.2 RTK và GitNexus preflight

Mọi code task phải chạy:

```bash
rtk --version
gitnexus --version
gitnexus status
```

- Nếu GitNexus index thiếu/stale, chạy `gitnexus analyze` rồi kiểm tra lại status.
- Dùng GitNexus `query`/`context` để định vị và `impact` trước thay đổi cross-file/public symbol/contract.
- Sau thay đổi, dùng `detect_changes` và đối chiếu blast radius với allowlist.
- Dùng `maxTokens` 2.000 cho query đầu, tối đa mặc định 4.000; tăng thêm phải có lý do.
- Dùng RTK explicit cho read/search/Git/test/lint/Docker command được hỗ trợ; verify line trong task là command intent.
- Project/CI đặt `RTK_TELEMETRY_DISABLED=1`; không tự opt-in telemetry.
- Raw output chỉ dùng cho exact/security/destructive/benchmark, unsupported command hoặc khi output bị truncate; ghi exception trong handoff.
- Source, `rg`, compiler và test là source of truth. RTK/GitNexus không thay thế correctness gate.

Nếu tool thiếu/hỏng, code task là `BLOCKED` trừ khi reviewer duyệt fallback theo [ai-agent-tooling.md](./ai-agent-tooling.md). Agent không tự cài tool, chạy global setup, sửa user config hoặc dùng unpinned `latest`.

GitNexus dùng PolyForm Noncommercial 1.0.0. Portfolio/noncommercial work được phép theo decision hiện tại; mọi commercial use phải block cho đến khi owner/legal xác nhận license.

### 1.3 File budget

- Chỉ được thay đổi các file trong `Files` allowlist của task.
- Tổng số file changed, kể cả generated file, migration, test, fixture và documentation, không quá 5.
- `go.mod` và `go.sum` là hai file riêng.
- Generated code vẫn tính vào file budget.
- Không format hoặc sửa file ngoài scope.
- Nếu cần file thứ 6, dừng task và đề xuất follow-up có ID mới.
- Nếu một generator thay đổi file ngoài allowlist, revert các file ngoài scope hoặc dừng; không commit output vượt budget.

### 1.4 Dependency

- Không thêm module trực tiếp trong feature task. Dependency runtime/tool chỉ được thêm trong task dependency manifest chuyên biệt.
- Không dùng `latest`; pin version theo `technology-decisions.md`.
- Không thay contract, schema hoặc delivery semantics âm thầm để làm test pass.
- Task cùng wave chỉ chạy song song khi allowlist không giao nhau.
- Task sửa cùng file phải chạy tuần tự theo dependency.

### 1.5 Quality gate

Mỗi task phải:

- có test cho happy path và failure path phù hợp;
- propagate `context.Context`;
- phân loại/wrap error, không so sánh error string;
- không log secret, API key, payload hoặc response body;
- không tạo goroutine/channel/response body/DB rows leak;
- thêm metric/trace chỉ khi label cardinality đã được review;
- chạy verify command được ghi trong task;
- chạy GitNexus `detect_changes` và verify source/compiler/test tương ứng;
- báo cáo file changed, command/result, assumptions và known limitations.

### 1.6 Definition of task completion

Agent trả về:

```text
Status: completed | blocked
Changed files: N/5
Files:
  - ...
AI tooling:
  - RTK: version, commands, raw exceptions, gain/session nếu có
  - GitNexus: version, index freshness, query/context/impact/detect_changes, maxTokens, fallback
Verification:
  - command: result
Acceptance criteria:
  - AC1: evidence
Decisions/assumptions:
  - ...
Follow-ups:
  - ...
```

Trước khi handoff phải chạy `rtk git diff --check` nếu workspace là Git repository và kiểm tra `rtk git status --short` để chứng minh không vượt file budget. Nếu RTK không giữ đủ output cho audit allowlist, rerun raw và ghi exception.

## 2. Cách điều phối

### 2.1 Trạng thái

- `BLOCKED`: prerequisite/decision chưa có.
- `READY`: mọi dependency hoàn thành, allowlist không xung đột task đang chạy.
- `IN_PROGRESS`: chỉ một agent sở hữu task.
- `REVIEW`: code và verify hoàn tất.
- `DONE`: acceptance criteria được reviewer xác nhận.

### 2.2 Wave

| Wave | Task | Số lượng | Phạm vi | Điều kiện thoát |
|---|---|---:|---|---|
| W0 | 001–010 | 10 | Decisions, module, tool config | Decisions accepted, module/tool pin reproducible |
| W1 | 011–022 | 12 | Platform primitives và local infrastructure | Ba binary build, config/lifecycle/database/Rabbit shell test được |
| W2 | 023–040 | 18 | Schema và repositories | Migration + generated query + repository integration pass |
| W3 | 041–055 | 15 | API control plane và ingestion | Event idempotent tạo delivery/outbox atomic |
| W4 | 056–068 | 13 | RabbitMQ outbox relay | Confirmed publish, duplicate/unroutable/outage recovery |
| W5 | 069–086 | 18 | Delivery worker | Signed webhook success/permanent failure persisted |
| W6 | 087–100 | 14 | Retry, DLQ và replay | Retry schedule, dead state và replay E2E |
| W7 | 101–120 | 20 | Protection và observability | Quota/rate/circuit/fairness + dashboard/SLO signals |
| W8 | 121–140 | 20 | Failure, performance và release | Race/load/chaos/security/quickstart evidence |

Tổng cộng: **140 task**. RF-AI-114 đến RF-AI-117 là stretch scope và chỉ chuyển `READY` nếu ADR-006 được accepted; các task còn lại không được phụ thuộc ngược vào ordered mode.

### 2.3 Quy tắc merge

- Merge task theo dependency order.
- Migration đã merge không được sửa; tạo migration mới.
- Generated output merge cùng query/spec/config gây ra output đó hoặc ở task codegen kế tiếp được nêu rõ.
- Contract/schema change phải merge trước consumer code.
- Không squash nhiều task độc lập thành change vượt 5 file nếu mục tiêu là review theo task.

## 3. W0 — Decisions và repository bootstrap

### RF-AI-001 — Khóa product decisions và agent contract

**Depends:** none  
**Files (4/5):**

- `docs/product-decisions.md`
- `docs/architecture.md`
- `AGENTS.md`
- `docs/ai-agent-tooling.md`

**Implement**

- Trả lời 10 câu hỏi mở ở architecture §22.
- Chốt payload limit, retention, endpoint snapshot timing, success codes, private endpoint policy, replay authorization, quota unit, RPO/RTO.
- Ghi rõ assumption nào là MVP default và owner cần approve.
- Khóa rule tối đa 5 file, RTK/GitNexus preflight, context budget, raw/fallback policy và handoff evidence.

**Acceptance**

- Không còn blocking ambiguity cho OpenAPI/schema.
- Mỗi decision có rationale, alternatives và revisit trigger.
- Architecture §22 link tới decision đã chốt thay vì giữ câu hỏi mơ hồ.
- Agent contract link đúng và không cho tool optimization thay source/compiler/test correctness.

**Verify:** review Markdown links và `rg -n "TBD|TO-DECIDE" docs/product-decisions.md docs/architecture.md`.

### RF-AI-002 — Tách ADR core architecture

**Depends:** RF-AI-001  
**Files (5/5):**

- `docs/adr/0001-modular-monolith.md`
- `docs/adr/0002-transactional-outbox.md`
- `docs/adr/0003-at-least-once-delivery.md`
- `docs/adr/0004-rabbitmq-quorum-queues.md`
- `docs/adr/README.md`

**Implement**

- Dùng `docs/adr/template.md`.
- Ghi alternatives, failure semantics, rollback và revisit trigger.
- ADR-004 phải bao phủ Kafka/NATS, publisher confirm, alternate recovery queue và `amqp091-go` return/confirm limitation.

**Acceptance**

- Bốn ADR ở trạng thái `Accepted`.
- Index link đúng.
- Không lặp buzzword thiếu consequences.

**Verify:** Markdown local-link check.

### RF-AI-003 — Tách ADR delivery policy

**Depends:** RF-AI-001  
**Files (5/5):**

- `docs/adr/0005-database-delayed-retry.md`
- `docs/adr/0006-endpoint-ordering.md`
- `docs/adr/0007-retry-and-business-dlq.md`
- `docs/adr/0009-stable-payload-hmac.md`
- `docs/adr/README.md`

**Implement**

- ADR-006 giữ `Proposed` nếu ordered mode chưa được product approve.
- Khóa attempt reservation, unknown attempt, retry budget và replay semantics.

**Acceptance**

- Mỗi ADR có state transition/failure evidence cần test.
- Index phản ánh đúng trạng thái.

**Verify:** Markdown local-link check.

### RF-AI-004 — Tách ADR isolation và security

**Depends:** RF-AI-001  
**Files (5/5):**

- `docs/adr/0008-multi-tenant-isolation.md`
- `docs/adr/0010-secret-version-rotation.md`
- `docs/adr/0011-attempt-partitioning.md`
- `docs/adr/0012-webhook-ssrf-policy.md`
- `docs/adr/README.md`

**Implement**

- Ghi composite FK, repository tenant predicate, encryption/KMS, partition trigger và DNS rebinding defense.

**Acceptance**

- Threat/failure implications và negative consequences được nêu.
- ADR-011 giữ `Proposed` đến khi volume trigger được chứng minh.

**Verify:** Markdown local-link check.

### RF-AI-005 — Go module và dependency manifest

**Depends:** RF-AI-001  
**Files (2/5):**

- `go.mod`
- `go.sum`

**Implement**

- Khởi tạo module `github.com/<owner>/relayforge` sau khi owner được xác nhận.
- Pin Go 1.26 toolchain và approved dependencies: pgx/v5, amqp091-go, google/uuid, x/time/rate, OTel, oapi-codegen/v2, goose/v3, go-cmp.
- Pin build tools bằng `tool` directive khi hỗ trợ: sqlc, oapi-codegen, goose, golangci-lint, govulncheck.

**Acceptance**

- Không có dependency ngoài technology catalog.
- `go mod verify` pass.
- Không có `latest`, replace local hoặc pseudo-version không giải thích.

**Verify:** `go mod verify && go list -m all`.

### RF-AI-006 — Code generation và lint config

**Depends:** RF-AI-005  
**Files (5/5):**

- `sqlc.yaml`
- `api/oapi-codegen.yaml`
- `.golangci.yml`
- `.gitnexusrc`
- `.gitignore`

**Implement**

- Predeclare sqlc packages/output paths cho auth, endpoint, event, delivery, outbox, replay.
- Configure oapi `std-http-server`, `strict-server`, models.
- Pin lint rules; không enable-all.
- Configure GitNexus `indexOnly`, no-embeddings baseline; ignore `.gitnexus/`, build artifacts, local volumes, coverage và secrets.

**Acceptance**

- Config parse được dù query/spec chưa tồn tại nếu tool hỗ trợ; nếu chưa, document expected bootstrap ordering trong comment.
- Không download remote templates/schema ở generation time.
- `gitnexus analyze` không tạo/sửa agent context hoặc skill files ngoài allowlist.

**Verify:** tool config validation hoặc parse command tương ứng.

### RF-AI-007 — Makefile và developer commands

**Depends:** RF-AI-005, RF-AI-006  
**Files (5/5):**

- `Makefile`
- `scripts/check-generated.sh`
- `scripts/wait-services.sh`
- `README.md`
- `.editorconfig`

**Implement**

- Targets: `build`, `test`, `test-race`, `lint`, `generate`, `check-generated`, `compose-up`, `compose-down`, `migrate`, `smoke`.
- Shell scripts strict mode, timeout bounded, no hidden environment mutation.
- README chỉ bootstrap/command index ở task này.
- Document command intent; AI agents dùng RTK wrapper theo global policy.

**Acceptance**

- `make help` mô tả target.
- Generated drift target trả non-zero khi có diff.

**Verify:** `make help` và shell syntax check.

### RF-AI-008 — Docker Compose PostgreSQL/RabbitMQ

**Depends:** RF-AI-001  
**Files (4/5):**

- `deploy/docker-compose.yaml`
- `deploy/rabbitmq/rabbitmq.conf`
- `deploy/rabbitmq/definitions.json`
- `.env.example`

**Implement**

- PostgreSQL 18 current minor và RabbitMQ supported stable management image, pin version.
- Durable volumes, health checks, non-default local credentials qua env.
- Define vhost/user/policies/exchanges/quorum queues/bindings gồm alternate recovery path.

**Acceptance**

- Restart giữ data.
- Ready queues là quorum.
- Không commit real secret.

**Verify:** `docker compose -f deploy/docker-compose.yaml config`.

### RF-AI-009 — Local telemetry infrastructure

**Depends:** RF-AI-008  
**Files (5/5):**

- `deploy/otel-collector.yaml`
- `deploy/prometheus.yaml`
- `deploy/grafana/provisioning/datasources.yaml`
- `deploy/grafana/provisioning/dashboards.yaml`
- `deploy/docker-compose.observability.yaml`

**Implement**

- OTel OTLP receiver, batch/memory limiter, trace exporter local và Prometheus-compatible metric export.
- Provision Grafana datasource/dashboard folder.
- Không expose telemetry ports public mặc định.

**Acceptance**

- Config validate.
- Collector shutdown/queue policy bounded.

**Verify:** Compose config và collector config validation.

### RF-AI-010 — CI baseline

**Depends:** RF-AI-005, RF-AI-006, RF-AI-007  
**Files (4/5):**

- `.github/workflows/ci.yml`
- `.github/dependabot.yml`
- `docs/ci-policy.md`
- `scripts/check-ai-tools.sh`

**Implement**

- Jobs: format/generated, lint/vet, unit, integration services, race, build, govulncheck.
- Pin action versions/commits.
- Document required checks, cache keys và dependency/decision-record gate.
- Thêm preflight kiểm tra approved RTK/GitNexus version, `.gitnexusrc`, read-only/allowlist guidance và smoke index/query; script không sửa global config.
- Enforce `RTK_TELEMETRY_DISABLED=1` và GitNexus noncommercial/commercial-license gate trong policy.

**Acceptance**

- No secret required cho PR từ fork.
- Integration jobs có timeout.
- Tool versions lấy từ module/tool manifest.
- Raw CI artifact giữ đầy đủ; agent-facing summary mới đi qua RTK.

**Verify:** YAML parse/action lint nếu có.

## 4. W1 — Platform primitives

### RF-AI-011 — Typed configuration loader

**Depends:** RF-AI-005  
**Files (3/5):**

- `internal/platform/config/config.go`
- `internal/platform/config/load.go`
- `internal/platform/config/config_test.go`

**Implement**

- Typed groups: server, database, rabbitmq, worker, delivery, telemetry, security.
- Parse env bằng standard library; validate ranges/URLs/durations.
- Redacted effective config.

**Acceptance**

- Missing/invalid values fail fast với field-specific error.
- Secret không xuất hiện trong formatted config.

**Verify:** `go test ./internal/platform/config`.

### RF-AI-012 — UUIDv7 typed identifiers

**Depends:** RF-AI-005  
**Files (3/5):**

- `internal/platform/id/id.go`
- `internal/platform/id/types.go`
- `internal/platform/id/id_test.go`

**Implement**

- UUIDv7 generator.
- Typed ID parse/format cho tenant, application, endpoint, event, delivery, outbox, attempt.
- Public prefix validation; DB value không chứa prefix.

**Acceptance**

- Wrong prefix/version bị reject.
- Round trip text/DB pass.
- IDs không dùng làm auth.

**Verify:** `go test ./internal/platform/id`.

### RF-AI-013 — Clock và random abstractions

**Depends:** RF-AI-005  
**Files (4/5):**

- `internal/platform/clock/clock.go`
- `internal/platform/clock/fake.go`
- `internal/platform/random/random.go`
- `internal/platform/clock/clock_test.go`

**Implement**

- Minimal real/fake clock; fake advance deterministic và concurrency-safe.
- Random interface chỉ cho jitter/test, không dùng thay crypto/rand.

**Acceptance**

- Không sleep trong unit test.
- Fake clock không race.

**Verify:** `go test -race ./internal/platform/clock ./internal/platform/random`.

### RF-AI-014 — Error taxonomy

**Depends:** RF-AI-005  
**Files (3/5):**

- `internal/platform/fault/fault.go`
- `internal/platform/fault/codes.go`
- `internal/platform/fault/fault_test.go`

**Implement**

- Typed codes: validation, auth, forbidden, not found, conflict, quota, transient dependency, permanent delivery, internal.
- Wrapping giữ cause, safe public message và retryability.

**Acceptance**

- `errors.Is/As` hoạt động.
- Internal cause không leak qua public message.

**Verify:** `go test ./internal/platform/fault`.

### RF-AI-015 — Lifecycle và graceful shutdown

**Depends:** RF-AI-013, RF-AI-014  
**Files (3/5):**

- `internal/platform/lifecycle/group.go`
- `internal/platform/lifecycle/signal.go`
- `internal/platform/lifecycle/lifecycle_test.go`

**Implement**

- Run group, context cancel, reverse-order close, bounded shutdown.
- Aggregate errors không bỏ mất cause.

**Acceptance**

- Shutdown idempotent.
- Goroutine lỗi đầu tiên cancel group.
- Timeout path test deterministic.

**Verify:** `go test -race ./internal/platform/lifecycle`.

### RF-AI-016 — Structured logger và redaction

**Depends:** RF-AI-011, RF-AI-014  
**Files (4/5):**

- `internal/observability/logging/logger.go`
- `internal/observability/logging/context.go`
- `internal/observability/logging/redact.go`
- `internal/observability/logging/logger_test.go`

**Implement**

- `slog` JSON logger, level config, correlation fields.
- Safe wrapper types/redaction cho secret, key, URL credential.

**Acceptance**

- Golden test không chứa raw secret/payload.
- Context fields tenant/event/delivery có thể gắn mà không làm auth.

**Verify:** `go test ./internal/observability/logging`.

### RF-AI-017 — OpenTelemetry bootstrap

**Depends:** RF-AI-011, RF-AI-015  
**Files (4/5):**

- `internal/observability/otel/provider.go`
- `internal/observability/otel/resource.go`
- `internal/observability/otel/shutdown.go`
- `internal/observability/otel/provider_test.go`

**Implement**

- OTLP trace/metric providers, resource attrs, propagation, sampling.
- No-op mode và bounded flush/shutdown.

**Acceptance**

- Invalid endpoint fail theo config policy.
- Shutdown flush không treo.
- Không dùng tenant ID làm resource attr.

**Verify:** `go test ./internal/observability/otel`.

### RF-AI-018 — PostgreSQL pool

**Depends:** RF-AI-011, RF-AI-015  
**Files (3/5):**

- `internal/platform/postgres/pool.go`
- `internal/platform/postgres/health.go`
- `internal/platform/postgres/pool_test.go`

**Implement**

- pgxpool config, TLS, statement mode, per-process pool budget.
- Ping/readiness và close.

**Acceptance**

- Context/timeout respected.
- DSN credential không log.
- Pool size validation.

**Verify:** `go test ./internal/platform/postgres`.

### RF-AI-019 — RabbitMQ connection supervisor

**Depends:** RF-AI-011, RF-AI-013, RF-AI-015  
**Files (4/5):**

- `internal/platform/rabbitmq/connection.go`
- `internal/platform/rabbitmq/supervisor.go`
- `internal/platform/rabbitmq/health.go`
- `internal/platform/rabbitmq/supervisor_test.go`

**Implement**

- Explicit reconnect with exponential jitter, heartbeat/TLS, readiness state.
- Separate channel creation APIs cho publisher/consumer.

**Acceptance**

- Connection close triggers reconnect, không spin.
- Shutdown dừng reconnect.
- Credential không log.

**Verify:** `go test -race ./internal/platform/rabbitmq`.

### RF-AI-020 — HTTP server shell

**Depends:** RF-AI-011, RF-AI-015, RF-AI-016  
**Files (4/5):**

- `internal/transport/httpserver/server.go`
- `internal/transport/httpserver/middleware.go`
- `internal/transport/httpserver/recovery.go`
- `internal/transport/httpserver/server_test.go`

**Implement**

- `net/http` server timeout/header limit, request ID, panic recovery, graceful shutdown.
- Middleware chain explicit.

**Acceptance**

- Panic trả safe 500 và log request ID.
- Slow/header oversized request bị giới hạn.

**Verify:** `go test ./internal/transport/httpserver`.

### RF-AI-021 — Health endpoints

**Depends:** RF-AI-018, RF-AI-019, RF-AI-020  
**Files (3/5):**

- `internal/health/service.go`
- `internal/health/handler.go`
- `internal/health/handler_test.go`

**Implement**

- Liveness chỉ process loop.
- Readiness policy theo role: API DB; relay DB+Rabbit/topology; worker DB+Rabbit queue.

**Acceptance**

- Dependency timeout bounded.
- Response không leak DSN/topology credential.

**Verify:** `go test ./internal/health`.

### RF-AI-022 — Binary entrypoint skeletons

**Depends:** RF-AI-011, RF-AI-015, RF-AI-020, RF-AI-021  
**Files (3/5):**

- `cmd/api/main.go`
- `cmd/outbox-relay/main.go`
- `cmd/worker/main.go`

**Implement**

- Composition root skeleton, config/logger/lifecycle/health wiring.
- Không có domain logic trong `main`.

**Acceptance**

- Ba binary compile.
- SIGTERM path gọi shutdown.

**Verify:** `go build ./cmd/...`.

## 5. W2 — Database schema, generated queries và repositories

### RF-AI-023 — Migration tenant và API key

**Depends:** RF-AI-001, RF-AI-008  
**Files (2/5):**

- `migrations/00001_tenants_api_keys.sql`
- `tests/integration/schema_tenants_test.go`

**Implement**

- Tenant, plan/status/quota và API key prefix/hash/scope/expiry/revoke.
- Constraints, tenant-scoped index, timestamps.

**Acceptance**

- Up/down/up pass trên PostgreSQL 18.
- Raw key không có column.
- Duplicate prefix policy được test.

**Verify:** targeted migration integration test.

### RF-AI-024 — Migration application, endpoint và secrets

**Depends:** RF-AI-023  
**Files (2/5):**

- `migrations/00002_applications_endpoints.sql`
- `tests/integration/schema_endpoints_test.go`

**Implement**

- Application, endpoint policy/snapshot fields và endpoint secret versions.
- Composite tenant FKs/check constraints.

**Acceptance**

- Cross-tenant FK bị reject.
- Một active secret version invariant được enforce hoặc documented transactionally.

**Verify:** targeted integration test.

### RF-AI-025 — Migration events và deliveries

**Depends:** RF-AI-024  
**Files (2/5):**

- `migrations/00003_events_deliveries.sql`
- `tests/integration/schema_deliveries_test.go`

**Implement**

- Event data JSONB + immutable webhook body/hash.
- Delivery state, lease, attempt budget, endpoint snapshot, replay link.
- Idempotency/fan-out unique constraints.

**Acceptance**

- Same tenant idempotency conflict; other tenant allowed.
- Invalid status/count/lease data rejected.

**Verify:** targeted integration test.

### RF-AI-026 — Migration attempts và outbox

**Depends:** RF-AI-025  
**Files (2/5):**

- `migrations/00004_attempts_outbox.sql`
- `tests/integration/schema_outbox_test.go`

**Implement**

- Attempt `started|finished|unknown`.
- Outbox lease/publish/available/error fields và hot partial index.

**Acceptance**

- Attempt number unique.
- Due unpublished query dùng intended index.
- Cross-tenant FK reject.

**Verify:** integration test + `EXPLAIN`.

### RF-AI-027 — Migration replay, audit và maintenance

**Depends:** RF-AI-026  
**Files (2/5):**

- `migrations/00005_replay_audit.sql`
- `tests/integration/schema_replay_test.go`

**Implement**

- Replay jobs, command idempotency, audit log.
- Index cursor/progress/tenant time.

**Acceptance**

- Duplicate replay command không tạo job mới.
- Audit before/after metadata không có secret field.

**Verify:** targeted integration test.

### RF-AI-028 — Generated auth queries

**Depends:** RF-AI-006, RF-AI-023  
**Files (5/5):**

- `internal/platform/postgres/authdb/query.sql`
- `internal/platform/postgres/authdb/db.go`
- `internal/platform/postgres/authdb/models.go`
- `internal/platform/postgres/authdb/querier.go`
- `internal/platform/postgres/authdb/query.sql.go`

**Implement**

- Lookup API key by prefix, update last-used, tenant/plan fetch.
- Run sqlc; không hand-edit generated files.

**Acceptance**

- Query luôn tenant/key status/expiry-aware.
- Generated drift check pass.

**Verify:** `go tool sqlc generate && make check-generated`.

### RF-AI-029 — Generated application/endpoint queries

**Depends:** RF-AI-006, RF-AI-024  
**Files (5/5):**

- `internal/platform/postgres/endpointdb/query.sql`
- `internal/platform/postgres/endpointdb/db.go`
- `internal/platform/postgres/endpointdb/models.go`
- `internal/platform/postgres/endpointdb/querier.go`
- `internal/platform/postgres/endpointdb/query.sql.go`

**Implement**

- Tenant-scoped application/endpoint CRUD, active endpoint snapshot, secret versions.

**Acceptance**

- Không có get/update bằng resource ID thiếu tenant ID.
- Generated drift pass.

**Verify:** sqlc generate/check.

### RF-AI-030 — Generated event queries

**Depends:** RF-AI-006, RF-AI-025  
**Files (5/5):**

- `internal/platform/postgres/eventdb/query.sql`
- `internal/platform/postgres/eventdb/db.go`
- `internal/platform/postgres/eventdb/models.go`
- `internal/platform/postgres/eventdb/querier.go`
- `internal/platform/postgres/eventdb/query.sql.go`

**Implement**

- Insert/get event, idempotency lookup/fingerprint, cursor list.
- Batch insert delivery support nếu sqlc output giữ file budget.

**Acceptance**

- Cursor order `(created_at,id)`.
- Tenant predicate ở mọi query.

**Verify:** sqlc generate/check.

### RF-AI-031 — Generated delivery queries

**Depends:** RF-AI-006, RF-AI-025, RF-AI-026  
**Files (5/5):**

- `internal/platform/postgres/deliverydb/query.sql`
- `internal/platform/postgres/deliverydb/db.go`
- `internal/platform/postgres/deliverydb/models.go`
- `internal/platform/postgres/deliverydb/querier.go`
- `internal/platform/postgres/deliverydb/query.sql.go`

**Implement**

- Atomic claim/lease, reserve attempt, finalize transition, expire lease.
- Tenant/event/status/cursor query.

**Acceptance**

- Claim/finalize có status, lease owner và state-version predicate.
- Không giữ transaction trong HTTP call.

**Verify:** sqlc generate/check.

### RF-AI-032 — Generated outbox queries

**Depends:** RF-AI-006, RF-AI-026  
**Files (5/5):**

- `internal/platform/postgres/outboxdb/query.sql`
- `internal/platform/postgres/outboxdb/db.go`
- `internal/platform/postgres/outboxdb/models.go`
- `internal/platform/postgres/outboxdb/querier.go`
- `internal/platform/postgres/outboxdb/query.sql.go`

**Implement**

- `SKIP LOCKED` claim, lease, confirmed mark, publish error/backoff, recovery reset và cleanup.

**Acceptance**

- Claim transaction ngắn.
- Confirm mark yêu cầu matching lease owner.
- Due scan theo partial index.

**Verify:** sqlc generate/check.

### RF-AI-033 — Generated replay/audit queries

**Depends:** RF-AI-006, RF-AI-027  
**Files (5/5):**

- `internal/platform/postgres/replaydb/query.sql`
- `internal/platform/postgres/replaydb/db.go`
- `internal/platform/postgres/replaydb/models.go`
- `internal/platform/postgres/replaydb/querier.go`
- `internal/platform/postgres/replaydb/query.sql.go`

**Implement**

- Create/claim/progress/cancel replay job, command idempotency và audit append/query.

**Acceptance**

- Job claim resumable với lease/cursor.
- Audit insert append-only.

**Verify:** sqlc generate/check.

### RF-AI-034 — Auth repository adapter

**Depends:** RF-AI-028, RF-AI-018  
**Files (3/5):**

- `internal/auth/repository.go`
- `internal/platform/postgres/auth_repository.go`
- `internal/platform/postgres/auth_repository_test.go`

**Implement**

- Domain-facing API key/tenant lookup.
- Map pgx/no-row/error tới fault taxonomy.

**Acceptance**

- No generated DB model leaks vào domain.
- Repository timeout/cancellation test.

**Verify:** `go test ./internal/platform/postgres -run AuthRepository`.

### RF-AI-035 — Endpoint repository adapter

**Depends:** RF-AI-029, RF-AI-018  
**Files (3/5):**

- `internal/endpoint/repository.go`
- `internal/platform/postgres/endpoint_repository.go`
- `internal/platform/postgres/endpoint_repository_test.go`

**Implement**

- Tenant-scoped application/endpoint/secret repository.
- Transaction callback cho rotate secret.

**Acceptance**

- Cross-tenant result indistinguishable from not found.
- State/version mapping validated.

**Verify:** targeted repository test.

### RF-AI-036 — Event repository adapter

**Depends:** RF-AI-030, RF-AI-018  
**Files (3/5):**

- `internal/event/repository.go`
- `internal/platform/postgres/event_repository.go`
- `internal/platform/postgres/event_repository_test.go`

**Implement**

- Event lookup/list và idempotency conflict mapping.
- Preserve immutable body bytes.

**Acceptance**

- Byte exact round trip.
- Stable cursor.

**Verify:** targeted repository test.

### RF-AI-037 — Delivery repository adapter

**Depends:** RF-AI-031, RF-AI-018  
**Files (3/5):**

- `internal/delivery/repository.go`
- `internal/platform/postgres/delivery_repository.go`
- `internal/platform/postgres/delivery_repository_test.go`

**Implement**

- Claim/reserve/finalize/query mapping.
- Optimistic conflict là typed result, không internal 500.

**Acceptance**

- Concurrent claim chỉ một winner trên PostgreSQL thật.
- Stale finalize không ghi đè.

**Verify:** targeted repository integration test.

### RF-AI-038 — Outbox repository adapter

**Depends:** RF-AI-032, RF-AI-018  
**Files (3/5):**

- `internal/outbox/repository.go`
- `internal/platform/postgres/outbox_repository.go`
- `internal/platform/postgres/outbox_repository_test.go`

**Implement**

- Claim/mark/error/reset/cleanup APIs, typed lease token.

**Acceptance**

- Hai relay không claim cùng row.
- Expired lease reclaim.

**Verify:** targeted repository integration test.

### RF-AI-039 — Replay/audit repository adapter

**Depends:** RF-AI-033, RF-AI-018  
**Files (4/5):**

- `internal/replay/repository.go`
- `internal/audit/repository.go`
- `internal/platform/postgres/replay_repository.go`
- `internal/platform/postgres/replay_repository_test.go`

**Implement**

- Replay job/command/audit mapping.
- Audit metadata redaction.

**Acceptance**

- Resume cursor atomic.
- Duplicate command trả cùng job.

**Verify:** targeted repository integration test.

### RF-AI-040 — Atomic ingest repository transaction

**Depends:** RF-AI-029, RF-AI-030, RF-AI-032, RF-AI-035, RF-AI-036  
**Files (3/5):**

- `internal/event/ingest_store.go`
- `internal/platform/postgres/ingest_store.go`
- `internal/platform/postgres/ingest_store_test.go`

**Implement**

- Một transaction: insert event, snapshot active endpoints, batch insert delivery, insert outbox.
- Constraint-driven concurrent idempotency; không check-then-insert.

**Acceptance**

- Inject failure ở từng statement rollback toàn bộ.
- Concurrent same key tạo một event/fan-out set.
- Zero endpoint vẫn commit event.

**Verify:** targeted PostgreSQL integration test, gồm concurrent case.

## 6. W3 — OpenAPI, control plane và ingestion API

### RF-AI-041 — OpenAPI contract v1

**Depends:** RF-AI-001  
**Files (1/5):**

- `api/openapi.yaml`

**Implement**

- Application/endpoint/event/delivery/replay/health schemas/routes.
- Auth scheme, idempotency header, cursor, error envelope, examples.
- Size/range/enum constraints từ product decisions.

**Acceptance**

- Mọi operation có stable `operationId`.
- Success và documented error status đầy đủ.
- API không nhận `tenant_id` từ body.

**Verify:** OpenAPI validate command.

### RF-AI-042 — Generate strict HTTP server

**Depends:** RF-AI-006, RF-AI-041  
**Files (2/5):**

- `internal/transport/httpapi/generate.go`
- `internal/transport/httpapi/server.gen.go`

**Implement**

- Generate từ pinned oapi tool; không hand-edit generated file.

**Acceptance**

- Std HTTP + strict server compile.
- Regeneration deterministic.

**Verify:** `go generate ./internal/transport/httpapi && make check-generated`.

### RF-AI-043 — HTTP error mapper

**Depends:** RF-AI-014, RF-AI-042  
**Files (3/5):**

- `internal/transport/httpapi/errors.go`
- `internal/transport/httpapi/response.go`
- `internal/transport/httpapi/errors_test.go`

**Implement**

- Map fault code tới status/error envelope.
- Request ID, safe message, optional safe details.

**Acceptance**

- Internal cause/SQL/URL secret không leak.
- 404/409/429/503 mapping golden test.

**Verify:** targeted unit test.

### RF-AI-044 — API key generation và verification

**Depends:** RF-AI-005, RF-AI-012, RF-AI-014, RF-AI-034  
**Files (4/5):**

- `internal/auth/key.go`
- `internal/auth/hasher.go`
- `internal/auth/service.go`
- `internal/auth/service_test.go`

**Implement**

- 256-bit generated key, public prefix, HMAC-SHA256 pepper hash, constant-time compare.
- Expiry/revoke/scope checks.

**Acceptance**

- Raw key chỉ return create-time.
- Wrong/expired/revoked keys indistinguishable.
- No secret log.

**Verify:** `go test ./internal/auth`.

### RF-AI-045 — Authentication middleware

**Depends:** RF-AI-020, RF-AI-042, RF-AI-043, RF-AI-044  
**Files (3/5):**

- `internal/transport/httpapi/auth_middleware.go`
- `internal/transport/httpapi/tenant_context.go`
- `internal/transport/httpapi/auth_middleware_test.go`

**Implement**

- Bearer/API-key parsing, tenant/actor context, route scope enforcement.

**Acceptance**

- Tenant body/header không override authenticated tenant.
- Missing/wrong scope response contract.

**Verify:** targeted HTTP tests.

### RF-AI-046 — Application domain service

**Depends:** RF-AI-012, RF-AI-014, RF-AI-035  
**Files (3/5):**

- `internal/application/model.go`
- `internal/application/service.go`
- `internal/application/service_test.go`

**Implement**

- Create/get/list application với name/status rules và audit hook interface.

**Acceptance**

- Duplicate name typed conflict.
- Tenant-scoped repository calls asserted.

**Verify:** `go test ./internal/application`.

### RF-AI-047 — Application handlers

**Depends:** RF-AI-042, RF-AI-043, RF-AI-045, RF-AI-046  
**Files (3/5):**

- `internal/transport/httpapi/application_handler.go`
- `internal/transport/httpapi/application_mapper.go`
- `internal/transport/httpapi/application_handler_test.go`

**Implement**

- Strict-server application methods, cursor mapping và error contract.

**Acceptance**

- Contract examples pass.
- Tenant isolation comes only from auth context.

**Verify:** targeted HTTP tests.

### RF-AI-048 — Endpoint URL validation và SSRF policy

**Depends:** RF-AI-014  
**Files (3/5):**

- `internal/endpoint/url_policy.go`
- `internal/endpoint/net_policy.go`
- `internal/endpoint/url_policy_test.go`

**Implement**

- Scheme/host/port/IDNA normalization.
- Block loopback, private, link-local, metadata; env-specific HTTP allowance.

**Acceptance**

- Table test IPv4/IPv6/encoded host/userinfo.
- Validation không tự follow/resolve unsafe.

**Verify:** `go test ./internal/endpoint`.

### RF-AI-049 — Endpoint secret encryption

**Depends:** RF-AI-005, RF-AI-012, RF-AI-014  
**Files (4/5):**

- `internal/endpoint/secret.go`
- `internal/endpoint/secret_crypto.go`
- `internal/endpoint/kms.go`
- `internal/endpoint/secret_crypto_test.go`

**Implement**

- Versioned envelope, AES-GCM local adapter, KMS interface, secure nonce.

**Acceptance**

- Tamper/wrong key fails closed.
- Plaintext/redacted types không printable.

**Verify:** `go test ./internal/endpoint -run Secret`.

### RF-AI-050 — Endpoint domain service

**Depends:** RF-AI-035, RF-AI-048, RF-AI-049  
**Files (3/5):**

- `internal/endpoint/model.go`
- `internal/endpoint/service.go`
- `internal/endpoint/service_test.go`

**Implement**

- Create/patch/disable/rotate secret.
- Validate timeout/rate/order/max attempts.

**Acceptance**

- Rotation atomic, old version grace preserved.
- Disabled endpoint không nhận event snapshot mới.

**Verify:** `go test ./internal/endpoint`.

### RF-AI-051 — Endpoint handlers

**Depends:** RF-AI-042, RF-AI-043, RF-AI-045, RF-AI-050  
**Files (3/5):**

- `internal/transport/httpapi/endpoint_handler.go`
- `internal/transport/httpapi/endpoint_mapper.go`
- `internal/transport/httpapi/endpoint_handler_test.go`

**Implement**

- Create/list/patch/rotate endpoints; secret only in create/rotate response.

**Acceptance**

- Cross-tenant returns 404.
- Secret absent from list/get/error/log.

**Verify:** targeted HTTP tests.

### RF-AI-052 — Event payload builder và fingerprint

**Depends:** RF-AI-012, RF-AI-014  
**Files (3/5):**

- `internal/event/payload.go`
- `internal/event/fingerprint.go`
- `internal/event/payload_test.go`

**Implement**

- Validate raw data JSON, compute length-prefixed fingerprint.
- Build immutable webhook body once, hash body.

**Acceptance**

- Golden bytes stable.
- Map iteration không ảnh hưởng output.
- Oversized/invalid JSON reject.

**Verify:** `go test ./internal/event`.

### RF-AI-053 — Event ingestion service

**Depends:** RF-AI-040, RF-AI-052  
**Files (3/5):**

- `internal/event/ingest.go`
- `internal/event/ingest_policy.go`
- `internal/event/ingest_test.go`

**Implement**

- Validate app/status/idempotency input, call atomic store, map same/different fingerprint behavior.

**Acceptance**

- Same key/body returns existing event.
- Same key/different body conflict.
- Accepted response only after commit.

**Verify:** `go test ./internal/event -run Ingest`.

### RF-AI-054 — Event ingestion handler

**Depends:** RF-AI-042, RF-AI-043, RF-AI-045, RF-AI-053  
**Files (3/5):**

- `internal/transport/httpapi/event_ingest_handler.go`
- `internal/transport/httpapi/event_mapper.go`
- `internal/transport/httpapi/event_ingest_handler_test.go`

**Implement**

- Body size limit, `Idempotency-Key`, request mapping và 202 response.

**Acceptance**

- Không đọc body vượt limit.
- Duplicate đúng trả same ID.
- Conflict/error envelope match spec.

**Verify:** targeted HTTP tests.

### RF-AI-055 — Event/delivery query handlers

**Depends:** RF-AI-036, RF-AI-037, RF-AI-042, RF-AI-043, RF-AI-045  
**Files (4/5):**

- `internal/event/query_service.go`
- `internal/delivery/query_service.go`
- `internal/transport/httpapi/query_handler.go`
- `internal/transport/httpapi/query_handler_test.go`

**Implement**

- Get event, list event deliveries, get delivery/attempts, cursor/filter.

**Acceptance**

- Stable pagination.
- Lease/ciphertext/internal DB fields không expose.
- Cross-tenant 404.

**Verify:** targeted service/HTTP tests.

## 7. W4 — RabbitMQ topology và outbox relay

### RF-AI-056 — RabbitMQ message envelope

**Depends:** RF-AI-012, RF-AI-014  
**Files (3/5):**

- `internal/queue/message.go`
- `internal/queue/codec.go`
- `internal/queue/codec_test.go`

**Implement**

- Versioned envelope, AMQP properties builder/parser, IDs/available time/trace context.

**Acceptance**

- Unknown version typed technical error.
- Size bounded; secret/payload absent.
- Fuzz parser không panic.

**Verify:** `go test ./internal/queue` và bounded fuzz run.

### RF-AI-057 — RabbitMQ topology declarer

**Depends:** RF-AI-019, RF-AI-056  
**Files (3/5):**

- `internal/queue/topology.go`
- `internal/queue/names.go`
- `internal/queue/topology_test.go`

**Implement**

- Durable primary/alternate/technical exchanges, quorum queue shards, bindings và policy verification.

**Acceptance**

- Idempotent same config.
- Mismatched queue argument fails readiness.
- Shard/routing mapping deterministic.

**Verify:** unit + RabbitMQ integration topology test.

### RF-AI-058 — Publisher confirm tracker

**Depends:** RF-AI-013, RF-AI-014, RF-AI-019  
**Files (3/5):**

- `internal/queue/confirm_tracker.go`
- `internal/queue/publish_result.go`
- `internal/queue/confirm_tracker_test.go`

**Implement**

- Bounded in-flight publish sequence → outbox correlation.
- Handle ACK/NACK/return/channel close/timeout without assuming return-confirm callback order.

**Acceptance**

- Every registered publish reaches exactly one terminal/unknown result.
- Channel close resolves all pending.
- Race test pass.

**Verify:** `go test -race ./internal/queue -run Confirm`.

### RF-AI-059 — RabbitMQ publisher adapter

**Depends:** RF-AI-056, RF-AI-057, RF-AI-058  
**Files (3/5):**

- `internal/queue/publisher.go`
- `internal/queue/amqp_publisher.go`
- `internal/queue/amqp_publisher_test.go`

**Implement**

- Persistent mandatory publish, confirm mode, alternate route semantics, reconnect channel replacement.

**Acceptance**

- Socket write không được coi success.
- Context timeout trả unknown/transient result.
- No concurrent unsafe channel use.

**Verify:** RabbitMQ integration tests.

### RF-AI-060 — Outbox relay batch service

**Depends:** RF-AI-038, RF-AI-059  
**Files (3/5):**

- `internal/outbox/relay.go`
- `internal/outbox/publish_policy.go`
- `internal/outbox/relay_test.go`

**Implement**

- Claim bounded batch, publish outside DB transaction, mark confirm/error.
- Backoff publish failure và lease recovery.

**Acceptance**

- Crash windows explicitly testable.
- One failed publish không mất other confirm result.
- Shutdown stops claim.

**Verify:** `go test -race ./internal/outbox`.

### RF-AI-061 — Outbox relay run loop

**Depends:** RF-AI-013, RF-AI-015, RF-AI-060  
**Files (3/5):**

- `internal/outbox/runner.go`
- `internal/outbox/runner_metrics.go`
- `internal/outbox/runner_test.go`

**Implement**

- Poll cadence, wake/backoff, bounded concurrency, readiness/lag state.

**Acceptance**

- Empty poll không busy-loop.
- DB/Rabbit outage backoff có jitter.
- Graceful drain bounded.

**Verify:** `go test -race ./internal/outbox -run Runner`.

### RF-AI-062 — Unroutable recovery consumer

**Depends:** RF-AI-038, RF-AI-057, RF-AI-059  
**Files (3/5):**

- `internal/outbox/unroutable_consumer.go`
- `internal/outbox/unroutable_policy.go`
- `internal/outbox/unroutable_consumer_test.go`

**Implement**

- Consume alternate recovery quorum queue manual ACK.
- Atomically reset/recreate outbox with backoff + routing error, sau đó ACK.

**Acceptance**

- DB failure không ACK recovery message.
- Duplicate recovery message idempotent.
- Không hot-loop khi binding vẫn lỗi.

**Verify:** RabbitMQ/PostgreSQL integration test.

### RF-AI-063 — Technical DLQ consumer/inspector

**Depends:** RF-AI-039, RF-AI-057  
**Files (3/5):**

- `internal/queue/technical_dlq.go`
- `internal/queue/technical_record.go`
- `internal/queue/technical_dlq_test.go`

**Implement**

- Parse bounded metadata, persist/audit technical fault hoặc expose inspector interface.
- Không tự replay poison message.

**Acceptance**

- Raw message truncated/redacted.
- Invalid metadata không crash consumer.

**Verify:** targeted tests.

### RF-AI-064 — Outbox reconciler

**Depends:** RF-AI-037, RF-AI-038, RF-AI-013  
**Files (3/5):**

- `internal/outbox/reconciler.go`
- `internal/outbox/invariants.go`
- `internal/outbox/reconciler_test.go`

**Implement**

- Find due delivery thiếu active signal, expired lease, stuck outbox.
- Dry-run/repair idempotent.

**Acceptance**

- Run twice không tạo effect thứ hai.
- Terminal delivery không re-enqueue.

**Verify:** PostgreSQL integration test.

### RF-AI-065 — Wire outbox relay binary

**Depends:** RF-AI-017, RF-AI-021, RF-AI-057, RF-AI-061, RF-AI-062  
**Files (2/5):**

- `cmd/outbox-relay/main.go`
- `internal/app/outboxrelay/app.go`

**Implement**

- Construct pool/supervisor/topology/publisher/relay/recovery/telemetry/health.

**Acceptance**

- Startup fails on invalid topology.
- SIGTERM stop claim, drain confirms, close.

**Verify:** `go build ./cmd/outbox-relay` và process smoke test.

### RF-AI-066 — Outbox happy/outage integration

**Depends:** RF-AI-065  
**Files (3/5):**

- `tests/integration/outbox_publish_test.go`
- `tests/integration/outbox_outage_test.go`
- `tests/integration/helpers/broker.go`

**Implement**

- Confirmed publish mark, broker unavailable accumulation, recovery drain.

**Acceptance**

- Accepted DB outbox survives Rabbit restart.
- Mark only after safe path.

**Verify:** targeted integration suite.

### RF-AI-067 — Outbox duplicate/crash integration

**Depends:** RF-AI-065  
**Files (3/5):**

- `tests/integration/outbox_duplicate_test.go`
- `tests/integration/outbox_crash_window_test.go`
- `tests/integration/helpers/failpoint.go`

**Implement**

- Kill/fail after publish before mark; expired lease republish.

**Acceptance**

- Duplicate signal observed but one logical delivery remains.
- No outbox row stuck forever.

**Verify:** targeted integration suite.

### RF-AI-068 — Unroutable topology integration

**Depends:** RF-AI-062, RF-AI-065  
**Files (2/5):**

- `tests/integration/rabbit_unroutable_test.go`
- `tests/integration/rabbit_topology_mismatch_test.go`

**Implement**

- Remove ready binding → alternate queue → reset outbox; restore → delivery queue.
- Mismatched quorum/classic declaration failure.

**Acceptance**

- No logical signal loss.
- Alert/metric hook invoked.

**Verify:** targeted RabbitMQ integration suite.

## 8. W5 — Delivery worker

### RF-AI-069 — Delivery state machine

**Depends:** RF-AI-014  
**Files (3/5):**

- `internal/delivery/state.go`
- `internal/delivery/transition.go`
- `internal/delivery/transition_test.go`

**Implement**

- Allowed transitions, terminal rules, version/lease preconditions.

**Acceptance**

- Table test mọi transition hợp lệ/không hợp lệ.
- Terminal không quay lại non-terminal; replay tạo record mới.

**Verify:** `go test ./internal/delivery -run Transition`.

### RF-AI-070 — HTTP outcome classifier

**Depends:** RF-AI-014  
**Files (3/5):**

- `internal/delivery/outcome.go`
- `internal/delivery/classifier.go`
- `internal/delivery/classifier_test.go`

**Implement**

- 2xx success; 408/425/429/5xx/network timeout retryable; other 4xx/TLS policy permanent/internal.

**Acceptance**

- Table covers status and wrapped net errors.
- Classifier không dùng error string khi typed signal có sẵn.

**Verify:** targeted unit test.

### RF-AI-071 — HMAC signing và verification

**Depends:** RF-AI-005, RF-AI-012  
**Files (4/5):**

- `internal/signing/signer.go`
- `internal/signing/header.go`
- `internal/signing/verifier.go`
- `internal/signing/signing_test.go`

**Implement**

- Canonical `v1.timestamp.delivery_id.raw_body`, HMAC-SHA256, base64url, kid.
- Constant-time verify và timestamp tolerance.

**Acceptance**

- Golden vectors.
- Fuzz header parser.
- Mutation/wrong secret/expired timestamp fail.

**Verify:** unit + fuzz test.

### RF-AI-072 — SSRF-safe resolver/dialer

**Depends:** RF-AI-048  
**Files (4/5):**

- `internal/httpclient/resolver.go`
- `internal/httpclient/dialer.go`
- `internal/httpclient/netblock.go`
- `internal/httpclient/dialer_test.go`

**Implement**

- Resolve then validate every candidate IP; revalidate actual dial target.
- Block loopback/private/link-local/metadata IPv4/IPv6.

**Acceptance**

- DNS rebinding fake resolver test.
- No fallback to blocked address.

**Verify:** `go test ./internal/httpclient -run Dial`.

### RF-AI-073 — Shared webhook HTTP transport

**Depends:** RF-AI-011, RF-AI-072  
**Files (3/5):**

- `internal/httpclient/client.go`
- `internal/httpclient/response.go`
- `internal/httpclient/client_test.go`

**Implement**

- Shared transport, granular timeout, no redirect, per-host/global connection cap, 64 KiB response cap.

**Acceptance**

- Connection reuse proven.
- Body always close/drain safely.
- Redirect/private target rejected.

**Verify:** `go test -race ./internal/httpclient`.

### RF-AI-074 — Endpoint secret loader/cache

**Depends:** RF-AI-035, RF-AI-049  
**Files (3/5):**

- `internal/endpoint/secret_loader.go`
- `internal/endpoint/secret_cache.go`
- `internal/endpoint/secret_cache_test.go`

**Implement**

- Load version snapshot, decrypt, bounded TTL cache, zero/reference handling.

**Acceptance**

- Rotation không đổi secret của delivery cũ.
- Cache eviction bounded.
- Decrypt error no secret log.

**Verify:** `go test -race ./internal/endpoint -run SecretCache`.

### RF-AI-075 — Delivery claim service

**Depends:** RF-AI-037, RF-AI-056, RF-AI-069  
**Files (3/5):**

- `internal/delivery/claim.go`
- `internal/delivery/message_decision.go`
- `internal/delivery/claim_test.go`

**Implement**

- Parse message, terminal/not-due/leased/due decision, atomic claim.

**Acceptance**

- Terminal duplicate → ACK without HTTP.
- Future scheduled duplicate → ACK because delayed outbox owns wakeup.
- Stale lease behavior explicit.

**Verify:** targeted unit/integration test.

### RF-AI-076 — Attempt reservation

**Depends:** RF-AI-037, RF-AI-069  
**Files (3/5):**

- `internal/delivery/attempt.go`
- `internal/delivery/reserve.go`
- `internal/delivery/reserve_test.go`

**Implement**

- Conditional attempt count increment và insert `started` ngay trước HTTP.

**Acceptance**

- Unique number under concurrency.
- Crash after reserve can become `unknown`.
- Rate/circuit wait không reserve.

**Verify:** targeted PostgreSQL integration test.

### RF-AI-077 — Webhook request executor

**Depends:** RF-AI-070, RF-AI-071, RF-AI-073, RF-AI-074, RF-AI-076  
**Files (3/5):**

- `internal/delivery/executor.go`
- `internal/delivery/request.go`
- `internal/delivery/executor_test.go`

**Implement**

- Load immutable body/snapshot secret, reserve, sign, send, classify, capture bounded response metadata.

**Acceptance**

- Required headers/golden body correct.
- Attempt ID/number stable.
- Timeout and cancellation classified.

**Verify:** `go test ./internal/delivery -run Executor`.

### RF-AI-078 — Attempt finalization

**Depends:** RF-AI-037, RF-AI-069, RF-AI-070, RF-AI-077  
**Files (3/5):**

- `internal/delivery/finalize.go`
- `internal/delivery/result.go`
- `internal/delivery/finalize_test.go`

**Implement**

- Transaction finalize attempt + delivery state; success/permanent terminal path.
- Retryable result returns schedule command cho W6.

**Acceptance**

- ACK eligibility chỉ sau commit.
- Stale lease/finalize không overwrite.
- Response excerpt truncated/redacted.

**Verify:** targeted PostgreSQL integration test.

### RF-AI-079 — RabbitMQ consumer channel owner

**Depends:** RF-AI-019, RF-AI-057, RF-AI-075  
**Files (3/5):**

- `internal/worker/consumer.go`
- `internal/worker/ack_owner.go`
- `internal/worker/consumer_test.go`

**Implement**

- Long-lived manual-ack consumer, per-consumer prefetch, serialize ACK/NACK đúng channel.
- Reconnect invalidates old delivery tags.

**Acceptance**

- Channel close redelivers unacked.
- No ACK on wrong/replaced channel.
- Cancel consumer stops intake.

**Verify:** `go test -race ./internal/worker -run Consumer`.

### RF-AI-080 — Bounded worker dispatcher

**Depends:** RF-AI-015, RF-AI-079  
**Files (3/5):**

- `internal/worker/pool.go`
- `internal/worker/dispatcher.go`
- `internal/worker/dispatcher_test.go`

**Implement**

- Global bounded pool, no goroutine per unbounded delivery, prefetch/slot coordination.

**Acceptance**

- Inflight không vượt config.
- Shutdown drain/cancel behavior deterministic.
- Queue intake pauses khi DB dependency degraded.

**Verify:** `go test -race ./internal/worker`.

### RF-AI-081 — Delivery job orchestrator

**Depends:** RF-AI-075, RF-AI-077, RF-AI-078, RF-AI-079, RF-AI-080  
**Files (3/5):**

- `internal/worker/job.go`
- `internal/worker/orchestrator.go`
- `internal/worker/orchestrator_test.go`

**Implement**

- Message → claim → protection hooks → execute → finalize → ACK decision.
- Preserve ACK boundary across every error.

**Acceptance**

- DB fail after HTTP leaves message unacked.
- Success commit then ACK.
- Permanent failure commit then ACK.

**Verify:** targeted orchestrator tests with failpoints.

### RF-AI-082 — Worker metrics và tracing hooks

**Depends:** RF-AI-017, RF-AI-081  
**Files (3/5):**

- `internal/worker/telemetry.go`
- `internal/delivery/telemetry.go`
- `internal/worker/telemetry_test.go`

**Implement**

- Inflight, attempts, duration, result/error class, redelivery; span link từ message trace.

**Acceptance**

- Không label tenant/endpoint/delivery.
- Retry tạo trace mới với link.

**Verify:** in-memory OTel exporter test.

### RF-AI-083 — Wire worker binary

**Depends:** RF-AI-021, RF-AI-057, RF-AI-074, RF-AI-081, RF-AI-082  
**Files (2/5):**

- `cmd/worker/main.go`
- `internal/app/worker/app.go`

**Implement**

- Compose DB/Rabbit/HTTP/secret/dispatcher/orchestrator/telemetry/health.

**Acceptance**

- Startup verifies topology/dependencies.
- SIGTERM cancel consumer, drain, then close.

**Verify:** `go build ./cmd/worker` và process smoke.

### RF-AI-084 — Wire API binary

**Depends:** RF-AI-021, RF-AI-045, RF-AI-047, RF-AI-051, RF-AI-054, RF-AI-055  
**Files (2/5):**

- `cmd/api/main.go`
- `internal/app/api/app.go`

**Implement**

- Compose repositories/services/strict handlers/middleware/health/telemetry.

**Acceptance**

- Route contract registered once.
- Readiness follows API policy.
- Graceful server shutdown.

**Verify:** `go build ./cmd/api` và route smoke.

### RF-AI-085 — Webhook contract integration

**Depends:** RF-AI-083, RF-AI-084  
**Files (3/5):**

- `tests/integration/webhook_contract_test.go`
- `tests/integration/helpers/target.go`
- `tests/integration/fixtures/signature_vectors.json`

**Implement**

- Ingest → deliver tới mock target; verify exact bytes, headers, signature và DB success attempt.

**Acceptance**

- Mock verifier độc lập với signer implementation.
- Duplicate delivery ID handling demonstrated.

**Verify:** targeted E2E integration.

### RF-AI-086 — Worker crash boundary integration

**Depends:** RF-AI-083  
**Files (3/5):**

- `tests/integration/worker_crash_test.go`
- `tests/integration/attempt_unknown_test.go`
- `tests/integration/helpers/worker_process.go`

**Implement**

- Crash before HTTP, after reserve, after HTTP before finalize và after commit before ACK.

**Acceptance**

- Unknown attempt recorded đúng.
- Duplicate possible nhưng logical delivery eventually terminal.
- Attempt number không reuse.

**Verify:** targeted process integration test.

## 9. W6 — Retry, DLQ và replay

### RF-AI-087 — Retry backoff với full jitter

**Depends:** RF-AI-013, RF-AI-014  
**Files (3/5):**

- `internal/retry/backoff.go`
- `internal/retry/policy.go`
- `internal/retry/backoff_test.go`

**Implement**

- Schedule 5s, 30s, 2m, 10m, 1h, 6h, 24h; full jitter/floor/max budget.

**Acceptance**

- Deterministic injected random.
- Overflow/negative input safe.

**Verify:** `go test ./internal/retry`.

### RF-AI-088 — `Retry-After` parser

**Depends:** RF-AI-013  
**Files (2/5):**

- `internal/retry/retry_after.go`
- `internal/retry/retry_after_test.go`

**Implement**

- Delta seconds + HTTP date, clamp 1s–24h, invalid fallback.

**Acceptance**

- Timezone/past/overflow/fuzz cases.

**Verify:** unit + bounded fuzz.

### RF-AI-089 — Atomic retry scheduling

**Depends:** RF-AI-032, RF-AI-037, RF-AI-078, RF-AI-087, RF-AI-088  
**Files (3/5):**

- `internal/retry/scheduler.go`
- `internal/platform/postgres/retry_store.go`
- `internal/retry/scheduler_test.go`

**Implement**

- Finalize retryable attempt, set `retry_scheduled/next_attempt_at`, insert delayed outbox cùng transaction.

**Acceptance**

- DB rollback không có partial state/outbox.
- Delay là max(policy, valid Retry-After).
- Exhausted budget goes dead.

**Verify:** PostgreSQL integration test.

### RF-AI-090 — Integrate retry into worker

**Depends:** RF-AI-081, RF-AI-089  
**Files (2/5):**

- `internal/worker/orchestrator.go`
- `internal/worker/orchestrator_test.go`

**Implement**

- Retryable outcome uses scheduler trước ACK; business failure không NACK/requeue.

**Acceptance**

- Retry state/outbox committed trước ACK.
- Scheduler error leaves broker message unacked.

**Verify:** targeted orchestrator tests.

### RF-AI-091 — Expired attempt/lease recovery

**Depends:** RF-AI-037, RF-AI-064, RF-AI-089  
**Files (3/5):**

- `internal/delivery/recovery.go`
- `internal/platform/postgres/delivery_recovery.go`
- `internal/delivery/recovery_test.go`

**Implement**

- Expired in-flight lease: mark started attempt unknown, schedule retry/reclaim idempotently.

**Acceptance**

- Late finalize cannot overwrite recovered version.
- Repeated recovery no extra attempt number.

**Verify:** PostgreSQL concurrency integration test.

### RF-AI-092 — Business DLQ service

**Depends:** RF-AI-037, RF-AI-039, RF-AI-089  
**Files (3/5):**

- `internal/delivery/dlq.go`
- `internal/delivery/dlq_query.go`
- `internal/delivery/dlq_test.go`

**Implement**

- Dead transition metadata, tenant/filter/count/query.

**Acceptance**

- Business DLQ state ở DB, không phụ thuộc technical queue.
- Final error safe/truncated.

**Verify:** targeted tests.

### RF-AI-093 — Single replay domain service

**Depends:** RF-AI-035, RF-AI-037, RF-AI-039  
**Files (3/5):**

- `internal/replay/service.go`
- `internal/replay/command.go`
- `internal/replay/service_test.go`

**Implement**

- New delivery generation, `replay_of`, active config/secret snapshot, idempotent command.

**Acceptance**

- Old history immutable.
- Success delivery requires force.
- Disabled endpoint conflict.

**Verify:** `go test ./internal/replay`.

### RF-AI-094 — Single replay HTTP handler

**Depends:** RF-AI-042, RF-AI-043, RF-AI-045, RF-AI-093  
**Files (2/5):**

- `internal/transport/httpapi/replay_handler.go`
- `internal/transport/httpapi/replay_handler_test.go`

**Implement**

- Replay route, idempotency key, force, reason/audit actor.

**Acceptance**

- Double request same key returns same generation.
- Cross-tenant 404.

**Verify:** targeted HTTP tests.

### RF-AI-095 — Batch replay planner

**Depends:** RF-AI-039, RF-AI-092, RF-AI-093  
**Files (3/5):**

- `internal/replay/planner.go`
- `internal/replay/filter.go`
- `internal/replay/planner_test.go`

**Implement**

- Validate filter, dry-run count, hard max, normalized snapshot.

**Acceptance**

- Filter tenant-bound.
- Too broad returns explicit refusal.

**Verify:** targeted unit/integration test.

### RF-AI-096 — Batch replay runner

**Depends:** RF-AI-015, RF-AI-039, RF-AI-095  
**Files (3/5):**

- `internal/replay/runner.go`
- `internal/replay/checkpoint.go`
- `internal/replay/runner_test.go`

**Implement**

- Claim job, cursor batches, create replay generations, progress/cancel/resume.

**Acceptance**

- Restart resumes without duplicate generation.
- Bounded transaction/batch/concurrency.

**Verify:** PostgreSQL integration test.

### RF-AI-097 — Batch replay HTTP handlers

**Depends:** RF-AI-042, RF-AI-043, RF-AI-045, RF-AI-095, RF-AI-096  
**Files (3/5):**

- `internal/transport/httpapi/replay_batch_handler.go`
- `internal/transport/httpapi/replay_job_handler.go`
- `internal/transport/httpapi/replay_batch_handler_test.go`

**Implement**

- Dry-run/create/get/cancel job endpoints theo OpenAPI.

**Acceptance**

- Async response/progress contract.
- No unbounded sync work trong request.

**Verify:** targeted HTTP tests.

### RF-AI-098 — Retry/429 E2E

**Depends:** RF-AI-090, RF-AI-083, RF-AI-084  
**Files (3/5):**

- `tests/e2e/retry_5xx_test.go`
- `tests/e2e/retry_429_test.go`
- `tests/e2e/helpers/clock_target.go`

**Implement**

- 500→200, 429 delta/date, timeout→retry.

**Acceptance**

- Không retry sớm.
- Attempt history/error class chính xác.

**Verify:** targeted E2E.

### RF-AI-099 — Dead/replay E2E

**Depends:** RF-AI-092, RF-AI-094, RF-AI-097  
**Files (2/5):**

- `tests/e2e/dead_replay_test.go`
- `tests/e2e/batch_replay_test.go`

**Implement**

- Exhaust retry → dead → single replay success; batch dry-run/run/resume.

**Acceptance**

- History generation immutable/link đúng.
- Idempotency pass.

**Verify:** targeted E2E.

### RF-AI-100 — Wire reconciler/replay runner

**Depends:** RF-AI-064, RF-AI-091, RF-AI-096  
**Files (3/5):**

- `internal/app/worker/app.go`
- `internal/app/outboxrelay/app.go`
- `cmd/maintenance/main.go`

**Implement**

- Schedule maintenance/replay loops theo role/config; maintenance CLI dry-run/repair.

**Acceptance**

- Single leader/lease prevents duplicate maintenance effect.
- Shutdown bounded.

**Verify:** build all commands + runner tests.

## 10. W7 — Quota, rate limit, fairness, circuit và observability

### RF-AI-101 — In-memory limiter registry

**Depends:** RF-AI-005, RF-AI-013  
**Files (3/5):**

- `internal/ratelimit/registry.go`
- `internal/ratelimit/policy.go`
- `internal/ratelimit/registry_test.go`

**Implement**

- `x/time/rate`, keyed entry, bounded size/TTL eviction, config update.

**Acceptance**

- Registry memory bounded.
- Race test/clock deterministic.
- Restart/local-state limitation documented in code comment.

**Verify:** `go test -race ./internal/ratelimit`.

### RF-AI-102 — Tenant ingest quota

**Depends:** RF-AI-034, RF-AI-053, RF-AI-101  
**Files (3/5):**

- `internal/tenant/quota.go`
- `internal/event/ingest_policy.go`
- `internal/tenant/quota_test.go`

**Implement**

- Per-second burst + monthly event policy trước ingest; typed retry delay.

**Acceptance**

- Tenant A không ảnh hưởng B.
- Quota rejection không tạo event/outbox.

**Verify:** targeted race/unit tests.

### RF-AI-103 — API quota response

**Depends:** RF-AI-043, RF-AI-054, RF-AI-102  
**Files (2/5):**

- `internal/transport/httpapi/event_ingest_handler.go`
- `internal/transport/httpapi/event_ingest_handler_test.go`

**Implement**

- Map quota to 429, `Retry-After` và safe quota headers.

**Acceptance**

- Headers/status match OpenAPI.
- Monthly exhaustion không nói sai reset.

**Verify:** targeted HTTP tests.

### RF-AI-104 — Endpoint delivery rate limit

**Depends:** RF-AI-074, RF-AI-081, RF-AI-101  
**Files (3/5):**

- `internal/delivery/rate_gate.go`
- `internal/worker/orchestrator.go`
- `internal/delivery/rate_gate_test.go`

**Implement**

- Acquire/reserve endpoint token trước attempt reservation; delayed signal khi wait dài.

**Acceptance**

- Wait không tiêu attempt.
- Request rate trong tolerance.
- Không giữ HTTP slot khi scheduled later.

**Verify:** deterministic rate test + orchestrator test.

### RF-AI-105 — Per-tenant inflight fairness

**Depends:** RF-AI-080  
**Files (3/5):**

- `internal/worker/fairness.go`
- `internal/worker/tenant_bucket.go`
- `internal/worker/fairness_test.go`

**Implement**

- Bounded logical tenant buckets, deficit/weighted round robin, per-tenant inflight.

**Acceptance**

- Noisy tenant 100× không starve tenant nhỏ.
- Bucket eviction bounded.

**Verify:** race + deterministic scheduling test.

### RF-AI-106 — Integrate fairness dispatcher

**Depends:** RF-AI-080, RF-AI-105  
**Files (2/5):**

- `internal/worker/dispatcher.go`
- `internal/worker/dispatcher_test.go`

**Implement**

- Feed consumed messages vào fair scheduler mà không vượt broker prefetch/global slots.

**Acceptance**

- No message lost khi tenant bucket full; ACK ownership unchanged.

**Verify:** `go test -race ./internal/worker`.

### RF-AI-107 — Endpoint circuit breaker state machine

**Depends:** RF-AI-013, RF-AI-070  
**Files (3/5):**

- `internal/circuitbreaker/breaker.go`
- `internal/circuitbreaker/policy.go`
- `internal/circuitbreaker/breaker_test.go`

**Implement**

- Closed/open/half-open, sample threshold, cooldown/backoff, bounded probes.

**Acceptance**

- Permanent payload 4xx không trip.
- Timeout/429/5xx theo policy.
- Race/deterministic clock pass.

**Verify:** `go test -race ./internal/circuitbreaker`.

### RF-AI-108 — Circuit breaker registry

**Depends:** RF-AI-101, RF-AI-107  
**Files (3/5):**

- `internal/circuitbreaker/registry.go`
- `internal/circuitbreaker/snapshot.go`
- `internal/circuitbreaker/registry_test.go`

**Implement**

- Endpoint-scoped bounded/evictable state và observable snapshot.

**Acceptance**

- No unbounded endpoint map.
- Restart limitation explicit.

**Verify:** targeted race test.

### RF-AI-109 — Integrate circuit breaker

**Depends:** RF-AI-081, RF-AI-089, RF-AI-108  
**Files (2/5):**

- `internal/worker/orchestrator.go`
- `internal/worker/orchestrator_test.go`

**Implement**

- Check breaker trước reserve; open schedules delayed outbox without consuming attempt; outcome updates breaker.

**Acceptance**

- Timeout storm không chiếm HTTP pool.
- Half-open concurrency bounded.

**Verify:** orchestrator integration test.

### RF-AI-110 — Application metrics instruments

**Depends:** RF-AI-017  
**Files (4/5):**

- `internal/observability/metrics/http.go`
- `internal/observability/metrics/outbox.go`
- `internal/observability/metrics/delivery.go`
- `internal/observability/metrics/metrics_test.go`

**Implement**

- Instruments theo architecture §17, approved low-cardinality attributes.

**Acceptance**

- Không tenant/endpoint/event ID labels.
- Units/names/histogram boundaries consistent.

**Verify:** OTel in-memory metric test.

### RF-AI-111 — Instrument HTTP/outbox paths

**Depends:** RF-AI-060, RF-AI-084, RF-AI-110  
**Files (3/5):**

- `internal/transport/httpserver/middleware.go`
- `internal/outbox/runner_metrics.go`
- `internal/observability/metrics/instrumentation_test.go`

**Implement**

- Request latency/status, events accepted/rejected, outbox pending/oldest/publish result.

**Acceptance**

- Route template, không raw URL label.
- Error paths record once.

**Verify:** metrics test.

### RF-AI-112 — Instrument RabbitMQ/worker/protection

**Depends:** RF-AI-058, RF-AI-082, RF-AI-104, RF-AI-108, RF-AI-110  
**Files (4/5):**

- `internal/queue/telemetry.go`
- `internal/worker/telemetry.go`
- `internal/ratelimit/telemetry.go`
- `internal/circuitbreaker/telemetry.go`

**Implement**

- Confirm/return/redelivery/ready-unacked observer hook, inflight, rate delay, circuit count.

**Acceptance**

- Metric callback không block message hot path.
- Cardinality bounded.

**Verify:** package tests + metric snapshot.

### RF-AI-113 — Trace asynchronous links

**Depends:** RF-AI-017, RF-AI-056, RF-AI-060, RF-AI-081  
**Files (3/5):**

- `internal/observability/otel/links.go`
- `internal/outbox/trace.go`
- `internal/worker/trace.go`

**Implement**

- Serialize safe trace context in message; outbox publish/consume/retry span links.

**Acceptance**

- Retry không giữ original span open.
- Invalid external trace context ignored safely.

**Verify:** in-memory trace graph test.

### RF-AI-114 — Ordered delivery sequence schema

**Depends:** RF-AI-003, RF-AI-025  
**Files (2/5):**

- `migrations/00006_ordered_delivery_sequence.sql`
- `tests/integration/schema_ordering_test.go`

**Implement**

- Chỉ thực hiện nếu ADR-006 `Accepted`.
- Endpoint delivery sequence, blocked-by query/index/invariant.

**Acceptance**

- Ingest assigns monotonic sequence per endpoint trong transaction.
- Migration compatible với unordered rows.

**Verify:** migration integration test.

### RF-AI-115 — Ordered claim repository

**Depends:** RF-AI-031, RF-AI-037, RF-AI-114  
**Files (3/5):**

- `internal/platform/postgres/ordered_delivery.go`
- `internal/delivery/ordered_repository.go`
- `internal/platform/postgres/ordered_delivery_test.go`

**Implement**

- Advisory lock/sequence predecessor check; expose blocked delivery.

**Acceptance**

- Multiple workers không claim concurrent cùng endpoint.
- Retry N blocks N+1.

**Verify:** concurrent PostgreSQL integration test.

### RF-AI-116 — Ordered worker gate

**Depends:** RF-AI-075, RF-AI-081, RF-AI-115  
**Files (3/5):**

- `internal/delivery/order_gate.go`
- `internal/worker/orchestrator.go`
- `internal/delivery/order_gate_test.go`

**Implement**

- Gate ordered endpoints; blocked signal scheduled lại và ACK hiện tại, không giữ worker.

**Acceptance**

- Unordered endpoint vẫn parallel.
- Replay appended theo accepted ADR.

**Verify:** orchestrator concurrency test.

### RF-AI-117 — Ordered mode E2E

**Depends:** RF-AI-116  
**Files (2/5):**

- `tests/e2e/ordered_delivery_test.go`
- `tests/e2e/ordered_poison_test.go`

**Implement**

- Concurrent ingest same endpoint, retry poison, cancel/replay rule.

**Acceptance**

- Target observes order.
- Head-of-line visibility verified.

**Verify:** targeted E2E.

### RF-AI-118 — Grafana operational dashboard

**Depends:** RF-AI-009, RF-AI-110, RF-AI-111, RF-AI-112  
**Files (2/5):**

- `dashboards/relayforge-overview.json`
- `docs/dashboard-guide.md`

**Implement**

- Panels ingest, outbox, Rabbit ready/unacked/confirm, delivery latency/result, retry/dead, worker, DB, circuit.

**Acceptance**

- Queries match emitted metric names.
- Units/legends/thresholds meaningful.
- No high-cardinality variable.

**Verify:** JSON parse + Grafana import smoke.

### RF-AI-119 — Alert rules

**Depends:** RF-AI-110, RF-AI-118  
**Files (3/5):**

- `deploy/prometheus-alerts.yaml`
- `docs/alerts.md`
- `tests/observability/alert_rules_test.go`

**Implement**

- SLO burn, outbox oldest, queue growth, DLQ, DB pool, worker lease expiry, Rabbit confirm/quorum.

**Acceptance**

- Each alert has impact, threshold rationale, runbook link.
- Rule syntax pass.

**Verify:** `promtool check rules`.

### RF-AI-120 — Readiness degradation policy

**Depends:** RF-AI-021, RF-AI-061, RF-AI-119  
**Files (3/5):**

- `internal/health/degradation.go`
- `internal/health/service.go`
- `internal/health/degradation_test.go`

**Implement**

- API reject/not-ready khi outbox age/storage safety threshold; role-specific dependency degradation.

**Acceptance**

- Short Rabbit outage không ngay lập tức stop ingest.
- Safety limit vượt thì 503 trước DB full.

**Verify:** targeted health tests.

## 11. W8 — Verification, performance, operations và release

### RF-AI-121 — E2E happy/idempotency suite

**Depends:** RF-AI-065, RF-AI-083, RF-AI-084, RF-AI-085  
**Files (3/5):**

- `tests/e2e/happy_path_test.go`
- `tests/e2e/idempotency_test.go`
- `tests/e2e/helpers/stack.go`

**Implement**

- Clean stack → seed → endpoint → ingest → success/query.
- 100 concurrent same key và cross-tenant same key.

**Acceptance**

- Một event/fan-out set.
- Accepted event terminal.

**Verify:** E2E target.

### RF-AI-122 — Tenant isolation security suite

**Depends:** RF-AI-084, RF-AI-094, RF-AI-097  
**Files (3/5):**

- `tests/security/tenant_api_test.go`
- `tests/security/tenant_repository_test.go`
- `tests/security/fixtures.go`

**Implement**

- Cross-tenant get/update/list/replay/key/endpoint attempts.

**Acceptance**

- No data/count/timing-obvious enumeration beyond policy.
- Every public resource route covered.

**Verify:** security test target.

### RF-AI-123 — SSRF security suite

**Depends:** RF-AI-072, RF-AI-073  
**Files (3/5):**

- `tests/security/ssrf_url_test.go`
- `tests/security/ssrf_dns_rebind_test.go`
- `tests/security/ssrf_redirect_test.go`

**Implement**

- IPv4/IPv6, mixed encoding, redirect, DNS rebind, metadata host, userinfo/port.

**Acceptance**

- No request reaches blocked test listener.
- Allowed public/local-dev case explicit.

**Verify:** security test target.

### RF-AI-124 — Secret/redaction security suite

**Depends:** RF-AI-016, RF-AI-044, RF-AI-049, RF-AI-074  
**Files (3/5):**

- `tests/security/secrets_test.go`
- `tests/security/log_redaction_test.go`
- `tests/security/fixtures/secrets.json`

**Implement**

- Scan DB/API/log/error/trace outputs for raw key/secret/payload sentinel.

**Acceptance**

- Sentinel absent ngoài one-time authorized response.
- Ciphertext tamper fails.

**Verify:** security test target.

### RF-AI-125 — RabbitMQ failure chaos scripts

**Depends:** RF-AI-066, RF-AI-067, RF-AI-068  
**Files (4/5):**

- `tests/chaos/rabbit_restart.sh`
- `tests/chaos/rabbit_quorum_loss.sh`
- `tests/chaos/rabbit_binding_loss.sh`
- `tests/chaos/README.md`

**Implement**

- Repeatable injected restart, majority loss/recovery, binding removal.
- Bounded timeout và cleanup trap.

**Acceptance**

- Expected behavior/metric/recovery documented.
- Không destructive ngoài named Compose services/vhost.

**Verify:** run scripts trên disposable stack.

### RF-AI-126 — PostgreSQL/worker failure chaos scripts

**Depends:** RF-AI-086, RF-AI-091, RF-AI-120  
**Files (4/5):**

- `tests/chaos/postgres_outage.sh`
- `tests/chaos/worker_kill.sh`
- `tests/chaos/db_pressure.sh`
- `tests/chaos/worker_shutdown.sh`

**Implement**

- DB outage, worker kill at failpoints, bounded disk-pressure simulation, SIGTERM inflight.

**Acceptance**

- Cleanup safe.
- Expected duplicates/unknown attempts and readiness transitions asserted.

**Verify:** run on disposable stack only.

### RF-AI-127 — k6 steady/peak profiles

**Depends:** RF-AI-121  
**Files (4/5):**

- `tests/load/lib/client.js`
- `tests/load/steady.js`
- `tests/load/peak.js`
- `tests/load/config.js`

**Implement**

- 60 event/s steady, 500 event/s peak, payload/fan-out config, thresholds.

**Acceptance**

- Idempotency keys unique/reproducible.
- p99/error/accepted checks.
- No hardcoded credential.

**Verify:** k6 dry-run/small local execution.

### RF-AI-128 — k6 slow/noisy/high-fanout profiles

**Depends:** RF-AI-127  
**Files (4/5):**

- `tests/load/slow_target.js`
- `tests/load/noisy_tenant.js`
- `tests/load/high_fanout.js`
- `tests/load/README.md`

**Implement**

- Slow target, 10% 500, tenant 100×, 100 endpoint/event.

**Acceptance**

- Profiles declare hardware/config/data assumptions.
- Fairness/lag/drain thresholds defined.

**Verify:** small local runs.

### RF-AI-129 — Race/fuzz CI expansion

**Depends:** RF-AI-071, RF-AI-088, RF-AI-101, RF-AI-107  
**Files (4/5):**

- `.github/workflows/race-fuzz.yml`
- `scripts/run-fuzz.sh`
- `docs/testing.md`
- `Makefile`

**Implement**

- Nightly/full race, bounded fuzz corpus/time cho signature, Retry-After, message envelope, JSON input.

**Acceptance**

- Timeouts/artifacts/reproduction command documented.
- No unbounded CI run.

**Verify:** workflow parse + local short target.

### RF-AI-130 — Benchmark suite

**Depends:** RF-AI-052, RF-AI-058, RF-AI-071, RF-AI-087  
**Files (4/5):**

- `tests/benchmark/signing_test.go`
- `tests/benchmark/json_test.go`
- `tests/benchmark/confirm_tracker_test.go`
- `tests/benchmark/retry_test.go`

**Implement**

- Allocation/time benchmark với realistic payload/concurrency.

**Acceptance**

- `ReportAllocs`, fixed fixtures, no network noise.
- Benchmark names/config reproducible.

**Verify:** `go test -bench=. -benchmem ./tests/benchmark`.

### RF-AI-131 — Profiling harness

**Depends:** RF-AI-127, RF-AI-130  
**Files (4/5):**

- `internal/transport/debug/pprof.go`
- `internal/transport/debug/pprof_test.go`
- `scripts/capture-profile.sh`
- `docs/profiling.md`

**Implement**

- Pprof internal-only/config-gated; capture CPU/heap/goroutine/mutex profiles.

**Acceptance**

- Not exposed on public listener.
- Script records commit/config/workload.

**Verify:** local profile capture.

### RF-AI-132 — Performance report baseline

**Depends:** RF-AI-127, RF-AI-128, RF-AI-130, RF-AI-131  
**Files (2/5):**

- `docs/performance-report.md`
- `docs/capacity-planning.md`

**Implement**

- Hardware/container/tool versions, workload, baseline, bottleneck, one controlled optimization, before/after.

**Acceptance**

- Không claim design target là measured.
- Raw command/result location và uncertainty ghi rõ.

**Verify:** reviewer reproduce one profile.

### RF-AI-133 — Threat model

**Depends:** RF-AI-002, RF-AI-004, RF-AI-122, RF-AI-123, RF-AI-124  
**Files (2/5):**

- `docs/threat-model.md`
- `docs/security-checklist.md`

**Implement**

- Assets/trust boundaries/actors/threats/controls/residual risk: auth, tenant, SSRF, payload, key/KMS, replay abuse, DoS.

**Acceptance**

- Mỗi control link code/test/metric.
- Residual risks và owner rõ.

**Verify:** security review checklist.

### RF-AI-134 — Operational runbook: dependencies

**Depends:** RF-AI-119, RF-AI-125, RF-AI-126  
**Files (3/5):**

- `docs/runbooks/rabbitmq.md`
- `docs/runbooks/postgresql.md`
- `docs/runbooks/worker.md`

**Implement**

- Symptom, impact, checks, mitigate, recover, verify, escalate.
- Rebuild topology/reconcile; DB PITR caveat; stuck worker/lease.

**Acceptance**

- Commands safe/scoped.
- Alert links match.

**Verify:** tabletop exercise.

### RF-AI-135 — Operational runbook: delivery

**Depends:** RF-AI-092, RF-AI-098, RF-AI-099, RF-AI-119  
**Files (3/5):**

- `docs/runbooks/delivery-failures.md`
- `docs/runbooks/dlq-replay.md`
- `docs/runbooks/secret-rotation.md`

**Implement**

- Endpoint outage/429/timeout, DLQ growth/replay, secret rotate/rollback.

**Acceptance**

- Không khuyên replay success hàng loạt thiếu guard.
- Audit/metric verification included.

**Verify:** tabletop exercise với mock target.

### RF-AI-136 — Backup restore và queue rebuild drill

**Depends:** RF-AI-064, RF-AI-134  
**Files (4/5):**

- `scripts/backup-postgres.sh`
- `scripts/restore-postgres.sh`
- `scripts/rebuild-queue.sh`
- `docs/disaster-recovery.md`

**Implement**

- Scoped backup/restore disposable DB; recreate topology và delivery signal từ DB dry-run/execute.

**Acceptance**

- Scripts require explicit target/environment confirmation.
- Count/hash verification trước/sau.
- Không dùng destructive broad path.

**Verify:** disposable restore drill.

### RF-AI-137 — SLO definitions và recording rules

**Depends:** RF-AI-110, RF-AI-118, RF-AI-119  
**Files (3/5):**

- `deploy/prometheus-recording-rules.yaml`
- `docs/slo.md`
- `tests/observability/slo_rules_test.go`

**Implement**

- Ingest availability/latency, first-attempt delay, outbox/queue lag và error budget.

**Acceptance**

- Good/valid event denominator rõ.
- Dependency unhealthy exclusions không che incident.

**Verify:** promtool + fixture query test.

### RF-AI-138 — README production-quality quickstart

**Depends:** RF-AI-007, RF-AI-121, RF-AI-132, RF-AI-133  
**Files (2/5):**

- `README.md`
- `docs/quickstart.md`

**Implement**

- Problem, diagram, <5 minute start, sample curl, verifier, guarantee, benchmark summary, failure behavior, trade-offs/non-goals.

**Acceptance**

- Clean checkout instructions reproducible.
- Không quảng cáo exactly-once.
- Technology/ADR links.

**Verify:** follow quickstart trên clean/disposable environment.

### RF-AI-139 — Demo script và mock target CLI

**Depends:** RF-AI-098, RF-AI-099, RF-AI-138  
**Files (4/5):**

- `cmd/mock-target/main.go`
- `internal/mocktarget/server.go`
- `scripts/demo.sh`
- `docs/demo-script.md`

**Implement**

- Configurable 2xx/500/429/timeout/signature verify; scripted 3–5 minute flow.

**Acceptance**

- Demo covers idempotency, retry, dead/replay, Rabbit outage, dashboard.
- Cleanup idempotent.

**Verify:** full demo run.

### RF-AI-140 — Release workflow và checklist

**Depends:** RF-AI-129, RF-AI-132, RF-AI-136, RF-AI-138  
**Files (4/5):**

- `.github/workflows/release.yml`
- `docs/release-checklist.md`
- `CHANGELOG.md`
- `scripts/release-smoke.sh`

**Implement**

- Tagged build, pinned toolchain, tests, image/SBOM/signing hooks, migration compatibility, smoke.

**Acceptance**

- No publish on untrusted PR.
- Artifact version traceable.
- Rollback/known limitations checklist.

**Verify:** dry-run release without external publish.

## 12. Task dependencies quan trọng

```mermaid
flowchart TD
    D["001 product decisions"] --> M["005 module manifest"]
    D --> S["023-027 schema"]
    M --> P["011-022 platform"]
    S --> Q["028-033 generated queries"]
    Q --> R["034-040 repositories"]
    D --> O["041 OpenAPI"]
    O --> H["042-055 API"]
    R --> H
    P --> H
    R --> B["056-068 outbox/RabbitMQ"]
    B --> W["069-086 worker"]
    H --> W
    W --> Y["087-100 retry/replay"]
    Y --> G["101-120 protection/observability"]
    G --> V["121-140 verification/release"]
```

## 13. Parallelization guide

Các nhóm có thể chạy song song sau khi dependency đã done và allowlist không overlap:

- RF-AI-011, 012, 013, 014 sau RF-AI-005.
- RF-AI-016, 017, 018, 019 sau config/lifecycle dependency tương ứng.
- RF-AI-023→027 phải tuần tự vì migration; test trong từng task độc lập.
- RF-AI-028→033 có thể song song sau toàn bộ migrations/config sqlc.
- RF-AI-034→039 có thể song song theo generated package.
- RF-AI-046, 048, 049, 052 có thể song song.
- RF-AI-056, 069, 070, 071, 072 có thể song song khi platform sẵn sàng.
- RF-AI-087, 088, 101, 107 có thể song song.
- RF-AI-122, 123, 124 có thể song song.
- RF-AI-125, 126, 127/128 có thể chạy trên các disposable stack riêng.

Không chạy song song:

- Task cùng sửa `internal/worker/orchestrator.go`: RF-AI-081 → 090 → 104 → 109 → 116.
- Task cùng sửa `internal/transport/httpapi/event_ingest_handler.go`: RF-AI-054 → 103.
- Task cùng sửa `internal/app/*/app.go`: wiring tasks theo dependency.
- Task sửa `Makefile`: RF-AI-007 → 129.
- Task sửa ADR index: RF-AI-002 → 003 → 004.

## 14. Review checklist cho từng task

- [ ] Changed files ≤ 5 và nằm đúng allowlist.
- [ ] Không có drive-by format/refactor.
- [ ] Dependency tasks thực sự đã tồn tại/pass.
- [ ] Test happy + failure path.
- [ ] Context/timeout/cancellation đúng.
- [ ] Transaction/ACK boundary không thay đổi ngoài ADR.
- [ ] Tenant predicate/authorization đầy đủ.
- [ ] Không leak secret/payload/response.
- [ ] Error typed/wrapped.
- [ ] Goroutine/channel/body/rows đóng đúng.
- [ ] Metric labels bounded.
- [ ] Generated files reproducible.
- [ ] RTK version/commands và raw-output exceptions được báo cáo.
- [ ] GitNexus index fresh; query/context/impact trước thay đổi và `detect_changes` sau thay đổi có evidence.
- [ ] Graph conclusion đã được xác minh bằng source/`rg`/compiler/test.
- [ ] Verify command pass và evidence được báo cáo.
- [ ] Assumption/follow-up/known limitation rõ.

## 15. Điều kiện dừng của agent

Agent phải dừng và báo blocker thay vì tự quyết nếu:

- product decision/ADR cần thiết chưa accepted;
- task cần file thứ 6;
- cần dependency chưa có trong manifest/technology catalog;
- migration đã merge cần sửa;
- public API/schema/delivery semantics phải đổi;
- cần quyền external publish/deploy/secret;
- RTK/GitNexus bắt buộc thiếu hoặc stale và chưa có reviewer-approved fallback;
- GitNexus blast radius vượt allowlist 5 file;
- test chứng minh architecture assumption sai;
- worktree có user change chồng lên allowlist mà không thể merge an toàn.
