# Release change: Disable "Tool approval requested" cho normal user (owner/co-admin only)

**Loại:** Behavior change / security (Slack gateway) — **đảo ngược** release change trước
**Nhánh:** `feature/slack-allowlist`
**Range:** `66067a58c1c9b5c98464e3ae58d69fe6e2a73356` → `c22e755028df3d5464d6f4e25de39be2583cb3d1` (5 commit — Task 4→8)
**Ngày:** 2026-09-24
**Spec:** [docs/spec-restrict-tool-approval-to-admins.md](../spec-restrict-tool-approval-to-admins.md)
**Supersedes:** [Enable tool approval cho linked member](./2026-09-23-enable-tool-approval-linked-member.md)

---

## Tóm tắt (một dòng)

Đổi ý: **chỉ owner chính + co-admin** được resolve tool approval trên cả đường native lẫn
linked. Member (normal user) bấm Approve/Trust/Reject bị từ chối và bot post **một message
công khai trong thread** nêu **tên tool** để admin quyết định whitelist. Kèm nới
`_APPROVAL_TIMEOUT` 120s → 540s.

## Lý do đổi ý

Quyền chạy tool là quyết định của **admin**, không phải của người gửi prompt. Member vẫn gửi
prompt, vẫn dùng OPTIONS / stop như cũ — chỉ mất quyền duyệt tool. Thay đổi này làm code khớp
với hành vi production đang có (bản vá member-can-approve chưa từng được deploy), cộng thêm
notice có tên tool, siết thêm đường native, và nới timeout.

## Thay đổi hành vi

| Bề mặt | Trước (enable) | Sau (disable) |
| :--- | :--- | :--- |
| Native approval (bề mặt 1) | Requester bất kỳ trong roster resolve card của mình | **Chỉ owner/co-admin**; owner/admin resolve được card do member tạo (miễn card có requester) |
| Linked-dashboard (bề mặt 2) | Thread-bound cho mọi roster member | **Chỉ owner/co-admin** thấy card trong thread |
| Messaging-transport (bề mặt 3) | Member qua được | **Không đổi — ngoài phạm vi** (rủi ro đã chấp nhận) |
| Member click bị deny | Ephemeral no-op | **Message công khai** trong thread: `🔐 ⛔ Not authorized — <@user> … *<tool>*` + hướng dẫn whitelist |
| Admin click card hết hạn/đã trả lời/không phải của mình | — | Vẫn nhận **ephemeral** như cũ (không có message công khai) |
| `_APPROVAL_TIMEOUT` | 120.0s | **540.0s** |

## Thay đổi code

**`src/kiro_crew/slack/handler.py`** — ba điểm sửa predicate (Quyết định 1):

| Điểm sửa | Từ → thành |
| :--- | :--- |
| Gate đầu `handle_interaction` (`:4713`) | `is_prompt_allowed_user` → `is_owner` |
| Requester match đường native (`:4793`) | thêm `not (is_owner(user_id) and pending.requester_id) and` đứng trước `not _slack_user_ids_match(...)` |
| Predicate trust re-check (`:4824`) | `is_prompt_allowed_user` → `is_owner` |

- Bản vá `:4793` là **bắt buộc**: thiếu nó thì member bị chặn ở `4704`, admin bị chặn ở
  `4784` ⇒ **không ai** resolve được tool request native của member (deadlock). Điều kiện
  `and pending.requester_id` giữ invariant fail-closed cũ: card có `requester_id == ""` vẫn
  không ai resolve được, kể cả owner (`test_empty_requester_id_denies_even_owner`).
- `:4824` không thể fail (không có `await` giữa `:4713` và `:4824`) nhưng vẫn đổi cho **khỏi
  nói sai** về authority; **không xoá** guard fail-closed.
- `_approval_session_matches` (`:4806`) **không** đổi.
- Sửa docstring `handle_interaction`, `_LinkedApproval`, `post_linked_approval` + comment
  block nhánh linked + comment `ponytail` cho khớp mô hình owner/admin-only.
- `_APPROVAL_TIMEOUT`: `120.0` → `540.0` với comment giải thích trần cứng (Quyết định 6).

