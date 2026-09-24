**Loại:** Feature / behavior change (Slack gateway)
**Nhánh:** `feature/slack-allowlist`
**Range:** `e5fa1dad0a076b0b19ab7e7893bb70de42d19e5b` → `8718705eea557a9b6f0682c0708f1403fc1c5f9d` (11 commit)
**Ngày:** 2026-09-23
**Spec:** [docs/spec-fix-linked-approval-member-gate.md](../spec-fix-linked-approval-member-gate.md) (nay đã **SUPERSEDED**)

---

## Tóm tắt (một dòng)

Member trong `KIROCREW_ALLOWED_USER_IDS` giờ **resolve được** card "Tool approval requested"
trong một thread đã link vào Dashboard slot; kèm ephemeral no-op và một attribution message
nêu tên người bấm cho **mọi** click resolve được (cả native lẫn linked).

## Vấn đề đã sửa

Trước thay đổi này, member bấm **Approve** / **Reject** trên card approval trong linked
thread không có gì xảy ra: card đứng im, tool nằm pending tới khi hết cửa sổ approval.

Nguyên nhân gốc: `handle_interaction()` có **hai** gate. Gate đầu hàm đã dùng
`is_prompt_allowed_user()` nên member đi qua, nhưng nhánh `_linked_approvals` có gate thứ
hai đòi `is_owner()` — mà `is_owner()` chỉ nhận owner chính hoặc `KIROCREW_ADMIN_USER_IDS`,
không đọc `_allowed_users`. Hàm trả `None`, và `_handle_tool_approval` chỉ đổi nút thành nhãn
kết quả khi `effective_action` khác `None`, nên card "chết im lặng".

Triệu chứng quan sát trên production (channel `C0837M2CXDY`):

```
WARNING kiro_crew.slack.handler: Rejecting linked approval for C0837M2CXDY:...: owner required
```

## Thay đổi hành vi

| Bề mặt | Trước | Sau |
| :--- | :--- | :--- |
| Linked-dashboard approval | Chỉ owner/co-admin resolve được | **Thread-bound:** bất kỳ ai trong roster (owner, admin, member) thấy card trong linked thread đều resolve được |
| Native approval (`_pending_approvals`) | Requester-bound + session-bound | **Không đổi** — vẫn requester- và session-bound |
| Click không resolve được (`handle_interaction` trả `None`) | Im lặng | Nhận **ephemeral** (chỉ người bấm thấy) nói nút không xử lý được |
| Mọi approval resolve (approve/reject/trust, native + linked) | Chỉ SEL audit ghi `caller` | Thêm **một message threaded** `🔐 <nhãn> — <@user>` + một dòng `logger.info` |

Mô hình quyền cho linked approval là **thread-bound, không phải requester-bound**: card được
post đúng vào `slot._slack_channel` + `slot._slack_thread_ts`, nên Slack chỉ gửi interaction
cho người thấy card trong thread đó. `_LinkedApproval` chỉ lưu `request_id` + `session_key`,
không mang danh tính requester.

## Thay đổi code

**`src/kiro_crew/slack/handler.py`**
- Xoá gate thứ hai `if not is_owner(user_id): ... return None` trong nhánh `linked_entry is
  not None`, thay bằng comment giải thích authority thread-bound nằm ở gate đầu hàm (một
  check trùng predicate là nhánh không thể chạm tới vì không có `await` xen giữa). Kèm comment
  `ponytail:` ghi ceiling và đường nâng cấp (plumbing `_slack_requester_id` per-turn).
- Sửa docstring `handle_interaction`, `_LinkedApproval`, `post_linked_approval` cho khớp mô
  hình thread-bound (bỏ "linked-dashboard approvals remain owner-only").

**`src/kiro_crew/slack/interactions.py`** — `_handle_tool_approval`:
- Khi `effective_action` khác `None`: sau `ack_button`, post **attribution message**
  `🔐 {label} — <@{user_id}>` vào thread (`thread_ts or None`), best-effort (`try/except` +
  `logger.debug`), cộng một dòng `logger.info`. Dùng `slack.post_message` sẵn có.
- Khi `effective_action is None`: post **ephemeral** (`slack.post_ephemeral`) báo nút không
  xử lý được, không nói rõ nguyên nhân nào trong ba (đã trả lời / hết hạn / không phải của bạn).

## Điểm cần lưu ý (đánh đổi đã chấp nhận)

- Một turn owner mở **từ dashboard** nhưng mirror vào linked thread thì member trong thread
  đó cũng duyệt được tool của nó — ngoại lệ tường minh với dòng "Never: let a member approve
  another user's tool call". Approval **native** không đổi.
- Attribution message là **công khai** trong thread (đây là mục tiêu, đã ghi trong
  `slack-permissions.md`), và thêm đúng một message mỗi approval (ồn hơn khi một session duyệt
  nhiều tool chưa bật trust).
- Trust chỉ xuất hiện ở đường native — card linked không có nút Trust.
- Transport approvals (`TOOL_APPROVE/TRUST/DENY_ACTION_PREFIX`) **ngoài phạm vi**.

## Kiểm thử

- `test/test_slack_linked_approval.py`: member/admin resolve được linked approval
  (đỏ-trước-xanh-sau); người ngoài roster vẫn bị deny + SEL audit; fail-closed khi roster bị
  thu hồi; provider (`approve_tool`/`reject_tool`) không bị gọi trên đường linked.
- `test/test_action_interactions.py`, `test/test_slack_interactions_coverage.py`: attribution
  message + ephemeral no-op.

## Nghiệm thu trên Slack (operator, sau rebuild image)

Member bấm Approve trong thread đã link ⇒ tool chạy **và** thread có
`🔐 ✅ Approved — @member`; người ngoài roster bị chặn; approval native trong thread thường
vẫn chỉ requester resolve được.

## Trạng thái

⚠️ Quyết định "thread-bound" (mở linked approval cho member) đã bị **đảo ngược** bởi release
change tiếp theo — [Disable tool approval cho normal user](./2026-09-24-disable-tool-approval-normal-user.md).
Attribution message và ephemeral no-op **vẫn còn hiệu lực**, không bị đảo.
