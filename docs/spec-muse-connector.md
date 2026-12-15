# Spec: Muse Custom Connector (giao thức `/agent/v1`) — build & nhân rộng đa thiết bị

Ngày: 2026-12-15 · Nguồn: `Aenvo/MuseLink` tag `v0.6.5` (commit `48a7711`).
Phân tích sâu đầy đủ (line refs): xem §Tham chiếu cuối tài liệu; mã nguồn tag `v0.6.5` tại upstream.
Chi tiết fork: `muse-connector/docs/fork-timai.md` (thư mục gốc repo này).

Tài liệu này trả lời 2 việc:
1. **Connector là gì, giao thức wire-format ra sao** (đặc tả để build bản riêng).
2. **Kiến trúc đa thiết bị / đa Muse** — cái gì có sẵn, cái gì phải tự xây.

---

## 1. Mô hình hệ thống — điều quan trọng nhất

```
MuseAI (cloud/client)  ──── HTTPS inbound ────▶  Connector (máy của bạn, HTTP server 127.0.0.1:18790)
   "Custom Connector"                            ├─ Bearer token (mfa_…) do user dán 1 lần vào Muse
   = {base URL, instructions, secure credential} ├─ Policy file (roots/deny-list) + ETag + sandbox + audit
                                                 └─ GUI/approval console cho NGƯỜI duyệt lệnh nhạy cảm
```

Ba tính chất nền (tất cả đã verify trong code, negative evidence grep 0 outbound):

- **Connector không bao giờ gọi ra Muse.** Không có cloud registry, không handshake, không heartbeat. "Kết nối" = user tự copy URL + token dán vào mục Custom Connector của Muse. Muse chỉ là HTTPS client thông thường. → Mọi thứ ngoài đường dây HTTP đó đều là *thói quen do instructions quy định*, không phải protocol.
- **Connector tự phát hiện là impossible** (mặt khác: zero credential phía Muse bị lộ khi connector chết). Việc "Muse biết có máy mới" thuộc về con người hoặc orchestrator tự dựng.
- **Đơn tenant theo token, đa token theo máy.** Một connector phục vụ ≤32 token; mỗi token = một "Muse" được cô lập hoàn toàn (scope, roots, session grant, timed grant, audit riêng). Không có khái niệm "connector hub".

Vai trò của **instructions (Connector Brief)**: app MuseLink sinh khối instructions dài (`connectorBrief()`, `src/lib/agent-setup.ts:180+`, có bản EN/zh/ja/ko) — user dán vào trường instructions của Custom Connector trên Muse. **Giao thức thực chất được "đặc tả" bằng prompt này**: Muse được dạy gọi endpoint nào, xử lý 409/412/202/expired ra sao, poll exec thế nào, đặt tên thiết bị theo khuôn `"Muse Local Files - <device>"`. Build connector riêng = hoặc wire-compatible 100% để tái dùng brief, hoặc viết brief của riêng bạn.

## 2. Hợp đồng mạng (wire contract)

| Thuộc tính | Giá trị |
|---|---|
| Base URL | HTTPS (qua tunnel), prefix `/agent/v1` |
| Auth | `Authorization: Bearer <mfa_…>` — thiếu/sai → `401 {"error":"unauthorized"}` (không phân biệt token sai/chưa có) |
| Nội dung | JSON; POST bắt buộc `Content-Type: application/json` |
| Đường dẫn | **tương đối so với root alias**, không có `/` đầu. Sai định dạng → 404/403 khó hiểu |
| Body lạ | `deny_unknown_fields` ở `/search`, `/exec`… → 400 |
| Health | `GET /` không auth → `200 {"ok":true}`; `GET /agent/v1/health` (auth) chi tiết hơn |

### Bảng endpoint (v0.6.5 — 16 route)

