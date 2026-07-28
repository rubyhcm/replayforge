# RelayForge — Thiết kế kiến trúc hệ thống

| Thuộc tính | Giá trị |
|---|---|
| Trạng thái | Proposed |
| Phiên bản | 1.0 |
| Phạm vi | MVP có đường nâng cấp tới production |
| Delivery contract | At-least-once |
| Source of truth | PostgreSQL |
| Message transport | RabbitMQ quorum queues |

Tài liệu này cụ thể hóa [requirements.md](../requirements.md). Lý do chọn runtime, database, broker, protocol, thư viện và các phương án bị loại được quản lý trong [technology-decisions.md](./technology-decisions.md). Quy trình AI agent dùng RTK/GitNexus để giới hạn context và kiểm tra blast radius nằm tại [ai-agent-tooling.md](./ai-agent-tooling.md). Những con số chưa có benchmark được ghi rõ là giả định hoặc design target.

## 1. Tóm tắt quyết định

RelayForge được xây theo **modular monolith**, dùng chung một codebase nhưng chạy thành ba process độc lập:

1. `api`: nhận và truy vấn event, quản lý application/endpoint, replay.
2. `outbox-relay`: publish công việc đã commit từ PostgreSQL sang RabbitMQ.
3. `worker`: lấy công việc, áp dụng policy và gửi webhook.

PostgreSQL là nguồn dữ liệu chuẩn cho event, delivery, attempt, retry và audit. RabbitMQ là lớp vận chuyển work signal, không phải nguồn dữ liệu nghiệp vụ. Event và outbox record được ghi trong cùng transaction. Consumer và mọi command thay đổi trạng thái đều idempotent.

Hệ thống cam kết:

- API chỉ trả `202 Accepted` sau khi event, delivery và outbox đã commit.
- Một event đã được xác nhận sẽ không mất trong fault model process/broker đơn lẻ; thảm họa mất PostgreSQL tuân theo RPO backup ở mục 18.
- Delivery là at-least-once; phía nhận phải deduplicate bằng stable delivery ID.
- Retry có giới hạn, có jitter, tôn trọng `Retry-After`, sau đó chuyển `dead`.
- Tenant và endpoint có quota/rate limit độc lập.
- Có lịch sử attempt, replay, audit, metric và trace để điều tra sự cố.

Hệ thống không cam kết:

- Exactly-once tại webhook đích.
- Global ordering.
- Gửi tức thời khi endpoint hoặc dependency đang lỗi.
- Isolation vật lý giữa tenant ở phiên bản đầu.

## 2. Mục tiêu và phạm vi

### 2.1 Mục tiêu chức năng

- Quản lý tenant, API key, application và webhook endpoint.
- Nhận event không đồng bộ, hỗ trợ `Idempotency-Key`.
- Fan-out một event tới tất cả endpoint active của application tại thời điểm ingest.
- Ký request bằng HMAC và hỗ trợ rotate secret không làm hỏng delivery đang chờ.
- Retry lỗi tạm thời; không retry lỗi vĩnh viễn.
- Rate limit theo tenant và endpoint.
- Tra cứu event, delivery, attempt và nguyên nhân thất bại.
- Replay một delivery hoặc một tập delivery có filter và giới hạn.
- Health check, metric, trace và structured log.

### 2.2 Non-goals của MVP

- Biến đổi payload theo endpoint.
- Filter event bằng expression phức tạp.
- Multi-region active-active.
- Exactly-once delivery.
- Workflow orchestration tổng quát.
- Broker là nguồn dữ liệu có retention vô hạn.
- Kubernetes operator hoặc service mesh.
- Billing hoàn chỉnh.
- UI quản trị lớn; dashboard nghiệp vụ chỉ cần read-only cơ bản.

### 2.3 Giả định capacity ban đầu

Các con số dưới đây là **design target**, không phải benchmark đã được chứng minh. Performance report phải thay chúng bằng kết quả đo trên phần cứng được ghi rõ.

| Tham số | Baseline | Peak thiết kế |
|---|---:|---:|
| Tenant active | 100 | 1.000 |
| Event/ngày | 5 triệu | 20 triệu |
| Fan-out trung bình | 3 endpoint | 10 endpoint |
| Event ingest/giây | 60 trung bình | 500 |
| Delivery attempt/giây | 180 trung bình | 2.000 |
| Payload p95 / tối đa | 8 KiB / 256 KiB | cấu hình được |
| Endpoint/tenant | 20 trung bình | 1.000 |
| Retention event/delivery | 30 ngày | theo plan |
| Retention attempt | 90 ngày | archive hoặc xóa theo partition |
| Số attempt tối đa | 8 | cấu hình theo tenant |

Ước lượng ở baseline:

- `5M × 3 = 15M` delivery mới/ngày.
- Nếu trung bình 1,2 attempt/delivery: `18M` attempt/ngày.
- Với khoảng 0,7 KiB metadata/attempt chưa tính index: xấp xỉ 12,6 GiB/ngày trước compression/overhead.
- Payload event chỉ lưu một lần; queue message chỉ chứa ID và routing metadata, không nhân bản payload.
- `delivery_attempts` là bảng tăng nhanh nhất, do đó cần partition theo thời gian và retention rõ ràng trước khi tải thật đạt baseline.

## 3. Nguyên tắc thiết kế

1. **Durability trước throughput**: acknowledge cho producer chỉ sau database commit.
2. **State trong database, signal trong broker**: mất hoặc trùng signal có thể tự phục hồi từ database.
3. **Idempotent ở mọi boundary**: API, relay, consumer, replay và state transition.
4. **Bounded concurrency**: mọi queue, goroutine pool và connection pool đều có giới hạn.
5. **Tenant-aware từ đầu**: query, unique key, quota, metric và audit đều mang tenant context.
6. **Failure là trạng thái bình thường**: timeout, duplicate, process crash và partial failure có đường phục hồi xác định.
7. **Đo trước khi tối ưu**: partition, Redis và service split chỉ được thêm khi metric chứng minh nhu cầu.

### 3.1 Vì sao chọn RabbitMQ thay vì Kafka

Kafka và RabbitMQ đều có thể đáp ứng at-least-once ở boundary broker, nhưng chúng tối ưu cho hai mô hình khác nhau:

| Tiêu chí | RabbitMQ quorum queues | Kafka | Quyết định cho RelayForge |
|---|---|---|---|
| Vai trò chính | Work queue, competing consumers | Distributed append-only event log | RelayForge cần work signal; PostgreSQL đã là source of truth |
| Hoàn thành công việc | Manual ack, unacked tự requeue khi connection mất | Consumer commit offset | Ack theo từng delivery tự nhiên hơn với RabbitMQ |
| Backpressure | Per-consumer prefetch | Poll batch và consumer lag | Prefetch map trực tiếp vào bounded worker pool |
| Routing/DLQ | Exchange, binding, DLX | Topic/partition và retry topic tự thiết kế | RabbitMQ đơn giản hơn cho ready/technical DLQ |
| Retention/replay nhiều consumer | Hạn chế hơn, queue bị consume | Rất mạnh | Product replay từ PostgreSQL, không cần broker log dài hạn |
| Ordering | Queue order có thể bị phá bởi multi-consumer/redelivery | Ordering mạnh trong partition | RelayForge vẫn cần DB sequence/lock do HTTP retry |
| Producer duplicate | Không deduplicate mặc định | Idempotent producer giảm duplicate vào log | Consumer vẫn bắt buộc idempotent ở cả hai lựa chọn |
| Backlog rất dài | Không tối ưu cho backlog nhiều triệu kéo dài | Phù hợp hơn | Áp safety threshold, shard và reconcile; xem xét Kafka nếu backlog dài là trạng thái bình thường |

