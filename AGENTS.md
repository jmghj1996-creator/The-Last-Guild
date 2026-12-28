# AGENTS.md — quy ước làm chung cho nhiều agent

File này dành cho mọi agent làm việc trên repo (task Duet, Claude Code, Codex,
Antigravity, …). Nó **bổ sung** cho `CLAUDE.md` và bộ khung Claude Code Game
Studios (CCGS), không thay thế. Chỗ nào hai bên khác nhau: `CLAUDE.md` và
`.claude/` thắng, trừ các điểm ghi rõ "khác CCGS" ở dưới.

Kế hoạch gốc: *Kế hoạch triển khai The Last Guild* (10 workstream, 74 lát,
mốc M0–M4). Mọi con số trong kế hoạch là đề xuất, chưa chốt.

## 1. Đọc gì trước khi làm

1. `AGENTS.md` (file này) → `CLAUDE.md` → `project.yaml`.
2. `docs/handoff/<WS>.md` của workstream mình nhận.
3. Tài liệu thiết kế liên quan trong `design/` (đọc theo mục, không đọc cả file
   lớn: hook `validate-read` từ chối đọc nguyên file thiết kế > 40 KB).

Agent không phải Claude Code (Codex, Antigravity…) **không có hook và luật deny
của `.claude/settings.json`**. Tự tuân thủ: không `rm -rf`, không force-push,
không `git reset --hard`, không sửa `.env`.

## 2. Workstream và thư mục sở hữu

`<code>` = thư mục code theo engine (`engine.name` trong `project.yaml`; Godot/Web:
`src/`, Unity: `Assets/Scripts/`, Unreal: `Source/<Module>/`). Engine **chưa chốt**:
trước khi chốt, không agent nào được tạo code ngoài `prototypes/`.

| Mã | Workstream | Code | Dữ liệu | Phụ thuộc chính |
|---|---|---|---|---|
| BE | Backend (lõi mô phỏng, tick, save, truth/knowledge) | `<code>/core/` | `assets/data/core/` | — |
| GP | Gameplay (trụ sở, xuất quân, hợp đồng, hạng hội) | `<code>/gameplay/` | `assets/data/gameplay/` | BE1–BE3 |
| EC | Economic engine (giá, tồn kho, chế tạo, đấu giá) | `<code>/economy/` | `assets/data/economy/` | BE1–BE4 |
| DG | Dungeon engine (bản đồ nút, loot, mỏ) | `<code>/dungeon/` | `assets/data/dungeon/` | BE1–BE4, CB, EC1 |
| WD | World engine (hội AI, tin tức, quan hệ, thế lực) | `<code>/world/` (quyết định AI: `<code>/world/ai/`) | `assets/data/world/` | BE5, GP, DG, CB9, EC, CH, HG |
| CB | Combat engine (lưới độ cao, lượt, kỹ năng, auto-resolve) | `<code>/combat/` | `assets/data/combat/` | BE1–BE2, CH |
| CH | Character development (chỉ số, nghề, trait, scar, favor) | `<code>/character/` | `assets/data/character/` | BE4 |
| HG | Hero generator (unique + generic theo tier) | `<code>/herogen/` | `assets/data/herogen/` | BE1–BE2, CH1 |
| UI | Giao diện gray-box và công cụ debug | `<code>/ui/` | — | engine tương ứng |
| AR | Art pipeline | `assets/art/`, `design/art/` | — | chốt engine, CB1–CB4 |

Test theo cùng tên module trong test root (`tests/unit/<module>/`,
`tests/integration/<module>/`; Unity/Unreal xem `.claude/docs/directory-structure.md`).

**Luật sở hữu:** một PR chỉ sửa thư mục của workstream mình. Cần đổi giao diện
(interface) của workstream khác → ghi yêu cầu vào `docs/handoff/<WS-kia>.md`
phần "Yêu cầu từ workstream khác", không tự sửa code bên đó.

**File dùng chung** (dễ xung đột khi nhiều PR song song), chỉ sửa khi lát cần
và giữ thay đổi nhỏ, chỉ thêm dòng: `project.yaml`, `design/registry/entities.yaml`,
`docs/architecture/tr-registry.yaml` (hai registry là append-only), `CLAUDE.md`,
`AGENTS.md`. Không sửa `.claude/` (agent, skill, hook, settings) trừ khi chủ repo yêu cầu.

## 3. Lát = đơn vị công việc

- ID lát là mã trong kế hoạch: `BE1`, `CB9`, `HG4`… Dùng ID này làm story ID
  của CCGS (commit body ghi `Story: BE1`).
