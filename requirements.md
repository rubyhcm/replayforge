## Project nên làm: “RelayForge” — nền tảng phân phối Webhook đa tenant

Hãy xây một hệ thống tương tự phần lõi của Stripe Webhooks hoặc Svix:

> Client gửi sự kiện vào RelayForge. Hệ thống chịu trách nhiệm phân phối sự kiện tới hàng nghìn webhook endpoint, có retry, rate limiting, idempotency, chữ ký bảo mật, dead-letter queue và khả năng replay.

Đây là project rất hợp để thể hiện năng lực senior Golang/backend vì nó chứa những bài toán thực tế:

- Xử lý đồng thời và backpressure.
- Message delivery và retry.
- Transactional outbox.
- Idempotency và duplicate delivery.
- Rate limiting theo tenant/endpoint.
- Multi-tenancy và data isolation.
- Observability, SLO và incident debugging.
- Capacity planning, partitioning và horizontal scaling.
- Các trade-off khó như ordering, consistency và “exactly once”.

Điểm quan trọng: đừng biến project thành một “microservice zoo”. Seniority được thể hiện qua quyết định kiến trúc hợp lý, số liệu đo được và cách xử lý failure, không phải số lượng công nghệ.

---

## 1. Bài toán sản phẩm

Một công ty có nhiều ứng dụng muốn gửi event tới hệ thống bên ngoài:

```text
order.created
payment.succeeded
user.registered
shipment.delivered
```

Mỗi khách hàng có thể đăng ký nhiều endpoint:

```text
https://partner-a.com/webhooks
https://crm.example.com/events
https://analytics.example.com/ingest
```

RelayForge cần đảm bảo:

1. Nhận event nhanh và không làm client chờ quá trình delivery.
2. Không làm mất event khi server hoặc message broker gặp sự cố.
3. Retry khi endpoint trả `5xx`, `429` hoặc timeout.
4. Không retry đối với phần lớn lỗi `4xx`.
5. Hỗ trợ replay thủ công.
6. Hạn chế tốc độ gửi tới từng endpoint.
7. Ký payload bằng HMAC để phía nhận xác thực.
8. Cho phép xem toàn bộ lịch sử delivery và nguyên nhân thất bại.
9. Cô lập dữ liệu và quota giữa các tenant.
10. Có dashboard quan sát latency, error rate và queue lag.

---

## 2. Kiến trúc đề xuất

```mermaid
flowchart LR
    Client["Client / Producer"] --> API["Ingestion API"]
    API --> DB[("PostgreSQL")]
    DB --> Outbox["Outbox Relay"]
    Outbox --> Queue["RabbitMQ Quorum Queues"]
    Queue --> Dispatcher["Dispatcher Workers"]
    Dispatcher --> Limiter["Rate Limiter"]
    Limiter --> Delivery["Delivery Workers"]
    Delivery --> Target["Customer Webhook"]
    Delivery --> DB
    Delivery --> Retry["Retry Scheduler"]
    Retry --> Queue
    Delivery --> DLQ["Dead-letter Queue"]

    API --> OTel["OpenTelemetry"]
    Outbox --> OTel
    Dispatcher --> OTel
    Delivery --> OTel
```

### Thành phần chính

**Ingestion API**

- REST API viết bằng Go.
- Xác thực API key.
- Validate payload và quota.
- Hỗ trợ `Idempotency-Key`.
- Ghi event và outbox record trong cùng một database transaction.
- Trả về `202 Accepted`.

**Outbox Relay**

- Đọc các outbox record chưa publish.
- Publish persistent message vào RabbitMQ durable exchange/quorum queue.
- Bật publisher confirms, mandatory routing và durable alternate exchange/queue cho unroutable message.
- Chỉ đánh dấu published sau positive confirm từ ready queue hoặc recovery queue; `basic.return`/NACK/channel close là publish failure hoặc incident cần reconcile.
- Đánh dấu record đã publish.
- Có thể chạy nhiều instance, sử dụng row locking hoặc lease để tránh tranh chấp.

