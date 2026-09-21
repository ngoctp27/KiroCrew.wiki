## Date: 2026-Sep-19 - fork from v0.6.0.
- Implement Slack allow list can interact members allow list.
- LINK: https://github.com/kirodotdev/KiroCrew/compare/v0.6.0...ngoctp27:KiroCrew:feature/slack-allowlist?expand=1

### CHANGELOGS
  - fix(slack): enforce requester-bound transport approvals
  - fix(slack): bind approvals to requesters
  - fix(slack): enforce privacy modifier ownership on transports
  - fix: synchronize Slack owner authorization
  - fix: restore Slack owner and prompt authorization
  - feat: admit Slack allowlisted prompts
---

### KiroCrew Slack Permissions: Owner vs Allowed Users

#### Overview

KiroCrew Slack integration phân biệt hai vai trò truy cập chính:

- **Owner** (`KIROCREW_OWNER_ID`): Quản trị viên duy nhất, có toàn quyền điều khiển bot, cấu hình, và phê duyệt hành động nhạy cảm.
- **Allowed Users** (`KIROCREW_ALLOWED_USER_IDS`): Danh sách thành viên được phép gửi prompt thường và một số lệnh cơ bản, nhưng không thể thay đổi cấu hình hay phê duyệt tool execution.

Tài liệu này mô tả chi tiết sự khác biệt về quyền hạn và use case cụ thể cho từng nhóm action.

---

#### 1. Core Differences

| Tiêu chí | `KIROCREW_OWNER_ID` | `KIROCREW_ALLOWED_USER_IDS` |
| :--- | :--- | :--- |
| **Số lượng** | Duy nhất (1 user). | Nhiều users (comma-separated, deduplicated). |
| **Bắt buộc** | ✅ YES. Nếu unset/empty → Slack gateway từ chối kết nối (`init_socket_mode` fail-closed). | ❌ OPTIONAL. Nếu không set, chỉ owner được dùng prompt thường. |
| **Vai trò** | Principal quản trị, chủ sở hữu dashboard, subject của token auth. | Roster thành viên được phép gửi prompt thường và keyword commands. |
| **Namespace** | So sánh chéo prefix `U`/`W` (Enterprise Grid aliasing). | Cùng logic so sánh chéo prefix; owner luôn tự động nằm trong roster. |

---

#### 2. Permission Matrix

| Quyền / Action | Owner (`is_owner`) | Allowed User (`is_prompt_allowed_user`) | Code Reference |
| :--- | :---: | :---: | :--- |
| Gửi normal prompt / keyword cmd (`status`, `spawn`, `cron`, `task`) | ✅ | ✅ | `transport.py:172` |
| Bang commands (`!yolo`, `!dashboard`, `!channel`, `!restart`, `!agent`, `!link-to-dashboard`) | ✅ | ❌ | `events.py:428,516,630,756`; `handler.py:155-166` |
| Dashboard access / presigned link | ✅ | ❌ | `events.py:312` |
| Toggle YOLO mode (global auto-approve) | ✅ | ❌ | `events.py:428` |
| Quản lý allowlist / tracking channels (modal, buttons) | ✅ | ❌ | `interactions.py:222,711,727,1120,2295,2348,2399,2624,2666` |
| Session resume / end / restart | ✅ | ❌ | `interactions.py:2711,2834,3011` |
| `!stop` (cancel runaway session) | ✅ | ✅ | `events.py:2507` — ngoại lệ đặc biệt |
| Slash `/kirocrew sessions` data access | ✅ | ✅ | `events.py:676,1212` — read-only |
| Interactive button clicks (approve/deny/trust) | ✅ | ❌ | `interactions.py` deny-by-default |
| Thay đổi config (users, channels, activation) | ✅ | ❌ | `interactions.py:222,1120,1146,1177,1205` |

#### 3. Security Mechanisms

| Cơ chế | Mô tả |
| :--- | :--- |
| **Deny-by-default owner lock** | `_init_socket_mode()` refuse connect nếu `KIROCREW_OWNER_ID` unset → không có "open mode" vô tình. |
| **5-layer interactive button verification** | Mọi button click đều check `is_owner`; non-owner thấy ephemeral ⛔, buttons giữ nguyên cho owner click sau. |
| **Stale session reauth** | Đổi `KIROCREW_OWNER_ID` → mọi dashboard session cũ mang subject `local-app`/`local-startup` bị reject tại refresh endpoint, buộc đăng nhập lại. |
| **Roster immutability** | IDs được trim, validate, deduplicate một lần lúc load; owner luôn included dù không liệt kê trong env var. |
| **Governance gate on resume** | Session resume bị chặn nếu channel inbound bị deny bởi policy (`interactions.py:2897`), ngăn content leak qua transcript republication. |
| **`!stop` attachment block** | Pure text `!stop` được phép cho allowed users; attachment-bearing `!stop` bị chặn để tránh leak content qua transcription/download. |

---

#### 4. Environment Variables Reference

| Variable | Required | Format | Description |
| :--- | :--- | :--- | :--- |
| `KIROCREW_OWNER_ID` | ✅ Yes | Single Slack user ID (`U...` or `W...`) | Owner/admin principal. Gateway refuses to start if unset. |
| `KIROCREW_ALLOWED_USER_IDS` | ❌ No | Comma-separated Slack user IDs | Prompt roster. Owner auto-included. If unset, only owner can send prompts. |

---

#### 5. Source References

- Owner check: `./KiroCrew/src/kiro_crew/slack/handler.py:1389` (`is_owner`)
- Prompt roster check: `./KiroCrew/src/kiro_crew/slack/handler.py:1449` (`is_prompt_allowed_user`)
- Transport gate: `./KiroCrew/src/kiro_crew/slack/transport.py:172`
- Bang commands mapping: `./KiroCrew/src/kiro_crew/slack/handler.py:155-166`
- Session resume: `./KiroCrew/src/kiro_crew/slack/interactions.py:2707`
- Resume choice dispatch: `./KiroCrew/src/kiro_crew/slack/interactions.py:2825`
- Session end: `./KiroCrew/src/kiro_crew/slack/interactions.py:3007`
- Interactive dispatch: `./KiroCrew/src/kiro_crew/slack/interactions.py:605`
- Allowlist approve/deny: `./KiroCrew/src/kiro_crew/slack/interactions.py:710`
- Track approve/deny: `./KiroCrew/src/kiro_crew/slack/interactions.py:726`