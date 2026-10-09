# howls-ba

Plugin Claude Code độc lập (3 skill vai BA `ba-srs`, `ba-design`, `ba-ui` trong `skills/`); marketplace `howls-skills` ở repo riêng: https://scm.howlpendragon.io.vn/howls-skills/howls-skills.git.

## Nguồn version

- `.claude-plugin/plugin.json` → `version`.
- Sau khi release: sync `version` của entry `howls-ba` trong `.claude-plugin/marketplace.json` của repo marketplace.

## Quy tắc bump version + changelog (bắt buộc)

- Mọi commit sửa nội dung ⇒ cùng commit đó nâng version + thêm mục `CHANGELOG.md`. Không bump khi chỉ sửa `CLAUDE.md`, `.gitignore`.
- Semver: patch = fix, docs, refactor không đổi hành vi; minor = thêm skill/reference/template/lệnh, đổi hành vi tương thích ngược; major = đổi tên skill, lệnh, đường dẫn output `.howl/ba/`, cấu trúc frontmatter SRS / design / ADR, hành vi mặc định.
- Nhiều thay đổi một commit ⇒ lấy mức cao nhất, bump một lần.
- Mục changelog: `## [x.y.z] - YYYY-MM-DD` (ngày hôm nay, ISO), nhóm `### Added / Changed / Fixed / Removed`, mỗi dòng nói việc gì thay đổi cho người dùng.
- Chưa có smoke test (không có script); nếu thêm script thì thêm `tests/` và chạy trước khi commit.
- Sau khi commit: `git tag v<version>`.
- Commit message theo Conventional Commits, tiếng Việt.

## Quy ước

- Nội dung SKILL.md, reference, template: tiếng Anh. README, CHANGELOG, CLAUDE.md: tiếng Việt.
- SKILL.md ≤ 200 dòng; chi tiết để ở `references/`, mẫu ở `templates/`.
- Không ghi tên dự án, URL, tên người, đường dẫn máy cụ thể vào skill; quy ước stack phát hiện từ repo người dùng.
- Mỗi quy tắc chỉ nằm ở một skill; skill khác (kể cả howls-pm, howls-dev, howls-tester) dẫn theo tên skill.
- Tên skill `ba-<chức năng>`; mỗi skill có 1 dòng nạp override dự án `.claude/skills/<skill>-x-*` (quy tắc đặt tên: `pm-evolve` của howls-pm, `references/constitution.md`).
- BA chỉ viết SRS, design, ADR, `DESIGN.md` (UI); không plan task, không code, không test case.
