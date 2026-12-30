# MuseLink Fork — `0.7.5-timai.1` (grants 365 ngày)

Fork của [Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) (MIT, giữ nguyên license + lịch sử commit upstream tới tag `v0.7.5`). MuseLink/muse-connector là **Custom Connector** chính thức cho MuseAI: một app Tauri (Rust) chạy thường trú, expose HTTP API `/agent/v1/*` cho agent Muse đọc/ghi file và chạy lệnh trên máy, kèm approval GUI, sandbox, audit.

> ⚠️ **Fork này GỠ BỎ chốt an toàn thời hạn của upstream**: grant auto-approve tối đa **365 ngày** (upstream 0.7.5: 72h Full / 7 ngày Sandbox) + **tự seed grant Full mỗi lần bật app** qua marker file. Chỉ dùng trên máy bạn làm chủ và hiểu rõ rủi ro ở [§Rủi ro](#-rủi-ro--chấp-nhận-có-chủ-đích).

## Thay đổi so với upstream v0.7.5

| # | Thay đổi | Vị trí |
|---|---|---|
| 1 | `MAX_TIMED_GRANT_FULL_SECS` / `MAX_TIMED_GRANT_SANDBOX_SECS`: 72h/7d → **365 ngày** | `muse-connector/src-tauri/src/core/exec_runtime.rs` |
| 2 | **Startup auto-grant**: nếu tồn tại `~/.muse-bridge/autoexec-full` và local exec đang bật → seed grant Full 365 ngày cho mọi token enabled có scope `exec`, mỗi lần app khởi động (`granted_by: timai_autostart`). needed vì grant của upstream chỉ sống trong RAM — reboot là mất | `exec_runtime.rs::seed_startup_full_grants` + `service.rs` |
| 3 | Dialog grant + web console approval: custom days tới **365**, được dùng **days cho cả tier Full**; chốt xác-nhận-gõ-số vẫn giữ | `src/components/timed-grant-dialog.tsx`, `core/remote_approval_assets/*` |
| 4 | **Tắt auto-update + tắt cài update trong app** (kẻo bản chính thức đè mất patch); muốn nâng cấp/rollback phải cài thủ công | `src-tauri/src/updater.rs`, `tauri.conf.json` |
| 5 | Version `0.7.5-timai.1`; 2 test biên adapt theo trần mới — `cargo test --locked` **486/486 pass** | — |

**Có thêm từ upstream v0.6.6 → v0.7.5:** cộng tác hai chiều với coding agent trên máy (Claude Code, Codex, Antigravity, Cursor, …) qua MCP loopback, Git worktree cách ly, giao diện mới, timeout lệnh tối đa 20 phút, chọn search engine, và các bản vá phân quyền theo token. Chi tiết: [CHANGELOG.en.md](CHANGELOG.en.md).

> Quyền **Agent collaboration** mặc định **bật** cho token cũ sau khi nâng cấp (upstream mặc định vậy). Task vẫn cần duyệt; auto-run CLI mặc định tắt.

**Giữ nguyên có chủ đích:** session-grant theo thư mục vẫn 4h (UI Muse client không truyền duration sang connector); PIN remote approval cho tier Full; deny-list (`~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.kube`, … — kể cả khi policy `full`); sandbox exec fail-closed (Linux bwrap→Landlock, Windows Job, macOS); audit JSONL mọi request + `[auto]/[timed_grant]` cho lệnh exec.

## Cài đặt

### Linux (deb)

```bash
# dependencies chỉ cần khi BUILT từ source; chạy binary đã build chỉ cần runtime như bản gốc
sudo dpkg -i MuseLink_0.7.5-timai.1_amd64.deb
# (nếu báo busy: kill $(pgrep -x muse-connector) rồi chạy lại)
dpkg-query -W muse-link   # → muse-link 0.7.5-timai.1
```

Tải bản build sẵn ở [Releases](../../releases/tag/v0.7.5-timai.1):

| File | Nền tảng | SHA256 |
|---|---|---|
| `MuseLink-0.7.5-timai.1-linux-x64.deb` | Linux x64 | `5c09627926f3b2167942bce46963ac328080692da71a04490b8af03d236d1a84` |
| `MuseLink-0.7.5-timai.1-windows-x64-setup.exe` | Windows x64 (NSIS, **không code-sign** — SmartScreen: More info → Run) | `753e193e9675fe19f24aa53579c1de2d06a6dfff00407e29bcb4bc34122a0f05` |

Bản Windows build bằng workflow `.github/workflows/build-windows.yml` (workflow_dispatch trên GitHub Actions; `cargo test --locked` chạy trên runner Windows trước khi đóng gói — bắt buộc PASS). Windows dùng marker `%USERPROFILE%\.muse-bridge\autoexec-full` để bật auto-reseed.

### Bật/tắt auto-approve dài hạn

```bash
# BẬT: tạo marker rồi khởi động lại MuseLink (đóng tray + mở lại, hoặc kill process — autostart respawn)
touch ~/.muse-bridge/autoexec-full

# TẮT ngay:
rm ~/.muse-bridge/autoexec-full
# grant đang chạy trong RAM vẫn còn tới khi bấm Revoke (banner đỏ đầu app) hoặc restart app
```

Không có marker = hành vi như upstream, chỉ khác trần chọn tới 365 ngày trong dialog **Grant auto-approve** (tab File Access). Banner đỏ `Full auto-approve: <Muse> · 365d` là trạng thái đang bật.

### Cấp grant qua dialog (không dùng marker)

File Access → mục Command Authorization → **Grant** → chọn tier:
- *Sandboxed*: chỉ tự duyệt lệnh an toàn/đã duyệt theo folder — tối đa 365 ngày
- *Full*: tự duyệt **mọi** lệnh kể cả ngoài sandbox cho token đó — tối đa 365 ngày, bắt buộc gõ xác nhận số ngày/giờ, có countdown 5s
- Custom Days nhập 1–365. Sau hạn, grant tự hết; Revoke bất cứ lúc nào.

### Bảo mật khi dùng từ xa

- Muse ở ngoài tailnet: Tailscale **Funnel** (public) — lớp chắn duy nhất sau tunnel là Bearer token. Muse ở cùng tailnet: dùng **Tailscale Serve** (tailnet-only) — an toàn hơn hẳn.
- Remote Approval Console (duyệt lệnh từ thiết bị khác): File Access → Remote Approval → pairing code + PIN.
- Token hiển thị 1 lần trong GUI; đĩa chỉ giữ hash. Thu hồi token = Revoke grant của token đó trước.

## Build từ source

Clone, rồi build **trên từng hệ điều hành đích** (Tauri không cross-compile deb/nsis/dmg):

```bash
git clone https://github.com/timaivn/muselink-365 && cd muselink-365
git checkout release/0.7.5-timai.1
```

Prerequisites chung: **Rust stable** (`rustup`), **Node ≥ 22**, **pnpm ≥ 11** (`corepack enable && corepack prepare pnpm@11.7.0 --activate`).

### Linux (deb/appimage) — Debian 13 / Ubuntu 22.04+

```bash
sudo apt-get update
sudo apt-get install -y build-essential pkg-config file patchelf zsync \
  libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev \
  librsvg2-dev libsoup-3.0-dev libxdo-dev libssl-dev
pnpm -C muse-connector install --frozen-lockfile
pnpm -C muse-connector tauri build --bundles deb   # hoặc appimage
# artifact: muse-connector/src-tauri/target/release/bundle/deb/MuseLink_0.7.5-timai.1_amd64.deb
```

### Windows (NSIS installer)

Cần: **Visual Studio Build Tools (Desktop C++)**, **WebView2 Runtime** (Win 11 có sẵn), Rust MSVC toolchain (`rustup default stable-msvc`). PowerShell:

```powershell
corepack enable; corepack prepare pnpm@11.7.0 --activate
pnpm -C muse-connector install --frozen-lockfile
pnpm -C muse-connector tauri build --bundles nsis
# artifact: muse-connector\src-tauri\target\release\bundle\nsis\MuseLink_0.7.5-timai.1_x64-setup.exe
```

### macOS (dmg)

Cần: Xcode Command Line Tools (`xcode-select --install`), Rust, pnpm. Build trên máy Mac (Apple Silicon/Intel tương ứng):

```bash
pnpm -C muse-connector install --frozen-lockfile
pnpm -C muse-connector tauri build --bundles dmg,app
# artifact: muse-connector/src-tauri/target/release/bundle/dmg/MuseLink_0.7.5-timai.1_aarch64.dmg
```

Lưu ý: bản build của ta **không ký code-sign / notarize** → macOS sẽ chặn Gatekeeper (`xattr -dr com.apple.quarantine` hoặc chuột-phải → Open). Không cần `TAURI_SIGNING_PRIVATE_KEY` vì fork này đã tắt `createUpdaterArtifacts` (upstream bắt buộc key cho updater).

Test trước khi phát hành: `cargo test --locked --manifest-path muse-connector/src-tauri/Cargo.toml` (kỳ vọng 484 + 2 passed trên Linux).

## Kiểm thử đã chạy trên fork (Linux, Debian 13)

- `cargo test --locked`: 484 unit + 2 TCP contract pass (test biên adapt theo trần 365d, thêm test cho marker auto-grant)
- Các kiểm tra GUI/live với marker được thực hiện trên bản `0.6.5-timai.1`; logic đó được giữ nguyên khi merge v0.7.5

## ⚠ Rủi ro — chấp nhận có chủ đích

Bất kỳ bên nào cầm token `mfa_` (Muse cloud, tiến trình local đọc được cấu hình Muse) chạy được **mọi lệnh không qua duyệt** trong thời gian grant/marker tồn tại. Còn lại: deny-list file nhạy cảm, sandbox cho lệnh tier thấp, audit đầy đủ. Máy chung hoặc máy có data nhạy cảm → **không dùng marker**, chỉ dùng grant dialog với hạn mức ngắn và Remote Approval.

## Rollback về bản chính thức

```bash
rm -f ~/.muse-bridge/autoexec-full
sudo dpkg -i MuseLink-0.7.5-linux-x64.deb   # tải từ release gốc của Aenvo/MuseLink
```

## Tài liệu thêm

- `muse-connector/docs/fork-timai.md` — bản tóm tắt patch cho maintainer
- `docs/spec-muse-connector.md` — đặc tả giao thức `/agent/v1` + thiết kế **đa thiết bị / đa MuseAI** (hub connector, lead-worker, file-protocol) khi bạn muốn build connector riêng hoặc mở rộng fleet
- Phân tích kiến trúc gốc có line-reference (bản đầy đủ có trong repo upstream tại tag `v0.7.5`)

## License

MIT — theo upstream Aenvo/MuseLink (xem `LICENSE`). Fork giữ nguyên giấy phép gốc.
