# Fork timai — MuseLink 0.6.5-timai.1

Fork này của `Aenvo/MuseLink` tag `v0.6.5` chỉ đổi **chính sách thời hạn auto-approve** để chạy bot dài hạn trên máy riêng. Không đổi protocol, auth, sandbox, audit.

## Đã sửa so với upstream

| File | Thay đổi |
|---|---|
| `src-tauri/src/core/exec_runtime.rs` | `MAX_TIMED_GRANT_FULL_SECS` / `MAX_TIMED_GRANT_SANDBOX_SECS`: 24h/7d → **365 ngày** (cả hai tier). Thông báo lỗi tiếng Trung/Anh cập nhật theo. |
| `src-tauri/src/core/exec_runtime.rs` | `seed_startup_full_grants()`: nếu tồn tại marker **`~/.muse-bridge/autoexec-full`** và local exec đang bật → seed grant Full 365 ngày cho mọi token enabled có scope `exec`, **mỗi lần khởi động app** (grant của upstream chỉ sống trong RAM, reboot là mất). `granted_by = "timai_autostart"`. |
| `src-tauri/src/service.rs` | Gọi seed ở startup. |
| `src/components/timed-grant-dialog.tsx` | Custom days: 7 → **365**, cho phép dùng **days với tier Full** (upstream chặn); confirm-gõ-số dùng ngày khi chọn days. |
| `src-tauri/src/core/remote_approval_assets/{app.js,index.html}` | Web console: cùng trần 365, bỏ ẩn nút days khi tier Full. |
| `src-tauri/src/updater.rs` | **Tắt auto-update + tắt cài update trong app** (bản chính thức sẽ đè mất patch). Nâng cấp/rollback: cài .deb thủ công. |
| version | `0.6.5-timai.1` (tauri.conf.json, Cargo.toml, package.json). |

## Giữ nguyên có chủ đích

- `SESSION_TTL` 4h (grant "theo thư mục" — UI client Muse không truyền duration sang connector; nâng TTL làm UI nói dối).
- Chốt xác nhận gõ-số khi grant dài; PIN remote cho tier Full qua console; deny-list (`~/.ssh`, `~/.aws`, …); audit JSONL; sandbox bwrap/Landlock fail-closed.

## Bật/tắt auto-approve vĩnh viễn

```bash
# Bật (grant Full 365 ngày tự seed mỗi lần muse-connector chạy):
touch ~/.muse-bridge/autoexec-full
# tắt GUI/tray rồi mở lại muse-connector (hoặc kill process — single-instance tự respawn qua autostart)

# TẮT ngay:
rm ~/.muse-bridge/autoexec-full
# rồi bấm Revoke grant trong GUI (tab File Access) — grant đang chạy trong RAM vẫn còn tới khi Revoke/restart
```

## Rollback về bản chính thức

```bash
sudo dpkg -i ~/Applications/muselink-upgrade-2026-12-15/backup/MuseLink-0.6.5-linux-x64.deb
rm -f ~/.muse-bridge/autoexec-full
```

## Rủi ro chấp nhận (có ý thức)

Bất kỳ bên nào cầm token `mfa_` (Muse cloud, tiến trình local đọc được token) được chạy **mọi lệnh không qua duyệt** trong thời gian marker tồn tại. Deny-list file vẫn còn. Audit.log vẫn ghi `[timed_grant:…]` mọi lệnh auto.

## Build

```bash
sudo apt-get install -y patchelf libssl-dev librsvg2-dev \
  libayatana-appindicator3-dev libxdo-dev libsoup-3.0-dev libwebkit2gtk-4.1-dev
pnpm -C muse-connector install --frozen-lockfile
pnpm -C muse-connector tauri build --bundles deb   # không cần TAURI_SIGNING_PRIVATE_KEY (updater artifacts off)
```