**Dispatcher/Delivery Worker**

- Consume qua long-lived consumer với manual acknowledgement và per-consumer prefetch giới hạn.
- Áp dụng tenant quota và endpoint rate limit.
- Gửi HTTP request có timeout.
- Ghi lại response code, duration và error class.
- Ack message chỉ sau khi trạng thái delivery đã được lưu.

RabbitMQ phù hợp với RelayForge vì mô hình work queue khớp trực tiếp với webhook delivery. Durable quorum queues ưu tiên data safety; publisher confirms giúp relay biết message đã được broker chấp nhận an toàn, manual consumer acknowledgements cho phép message chưa xử lý xong được requeue khi consumer mất kết nối, và prefetch giới hạn số message unacked để tạo backpressure. Production nên dùng quorum queues lâu dài, không dùng transient/classic queue cho delivery quan trọng. [RabbitMQ Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues), [Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)

Kafka vẫn là lựa chọn hợp lệ nếu hệ thống cần event log retention dài, nhiều consumer độc lập hoặc stream processing ở throughput rất lớn. Với RelayForge, PostgreSQL đã là source of truth và broker chỉ mang delivery signal; RabbitMQ đơn giản hơn cho competing consumers, acknowledgement và operational queue depth. Đổi lại, RabbitMQ không cung cấp broker-side dedup mặc định và backlog quorum queue quá dài cần được kiểm soát bằng sharding, alert và reconciler.

**Retry Scheduler**

- Exponential backoff kèm jitter.
- Ví dụ: 5 giây → 30 giây → 2 phút → 10 phút → 1 giờ.
- Sau số lần tối đa, chuyển sang dead-letter state.
- Cho phép người dùng replay sau khi sửa endpoint.

---

## 3. Delivery semantics: điểm “senior” quan trọng nhất

Đừng quảng cáo hệ thống là “exactly once webhook delivery”.

Ngay cả khi message broker hỗ trợ deduplication hoặc exactly-once trong phạm vi broker, hệ thống vẫn không thể đảm bảo webhook HTTP chỉ được xử lý đúng một lần:

1. RelayForge gửi request.
2. Endpoint đã xử lý request.
3. Response bị mất do network timeout.
4. RelayForge không biết request thành công hay chưa.
5. Hệ thống buộc phải retry.

Contract chính xác nên là:

> At-least-once delivery, kết hợp stable delivery ID để phía nhận xử lý idempotently.

Mỗi request gửi đi nên có:

```http
X-Relay-Event-ID: evt_0198...
X-Relay-Delivery-ID: dlv_0198...
X-Relay-Timestamp: 1750000000
X-Relay-Signature: v1=...
```

