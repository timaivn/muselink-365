# MuseLink Fork — `0.6.5-timai.1` (grants 365 ngày)

Fork của [Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) (MIT, giữ nguyên license + lịch sử commit upstream tới tag `v0.6.5`). MuseLink/muse-connector là **Custom Connector** chính thức cho MuseAI: một app Tauri (Rust) chạy thường trú, expose HTTP API `/agent/v1/*` cho agent Muse đọc/ghi file và chạy lệnh trên máy, kèm approval GUI, sandbox, audit.

> ⚠️ **Fork này GỠ BỎ chốt an toàn thời hạn của upstream**: grant auto-approve tối đa **365 ngày** (upstream: 24h Full / 7 ngày Sandbox) + **tự seed grant Full mỗi lần bật app** qua marker file. Chỉ dùng trên máy bạn làm chủ và hiểu rõ rủi ro ở [§Rủi ro](#-rủi-ro--chấp-nhận-có-chủ-đích).

## Thay đổi so với upstream v0.6.5

| # | Thay đổi | Vị trí |
|---|---|---|
| 1 | `MAX_TIMED_GRANT_FULL_SECS` / `MAX_TIMED_GRANT_SANDBOX_SECS`: 24h/7d → **365 ngày** | `muse-connector/src-tauri/src/core/exec_runtime.rs` |
| 2 | **Startup auto-grant**: nếu tồn tại `~/.muse-bridge/autoexec-full` và local exec đang bật → seed grant Full 365 ngày cho mọi token enabled có scope `exec`, mỗi lần app khởi động (`granted_by: timai_autostart`). needed vì grant của upstream chỉ sống trong RAM — reboot là mất | `exec_runtime.rs::seed_startup_full_grants` + `service.rs` |
| 3 | Dialog grant + web console approval: custom days tới **365**, được dùng **days cho cả tier Full**; chốt xác-nhận-gõ-số vẫn giữ | `src/components/timed-grant-dialog.tsx`, `core/remote_approval_assets/*` |
| 4 | **Tắt auto-update + tắt cài update trong app** (kẻo bản chính thức đè mất patch); muốn nâng cấp/rollback phải cài thủ công | `src-tauri/src/updater.rs`, `tauri.conf.json` |
| 5 | Version `0.6.5-timai.1`; 2 test biên adapt theo trần mới — `cargo test --locked` **262/262 pass** | — |

**Giữ nguyên có chủ đích:** session-grant theo thư mục vẫn 4h (UI Muse client không truyền duration sang connector); PIN remote approval cho tier Full; deny-list (`~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.kube`, … — kể cả khi policy `full`); sandbox exec fail-closed (Linux bwrap→Landlock, Windows Job, macOS); audit JSONL mọi request + `[auto]/[timed_grant]` cho lệnh exec.

## Cài đặt

### Linux (deb)

```bash
# dependencies chỉ cần khi BUILT từ source; chạy binary đã build chỉ cần runtime như bản gốc
sudo dpkg -i MuseLink_0.6.5-timai.1_amd64.deb
# (nếu báo busy: kill $(pgrep -x muse-connector) rồi chạy lại)
dpkg-query -W muse-link   # → muse-link 0.6.5-timai.1
```

Tải bản build sẵn ở [Releases](../../releases/tag/v0.6.5-timai.1):

| File | Nền tảng | SHA256 |
|---|---|---|
| `MuseLink-0.6.5-timai.1-linux-x64.deb` | Linux x64 | `dbf70417a41df7d2d2916f1388c039958aec8631b97fdd71af52478d3ce880a2` |
| `MuseLink-0.6.5-timai.1-windows-x64-setup.exe` | Windows x64 (NSIS, **không code-sign** — SmartScreen: More info → Run) | `054830a8a835018697d1726b94fe592e2dc598516c48b6413313501bc9d11ed5` |

Bản Windows build bằng workflow `.github/workflows/build-windows.yml` (workflow_dispatch trên GitHub Actions; `cargo test --locked` chạy trên runner Windows trước khi đóng gói — PASS). Binary bên trong installer đã kiểm chứa marker fork. Windows dùng marker `%USERPROFILE%\.muse-bridge\autoexec-full` để bật auto-reseed.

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
git checkout release/0.6.5-timai.1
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
# artifact: muse-connector/src-tauri/target/release/bundle/deb/MuseLink_0.6.5-timai.1_amd64.deb
```

### Windows (NSIS installer)

Cần: **Visual Studio Build Tools (Desktop C++)**, **WebView2 Runtime** (Win 11 có sẵn), Rust MSVC toolchain (`rustup default stable-msvc`). PowerShell:

```powershell
corepack enable; corepack prepare pnpm@11.7.0 --activate
pnpm -C muse-connector install --frozen-lockfile
pnpm -C muse-connector tauri build --bundles nsis
# artifact: muse-connector\src-tauri\target\release\bundle\nsis\MuseLink_0.6.5-timai.1_x64-setup.exe
```

### macOS (dmg)

Cần: Xcode Command Line Tools (`xcode-select --install`), Rust, pnpm. Build trên máy Mac (Apple Silicon/Intel tương ứng):

```bash
pnpm -C muse-connector install --frozen-lockfile
pnpm -C muse-connector tauri build --bundles dmg,app
# artifact: muse-connector/src-tauri/target/release/bundle/dmg/MuseLink_0.6.5-timai.1_aarch64.dmg
```

Lưu ý: bản build của ta **không ký code-sign / notarize** → macOS sẽ chặn Gatekeeper (`xattr -dr com.apple.quarantine` hoặc chuột-phải → Open). Không cần `TAURI_SIGNING_PRIVATE_KEY` vì fork này đã tắt `createUpdaterArtifacts` (upstream bắt buộc key cho updater).

Test trước khi phát hành: `cargo test --locked --manifest-path muse-connector/src-tauri/Cargo.toml` (kỳ vọng 262 passed).

## Kiểm thử đã chạy trên fork (Linux, Debian 13)

- `cargo test --locked`: 262/262 pass (2 test upstream adapt theo trần 365d)
- GUI: dialog Custom Days 1–365 cho cả Sandbox lẫn Full
- Live: bật marker → restart app → banner `Full auto-approve: <Muse> · 365d` xuất hiện; lệnh Muse gửi về (`uname -a`, `orca --version`, …) chạy **không duyệt**, audit ghi `[auto]`
- Updater: không còn kiểm tra bản mới, nút update trả lỗi "disabled in this build"

## ⚠ Rủi ro — chấp nhận có chủ đích

Bất kỳ bên nào cầm token `mfa_` (Muse cloud, tiến trình local đọc được cấu hình Muse) chạy được **mọi lệnh không qua duyệt** trong thời gian grant/marker tồn tại. Còn lại: deny-list file nhạy cảm, sandbox cho lệnh tier thấp, audit đầy đủ. Máy chung hoặc máy có data nhạy cảm → **không dùng marker**, chỉ dùng grant dialog với hạn mức ngắn và Remote Approval.

## Rollback về bản chính thức

```bash
rm -f ~/.muse-bridge/autoexec-full
sudo dpkg -i MuseLink-0.6.5-linux-x64.deb   # tải từ release gốc của Aenvo/MuseLink
```

## Tài liệu thêm

- `muse-connector/docs/fork-timai.md` — bản tóm tắt patch cho maintainer
- `docs/spec-muse-connector.md` — đặc tả giao thức `/agent/v1` + thiết kế **đa thiết bị / đa MuseAI** (hub connector, lead-worker, file-protocol) khi bạn muốn build connector riêng hoặc mở rộng fleet
- Phân tích kiến trúc gốc có line-reference (bản đầy đủ có trong repo upstream tại tag `v0.6.5`)

## License

MIT — theo upstream Aenvo/MuseLink (xem `LICENSE`). Fork giữ nguyên giấy phép gốc.