| Method | Route | Vai trò |
|---|---|---|
| GET | `/agent/v1/roots` | `roots.{search,read,write}` (alias hoặc `all_local`), tính khả dụng `exec`, `exec_cwd_required_roots` (alias không được exec tại cwd rỗng), `network_roots` (SMB/UNC: chỉ file, cấm exec) |
| GET | `/agent/v1/locations/desktop` | root/path/absolute_path của Desktop (nếu trong phạm vi) |
| POST | `/agent/v1/search` | `{name, limit, root?, extensions?, modified_since_ms?, modified_before_ms?, cursor?}` → `hits[{root,path,kind,size,modified_ms}], complete, scanning, backend, scopes, next_cursor?, retry_after_ms?`. `scanning:true` → chờ `retry_after_ms` rồi retry. 409 `search_index_cleared` → bảo user rebuild index |
| GET | `/agent/v1/list?root=&path=` | liệt kê folder (path rỗng = root) |
| GET | `/agent/v1/read?root=&path=` | file ≤10 MiB: `{encoding:"text"\|"base64", content, edit_version}`. `&raw=1` → body nhị phân trực tiếp, metadata trong `Content-Type/ETag/X-File-*`. Chunk: `&offset=&limit=` (raw ≤4 MiB/chunk, JSON ≤2 MiB), `&if_match=<etag>` chống sửa giữa chừng. >4 MiB hoặc 413 → bắt buộc chunk |
| POST | `/agent/v1/write` | `{root,path,content,encoding:"text"\|"base64", if_version?}` → trả `edit_version` mới. `if_version` lệch → **409/412 `path changed; retry`** (optimistic locking — chính là nguyên tắc phối hợp đa agent) |
| POST | `/agent/v1/mkdir` | `{root,path}` |
| POST | `/agent/v1/exec` | job model, xem §3.4 |
| GET | `/agent/v1/exec/<job_id>?wait_ms=` | long-poll trạng thái (`wait_ms` ≤ 25000) |
| POST | `/agent/v1/exec/<job_id>/cancel` | hủy job |
| GET | `/agent/v1/connection` | posture read-only: `provider` (`tailscale_funnel\|tailscale_serve\|cloudflare_named`), `exposure` (`tailnet\|public`), `https_port`, `tailscale_cli_ready`, `cloudflare_configured`, `remote_approval`/`pin_configured`. **Không trả hostname/token** |
| POST | `/agent/v1/connection/switch-request` | đổi provider; **không bao giờ im lặng**: 202 + dialog xác nhận tại máy, ~500ms sau mới đổi; poll `GET /connection/switch-request/<id>`. 409 `cloudflare_not_configured` → hướng dẫn user làm wizard tại chỗ, **cấm đòi credential Cloudflare qua chat** |
| GET | `/agent/v1/logs?kind=all&limit=30&errors_only=0` | log tự chẩn đoán **chỉ của token đó** + event tunnel/index đã mask (≤50 entry, ≤32KiB) |
| POST | `/agent/v1/client/identity` | `{name}` — Muse đồng bộ tên của nó vào connector (token → "Muse nào"). Gọi 1 lần lúc setup |
| GET | `/agent/v1/health` | health có auth |
| POST | `/agent/v1/device-name/confirm` | xác nhận đổi tên máy (nội bộ flow GUI) |

Legacy `/api/{health,list,read,write,mkdir,rotate-token}`: opt-in default OFF (client Muse cũ). Bản build mới **không cần implementing legacy**.

### 3. Mô hình an toàn (bất cứ bản connector nào cũng nên giữ nguyên)

**3.1 Token.** `mfa_` + random; đĩa (`~/.muse-bridge/agent-tokens.json`) chỉ lưu **SHA-256 hash + hint** — kể cả root không đọc được raw. So sánh constant-time. Per-token: `scopes {search,read,write,exec}` ⊆ policy máy, `roots` (alias subset hoặc null=all_local), `enabled`, tối đa 32/token-store. Token phát trong GUI, chỉ hiện 1 lần ("security card" trên Muse là nơi user dán nó).

**3.2 Path isolation (phần khó làm đúng nhất — đừng tự chế nếu có thể dùng lại).** `core/handle/unix.rs`: mở **từng component** bằng `openat` + `O_NOFOLLOW|O_CLOEXEC`, verify root mỗi bước; thao tác trên **fd đã verify**, không reopen theo path; write = `.muse-*.tmp` + rename nguyên tử, so `st_dev/st_ino` trước/sau. Chống TOCTOU + symlink escape. Windows: handle Win32 tương đương.

