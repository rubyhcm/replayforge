# RelayForge — AI agent contract

Scope của file này là toàn bộ repository.

## Nguồn bắt buộc phải đọc

Trước khi sửa code, đọc theo thứ tự:

1. `requirements.md`;
2. `docs/architecture.md`;
3. `docs/technology-decisions.md`;
4. `docs/ai-agent-tooling.md`;
5. task được giao trong `docs/agent-task-backlog.md`;
6. ADR và dependency task liên quan.

Nếu tài liệu mâu thuẫn, dừng và báo rõ các đoạn mâu thuẫn; không tự chọn semantics mới.

## Giới hạn thay đổi

- Chỉ sửa file trong allowlist của task.
- Tối đa 5 file changed cho một task, tính cả generated file, migration, fixture và docs.
- Không thêm dependency, đổi contract/schema/ACK boundary hoặc kiến trúc ngoài task chuyên biệt.
- Không sửa hoặc xóa thay đổi có sẵn của người khác.

## Tool AI bắt buộc

### RTK

- Chạy preflight `rtk --version`.
- Dùng RTK cho mọi shell command được hỗ trợ có thể sinh output đáng kể: `rtk read`, `rtk grep`, `rtk find`, `rtk git status`, `rtk git diff`, `rtk git log`, `rtk go test`, `rtk golangci-lint run`, `rtk docker ...`.
- Hook tự động chỉ là tiện ích; agent vẫn phải gọi explicit `rtk ...` khi không chắc hook có hoạt động.
- Giữ `RTK_TELEMETRY_DISABLED=1`; agent không tự opt-in telemetry.
- Dùng raw command khi cần byte-exact/full output, khi RTK không hỗ trợ hoặc khi điều tra lỗi của chính RTK. Ghi lý do trong handoff.
- Không dùng output đã nén làm bằng chứng duy nhất cho security audit, migration/destructive target, benchmark chi tiết hoặc việc “không có lỗi”.

### GitNexus

- Chạy preflight `gitnexus status`. Nếu index thiếu hoặc stale, chạy `gitnexus analyze`.
- Trước thay đổi cross-file hoặc thay đổi public symbol/contract, dùng `query`/`context` và `impact` để lấy phạm vi ảnh hưởng.
- Sau thay đổi, dùng `detect_changes`; với rename/API shape dùng thêm tool chuyên biệt phù hợp nếu read-only policy cho phép.
- Đặt response budget nhỏ trước (`maxTokens` 2.000–4.000 qua MCP), mở rộng có mục đích.
- GitNexus là index hỗ trợ định hướng, không phải source of truth. Luôn xác minh bằng source, `rg`, compiler và test.
- MCP mặc định phải chạy read-only và giới hạn vào repository RelayForge. Agent không dùng GitNexus `rename` hoặc raw `cypher` để sửa code.
- GitNexus chỉ được accepted cho portfolio/noncommercial work theo PolyForm Noncommercial 1.0.0; commercial use phải có owner/legal xác nhận license.

Nếu RTK hoặc GitNexus thiếu/hỏng, code task là `BLOCKED` cho đến khi bootstrap xong hoặc reviewer cho phép fallback. Docs-only/bootstrap task được dùng fallback nhưng phải ghi tool thiếu, lệnh thay thế và phần bằng chứng chưa có.

Không tự chạy global setup, `curl | sh`, sửa cấu hình người dùng hoặc cài plugin nếu chưa được người dùng phê duyệt. Hướng dẫn setup, version pin, security và fallback nằm trong `docs/ai-agent-tooling.md`.

## Verify và handoff

Verify command ghi trong backlog là command logic; dùng RTK wrapper khi được hỗ trợ. Exit code của command gốc vẫn là gate.

Handoff bắt buộc có:

```text
Status: completed | blocked
Changed files: N/5
Files:
  - ...
AI tooling:
  - RTK: version, commands, raw-output exceptions, gain/session nếu có
  - GitNexus: version, index freshness, queries/impact/detect_changes, maxTokens
Verification:
  - command: exit code/result
Acceptance criteria:
  - AC: evidence
Decisions/assumptions:
  - ...
Follow-ups:
  - ...
```
