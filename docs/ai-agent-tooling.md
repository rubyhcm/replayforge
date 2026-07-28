# RelayForge — Chính sách RTK và GitNexus cho AI agents

| Thuộc tính | Giá trị |
|---|---|
| Trạng thái | Accepted |
| Ngày review | 2026-07-28 |
| Phạm vi | Mọi AI coding agent và reviewer chạy command trên repository |
| Quyết định liên quan | TDR-020, TDR-021 trong [technology-decisions.md](./technology-decisions.md) |

## 1. Mục tiêu và ranh giới

RelayForge bắt buộc dùng hai lớp hỗ trợ:

- [RTK](https://github.com/rtk-ai/rtk) nén output của command trước khi đưa vào context.
- [GitNexus](https://github.com/abhigyanpatwari/GitNexus) index code thành knowledge graph và cung cấp search/context/impact qua CLI hoặc MCP.

Mục tiêu là giảm token, số file phải đọc, lặp lại search và rủi ro bỏ sót dependency. Hai tool không thay thế source code, Git diff, type checker, test, database/broker integration test hoặc review của con người.

RTK công bố giảm 60–90% output ở nhiều command phổ biến, không phải giảm 60–90% tổng token hay hóa đơn. Số token của RTK là ước lượng theo `bytes / 4`. GitNexus cũng dùng ước lượng bốn UTF-8 byte mỗi token cho response budget. Vì vậy chỉ dùng các số này để theo dõi xu hướng, không dùng làm benchmark chi phí tuyệt đối.

## 2. Vì sao chọn RTK

### 2.1 Decision drivers

- Test, lint, Git diff và Docker logs có output lớn, lặp và tiêu tốn context.
- Agent cần giữ lỗi, path và exit status nhưng thường không cần toàn bộ success log.
- RelayForge có 140 task nhỏ; savings nhỏ trên mỗi task cộng dồn đáng kể.
- Một binary độc lập dễ kiểm tra version và không đưa dependency vào runtime của RelayForge.

### 2.2 Cách dùng bắt buộc

Preflight:

```bash
rtk --version
rtk gain
```

Mapping mặc định:

| Nhu cầu | Command ưu tiên | Vì sao |
|---|---|---|
| Xem cấu trúc | `rtk ls .`, `rtk find '<pattern>' .` | Gom cây/file thay vì liệt kê dài |
| Đọc code lần đầu | `rtk read <file>` | Ưu tiên cấu trúc/signature |
| Tìm text/symbol | `rtk grep '<pattern>' .` | Gom kết quả theo file, cắt dòng dài |
| Git state/diff/log | `rtk git status`, `rtk git diff`, `rtk git log` | Loại metadata và progress dư |
| Go test | `rtk go test <packages>` | Thu gọn test pass, giữ failure |
| Lint | `rtk golangci-lint run` | Nhóm lỗi theo rule/file |
| Compose/container | `rtk docker compose ...` | Chỉ giữ field/log quan trọng |
| Tool chưa có adapter | `rtk err <command>` | Ưu tiên stderr/lỗi |
| Test runner tùy chỉnh | `rtk test <command>` | Thu gọn output success |

Command `Verify` trong backlog mô tả intent. Agent phải dùng RTK wrapper tương ứng nếu có; exit code của command gốc vẫn quyết định pass/fail.

### 2.3 Khi phải dùng output raw

Agent phải chuyển sang command gốc hoặc chế độ full, và ghi lý do, khi:

- cần exact bytes, complete SQL plan, full benchmark sample hoặc machine-readable output;
- xác định target trước action destructive;
- audit secret/security cần chứng minh không bỏ sót;
- output RTK bị truncate đúng phần đang điều tra;
- command/flag chưa được RTK hỗ trợ;
- kiểm tra RTK có làm thay đổi exit code/semantics hay không.

Pattern an toàn là dùng RTK để triage trước, sau đó mở đúng file/range hoặc raw output nhỏ. Không đổ toàn bộ log vào context chỉ vì cần một dòng bị thiếu.

### 2.4 Hook và portability

RTK có tích hợp Codex bằng `rtk init -g --codex`, nhưng hook chỉ áp dụng cho shell/Bash call; built-in read/search có thể bypass. RelayForge vì vậy yêu cầu command explicit `rtk ...`, còn hook chỉ là optimization bổ sung.

Global init sửa cấu hình người dùng nên không được agent tự chạy. Onboarding owner thực hiện sau khi review. CI không cần hook; CI chạy command gốc để log/artifact đầy đủ, còn agent đọc kết quả qua RTK.

RTK dùng Apache-2.0 nhưng có telemetry tùy chọn. RelayForge đặt `RTK_TELEMETRY_DISABLED=1` cho project/CI để giữ policy không phát metadata ra ngoài; chỉ owner được opt-in sau privacy review.

## 3. Vì sao chọn GitNexus

### 3.1 Decision drivers

- `rg` tìm text tốt nhưng không tự trả lời caller/callee, process path hoặc blast radius.
- Task bị giới hạn 5 file; agent phải biết phạm vi thật trước khi nhận task.
- Knowledge graph có thể gom context của symbol và impact vào ít call hơn so với mở tuần tự nhiều file.
- CLI/MCP index cục bộ, phù hợp yêu cầu không gửi source code ra dịch vụ ngoài.

### 3.2 Project mode đã chọn

Repository commit `.gitnexusrc`:

```json
{
  "analyze": {
    "defaultBranch": "main",
    "indexOnly": true,
    "embeddings": false
  }
}
```

Lý do:

- `indexOnly: true` ngăn `analyze` tự sửa `AGENTS.md`, `CLAUDE.md` và generated skill folders; như vậy task file budget và review diff không bị churn ngoài ý muốn.
- `embeddings: false` giảm download, disk/RAM và thời gian index ở giai đoạn codebase còn nhỏ. BM25/graph context/impact đủ cho navigation ban đầu.
- `defaultBranch: main` làm regression comparison deterministic; phải đổi nếu repository chính thức dùng branch khác.

Embedding được bật lại bằng một decision update nếu lexical/graph search có recall không đủ, sau khi đo index time, peak RSS, disk và query quality. Repo-specific generated skills chỉ được bật trong task riêng vì chúng tạo/sửa file.

### 3.3 Bootstrap và MCP policy

Owner chọn một installation route duy nhất và pin exact version/checksum; không dùng `@latest` trong CI hoặc tài liệu reproducible:

```bash
npx gitnexus@<approved-version> analyze
npx gitnexus@<approved-version> setup -c codex
```

Không cài đồng thời setup route và Codex plugin route vì hook có thể chạy hai lần. Setup/global config cần user approval vì sửa file ngoài repository.

**License gate:** GitNexus repository hiện dùng PolyForm Noncommercial 1.0.0. Việc dùng cho RelayForge portfolio/noncommercial được chấp nhận; dùng trong công ty, sản phẩm hoặc mục đích thương mại phải dừng ở onboarding cho đến khi owner/legal xác nhận commercial license. Không mô tả GitNexus là permissive open-source dependency.

MCP development mặc định:

```text
GITNEXUS_MCP_READ_ONLY=1
GITNEXUS_MCP_ALLOWED_REPOS=/absolute/path/to/relayforge
GITNEXUS_MCP_DEFAULT_REPO=<resolved-registry-name>
GITNEXUS_MCP_DEFAULT_MAX_TOKENS=4000
```

- Read-only loại bỏ mutation tools như rename/raw Cypher khỏi surface.
- Repository allowlist ngăn agent vô tình query codebase khác.
- Default response budget ngăn một query làm tràn context; agent có thể tăng có lý do.
- Không commit absolute path, token hoặc user-global MCP config.

### 3.4 Workflow bắt buộc theo task

#### Preflight

```bash
gitnexus --version
gitnexus status
```

Nếu chưa có index hoặc index stale:

```bash
gitnexus analyze
gitnexus status
```

Index phải được refresh sau checkout/merge/structural change trước khi dùng kết quả để chốt scope.

#### Trước khi sửa

1. Đọc `gitnexus://repos`, rồi context resource của RelayForge nếu dùng MCP.
2. Dùng `query` để tìm process/module phù hợp.
3. Dùng `context` cho symbol chính.
4. Dùng `impact` upstream/downstream trước khi đổi public symbol, state transition, repository method, handler hoặc schema-facing type.
5. Đối chiếu file đề xuất với task allowlist. Nếu blast radius cần file thứ 6, dừng và tách task.

Khởi đầu với `maxTokens: 2000`; tăng tới `4000` khi response bị cắt và phần thiếu thực sự cần. Không tăng vô hạn.

#### Sau khi sửa

1. Chạy `detect_changes` để map diff sang process bị ảnh hưởng.
2. Dùng `check` cho structural assertions phù hợp.
3. Refresh index rồi lặp `impact` nếu thay đổi symbol graph lớn.
4. Xác minh kết quả bằng `rg`, build, test và Git diff.

Với API route/response shape có thể dùng `route_map`, `api_impact` hoặc `shape_check`. PDG/taint chỉ được yêu cầu ở security-sensitive task sau khi index được tạo với `--pdg`; không bật mặc định vì tăng thời gian và storage.

## 4. Context-budget protocol

Mỗi agent theo thứ tự tăng dần chi phí:

1. GitNexus `query`/`context`/`impact` với budget nhỏ để định vị.
2. RTK `grep`/`read` để lấy file và signature liên quan.
3. Đọc range cụ thể hoặc raw output nhỏ khi cần implementation detail.
4. Chạy test hẹp bằng RTK.
5. Chạy gate rộng; lưu artifact raw ngoài context nếu cần audit.

Không đọc toàn repo, paste full log hoặc mở mọi dependency “để chắc chắn”. Context phải được chọn từ risk/impact evidence.

## 5. Source of truth, stale index và false confidence

| Rủi ro | Guardrail |
|---|---|
| RTK cắt mất warning/context | Triage bằng RTK, raw rerun có mục tiêu |
| Agent hiểu “token saved” là total-cost saving | Báo riêng RTK output estimate, không suy rộng |
| GitNexus index stale | `status` preflight, `analyze` sau branch/structural change |
| Parser bỏ sót generated/dynamic/reflection edge | Xác minh bằng `rg`, compiler, integration test |
| Graph trả blast radius thiếu | Không dùng làm bằng chứng duy nhất; `detect_changes` + tests |
| MCP query lộ repo khác | Read-only + allowed repo + explicit default |
| Tool tự sửa file vượt 5-file budget | `indexOnly: true`; mutation tools bị tắt |
| Supply-chain từ `latest`/curl-to-shell | Pin release/version và checksum; owner-controlled install |

## 6. Failure và fallback policy

Code-generating task fail-closed nếu một trong hai tool bắt buộc không sẵn sàng. Agent ghi `BLOCKED`, preflight output ngắn và remediation; không tự cài đặt.

Reviewer có thể cho phép fallback có thời hạn khi tool outage/unsupported parser:

| Tool lỗi | Fallback | Bằng chứng bổ sung |
|---|---|---|
| RTK | `rg`, raw Git/Go/Docker command với output range/file | Lý do raw, giới hạn output, exit code |
| GitNexus | `rg`, `go list -deps`, `go doc`, compiler, focused tests | Search terms, callers được kiểm tra, scope caveat |
| GitNexus index stale nhưng analyze lỗi | Không đổi public/cross-file contract; chỉ task cục bộ nếu reviewer approve | Exact files/symbols và risk chấp nhận |

Fallback không được biến thành mặc định và phải tạo follow-up khôi phục tool.

## 7. Handoff và số liệu

Mỗi task báo:

```text
AI tooling:
  RTK:
    version: ...
    commands: ...
    raw exceptions: none | command + reason
    gain/session: optional approximate trend
  GitNexus:
    version: ...
    index: fresh | stale | unavailable
    calls: query/context/impact/detect_changes + mục tiêu
    maxTokens: ...
    fallback: none | reason + checks
```

Không paste toàn bộ graph/output. Chỉ ghi kết luận, symbol/process bị ảnh hưởng, confidence/caveat và command có thể tái tạo.

## 8. Version, security và revisit

- Tool version được pin trong bootstrap/CI manifest khi các file đó được tạo; update qua task riêng.
- Kiểm tra license, release provenance/checksum và changelog trước upgrade.
- GitNexus commercial-use gate phải được ghi rõ trong onboarding/CI policy; thay license là trigger review TDR-021.
- `.gitnexus/` là generated local index, không commit. `.gitnexusrc` là policy được commit.
- Không index secret, local credential dump, production payload hoặc data export.
- Review TDR khi RTK đổi exit semantics/output fidelity, GitNexus không hỗ trợ Go constructs cần thiết, index cost vượt budget, hoặc tool không còn được maintain.

## 9. Acceptance cho onboarding

- `rtk --version` và `rtk gain` chạy được.
- `gitnexus --version`, `gitnexus analyze`, `gitnexus status` chạy được.
- Codex thấy GitNexus MCP ở read-only mode và chỉ thấy RelayForge.
- Một smoke flow chứng minh `query` → `context` → `impact` → code lookup → `detect_changes`.
- Handoff mẫu ghi đủ tool/version/index/fallback.
- Không có file generated ngoài allowlist sau analyze.