Phần README nên giải thích rõ giới hạn này. Đây là một chi tiết khiến project nổi bật hơn nhiều repo chỉ liệt kê “exactly once” như một buzzword. RabbitMQ publisher confirms và consumer acknowledgements bảo vệ hai phía của broker transfer, nhưng không thể tự động mở rộng guarantee đó sang một HTTP server bên ngoài. [RabbitMQ Reliability Guide](https://www.rabbitmq.com/docs/reliability)

---

## 4. Data model

Các bảng chính:

```text
tenants
- id
- name
- plan
- status
- created_at

api_keys
- id
- tenant_id
- key_hash
- scopes
- expires_at

applications
- id
- tenant_id
- name

endpoints
- id
- application_id
- url
- secret_encrypted
- status
- rate_limit
- timeout_ms

events
- id
- tenant_id
- application_id
- event_type
- payload
- idempotency_key
- created_at

deliveries
- id
- event_id
- endpoint_id
- status
- attempt_count
- next_attempt_at
- last_error
- created_at
- completed_at

delivery_attempts
- id
- delivery_id
- attempt_number
- response_code
- response_time_ms
- error_class
- created_at

outbox
- id
- aggregate_type
- aggregate_id
- topic
- payload
- published_at
- created_at
```

Các constraint đáng chú ý:

```sql
UNIQUE (tenant_id, idempotency_key)
UNIQUE (event_id, endpoint_id)
UNIQUE (delivery_id, attempt_number)
```

`delivery_attempts` là ứng viên tốt để partition theo tháng khi dữ liệu tăng. PostgreSQL hỗ trợ declarative partitioning và partition pruning, nhưng bạn nên chỉ áp dụng sau khi giải thích access pattern và retention policy. [PostgreSQL partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)

---

## 5. API nên triển khai

```http
POST   /v1/applications
POST   /v1/applications/{id}/endpoints
PATCH  /v1/endpoints/{id}
POST   /v1/endpoints/{id}/rotate-secret

POST   /v1/events
GET    /v1/events/{id}
GET    /v1/events/{id}/deliveries

GET    /v1/deliveries/{id}
POST   /v1/deliveries/{id}/replay
POST   /v1/deliveries/replay-batch

GET    /v1/health/live
GET    /v1/health/ready
GET    /metrics
```

Ví dụ ingest event:

```json
{
  "application_id": "app_0198...",
  "type": "payment.succeeded",
  "data": {
    "payment_id": "pay_123",
    "amount": 250000,
    "currency": "VND"
  }
}
```

Response:

```json
{
  "event_id": "evt_0198...",
  "status": "accepted"
}
```

---

## 6. Các quyết định system design cần trình bày

### Transactional outbox

Không thực hiện kiểu:

```text
INSERT event
PUBLISH message
```

Nếu database commit thành công nhưng publish thất bại, event sẽ bị kẹt. Nếu publish thành công nhưng transaction rollback, queue có message không tồn tại trong database.

Thay vào đó:

```text
Database transaction:
  INSERT event
  INSERT delivery
  INSERT outbox record
COMMIT
```

Outbox relay publish bất đồng bộ. Relay có thể publish trùng, vì vậy consumer vẫn phải idempotent.

### Ordering

Cung cấp hai chế độ:

- `unordered`: throughput cao, mặc định.
- `ordered_per_endpoint`: các event của cùng endpoint được xử lý tuần tự.

Trong design document, hãy giải thích rằng strict ordering làm giảm throughput và một “poison message” có thể chặn các message sau.

### Backpressure

Khi endpoint chậm hoặc queue tăng mạnh:

- Worker pool phải có kích thước giới hạn.
- Không tạo goroutine không giới hạn.
- Giới hạn số connection theo host.
- Per-consumer prefetch giới hạn, không để broker đẩy unbounded message vào worker.
- Tạm dừng consumer khi database quá tải.
- Queue lag phải được đo và cảnh báo.

### Rate limiting

Có ít nhất hai tầng:

- Quota theo tenant, ví dụ số event/phút.
- Delivery limit theo endpoint, ví dụ 20 request/giây.

Bản đầu có thể dùng token bucket trong memory. Bản scale-out chuyển state sang Redis hoặc phân vùng endpoint cố định cho worker.

### Circuit breaker

Nếu endpoint liên tục timeout:

- Mở circuit trong một khoảng thời gian.
- Không tiếp tục chiếm connection và goroutine.
- Đưa delivery sang scheduled retry.
- Cho phép half-open probe trước khi phục hồi.

---

## 7. Thể hiện năng lực Golang

Project nên cho thấy bạn sử dụng Go vì hiểu runtime và concurrency, không chỉ vì syntax:

- `context.Context` xuyên suốt request và worker lifecycle.
- Bounded worker pool.
- Graceful shutdown, ngừng nhận việc mới và chờ job đang chạy.
- Tái sử dụng `http.Transport`; không tạo HTTP client cho từng request.
- Connection pooling cho PostgreSQL.
- Batch insert, publisher confirms theo cửa sổ bounded và consumer prefetch có giới hạn.
- Error wrapping và phân loại lỗi retryable/permanent.
- Interface chỉ đặt tại nơi tiêu thụ, tránh abstraction quá mức.
- Dependency injection bằng constructor, không cần framework nặng.
- `go test -race` trong CI.
- Fuzz test cho signature parser, payload validation và retry policy.
- Benchmark cho HMAC signing, queue dispatch và JSON encoding.
- `pprof` để chứng minh bạn đã tìm allocation hoặc goroutine leak.

Go có race detector tích hợp, nhưng chỉ phát hiện race trên những code path thực sự được chạy; vì vậy hãy kết hợp unit test, integration test và load test. [Go race detector](https://go.dev/doc/articles/race_detector)

---

## 8. Observability và SRE

Dùng OpenTelemetry cho distributed tracing và metrics. Hiện tại Go support cho traces và metrics đã ở trạng thái stable; logs vẫn nên được xem xét thận trọng hơn. [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/)

Metrics nên có:

```text
events_accepted_total
deliveries_total{status, tenant}
delivery_duration_seconds
delivery_attempts_total
queue_lag_seconds
outbox_pending_total
retry_scheduled_total
dlq_size
worker_inflight
endpoint_circuit_state
```

Một trace nên đi được xuyên suốt:

```text
HTTP ingest
  └─ PostgreSQL transaction
      └─ outbox publish
          └─ message consume
              └─ webhook HTTP request
```

Đặt SLO cụ thể:

- 99.9% request ingest thành công trong tháng.
- p99 ingest latency dưới 200 ms ở mức tải đã công bố.
- 95% first delivery attempt bắt đầu trong vòng 3 giây.
- Không mất acknowledged event.
- Queue lag dưới 30 giây trong điều kiện bình thường.

Luôn ghi rõ phần cứng và cấu hình khi công bố benchmark.

---

## 9. Test strategy

Ít nhất cần có:

- Unit test cho retry policy, signing, state transition.
- Table-driven tests.
- Repository integration test với PostgreSQL thật.
- Consumer integration test với RabbitMQ thật.
- Contract test cho webhook headers/signature.
- Race test.
- Fuzz test.
- Load test.
- Chaos/failure test.

Các failure scenario nên demo:

1. Kill worker ngay sau khi gọi webhook nhưng trước khi ack.
2. Restart RabbitMQ trong lúc publish/đợi publisher confirm.
3. PostgreSQL tạm thời unavailable.
4. Endpoint trả `429 Retry-After`.
5. Endpoint timeout 30 giây.
6. Một tenant gửi traffic gấp 100 lần tenant khác.
7. Worker shutdown khi còn job đang chạy.
8. Outbox record bị publish trùng.
9. Secret được rotate trong lúc còn delivery cũ.

Mỗi scenario nên có một tài liệu ngắn: expected behavior, quan sát bằng metric nào và hệ thống phục hồi ra sao.

---

## 10. Lộ trình thực hiện

### Tuần 1–2: Foundation

- Viết requirements và non-goals.
- Capacity estimation.
- API contract.
- PostgreSQL schema.
- Ingestion API.
- Modular monolith, chưa tách nhiều service.
- Docker Compose chạy được bằng một lệnh.

### Tuần 3–4: Reliable delivery

- Transactional outbox.
- RabbitMQ durable exchange và quorum queues.
- Worker pool.
- Retry với exponential backoff và jitter.
- Idempotency.
- HMAC signing.
- Dead-letter state và replay.

### Tuần 5–6: Production concerns

- Multi-tenancy.
- Rate limiting.
- Circuit breaker.
- Graceful shutdown.
- OpenTelemetry.
- Metrics dashboard.
- Structured logging.
- Health/readiness endpoints.

### Tuần 7: Performance và failure

- Load test.
- Race detector.
- Profiling.
- Database index analysis.
- Chaos scenarios.
- Viết performance report trước/sau tối ưu.

### Tuần 8: Portfolio polish

- Dashboard nhỏ để xem event/delivery.
- Video demo 3–5 phút.
- Architecture diagram.
- ADRs.
- Runbook.
- Public demo hoặc recorded demo.
- Chuẩn bị các câu hỏi phỏng vấn từ chính project.

---

## 11. Cấu trúc repository

```text
relayforge/
├── AGENTS.md
├── .gitnexusrc
├── cmd/
│   ├── api/
│   ├── worker/
│   └── outbox-relay/
├── internal/
│   ├── event/
│   ├── delivery/
│   ├── endpoint/
│   ├── tenant/
│   ├── outbox/
│   ├── ratelimit/
│   └── observability/
├── migrations/
├── api/
│   └── openapi.yaml
├── deploy/
│   ├── docker-compose.yaml
│   └── kubernetes/
├── docs/
│   ├── architecture.md
│   ├── implementation-plan.md
│   ├── agent-task-backlog.md
│   ├── ai-agent-tooling.md
│   ├── technology-decisions.md
│   ├── capacity-planning.md
│   ├── delivery-semantics.md
│   ├── failure-modes.md
│   ├── performance-report.md
│   ├── runbook.md
│   └── adr/
├── tests/
│   ├── integration/
│   └── load/
├── dashboards/
├── Makefile
└── README.md
```

---

## 12. Những thứ nhà tuyển dụng thực sự nên nhìn thấy

README đầu repo phải trả lời ngay:

- Hệ thống giải quyết vấn đề gì?
- Kiến trúc tổng thể.
- Chạy local trong dưới 5 phút.
- Delivery guarantee là gì?
- Benchmark trên phần cứng nào?
- Hệ thống phản ứng thế nào khi dependency chết?
- Những trade-off bạn đã chủ động chọn.
- Vì sao chọn từng thành phần/phương pháp/thư viện chính, đã loại phương án nào và khi nào sẽ xem xét lại.
- Những gì bạn chưa làm và lý do.

Nên có 5–8 Architecture Decision Records, chẳng hạn:

```text
ADR-001: Vì sao chọn modular monolith ở giai đoạn đầu
ADR-002: Vì sao dùng transactional outbox
ADR-003: At-least-once thay vì tuyên bố exactly-once
ADR-004: RabbitMQ quorum queues thay vì Kafka/NATS JetStream
ADR-005: Chiến lược partition delivery_attempts
ADR-006: Ordering theo endpoint
ADR-007: Retry và dead-letter policy
ADR-008: Multi-tenant rate limiting
```

Ngoài ADR kiến trúc, repository phải có [technology decision catalog](./docs/technology-decisions.md) cho runtime và thư viện. Mỗi dependency mới phải ghi: requirement thúc đẩy, alternatives, lý do chọn, negative consequences, failure/reconnect behavior, security impact, version policy, test/benchmark evidence và revisit trigger. Pull request thêm dependency nhưng thiếu decision record chưa đủ điều kiện merge.

AI coding agents phải tuân theo [agent contract](./AGENTS.md) và [AI agent tooling policy](./docs/ai-agent-tooling.md): dùng RTK cho command output lớn, dùng GitNexus local graph cho discovery/impact trước và `detect_changes` sau thay đổi. Lý do chọn, alternatives, giới hạn, security, fallback và revisit trigger được ghi ở TDR-020/TDR-021. Hai tool chỉ tối ưu context; source code, diff, compiler và test vẫn là bằng chứng correctness.

Điểm tạo ấn tượng mạnh nhất sẽ không phải “Go + PostgreSQL + RabbitMQ + Redis + Kubernetes”, mà là:

> “Tôi có thể giải thích chính xác hệ thống đảm bảo điều gì, không đảm bảo điều gì, hỏng ở đâu, phục hồi thế nào và có số liệu chứng minh.”

Nếu hoàn thiện khoảng 70% phạm vi trên với code sạch, demo tốt, benchmark trung thực và design document sâu, project này đã đủ làm centerpiece cho CV của một senior backend Go developer.