**3.3 Deny-list hard-code** (kể cả mode `full`): `~/.ssh ~/.aws ~/.gnupg ~/.docker ~/.kube ~/.azure ~/.npmrc ~/.pypirc ~/.muse-bridge`, keychain/credential store, system dirs, shell profile (profile còn write-protect).

**3.4 Exec.** Risk 3 tầng tự phân loại (`exec_policy.rs`): **Auto** (readonly quen thuộc: `uname`, `git status`, `--version`…) chạy ngay `200`; **Session** → `202 awaiting_approval`, duyệt 1 lần cho folder ⇒ miễn duyệt folder đó 4h; **Always** (lệnh admin, xoá đệ quy, git --force, package install, lệnh ngoài whitelist…) luôn cần duyệt. Sandbox: Linux `bwrap`→Landlock→**fail-closed** (không có sandbox thì từ chối chạy), mask `~/.muse-bridge` bằng tmpfs; `unsandboxed:true` ⇒ luôn vào hàng chờ người duyệt. Job: `202 {job_id,status,retry_after_ms}` → poll `GET exec/<id>?wait_ms=20000` tới terminal (`completed|failed|timed_out|cancelled|denied|expired`); approval hết TTL **180s** → `expired` (agent cấm tự retry). cwd bắt buộc subfolder thật (không exec ngay tại chân drive).
**Approval của người**: GUI desktop, hoặc **Remote Approval Console** (web do chính connector serve, pairing code 1 phút + PIN + cookie `mas_`, chống CSRF/cross-site, lockout khi đoán PIN).
**Timed grant** (免审批 có hạn mức): Sandbox ≤7 ngày, Full (bỏ mọi duyệt kể cả unsandbox) ≤24h, **RAM-only — reboot/bật lại app là mất**. *Fork timai 0.6.5-timai.1: cả hai lên 365 ngày + `~/.muse-bridge/autoexec-full` auto-reseed mỗi lần bật app — thiết kế cho bot chạy dài hạn không người.*

**3.5 Audit.** JSONL mọi request: `token_id, token_name, endpoint, root, path, code, bytes, error`; exec audit ghi `[auto]/[session]/[timed_grant]/[approved_session] + lệnh` (đã redact). Không raw token.

**3.6 Tunnel.** Không tunnel tự chế: điều khiển CLI `tailscale` (serve = tailnet-only, funnel = public) hoặc **cloudflared Named Tunnel** (wizard GUI). Bind trong luôn là `127.0.0.1:18790` (`DEFAULT_PORT`, config.rs). Không có mTLS ở tầng app ⇒ **Bearer token là lớp chắn duy nhất phía sau tunnel** — funnel public + token yếu = mở máy. Toggle serve↔funnel phía Muse phải đi qua `connection/switch-request` + người xác nhận tại máy.

## 4. Đa thiết bị & đa Muse — cái gì có sẵn, cái gì phải tự xây

### 4.1 Có sẵn (chỉ là cách tổ chức)

| Nhu cầu | Cách | Ghi chú |
|---|---|---|
| **1 Muse ↔ N máy** | Mỗi máy 1 connector + 1 mục Custom Connector trên Muse, tên theo khuôn `Muse Local Files - <device>`, mỗi máy token riêng | Brief đã nhúng luật: "device chưa được nêu tên thì phải hỏi, device đã nêu tên thì cấm tự đổi sang máy khác". Đây là routing **bằng prompt**, không phải protocol |
| **N Muse ↔ 1 máy** | Mỗi Muse 1 token (≤32) trên cùng connector | Cô lập per-token thật sự: scope/roots/session/grant/audit riêng; grant UI còn gọi rõ từng "Muse" |
| **N Muse ↔ N máy** | Ma trận token × máy, mỗi ô = 1 Custom Connector entry | Chi phí quản lý là trên Muse, connector không quan tâm |
| **Phối hợp multi-agent trên 1 máy** | Shared filesystem + **`if_version`/409** (optimistic lock) + `search`/`modified_ms` để polling "tin nhắn dạng file" | Đây là cơ chế đồng bộ nguyên tử duy nhất connector cung cấp — hãy coi nó như CAS |
| **Muse điều khiển agent khác** | tier Auto/`exec` chạy CLI worker (orca, claude, codex…) trong folder dự án | Đúng pattern đang chạy trên máy này (audit cho thấy Muse bots gọi `orca` qua exec) |