**`src/kiro_crew/slack/interactions.py`:**
- Comment ở `dispatch` (`:662`) giải thích **cố ý** để member đi qua gate này; authority nằm
  sâu hơn trong `handle_interaction` và nhánh `elif` của `_handle_tool_approval`. Chặn ở đây
  sẽ mất notice có tên tool.
- Helper mới `_approval_tool_label(payload)` + `_APPROVAL_FOOTER_RE` + `_APPROVAL_LABEL_MAX`:
  trích **title** của tool từ footer context block của card (đã redact lúc build), re-redact
  lại (`redact_exfiltration_urls` + `redact_credentials`), cắt 200 ký tự, degrade gracefully
  (không match ⇒ trả `""`). **Không** mang `purpose`, `tool_input`, source tag.
- Nhánh `elif` của `_handle_tool_approval` tách hai: member (`not is_owner`) ⇒ **message
  công khai** kèm tên tool + `logger.info`; admin ⇒ ephemeral no-op như cũ. `return` sau
  message công khai (không double-notify), best-effort (`try/except` + `logger.debug`).

## `_APPROVAL_TIMEOUT`: vì sao đúng 540 (không hơn)

540 là **trần cứng**: `acp/client.py` có `_TOOL_STALL_TIMEOUT = 600.0` force-kill backend khi
không có frame trong 600s, và **không** trừ thời gian park của approval. Approval chờ quá 600s
⇒ mất **cả session**, tệ hơn auto-reject. `540 = 600 − APPROVAL_TURN_MARGIN_SECS (60)` — cùng
quy tắc lề an toàn config loader đã dùng. Constant này được share với `slack/renderer.py`
(import trực tiếp) nên đổi giá trị làm renderer cũng chờ theo — có chủ ý.

## Rủi ro đã chấp nhận

- **Bề mặt 3 (messaging-transport) vẫn cho member duyệt tool** — ngoài phạm vi theo quyết
  định operator; phải kiểm ở bước nghiệm thu xem đường này có active không.
- **Tool trong DM riêng của member không bao giờ duyệt được** (chỉ trong DM): admin không
  thấy card, nên chờ hết 540s rồi auto-reject. Trong channel thread thì admin resolve được.
- **Một message mỗi click, không phải mỗi approval** — không dedupe.
- **Trust của admin vẫn mở đường** cho tool do member kích hoạt trong session đó (session-scoped).
- **Tool request của member vẫn chết nếu không admin nào bấm trong 540s** — nới từ 120s giảm
  tần suất, không loại bỏ.
- **Việc member bị từ chối là công khai** trong thread (ngoài DM) — mục tiêu, không phải leak.
- Notice chỉ mang **title** của tool; full command vẫn còn trên card ngay phía trên.

## Kiểm thử

- `test/test_slack_linked_approval.py`: đảo kỳ vọng — member **không** resolve được linked
  approval; giữ case admin/owner resolve được.
- `test/test_action_interactions.py`: 8 case message not-authorized (member ⇒ post_message
  kèm tên tool; admin ⇒ ephemeral; source tag / purpose bị loại khỏi label; thiếu context
  block; DM `thread_ts=None`; post raise không propagate; action ⇒ attribution cũ chạy).
- `test/test_slack_handler*.py`: native member bị chặn trên card của chính mình; **admin
  resolve được card native do member tạo** (ca mà bản vá `:4793` mở ra).
- `test/test_slack_interactions_coverage.py` + `test_slack_renderer.py`/`test_slack_gateway.py`
  vẫn xanh với timeout mới.

## Baseline & gate

- Ghi baseline `FAILED` **trước** khi sửa code; `comm -13 baseline after` phải rỗng (không
  failure mới so với `8718705ee`).
- `flake8` + `mypy --platform linux` + `scripts/check_black_formatting.py` xanh (không chạy
  `black` trực tiếp).

## Nghiệm thu trên Slack (operator, sau rebuild image)

Member bấm Approve trong channel thread ⇒ thread có `🔐 ⛔ Not authorized — @member … *<tool>*`
và tool **không** chạy; admin bấm Approve ⇒ tool chạy và thread có `🔐 ✅ Approved — @admin`;
tên tool hiện ra đúng (xác nhận Slack echo `message.blocks` nguyên vẹn).
