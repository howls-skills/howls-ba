# howls-ba

Plugin Claude Code gồm **2 skill phân tích nghiệp vụ (BA)**, dùng chung mọi dự án, mọi tech stack: viết spec từ yêu cầu và sinh tài liệu test case từ spec. Không sinh code. Interface trong spec theo đúng loại dự án có (endpoint, màn hình, lệnh CLI, event), quy ước lấy từ chính repo.

## Skill

| Skill | Gọi khi nói | Việc |
|---|---|---|
| `ba-spec` | "viết spec", "phân tích yêu cầu", "đặc tả tính năng", "spec this feature" | Yêu cầu → spec ≤ 1 trang: intent, boundaries, entity + bảng trường có nguồn, vòng đời trạng thái, transition, ma trận role → capability, audit event, interface, I/O matrix, ≤ 8 acceptance, ≤ 3 câu hỏi mở. |
| `ba-test-cases` | "viết test case từ spec", "kiểm tra độ phủ spec", `cases <spec>`, `audit <spec>` | Sinh tài liệu test case (`TC-n` Given/When/Then, có nguồn) từ spec; audit các dòng spec chưa có case. |

Luồng: `ba-spec` → `ba-test-cases cases` → code theo TDD (`dev-tdd` của howls-dev) → `ba-test-cases audit` trước bàn giao. Khi cài howls-pm, `pm-hub` tự gọi các skill này; checklist Excel cho QA dùng `srs-checklist` của howls-tester.

## Cài đặt

```bash
claude plugin marketplace add https://scm.howlpendragon.io.vn/howls-skills/howls-skills.git
claude plugin install howls-ba@howls-skills
```

Repo: https://scm.howlpendragon.io.vn/howls-skills/howls-ba.git

## Output trong dự án

| File | Skill |
|---|---|
| `.howl/ba/specs/<slug>.md` | `ba-spec` |
| `.howl/ba/test-cases/<slug>.md` | `ba-test-cases cases` |

Các file này nên commit cùng code. Nếu có `.howl/dev/project.md` (bản đồ codebase của howls-dev), `ba-spec` đọc nó để dùng lại entity và quy ước sẵn có.

## Cấu trúc

```
.claude-plugin/plugin.json          version nguồn
skills/ba-spec/                     SKILL.md, references/ (workflow-security, status-vocabulary), templates/SPEC.template.md
skills/ba-test-cases/               SKILL.md, templates/test-cases.template.md
```