### 4.2 Không có — ba hướng giải quyết

Không tồn tại: service discovery giữa connector, message bus connector↔connector, hub/relay chính chủ, và "connector gọi connector" (connector là server thuần inbound, kể cả outbound để tự công bố nó).

**(a) Hub Connector (khuyến nghị nếu cần một cửa).** Tự build process **implement đúng giao thức §2/§3** (hoặc fork MuseLink) nhận 1 URL, và ở backend làm router tới N MuseLink: `root` alias = `{device}:{alias}`.
- Được: Muse thấy 1 connector "đa máy"; một điểm auth/audit; viết brief riêng mô tả `roots` gộp.
- Đau: exec là **job bất đồng bộ có approval của người ở máy đích** — hub phải forward `job_id` nguyên vẹn + proxy long-poll + giữ correlation khi máy đích offline giữa chừng; ETag/`if_version` phải namespace theo device; approval UI vẫn nằm ở máy đích (hub không duyệt hộ được — và đừng duyệt hộ, đó là chốt an toàn).
- verdict: khả thi vì mọi state đều nằm trong path/job_id, nhưng chỉ làm khi bạn ≥3 máy và hay phải "chỉ định thiết bị" trong chat.

**(b) Lead–Worker qua exec (khuyến nghị làm trước, rẻ nhất).** Một Muse "lead" giữ connector máy chính; worker là CLI agent trên các máy (`orca`/`ssh`/agent daemon) được lead spawn qua `exec` tier Auto; trao đổi qua shared folder (NFS/SMB `network_roots`, hoặc git repo làm message log). Không sửa gì cả — chỉ kỷ luật instructions: máy đích luôn qua một kênh exec duy nhất, không mở 32 connector.

**(c) File-protocol trên shared storage.** Nếu có shared FS (SMB/NFS mount vào mỗi máy): các Muse cùng connector-family polling `search?modified_since_ms` trên folder box, "gửi" = write file mới, "khoá" = `if_version` CAS. Đây chính xác là semantics connector mạnh nhất — đừng invent lock khác.

### 4.3 Build connector riêng — requirements

Wire-compatible với brief (mục tiêu: dán nguyên brief của MuseLink vào Muse):

| Mức | Phải có | Bỏ được |
|---|---|---|
| MVP read-only | `/health /roots /locations/desktop /list /read(+raw,offset,limit,if_match,edit_version) /search`(tối thiểu `scanning+retry_after_ms` nếu chưa có index) | write, exec, console |
| + write | `/write /mkdir`, **`edit_version` + 409 `path changed; retry`** (thiếu cái này là break brief + mất khả năng multi-agent) | exec |
| + exec | job model đầy đủ: `200` auto / `202 awaiting_approval` / terminal states; long-poll `wait_ms`; TTL 180s; cancel; **kênh approval cho người thật** (bất kể hình thức nào, miễn out-of-band với Muse) | risk-classifier tự động (có thể luôn trả `awaiting_approval`) |
| Hard requirement | deny-list theo §3.3 (tối thiểu `.ssh/.aws/.gnupg/.muse-bridge`), path isolation chống symlink/TOCTOU, audit log per-token, token hash at-rest, bind 127.0.0.1 + tunnel tự dựng (tailscale/cloudflared) | — |

Khác biệt được phép: backend (DB, k8s PVC, cluster FS), search không index, sandbox riêng — **miễn HTTP surface giữ nguyên** thì instructions/Muse không cần đổi. Nếu không wire-compatible, bắt buộc viết brief mới chi tiết như brief gốc (đọc `connectorBrief()` EN làm mẫu — nó chứa mọi case xử lý lỗi mà agent sẽ gặp).