- **Một lát = một branch = một PR.** Lát quá to thì tách `BE3a`, `BE3b` và ghi vào handoff.
- Chỉ nhận lát khi các lát nó phụ thuộc đã merge (hoặc đã có interface giả được
  ghi trong handoff).
- Mỗi lát nằm trong đúng một mốc M0–M4; không kéo lát của mốc sau lên khi mốc
  hiện tại chưa qua cổng, trừ khi chủ repo đồng ý.

## 4. Branch, commit, PR

- Branch: `<agent>/<lát>-<mô-tả-ngắn>`, ví dụ `claude/be1-core-data-model`,
  `codex/cb1-combat-headless`. Nếu công cụ tự đặt tên branch (task Duet), giữ
  tên đó và đặt ID lát ở đầu tiêu đề PR.
- Commit: Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `refactor:`,
  `chore:`), body có `Story: <ID lát>`.
- PR tiêu đề: `[BE1] Mô hình dữ liệu lõi`. Mô tả PR gồm:
  1. **Lát** và link tới dòng trong kế hoạch.
  2. **Xong khi:** chép nguyên cột "Xong khi" của lát, kèm bằng chứng
     (lệnh test đã chạy + kết quả, hoặc ảnh chụp trong `production/qa/evidence/`
     nếu là UI/hình ảnh).
  3. **Ảnh hưởng workstream khác** (nếu có).
- Không merge PR của chính mình. Merge vào `main` chỉ khi chủ repo đồng ý.
- Không push thẳng `main`, không force-push branch của người/agent khác.

## 5. Bàn giao (handoff)

Mỗi workstream có một file `docs/handoff/<WS>.md` (BE.md, GP.md, …). Agent
**cập nhật trong cùng PR** của lát mình, ghi ở đầu file (mới nhất lên trên):

```markdown
## 2026-12-28 · BE1 · claude · PR #12
- Xong: Hero, Party, Guild, Item, Location, Material, Contract; load từ JSON.
- Interface công khai: <code>/core/model (WorldState, loadWorld()).
- Chưa xong / nợ: Contract chưa có trạng thái "quá hạn" (để GP4).
- Lát tiếp theo nên làm: BE2.
- Quyết định đã tự chọn (cần chủ repo xem): ID dạng chuỗi "hero_0001".
```

File cũng có phần **Yêu cầu từ workstream khác** để workstream khác ghi nhờ.
Không ghi mật khẩu, token, khóa API vào handoff.

## 6. Tài liệu thiết kế ở đâu

| Loại | Chỗ |
|---|---|
| Tài liệu ý tưởng tổng (v0.1 trở đi) | `design/concept/` |
| Kế hoạch triển khai (workstream, lát, mốc) | `design/plan/` |
| GDD từng hệ (8 mục theo CCGS) | `design/gdd/<system>.md` |
| Quyết định kiến trúc (ADR) | `docs/architecture/` |
| Bàn giao theo workstream | `docs/handoff/` |
| Bản thử, code bỏ đi được | `prototypes/<tên>/` |

Bản thử Aldric (web, một file HTML) là nguồn cho CB1, CH4, BE5; khi được đưa
vào repo nó nằm ở `prototypes/aldric/`.

## 7. Khớp với CCGS thế nào

- **Giao thức hỏi trước khi ghi** (`CLAUDE.md`: "May I write this to…?") vẫn áp
  dụng cho phiên Claude Code có người ngồi cùng. **Khác CCGS:** với task được
  giao nguyên một lát (task Duet, agent chạy không người), brief giao lát đó
  được coi là đã duyệt changeset **trong thư mục của lát**; phần duyệt thật nằm ở
  PR. Ra ngoài phạm vi đó thì dừng và hỏi.
- Dùng agent và skill của CCGS khi hợp: `/dev-story` để làm một lát,
  `/story-done` để kiểm tra trước khi mở PR, `/design-review` sau khi viết GDD,
  `/code-review` trước khi xin merge. Lát `CB*` có thể dùng `/team-combat`.
- `production/session-state/active.md` là checkpoint riêng từng phiên
  (gitignored). Thông tin cần cho agent khác phải nằm trong `docs/handoff/`,
  không phải ở đó.
- Luật CCGS về code vẫn giữ: số liệu gameplay nằm trong file dữ liệu, logic tách
  khỏi hiển thị, test trước cho hệ gameplay, seed cố định cho test.

## 8. Nguyên tắc của dự án (từ kế hoạch)

- Mô phỏng trước, hình sau: hệ nào cũng chạy được bằng dữ liệu và log chữ trước.
- Logic chạy headless (không màn hình) để test và để hội AI dùng chung luật.
- Cùng seed ra cùng kết quả.
- Lát nào cũng có điều kiện "Xong khi" kiểm tra được.