RabbitMQ quorum queues yêu cầu publisher confirms để publisher biết message đã được majority chấp nhận, và manual consumer acknowledgements để message chưa xử lý xong không bị mất khi consumer chết. Đây đúng với outbox relay và worker lifecycle của RelayForge. [RabbitMQ Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues), [RabbitMQ Reliability Guide](https://www.rabbitmq.com/docs/reliability)

Kafka nên được xem xét lại khi workload vượt xa design target, cần nhiều downstream consumer độc lập đọc cùng event, cần replay broker-level dài hạn, hoặc queue backlog hàng triệu message là trạng thái vận hành bình thường. Kafka chỉ đảm bảo thứ tự trong một partition, vì vậy chọn Kafka cũng không tạo global ordering hay exactly-once HTTP. [Apache Kafka Introduction](https://kafka.apache.org/documentation/)

## 4. System context và container

```mermaid
flowchart LR
    Producer["Producer / Client"]
    Operator["Tenant operator"]
    Target["Webhook endpoint"]

    subgraph RelayForge["RelayForge"]
        API["API process"]
        Relay["Outbox relay process"]
        Worker["Worker process"]
        PG[("PostgreSQL")]
        MQ[("RabbitMQ Quorum Queues")]
        OTEL["OTel Collector"]
    end

    Producer -->|"POST /v1/events"| API
    Operator -->|"CRUD / query / replay"| API
    API --> PG
    Relay --> PG
    Relay --> MQ
    MQ --> Worker
    Worker --> PG
    Worker -->|"HTTPS + HMAC"| Target
    API --> OTEL
    Relay --> OTEL
    Worker --> OTEL
```

### 4.1 Trách nhiệm từng process

| Process | Trách nhiệm | Có thể scale theo |
|---|---|---|
| API | auth, validate, quota ingest, transaction tạo event/delivery/outbox, query và replay command | request rate, DB connection |
| Outbox relay | claim outbox, publish RabbitMQ với publisher confirm, mark published, recovery record bị treo | outbox lag |
| Worker | consume, claim delivery, limit/circuit, sign, HTTP call, persist attempt/state, schedule retry | delivery throughput, endpoint latency |

Ba process dùng chung domain package và repository implementation nhưng có entry point/config/lifecycle độc lập. Điều này giữ transaction và model đơn giản, đồng thời cho phép scale workload khác nhau mà chưa phải tách microservice.

### 4.2 Module map

```text
cmd/
  api/              composition root cho HTTP server
  outbox-relay/     composition root cho publisher
  worker/           composition root cho consumer/scheduler
internal/
  auth/             API key, scope, tenant context
  tenant/           tenant, plan, quota policy
  application/      application aggregate
  endpoint/         endpoint, secret version, rate/timeout policy
  event/            ingest và query event
  delivery/         state machine, claim, attempt, replay
  outbox/           outbox repository và publisher
  queue/            RabbitMQ adapter, topology và message envelope
  signing/          canonical input và HMAC
  retry/            classification, backoff, Retry-After
  ratelimit/        tenant/endpoint limiter
  circuitbreaker/   endpoint circuit state
  httpclient/       shared transport, SSRF policy
  observability/    log, metric, trace
  platform/         config, database, lifecycle, clock, ID
```

Domain package không import HTTP router, RabbitMQ client hoặc PostgreSQL driver. Interface được khai báo ở package tiêu thụ; adapter nằm sát composition root hoặc package hạ tầng tương ứng.

## 5. Luồng nghiệp vụ chính

### 5.1 Ingest event

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as PostgreSQL
    participant R as Outbox relay
    participant Q as RabbitMQ

    C->>A: POST /v1/events + Idempotency-Key
    A->>A: authenticate, validate, quota
    A->>D: BEGIN
    A->>D: insert event ON CONFLICT
    A->>D: snapshot active endpoints
    A->>D: insert deliveries
    A->>D: insert one outbox row per delivery
    A->>D: COMMIT
    A-->>C: 202 {event_id, status}
    R->>D: claim unpublished rows
    R->>Q: publish persistent + mandatory, message_id=outbox_id
    alt routed and positively confirmed
        Q-->>R: publisher confirm ACK
        R->>D: mark published_at
    else returned, NACK, timeout, or channel close
        Q-->>R: basic.return / confirm NACK / error
        R->>D: keep unpublished + record error
    end
```

Transaction ingest:

1. Lấy `tenant_id` từ API key, không lấy từ body.
2. Validate content type, event type, application ownership và kích thước payload.
3. Reserve/check tenant ingest quota.
4. `INSERT events` với unique `(tenant_id, idempotency_key)`.
5. Nếu conflict:
   - cùng request fingerprint: trả lại event cũ;
   - fingerprint khác: trả `409 IDEMPOTENCY_CONFLICT`.
6. Snapshot danh sách endpoint active thuộc application.
7. Tạo delivery và outbox tương ứng.
8. Commit rồi trả `202`.

Không có endpoint active vẫn tạo event, nhưng không tạo delivery. Response có thể trả `delivery_count: 0`.

### 5.2 Outbox publish

Relay chạy nhiều replica và claim theo batch:

```sql
SELECT id
FROM outbox
WHERE published_at IS NULL
  AND available_at <= now()
  AND (lease_until IS NULL OR lease_until < now())
ORDER BY id
FOR UPDATE SKIP LOCKED
LIMIT :batch_size;
```

Trong transaction ngắn, relay gán `lease_owner`, `lease_until`, tăng `publish_attempts`, rồi commit. Publish diễn ra ngoài transaction để không giữ lock khi gọi network. Relay bật confirm mode, publish persistent message với `mandatory=true`, theo dõi cả publisher confirmation lẫn `basic.return`, và chỉ update `published_at` khi message được confirm thành công và đã route tới queue.

Nếu crash sau publish nhưng trước update, message sẽ được publish lại. RabbitMQ không deduplicate message theo `message_id`; `message_id = outbox.id` chỉ phục vụ correlation. Vì vậy duplicate queue message là hành vi dự kiến và worker bắt buộc idempotent.

Một sweeper chỉ cần bỏ qua lease hết hạn; không cần “unlock” thủ công. Outbox publish lỗi lâu dài tăng backoff và phát alert, nhưng không được chuyển DLQ vì đây là đường durability của event đã accepted.

### 5.3 Delivery attempt

```mermaid
sequenceDiagram
    participant Q as RabbitMQ
    participant W as Worker
    participant D as PostgreSQL
    participant T as Target

    Q->>W: deliver message (manual ack, bounded prefetch)
    W->>D: atomically claim delivery
    alt terminal, not due, or already leased
        W-->>Q: ACK or NACK/requeue
    else claimed
        W->>W: rate limit + circuit check
        W->>D: load event + endpoint + secret version
        W->>D: reserve attempt number + insert started attempt
        W->>T: POST signed payload
        T-->>W: response / timeout
        W->>D: transaction finalize attempt + transition state
        W-->>Q: ACK after commit
    end
```

Worker không giữ database transaction trong lúc gọi HTTP:

1. Claim delivery bằng conditional update và lease.
2. Nếu message trùng và delivery chưa tới `next_attempt_at`, `ACK` signal hiện tại vì delayed outbox trong database chịu trách nhiệm publish lại đúng hạn. Nếu row đang được worker khác giữ lease và chưa có future signal, consumer có thể `NACK(requeue=true)` với guard chống hot loop hoặc ACK để reconciler tái tạo signal.
3. Acquire rate-limit token; nếu chưa có, schedule lại mà không tính là HTTP attempt.
4. Kiểm tra circuit.
5. Load immutable event payload, endpoint config snapshot và secret version.
6. Ngay trước network call, mở transaction ngắn để:
   - tăng `attempt_count` bằng conditional update theo lease;
   - insert `delivery_attempts(status = 'started')`;
   - commit và lấy `attempt_number`.
7. Gửi HTTP với timeout nhỏ hơn lease duration.
8. Mở transaction finalize:
   - update attempt thành `finished` với response/error;
   - update delivery bằng điều kiện `lease_owner` và state/version hiện tại;
   - nếu còn retry, tạo retry outbox với `available_at`;
   - nếu terminal, ghi audit/metric cần thiết.
9. Commit.
10. Gửi `basic.ack` cho RabbitMQ.

Nếu worker chết sau khi reserve attempt, attempt ở trạng thái `started`. Khi lease hết hạn, reconciler đổi nó thành `unknown` và schedule attempt mới. `unknown` nghĩa là hệ thống không thể biết request đã ra khỏi process/được target xử lý hay chưa. Trường hợp này tiêu một retry budget một cách bảo thủ. Nếu worker chết sau HTTP call nhưng trước commit/ACK, broker redeliver sau lease expiry và HTTP có thể được gọi lần nữa. Đây là lý do delivery ID phải ổn định.

### 5.4 Retry scheduler

MVP dùng **database-backed delayed outbox** thay vì phụ thuộc delayed message của broker:

- Khi attempt retryable thất bại, transaction đặt `status = retry_scheduled`, `next_attempt_at` và insert outbox với `available_at = next_attempt_at`.
- Relay chỉ publish record đã tới `available_at`.
- Index `(published_at, available_at)` làm đường scan chính.
- `delivery.next_attempt_at` vẫn là nguồn sự thật; duplicate signal trước hạn không gây gửi sớm.

Cách này tránh thêm một scheduler service và đảm bảo retry state cùng transaction với attempt. Nó cũng tránh phụ thuộc delayed-message plugin hoặc chuỗi TTL/DLX queue của RabbitMQ. Khi volume retry rất lớn, có thể tách bảng `scheduled_messages` theo time bucket, nhưng database vẫn giữ trạng thái chuẩn.

### 5.5 Replay

Replay không sửa/xóa lịch sử attempt cũ:

- `POST /deliveries/{id}/replay` tạo một record delivery mới với `replay_of_delivery_id`, ID mới và attempt count từ 0.
- Event ID giữ nguyên; delivery ID mới giúp audit rõ từng vòng đời.
- Replay yêu cầu endpoint hiện active và dùng config/secret hiện tại.
- Idempotency của replay command dùng header `Idempotency-Key`.
- Batch replay là asynchronous job có filter, dry-run count, max limit và audit actor.

Replay một delivery đã `succeeded` được cho phép nhưng API phải yêu cầu `force=true`; đây là duplicate có chủ ý.

### 5.6 Secret rotation

- Secret plaintext chỉ trả một lần khi tạo/rotate.
- Database lưu ciphertext cùng `secret_version`; khóa mã hóa lấy từ secret manager/KMS ở production.
- Delivery snapshot `secret_version` khi được tạo.
- Rotation tạo version mới và đặt version cũ vào grace period.
- Delivery cũ ký bằng version đã snapshot; replay mới dùng version active hiện tại.
- Header signature có `kid`/version để consumer chọn đúng secret.
- Sau retention/grace period và khi không còn delivery non-terminal tham chiếu, version cũ mới được retire.

## 6. Delivery semantics và idempotency

### 6.1 Contract

RelayForge cung cấp **at-least-once webhook delivery**. Stable identifiers:

```http
X-Relay-Event-ID: evt_0198...
X-Relay-Delivery-ID: dlv_0198...
X-Relay-Attempt: 3
X-Relay-Timestamp: 1750000000
X-Relay-Signature: v1,kid=secv_0198...,t=1750000000,h=base64url(...)
```

Endpoint nên lưu `X-Relay-Delivery-ID` hoặc cặp `(event_id, endpoint_id)` và trả `2xx` cho duplicate đã xử lý.

### 6.2 Các lớp idempotency

| Boundary | Khóa | Hành vi |
|---|---|---|
| Client → API | `(tenant_id, idempotency_key)` | cùng fingerprint trả resource cũ; khác fingerprint trả 409 |
| API fan-out | `(event_id, endpoint_id)` | không tạo trùng delivery |
| Outbox → RabbitMQ | publisher confirm + `outbox_id` làm correlation ID | publish có thể trùng; không mất signal đã confirm trong fault model quorum |
| RabbitMQ → worker | manual ack + conditional claim/state version | terminal delivery không gọi HTTP lại |
| Attempt persist | `(delivery_id, attempt_number)` | không ghi trùng attempt |
| Replay command | `(tenant_id, idempotency_key)` | không tạo trùng replay |

### 6.3 Request fingerprint

Fingerprint ingest là SHA-256 của tuple có length-prefix:

```text
len(tenant_id) || tenant_id ||
len(application_id) || application_id ||
len(event_type) || event_type ||
sha256(raw_data_bytes)
```

Length-prefix tránh hai tuple khác nhau tạo cùng chuỗi nối. MVP coi thay đổi whitespace/key order trong `data` là request khác khi dùng lại idempotency key; contract phải nói rõ điều này. Không canonicalize JSON object bằng map iteration.

Tại ingest, hệ thống tạo webhook envelope đúng một lần rồi lưu `webhook_body bytea`. Mọi attempt của một delivery generation gửi lại chính các bytes này:

```json
{
  "id": "evt_0198...",
  "type": "payment.succeeded",
  "created_at": "2026-07-28T10:00:00.000Z",
  "data": {
    "payment_id": "pay_123"
  }
}
```

Nhờ vậy signature, body hash và nội dung retry ổn định, không phụ thuộc thứ tự map hoặc phiên bản JSON encoder. `data_jsonb` chỉ phục vụ query/UI, không được marshal lại để delivery.

## 7. Delivery state machine

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> in_flight: worker claims
    in_flight --> succeeded: HTTP 2xx
    in_flight --> retry_scheduled: retryable failure
    in_flight --> failed: permanent failure
    in_flight --> dead: retry budget exhausted
    in_flight --> retry_scheduled: lease expired / recovery
    retry_scheduled --> in_flight: due + worker claims
    pending --> cancelled: endpoint/event cancelled
    retry_scheduled --> cancelled: operator cancels
    succeeded --> pending: replay creates new delivery
    failed --> pending: replay creates new delivery
    dead --> pending: replay creates new delivery
```

Các trạng thái terminal: `succeeded`, `failed`, `dead`, `cancelled`.

Transition phải dùng optimistic condition, ví dụ:

```sql
UPDATE deliveries
SET status = 'in_flight',
    lease_owner = :worker,
    lease_until = :until,
    state_version = state_version + 1
WHERE id = :id
  AND status IN ('pending', 'retry_scheduled')
  AND next_attempt_at <= now()
  AND (lease_until IS NULL OR lease_until < now())
RETURNING *;
```

`attempt_count` tăng ở transaction reserve ngay trước network call. Crash giữa reserve và socket write có thể làm một attempt `unknown` dù target chưa nhận request; trade-off bảo thủ này tránh tái dùng attempt number và tránh retry vô hạn khi process liên tục crash. Rate-limit wait, open circuit và queue redelivery trước bước reserve không tiêu retry budget.

## 8. Phân loại response và retry policy

| Kết quả | Classification | Hành vi mặc định |
|---|---|---|
| `200–299` | success | `succeeded` |
| `408`, `425`, `429` | retryable | retry, tôn trọng `Retry-After` |
| `500–599` | retryable | retry |
| connect/reset/DNS tạm thời | retryable | retry |
| timeout | retryable | retry |
| TLS certificate/hostname invalid | permanent/configuration | `failed`, alert endpoint |
| redirect `3xx` | permanent mặc định | không tự follow để tránh SSRF |
| `400–407`, `409–424`, `426–499` trừ ngoại lệ | permanent | `failed` |
| payload/signing internal error | internal | retry ngắn + page nếu diện rộng |

Backoff mặc định cho 8 attempt:

```text
5s, 30s, 2m, 10m, 1h, 6h, 24h
```

Áp dụng full jitter: delay thực tế ngẫu nhiên trong `[0, base_delay]`, nhưng có floor nhỏ để tránh retry tức thì. `Retry-After` hợp lệ được clamp trong khoảng `[1s, 24h]` và ưu tiên `max(policy_delay, retry_after)`.

Giới hạn response:

- Chỉ đọc tối đa 64 KiB response body cho debug.
- Redact token/secret.
- Không lưu toàn bộ body mặc định; lưu truncated hash/excerpt nếu tenant bật.
- Luôn đóng body để tái sử dụng connection.

## 9. Data model

Mọi primary key dùng UUIDv7 lưu bằng PostgreSQL `uuid`; application tạo ID trước transaction và API thêm typed prefix như `evt_`, `dlv_`, `ep_`. UUIDv7 cải thiện index locality so với UUIDv4 nhưng vẫn để lộ timestamp gần đúng, vì vậy ID không phải secret và authorization luôn tenant-scoped. Thời gian lưu `timestamptz` UTC. Field user-facing có `created_at`, `updated_at`; row mutable có `state_version`.

### 9.1 Bảng lõi

#### `tenants`

```text
id, name, plan, status
ingest_rate_limit, ingest_burst
monthly_event_quota
created_at, updated_at
```

#### `api_keys`

```text
id, tenant_id, key_prefix, key_hash, scopes[]
status, expires_at, last_used_at
created_at, revoked_at
```

Chỉ lưu Argon2id/SHA-256 keyed hash phù hợp với entropy của generated key; lookup bằng public prefix rồi constant-time compare hash. Không log raw key.

#### `applications`

```text
id, tenant_id, name, status
created_at, updated_at
UNIQUE (tenant_id, name)
UNIQUE (tenant_id, id)
```

#### `endpoints`

```text
id, tenant_id, application_id, url, status
rate_limit_rps, rate_limit_burst, timeout_ms
ordering_mode, max_attempts
created_at, updated_at
UNIQUE (tenant_id, id)
```

`tenant_id` được denormalize có chủ đích để mọi query isolation có predicate trực tiếp và composite foreign key.

#### `endpoint_secrets`

```text
id, tenant_id, endpoint_id, version
ciphertext, key_encryption_key_id, status
valid_from, retire_after, created_at
UNIQUE (endpoint_id, version)
```

#### `events`

```text
id, tenant_id, application_id
event_type, data_jsonb, raw_data_sha256
webhook_body bytea, webhook_body_sha256, payload_size
idempotency_key, request_fingerprint
created_at, expires_at
UNIQUE (tenant_id, idempotency_key)
UNIQUE (tenant_id, id)
```

`data_jsonb` cho phép inspect/filter có giới hạn. `webhook_body` là bytes bất biến dùng khi gửi và ký; worker tuyệt đối không tái tạo body từ `jsonb`. ADR signing khóa schema envelope, timestamp format và byte stability.

#### `deliveries`

```text
id, tenant_id, event_id, endpoint_id
endpoint_url_snapshot, secret_version
status, attempt_count, max_attempts
next_attempt_at, last_error_class, last_error_message
lease_owner, lease_until, state_version
replay_of_delivery_id, replay_reason
created_at, first_attempt_at, completed_at, updated_at
UNIQUE (event_id, endpoint_id) WHERE replay_of_delivery_id IS NULL
UNIQUE (tenant_id, id)
```

Snapshot URL và policy quan trọng để update endpoint không âm thầm thay đổi delivery đã accepted. Replay là ý định mới nên snapshot config mới.

#### `delivery_attempts`

```text
id, tenant_id, delivery_id, attempt_number
status, started_at, finished_at, response_code, response_time_ms
error_class, error_message, response_excerpt, response_body_sha256
worker_id, trace_id, created_at
UNIQUE (delivery_id, attempt_number)
```

`status` là `started`, `finished` hoặc `unknown`. Attempt `started` chỉ được chuyển `unknown` khi delivery lease tương ứng hết hạn; recovery không được ghi đè một finalize hợp lệ đến muộn nếu lease/version đã mất.

Partition monthly theo `created_at`; primary/unique key trên partitioned table phải tương thích partition key. Nếu PostgreSQL version làm unique toàn cục khó, dùng `(delivery_id, attempt_number, created_at)` kết hợp attempt reservation trong `deliveries`.

#### `outbox`

```text
id, tenant_id, aggregate_type, aggregate_id
topic, message_key, payload_json, available_at
lease_owner, lease_until, publish_attempts
published_at, last_error, created_at
```

Index nóng:

```text
outbox (available_at, id) WHERE published_at IS NULL
deliveries (tenant_id, event_id)
deliveries (status, next_attempt_at)
delivery_attempts (tenant_id, delivery_id, attempt_number DESC)
events (tenant_id, created_at DESC, id DESC)
endpoints (tenant_id, application_id, status)
```

#### `replay_jobs` và `audit_logs`

Batch replay dùng `replay_jobs` với filter snapshot, cursor, counts và status. Mọi rotate secret, endpoint change, replay/cancel, API key change ghi `audit_logs` có `tenant_id`, actor, action, resource, request ID, before/after metadata đã redact.

### 9.2 Tenant isolation

- Repository method bắt buộc nhận `tenantID`; không có query resource theo ID đơn lẻ ở API path.
- Composite FK gồm `tenant_id` ngăn tham chiếu chéo tenant.
- API trả `404` thay vì `403` khi resource không thuộc tenant để tránh enumeration.
- Integration test tự động tạo hai tenant và thử cross-tenant cho mọi endpoint.
- Có thể bật PostgreSQL Row Level Security như defense-in-depth sau khi connection/session context được quản lý đúng; không dựa riêng vào RLS ở MVP.

## 10. Queue topology

### 10.1 Exchange, routing key và queue

```text
Durable direct exchange:
  rf.delivery.v1
  alternate-exchange: rf.unroutable.v1

Routing keys:
  ready.<shard>
  ordered.<endpoint_hash_shard>

Durable quorum queues:
  rf.delivery.ready.v1.shard-00 ... shard-N
  rf.delivery.ordered.v1.shard-00 ... shard-M

Technical dead-letter exchange/queue:
  rf.technical.dlx.v1
  rf.technical.dlq.v1

Durable unroutable recovery exchange/queue:
  rf.unroutable.v1
  rf.unroutable.recovery.v1
```

Topology được khai báo idempotently lúc process khởi động hoặc qua provisioning job. Exchange/queue đều durable; delivery, technical và recovery queues dùng `x-queue-type=quorum`. Nếu queue đã tồn tại với argument không tương thích, process fail readiness thay vì âm thầm dùng topology sai. Production dùng RabbitMQ policy cho delivery limit, dead-letter exchange, queue length/bytes, overflow `reject-publish` và `dead-letter-strategy=at-least-once`. At-least-once DLX vẫn có thể tạo duplicate ở target queue nên technical consumer cũng idempotent.

Message envelope nhỏ và versioned:

```json
{
  "schema_version": 1,
  "message_id": "obx_...",
  "tenant_id": "tnt_...",
  "delivery_id": "dlv_...",
  "available_at": "2026-07-28T10:00:00Z",
  "trace_context": {
    "traceparent": "..."
  }
}
```

AMQP properties:

```text
content_type: application/json
delivery_mode: persistent
message_id: outbox_id
correlation_id: delivery_id
type: rf.delivery.ready.v1
timestamp: publish time
headers:
  traceparent: ...
  schema_version: 1
```

Không đưa secret hoặc payload event vào queue. Worker luôn kiểm tra database state; message cũ không thể override state mới. `message_id` không tạo deduplication tự động trong RabbitMQ.

### 10.2 Consumer config

- Long-lived consumer trên quorum queue, `auto_ack=false`.
- Per-consumer QoS/prefetch khớp bounded worker capacity; không dùng unlimited prefetch.
- RabbitMQ `consumer_timeout` lớn hơn `HTTP timeout + DB persist budget + shutdown margin`.
- Delivery tag chỉ có hiệu lực trong channel đã nhận message; ACK/NACK phải được gửi trên đúng consumer channel. Channel owner serialize acknowledgement và không tái dùng delivery tag sau reconnect.
- `basic.ack` chỉ gửi sau database commit; connection/channel đóng làm unacked message tự requeue.
- Business failure không dùng `NACK(requeue=true)` để retry vì có thể tạo hot loop; worker persist delayed outbox rồi ACK message hiện tại.
- `basic.reject`/`basic.nack(requeue=false)` dành cho invalid envelope và route qua technical DLX.
- Quorum queue delivery limit ngăn poison signal requeue vô hạn; technical DLQ và reconciler bảo đảm operator có thể điều tra/tái tạo signal.
- Consumer cancel/reconnect có exponential backoff; topology được verify trước khi resume consume.
- Broker redelivery chỉ phục hồi consumer crash, không thay thế business retry.

### 10.3 Business DLQ và technical DLQ

- **Business DLQ**: delivery có status `dead` trong PostgreSQL sau khi hết retry; replay qua API.
- **Technical DLQ**: message không parse được, schema không hỗ trợ, vượt delivery limit hoặc invariant bị vi phạm; route qua dead-letter exchange tới durable technical queue, kèm raw metadata đã giới hạn.

Business DLQ không chỉ là RabbitMQ dead-letter queue vì operator cần query, filter, audit và retention ở database.

### 10.4 Publisher safety

- Channel bật publisher confirm trước khi publish.
- Primary exchange cấu hình durable alternate exchange; message không match ready binding vẫn được đưa vào durable unroutable recovery quorum queue.
- Publish dùng `mandatory=true`; `basic.return` chỉ còn xảy ra khi cả primary và alternate topology không route được, và luôn được coi là incident.
- Relay correlate publish sequence number, confirm/return và outbox ID; hỗ trợ nhiều in-flight confirm có giới hạn. Vì Go client không đảm bảo thứ tự quan sát giữa return/confirm channels, correctness không dựa vào việc “không thấy return ngay trước confirm”.
- Positive confirm cho biết message đã được ready queue hoặc recovery queue chấp nhận. Khi recovery consumer nhận unroutable message, nó atomically reset/recreate outbox signal với backoff, ghi routing error rồi mới ACK recovery message.
- Channel/connection đóng trước confirm khiến row giữ trạng thái unpublished và được publish lại sau lease; duplicate là hợp lệ.
- Khi channel đóng, toàn bộ publish chưa có terminal confirm/return được coi là unknown và lease hết hạn để retry; không suy đoán thành công từ socket write.
- Quorum queue phải có đa số member sẵn sàng để confirm message an toàn. Local một node chỉ phục vụ development, không chứng minh HA.

## 11. Ordering

### 11.1 Mặc định `unordered`

- Delivery của cùng endpoint có thể chạy đồng thời.
- Tối đa throughput, một poison delivery không chặn delivery sau.
- Không có cam kết thứ tự nhận.

### 11.2 `ordered_per_endpoint`

- `routing_key` được tính từ hash `endpoint_id`.
- Endpoint được map ổn định vào ordered queue shard; worker còn dùng PostgreSQL advisory lock/sequence check để bảo vệ khi có nhiều consumer.
- Chỉ có tối đa một in-flight delivery cho endpoint.
- Query/lease kiểm tra delivery trước theo sequence đã terminal.
- Retry của event trước chặn event sau; dashboard phải hiển thị `blocked_by_delivery_id`.

MVP có thể triển khai ordered mode với PostgreSQL advisory lock theo hash endpoint trong worker. Khi scale lớn, chuyển sang partition ownership hoặc keyed executor. Không dựa riêng vào thứ tự RabbitMQ: multiple consumers, redelivery và retry có thể thay đổi thứ tự quan sát ở consumer.

Contract phải nói rõ ordering là thứ tự **ingest commit** trong một application/endpoint, không phải timestamp do client cung cấp. Replay không giữ vị trí cũ; mặc định được append như delivery mới.

## 12. Rate limiting, fairness và backpressure

### 12.1 Hai tầng limit

1. Ingest quota theo tenant: token bucket `events/second` và monthly quota.
2. Delivery rate theo endpoint: token bucket `requests/second` + burst.

Single-instance MVP có limiter memory. Multi-replica production chọn một trong hai:

- sticky partition endpoint về một worker owner; hoặc
- Redis atomic token bucket có TTL.

Không cộng dồn burst vô hạn sau downtime. Thay đổi config rate có hiệu lực trong thời gian ngắn xác định.

### 12.2 Fairness

Một tenant lớn không được chiếm toàn bộ worker:

- Queue shard theo tenant hash.
- Dispatcher dùng weighted round-robin/deficit round-robin giữa các logical per-tenant scheduling bucket trong worker.
- Per-tenant `max_inflight`.
- Global `max_inflight` bảo vệ process.
- Plan chỉ thay weight/quota, không bỏ giới hạn.

### 12.3 Bounded resources

| Resource | Giới hạn |
|---|---|
| Worker goroutine | cấu hình `worker.concurrency` |
| RabbitMQ prefetch | không vượt tổng free worker slots được cấp cho consumer |
| HTTP global connections | `MaxConnsPerHost` + global semaphore |
| Connection/host | endpoint/host semaphore |
| DB connections | riêng theo process, tổng dưới server max |
| Payload/request body | hard limit 256 KiB mặc định |
| Response body | 64 KiB |
| API page size | mặc định 50, tối đa 200 |
| Replay batch | hard limit + async job |

Worker cancel/pause consumer intake khi:

- không còn slot;
- DB latency/error vượt threshold;
- shutdown bắt đầu;
- memory pressure hoặc queue nội bộ đầy.

## 13. Circuit breaker

Circuit scope mặc định là endpoint, không phải tenant:

- `closed`: gửi bình thường.
- Mở khi đủ số mẫu và failure ratio/timeout liên tiếp vượt threshold.
- `open`: không gọi HTTP; schedule lại nhưng không tính attempt.
- Sau cooldown chuyển `half_open`.
- Chỉ cho 1–N probe; thành công đóng circuit, lỗi mở lại với cooldown tăng.

MVP state in-memory chấp nhận mỗi replica có view riêng. Scale-out dùng sticky ownership hoặc Redis. Delivery state không phụ thuộc circuit state nên mất state breaker chỉ làm tăng request thử, không làm mất dữ liệu.

Không mở circuit trên lỗi permanent như `400` do payload riêng lẻ; chỉ tính network, timeout, `429`, `5xx` theo policy.

## 14. HTTP delivery và signing

### 14.1 HTTP client

- Một `http.Transport` dùng lại toàn process.
- Timeout chia thành dial, TLS handshake, response header và tổng request.
- Không tự follow redirect.
- Disable transparent retry không kiểm soát.
- Keep-alive bật, giới hạn per host.
- User-Agent versioned: `RelayForge/1.x`.
- Content-Type `application/json`.

### 14.2 SSRF protection

Endpoint URL là dữ liệu không tin cậy:

- Production chỉ cho `https`, local/dev có thể allow `http`.
- Resolve DNS và chặn loopback, link-local, private CIDR, metadata IP và Unix socket.
- Chống DNS rebinding bằng dialer kiểm tra IP sau resolve/ở connection.
- Không follow redirect.
- Có allowlist override qua admin policy nếu sản phẩm cần private endpoint.
- Giới hạn port và chuẩn hóa hostname/IDNA.

### 14.3 Signature

Canonical bytes:

```text
v1.{timestamp}.{delivery_id}.{raw_body_bytes}
```

`HMAC-SHA256(secret, canonical_bytes)`, encode base64url không padding. Consumer:

1. Parse version/kid/timestamp/signature.
2. Reject timestamp ngoài tolerance, ví dụ 5 phút.
3. Recompute trên raw body.
4. Constant-time compare.
5. Deduplicate delivery ID.

Timestamp thay đổi giữa attempt nên signature thay đổi; delivery ID không đổi. Payload bytes phải ổn định giữa các attempt.

## 15. API conventions

### 15.1 API surface

| Method | Route | Scope | Ghi chú |
|---|---|---|---|
| POST | `/v1/applications` | `applications:write` | tạo application |
| GET | `/v1/applications` | `applications:read` | cursor pagination |
| GET | `/v1/applications/{id}` | `applications:read` | tenant-scoped |
| POST | `/v1/applications/{id}/endpoints` | `endpoints:write` | trả secret một lần |
| GET | `/v1/applications/{id}/endpoints` | `endpoints:read` | filter status |
| PATCH | `/v1/endpoints/{id}` | `endpoints:write` | update policy/status |
| POST | `/v1/endpoints/{id}/rotate-secret` | `endpoints:write` | tạo secret version |
| POST | `/v1/events` | `events:write` | `Idempotency-Key`, trả 202 |
| GET | `/v1/events/{id}` | `events:read` | event metadata |
| GET | `/v1/events/{id}/deliveries` | `deliveries:read` | delivery fan-out |
| GET | `/v1/deliveries/{id}` | `deliveries:read` | gồm attempt pagination |
| POST | `/v1/deliveries/{id}/replay` | `deliveries:write` | idempotent command |
| POST | `/v1/deliveries/replay-batch` | `deliveries:write` | async + dry-run |
| GET | `/v1/replay-jobs/{id}` | `deliveries:read` | progress/count/error |
| GET | `/v1/health/live` | public/internal | process health |
| GET | `/v1/health/ready` | public/internal | traffic eligibility |
| GET | `/metrics` | internal | không expose public |

Tenant/bootstrap/API-key administration nằm ở control-plane admin riêng hoặc seed CLI trong MVP; không expose anonymous tenant creation.

### 15.2 Quy ước chung

- JSON UTF-8; IDs opaque.
- Cursor pagination theo `(created_at, id)`, không offset cho bảng lớn.
- Mutation hỗ trợ request ID; event/replay hỗ trợ idempotency.
- Error envelope:

```json
{
  "error": {
    "code": "IDEMPOTENCY_CONFLICT",
    "message": "Idempotency key was used with a different request",
    "request_id": "req_...",
    "details": {}
  }
}
```

- Không trả internal error/SQL/target secret.
- `429` API có `Retry-After` và quota headers.
- API version `/v1`; OpenAPI là contract testable.
- Read-after-write dùng PostgreSQL primary ở MVP.

## 16. Security

- API key có prefix để lookup, raw value chỉ hiển thị một lần, scope tối thiểu.
- TLS bắt buộc ở ingress và webhook production.
- Secret endpoint được envelope-encrypt; encryption key không nằm trong database.
- Payload/response có thể chứa PII: log chỉ IDs và metadata, không log body mặc định.
- Audit immutable cho mọi hành động nhạy cảm.
- RBAC tối thiểu: `admin`, `developer`, `viewer`; API key scope granular.
- Dependency/container scan, SAST và secret scan trong CI.
- Database backup mã hóa, PITR và restore drill.
- Retention/delete theo tenant; deletion chạy async và có audit.
- Egress policy và SSRF checks được test riêng.

## 17. Observability và SLO

### 17.1 Correlation

Mọi log có:

```text
timestamp, level, service, version, environment
request_id, trace_id, tenant_id
event_id, delivery_id, attempt_number
error_class, duration_ms
```

Không dùng `tenant_id`/`endpoint_id` làm label Prometheus nếu cardinality lớn; chi tiết tenant nằm trong log/tracing hoặc metric top-N có kiểm soát.

### 17.2 Metrics

```text
http_requests_total{route,method,status_class}
http_request_duration_seconds{route,method}
events_accepted_total{plan}
events_rejected_total{reason,plan}
outbox_pending
outbox_oldest_age_seconds
outbox_publish_total{result}
queue_consumers
queue_messages_ready
queue_messages_unacked
queue_redeliveries_total
queue_publish_confirms_total{result}
queue_unroutable_total
worker_inflight
delivery_attempts_total{result,error_class}
delivery_http_duration_seconds{status_class}
deliveries_terminal_total{status}
retry_scheduled_total{reason}
retry_delay_seconds
dlq_size
rate_limit_rejections_total{scope}
circuit_state_count{state}
db_pool_connections{state,service}
```

### 17.3 Trace

Trace ingest kết thúc sau commit; trace context được link qua outbox/queue thay vì giả định một span sống nhiều giờ. Retry tạo trace mới có span link tới original trace/delivery.

### 17.4 SLI/SLO

| SLO | SLI |
|---|---|
| 99,9% ingest thành công/tháng | valid non-throttled requests trả 2xx/202 |
| p99 ingest < 200 ms | latency từ ingress tới response tại tải công bố |
| 95% first attempt bắt đầu < 3 s | `first_attempt_at - event.created_at`, khi dependencies healthy |
| Không mất acknowledged event | accepted event có đủ delivery hoặc lý do terminal/audit |
| Queue/outbox lag < 30 s bình thường | tuổi message/outbox cũ nhất |

Alert theo symptom:

- Burn-rate ingest SLO.
- Oldest outbox > 30 s.
- Queue lag tăng liên tục.
- DLQ growth > threshold.
- Success rate giảm theo target class.
- DB pool saturation hoặc transaction latency.
- Worker inflight stuck/lease expiry tăng.

## 18. Availability, recovery và failure matrix

| Failure | Hành vi | Recovery | Tín hiệu |
|---|---|---|---|
| API crash trước commit | client không nhận 202; không có event | client retry cùng key | 5xx/network |
| API crash sau commit trước response | event tồn tại, client không chắc | retry trả cùng event | idempotency hit |
| RabbitMQ down/mất quorum | API vẫn nhận đến safety limit DB; outbox tăng | relay publish khi RabbitMQ phục hồi | outbox age/pending, confirm failure |
| Relay crash sau publish trước mark | message có thể trùng | consumer idempotent | duplicate publish |
| Worker connection/process crash | unacked message được requeue | worker khác consume, claim lease hết hạn | redelivery/unacked |
| Worker crash sau HTTP trước persist | có thể gửi duplicate | stable delivery ID + retry | lease expiry |
| PostgreSQL down | API readiness false; worker không ack | reconnect/backoff | DB errors |
| Endpoint timeout | retry + circuit | endpoint phục hồi/replay | timeout/error class |
| Endpoint trả 429 | tôn trọng Retry-After | scheduled retry | retry metric |
| Một tenant flood | quota/fair scheduling | throttle 429 | tenant quota logs |
| Secret rotate giữa retry | dùng snapshot version | retire sau grace | secret audit |
| Poison broker message | reject/DLX hoặc delivery-limit dead-letter | operator inspect/fix/requeue; DB reconciler repair signal | technical DLQ alert |
| Message unroutable | mandatory return; outbox không mark published | sửa binding/topology rồi republish | return/confirm metric |
| Disk/DB gần đầy | stop accepting trước nguy hiểm | expand/retention | storage alert |

### 18.1 RPO/RTO mục tiêu

- PostgreSQL: RPO ≤ 5 phút với WAL archiving/PITR; production mục tiêu có thể thấp hơn.
- RabbitMQ: mất queue không làm mất logical delivery vì PostgreSQL/reconciler có thể tái tạo signal, nhưng queue loss vẫn là incident và cần công cụ re-enqueue.
- RTO baseline ≤ 60 phút cho region đơn.
- Runbook phải có restore DB, rebuild exchange/queues/bindings, reconcile delivery và verify count.

### 18.2 Reconciler

Một maintenance job định kỳ tìm:

- delivery `pending/retry_scheduled` đã due nhưng không có unpublished outbox;
- delivery `in_flight` có lease hết hạn;
- attempt `started` thuộc lease đã hết hạn để chuyển thành `unknown`;
- outbox lease hết hạn;
- terminal state thiếu `completed_at`;
- event có số delivery lệch snapshot/audit expectation.

Job chỉ tạo signal idempotent hoặc sửa invariant an toàn; thay đổi dữ liệu bất thường phải có audit và metric.

## 19. Scaling và partitioning

### 19.1 Scale theo giai đoạn

| Giai đoạn | Kiến trúc |
|---|---|
| Local/MVP | 1 API, 1 relay, 1 worker; PostgreSQL + RabbitMQ một node |
| HA single-region | nhiều replica mỗi process; PG managed HA; RabbitMQ cluster với quorum queues |
| High throughput | nhiều quorum queue shard lâu dài, worker autoscale, partition attempts/outbox, read replica cho query |
| Very large tenant | tenant shard/placement, dedicated worker pool hoặc DB shard |

### 19.2 Database

- Pool budget phân bổ theo tổng replica, không cấu hình max pool độc lập vô hạn.
- API transaction ingest phải ngắn; không gọi network trong transaction.
- Partition `delivery_attempts` monthly khi volume/retention chứng minh.
- Có job tạo partition trước và drop/archive partition hết retention.
- Xóa/archive outbox đã publish theo batch sau safety window mặc định 7 ngày; không để published rows tăng vô hạn.
- Query plan (`EXPLAIN ANALYZE`) và index hit ratio được kiểm tra bằng dữ liệu gần production.
- Payload cũ có thể archive object storage ở phase sau; metadata searchable vẫn ở DB.

### 19.3 Autoscaling worker

Scale dựa trên:

- queue messages ready/oldest age;
- queue messages unacked và consumer utilization;
- oldest ready delivery age;
- inflight utilization;
- endpoint latency;
- DB pool saturation.

Không scale chỉ theo CPU vì webhook worker thường I/O-bound. Có upper bound để không làm quá tải DB hoặc outbound NAT.

### 19.4 Capacity và vận hành RabbitMQ

- Production tối thiểu 3 RabbitMQ node cho quorum queue replication factor 3; đặt node khác failure domain nếu hạ tầng cho phép.
- Queue shard là long-lived và số lượng bounded; không tạo queue theo tenant/endpoint vì quorum queue có chi phí Raft group và topology churn.
- Baseline bắt đầu với 16–32 ready shards; benchmark phân phối routing key trước khi tăng.
- Prefetch khởi điểm gần `worker.concurrency / consumer_count`, sau đó tune bằng consumer utilization, unacked count, latency và memory.
- Message envelope mục tiêu dưới 1 KiB; không đưa event payload vào broker để giảm replicated disk I/O.
- Dung lượng broker tối thiểu tính theo `peak publish rate × outage buffer × message size × replication factor`, cộng Raft/index overhead và safety margin.
- Backlog nhiều triệu message kéo dài là tín hiệu kiến trúc, không phải steady state mong muốn. Khi đó cần tăng drain capacity, giảm outage window, shard thêm hoặc đánh giá Kafka/RabbitMQ Streams.
- Alert disk watermark, file descriptor, connection/channel count, quorum member health, leader election, confirm latency, queue ready/unacked và consumer utilization.
- Có policy/automation rebalance quorum leaders sau failure; không chạy queue repair tùy tiện khi chưa xác định majority.

## 20. Deployment và lifecycle

### 20.1 Local

Docker Compose:

- PostgreSQL
- RabbitMQ Management (durable local volume)
- API
- relay
- worker
- OTel Collector
- Prometheus + Grafana (profile observability)
- mock webhook target

Một lệnh khởi động và một lệnh chạy smoke test.

### 20.2 Production

- Container non-root, read-only filesystem nếu có thể.
- Migrate bằng job riêng trước rollout; app không tự migrate đồng thời.
- Rolling deployment với PodDisruptionBudget.
- Readiness:
  - API: DB reachable, không yêu cầu RabbitMQ vì outbox hấp thụ gián đoạn ngắn. API chuyển not-ready hoặc reject `503` khi outbox age/storage vượt safety threshold để tránh đầy DB.
  - relay: DB và RabbitMQ reachable, confirm channel hoạt động và topology routable.
  - worker: DB và RabbitMQ reachable, queue/binding tồn tại.
- Liveness chỉ kiểm tra process/event loop, không restart do dependency tạm lỗi.

### 20.3 Graceful shutdown

API:

1. readiness false;
2. stop accept connection mới;
3. chờ request hiện tại trong deadline;
4. đóng DB/telemetry.

Worker:

1. readiness false;
2. cancel consumer và ngừng nhận message mới;
3. chờ attempt đang chạy trong grace period;
4. attempt chưa xong hủy context, không ACK;
5. flush telemetry và đóng connection.

Relay:

1. stop claim batch mới;
2. hoàn tất publish đang chạy;
3. record chưa mark sẽ được republish an toàn.

## 21. Các ADR cần chốt

1. ADR-001 — Modular monolith với ba process deployable.
2. ADR-002 — PostgreSQL transactional outbox.
3. ADR-003 — At-least-once và consumer idempotency.
4. ADR-004 — RabbitMQ quorum queues thay vì Kafka/NATS JetStream.
5. ADR-005 — Database-backed delayed retry.
6. ADR-006 — Unordered mặc định, ordered per endpoint opt-in.
7. ADR-007 — Retry taxonomy, budget và business DLQ.
8. ADR-008 — Multi-tenant isolation và rate limiting.
9. ADR-009 — Payload byte stability và signature format.
10. ADR-010 — Secret version snapshot và rotation.
11. ADR-011 — Partition/retention của delivery attempts.
12. ADR-012 — SSRF/egress policy cho webhook URL.

Mỗi ADR phải có context, decision, alternatives, positive/negative consequences và trigger để xem xét lại.

Decision policy, dependency acceptance checklist và library rationale là một phần bắt buộc của [technology-decisions.md](./technology-decisions.md). Thay đổi kiến trúc/dependency không được merge nếu tài liệu đó hoặc ADR tương ứng chưa cập nhật.

## 22. Câu hỏi cần product xác nhận

Các giả định sau không chặn scaffold nhưng phải được xác nhận trước khi khóa API/schema:

1. Event được gửi tới endpoint active tại thời điểm ingest hay tại thời điểm dispatch? Thiết kế này chọn snapshot lúc ingest.
2. Payload byte-exact có phải contract không? Thiết kế signing cần câu trả lời rõ.
3. Retention theo plan và yêu cầu xóa dữ liệu/PII là bao lâu?
4. `2xx` nào được coi thành công; có chấp nhận `202` như terminal không? Thiết kế chọn mọi `2xx`.
5. Có cho endpoint private network không? Mặc định không.
6. Ordered mode chấp nhận head-of-line blocking tối đa bao lâu?
7. Replay success delivery có cần cơ chế phê duyệt kép không?
8. Payload/response body có được hiển thị trên dashboard không, và ai có quyền?
9. Quota tính event hay delivery fan-out?
10. Target RPO/RTO và compliance cụ thể là gì?

## 23. Tiêu chí kiến trúc sẵn sàng triển khai

Architecture được coi là approved khi:

- Product trả lời hoặc chấp nhận default cho các câu hỏi ở mục 22.
- OpenAPI mô tả đủ success/error/idempotency/pagination.
- State transition table được test-design review.
- Schema migration và index được review với capacity baseline.
- Threat model bao phủ API key, secret storage, SSRF, data isolation.
- Failure matrix có owner metric/runbook.
- SLO có cách đo và load profile cụ thể.
- ADR-001 đến ADR-010 được accepted.
- Runtime/library choices có alternatives, negative consequences và revisit trigger trong technology decision catalog.
- AI agents có RTK/GitNexus preflight, index freshness, response budget, raw-output exception và source/compiler/test verification theo tooling policy.