### 4.4 Acceptance checklist (chạy được cả với MuseLink và bản build riêng)

```bash
B=https://<host>; T=<mfa_token>
curl -s $B/ -o /dev/null -w '%{http_code}\n'                         # 200
curl -s -H "Authorization: Bearer $T" $B/agent/v1/roots | jq .        # roots + exec flags
curl -s -H "Authorization: Bearer $T" $B/agent/v1/list?root=root\&path= | jq .
curl -s -H "Authorization: Bearer $T" "$B/agent/v1/read?root=root&path=.profile" | jq '.edit_version'
# CAS test: hai client cùng sửa 1 file -> kẻ về sau phải nhận 409
curl -s -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"root":"root","path":"spec/cas-test.txt","content":"A"}' $B/agent/v1/write
curl -s -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"root":"root","path":"spec/cas-test.txt","content":"B","if_version":"sa-i"}' $B/agent/v1/write  # phải 409/412
# exec job model:
curl -s -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"root":"root","cwd":"spec","program":"uname","args":["-a"],"reason":"acceptance"}' $B/agent/v1/exec | jq .
# auto -> 200 exit 0;  hoặc 202 job_id -> poll GET /agent/v1/exec/<job_id>?wait_ms=20000
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer bad" $B/agent/v1/roots  # phải 401
```

## 5. Giới hạn & cạm bẫy (đã đo/đã đọc)

1. **Không registry** — thêm máy mới luôn cần 1 thao tác người (URL+token+dán brief). Muốn tự động hoá: provision connector + in QR/clipboard brief, còn bước vào Muse là bắt buộc manual (trừ khi có API phía Muse — ngoài phạm vi repo này).
2. **Funnel ON = public** (máy này đang bật): hostname `.ts.net` public, proxy thẳng vào API. Chỉ dùng khi Muse chạy ngoài tailnet; còn lại **dùng `tailscale_serve` (exposure: tailnet)** — cùng trải nghiệm cho Muse ở trong tailnet, giảm 99% mặt tấn công.
3. **Exec approval là of-band thật sự**: Muse không thể duyệt hộ; mọi thiết kế "fully autonomous đa máy" phải chấp nhận một người (hoặc grant timai, hoặc tier Auto) ở đầu máy đích.
4. **Timed grant RAM-only** (upstream) — máy reboot là mất auto-approve giữa chừng job của Muse. Fork timai (`autoexec-full`) đã vá đúng điểm này.
5. `exec` Linux cần `bwrap` hoặc Landlock (fail-closed — thiếu thì lỗi rõ, không chạy trần); `network_roots` (SMB) cấm exec; cwd rỗng tại chân drive bị cấm — luôn chọn subfolder.
6. Version: brief + endpoint sinh bởi app cùng version; connector bản A với Muse đọc brief bản B cũ có thể vênh semantics (ví dụ cap 24h↔365d của fork timai — brief nói "tối đa" theo backend, an toàn nhưng hướng dẫn UI thì fork đã cập nhật trong dialog/console).

## 6. Tham chiếu

- Bản phân tích line-by-line: mở upstream `Aenvo/MuseLink` tại tag `v0.6.5` và đối chiếu các file liệt kê dưới đây.
- Fork 365 ngày + auto-reseed: `muse-connector/docs/fork-timai.md` (repo này).
- Source of truth của "brief": `muse-connector/src/lib/agent-setup.ts` (`connectorBrief`, `agentTrial`, instructions đổi tên máy) — bản EN là bản nên tái dùng làm instructions cho connector tự build.
- Handlers: `muse-connector/src-tauri/src/core/api.rs` (routes :843-877); exec: `core/exec_runtime.rs` + `core/exec_policy.rs`; approval remote: `core/remote_approval_api.rs` + `remote_approval_assets/`; tunnel: `src-tauri/src/tunnel.rs` + `service.rs::agent_connection_posture` (:1288).
