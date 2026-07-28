# RelayForge Architecture Decision Records

Decision policy, lựa chọn thư viện và rationale hiện tại nằm trong [technology-decisions.md](../technology-decisions.md).

## Quy ước

- Tên file: `NNNN-short-kebab-title.md`.
- Bắt đầu từ [template.md](./template.md), không xóa các section bắt buộc.
- Không sửa lịch sử của ADR đã superseded để giả như quyết định cũ chưa từng tồn tại.
- Khi thay đổi quyết định, tạo ADR mới và đặt `Supersedes`/`Superseded by`.
- ADR chỉ chuyển `Accepted` sau khi alternatives, negative consequences, failure modes, validation và revisit triggers đã được review.

## Index

| ADR | Quyết định | Trạng thái | Tài liệu hiện tại |
|---|---|---|---|
| ADR-000 | Decision record policy | Accepted | [technology-decisions.md](../technology-decisions.md) §1–5 |
| ADR-001 | Modular monolith, ba process | Accepted | [architecture.md](../architecture.md) §4 |
| ADR-002 | PostgreSQL transactional outbox | Accepted | [architecture.md](../architecture.md) §5.1–5.2 |
| ADR-003 | At-least-once delivery | Accepted | [architecture.md](../architecture.md) §6 |
| ADR-004 | RabbitMQ quorum queues | Accepted | [architecture.md](../architecture.md) §3.1, §10 |
| ADR-005 | Database-backed delayed retry | Accepted | [architecture.md](../architecture.md) §5.4 |
| ADR-006 | Ordering per endpoint | Proposed | [architecture.md](../architecture.md) §11 |
| ADR-007 | Retry và business DLQ | Accepted | [architecture.md](../architecture.md) §8, §10.3 |
| ADR-008 | Multi-tenant isolation/rate limit | Accepted | [architecture.md](../architecture.md) §9.2, §12 |
| ADR-009 | Stable payload và HMAC | Accepted | [architecture.md](../architecture.md) §6.3, §14 |
| ADR-010 | Secret version/rotation | Accepted | [architecture.md](../architecture.md) §5.6 |
| ADR-011 | Partition delivery attempts | Proposed | [architecture.md](../architecture.md) §9, §19 |
| ADR-012 | Webhook SSRF/egress policy | Accepted | [architecture.md](../architecture.md) §14.2 |

Khi implementation bắt đầu, mỗi entry trên sẽ được tách thành ADR file riêng nếu decision thay đổi hoặc cần approval độc lập. Catalog hiện tại là nguồn authoritative, không phải lý do để bỏ qua ADR trong thay đổi tương lai.
