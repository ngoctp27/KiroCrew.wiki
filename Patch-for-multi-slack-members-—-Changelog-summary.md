Trang tổng hợp mọi release change của patch multi-slack-members, mới nhất trên
cùng. Mỗi dòng trỏ tới tài liệu release đầy đủ. Wiki page cha:
`Patch-for-multi-slack-members`.

Nhánh `feature/slack-allowlist` được checkout từ `kirodotdev/KiroCrew:v0.6.0`;
mọi changelog dưới đây là patch nằm trên tag đó. Diff đầy đủ:
[`v0.6.0...ngoctp27:feature/slack-allowlist`](https://github.com/kirodotdev/KiroCrew/compare/v0.6.0...ngoctp27:KiroCrew:feature/slack-allowlist?expand=1).

> Quy ước: thêm một hàng vào bảng dưới **mỗi khi** tạo một changelog mới (skill
> `release-changelog-wiki` tự làm việc này). Newest-first. Cột **Thay** ghi khi
> một release đảo/thay một release trước.

## Releases

| Ngày | Release | Loại | Range | Trạng thái | Thay |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-09-24 | [Disable tool approval cho normal user (owner/co-admin only)](./Release-2029‐09‐24-disable‐tool‐approval‐linked‐member) | Behavior / security | `66067a58c` → `c22e75502` (5) | Hiện hành | Supersedes 2026-09-23 |
| 2026-09-23 | [Enable tool approval cho roster member (linked path)](./Release-2029‐09‐23-enable‐tool‐approval‐linked‐member) | Feature / behavior | `e5fa1dad0` → `8718705ee` (11) | ⚠️ Bị đảo một phần | Superseded bởi 2026-09-24 |

## Dòng thời gian quyền tool approval (Slack gateway)

- **2026-09-23 (Enable):** mở linked approval cho roster member (thread-bound);
  thêm ephemeral no-op + attribution message.
- **2026-09-24 (Disable):** đảo lại — chỉ owner/co-admin resolve được (native +
  linked); member bị deny kèm message công khai nêu tên tool; nới
  `_APPROVAL_TIMEOUT` 120→540s. Attribution + ephemeral no-op **giữ nguyên**.

Hiệu lực hiện tại: **tool approval là owner/co-admin-only**.
