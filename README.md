# howls-ba

Plugin Claude Code gồm **3 skill vai BA (phân tích nghiệp vụ)**, dùng chung mọi dự án, mọi tech stack: đọc hiểu hoặc viết SRS, rồi viết tài liệu thiết kế + kiến trúc + ADR, và giữ `.howl/ba/DESIGN.md` (nguồn sự thật UI) lớn dần theo từng màn hình. Không sinh code. Interface trong SRS theo đúng loại dự án có (endpoint, màn hình, lệnh CLI, event), quy ước lấy từ chính repo.

## Skill

| Skill | Gọi khi nói | Việc |
|---|---|---|
| `ba-srs` | "đọc SRS", "viết SRS", "phân tích yêu cầu", "đặc tả tính năng", `read <file>`, `write <yêu cầu>` | Đọc SRS có sẵn hoặc viết từ yêu cầu → SRS ≤ 1 trang: intent, boundaries, entity + bảng trường có nguồn, vòng đời trạng thái, transition, ma trận role → capability, audit event, interface, I/O matrix, ≤ 8 acceptance, bảng thuật ngữ, câu hỏi quyết định kèm đề xuất. |
| `ba-design` | "thiết kế", "chốt kiến trúc", "module layout", "API conventions", "viết ADR", `design <slug>`, `adr <tiêu đề>` | Tài liệu thiết kế: bố cục module + cây thư mục, phân tầng, data model (bảng, cột, khoá), bảng API + mã lỗi, chuỗi kiểm tra sau deploy; ADR cho mọi sai khác so với mặc định. |
| `ba-ui` | "DESIGN.md", "design system", "token", "thêm màn hình", "add screen", "UI spec", `design init`, `design add-screen`, `design set`, `design sync` | Người duy nhất viết `.howl/ba/DESIGN.md` (repo cũ có `DESIGN.md` ở gốc thì hỏi rồi `git mv` vào). File bắt đầu **rỗng**, chỉ thêm token / component / dòng Screens khi có màn hình dùng tới (mỗi dòng trỏ tới màn hình + SRS); repo đã có UI thì `sync` chỉ trích phần đang dùng. Không sinh code UI. |

Luồng: `ba-srs` → `ba-design` (chỉ cỡ L hoặc khi có kiến trúc mới / ADR; cỡ M / CRUD 1 module nhúng mục `Technical notes & Test seams` ngay trong SRS) (+ `ba-ui` khi có màn hình, chạy gộp trong 1 brief `BA-<slug>` trên pane `ba` `agy` Neon dưới `pm-orca`) → Gate 1 (`pm-orchestrate` của howls-pm) → `dev-implement` (howls-dev) và `tester-testcase` (howls-tester). `ba-design` và `ba-ui` đặt `disable-model-invocation: true` để tiết kiệm context load. BA sở hữu các file này; dev và tester chỉ đọc, thấy thiếu thì báo qua PM.

Project override: có `.claude/skills/<skill>-x-*/SKILL.md` trong dự án thì skill đọc trước, luật trong đó thắng (quy tắc đặt tên: `pm-evolve` của howls-pm).

## Cài đặt

```bash
claude plugin marketplace add https://github.com/howls-skills/howls-skills-marketplace.git
claude plugin install howls-ba@howls-skills
```

Repo: https://github.com/howls-skills/howls-ba.git

## Cài bằng npx skills (claude, codex, agy)

Cài vào dự án (bản gốc ở `.agents/skills/`: codex và agy đọc trực tiếp, claude qua symlink `.claude/skills/`):

```bash
npx skills add https://github.com/howls-skills/howls-ba.git -a claude-code -a codex -a antigravity-cli -y
```

Cài global (bản gốc `~/.agents/skills`, symlink sang `~/.claude/skills`, `~/.codex/skills`): thêm `-g`.

```bash
npx skills add https://github.com/howls-skills/howls-ba.git -a claude-code -a codex -a antigravity-cli -y -g
```

agy global: agy không đọc `~/.gemini/antigravity-cli/skills`; tạo một lần (thư mục config dùng chung cho mọi account `howl agy`):

```bash
printf '{"entries":[{"path":"%s/.agents/skills"}]}\n' "$HOME" > ~/.gemini/config/skills.json
```

## Output trong dự án

| File | Skill |
|---|---|
| `.howl/ba/srs/<slug>.html` | `ba-srs` |
| `.howl/ba/design/<slug>.html` | `ba-design design` |
| `.howl/ba/adr/NNNN-<slug>.html` | `ba-design` |
| `.howl/ba/DESIGN.md` | `ba-ui` |

SRS, design và ADR là trang HTML cho người đọc: có đoạn tóm tắt bằng lời thường, sơ đồ Mermaid (luồng use case, vòng đời trạng thái, module, data model, chuỗi gọi API) và ảnh mockup do người dùng đưa, đặt trong `<slug>.assets/` cạnh file. Trang được tạo bằng `html-doc.mjs` theo quy tắc `references/html-doc.md` của howls-lib, nên cần cài skill howls-lib. Trường máy đọc (`status`, `created`…) nằm trong `<meta name="howl:…">`. File `.md` của run cũ vẫn được đọc như cũ.

Các file này nên commit cùng code. Nếu có `.howl/dev/project.md` (bản đồ codebase của `dev-codemap`, howls-dev), hai skill đọc nó để dùng lại entity, bố cục và quy ước sẵn có.

## Cấu trúc

```
.claude-plugin/plugin.json          version nguồn
skills/ba-srs/                      SKILL.md, references/ (workflow-security, status-vocabulary), templates/SRS.template.html
skills/ba-design/                   SKILL.md, references/module-architecture.md, templates/ (DESIGN, ADR .template.html)
skills/ba-ui/                       SKILL.md, templates/DESIGN.template.md (DESIGN.md rỗng)
```
