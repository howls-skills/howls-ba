# Changelog

Format theo [Keep a Changelog](https://keepachangelog.com), version theo [Semantic Versioning](https://semver.org).

## [5.0.0] - 2026-12-15

### Changed

- **BREAKING:** `ba-srs` ghi SRS ra `.howl/ba/srs/<slug>.html` thay cho `.md`. Trang có đoạn tóm tắt dễ hiểu cho người không làm kỹ thuật, sơ đồ luồng use case chính (`flowchart`), sơ đồ vòng đời cho từng thực thể (`stateDiagram-v2`) và chỗ đặt mockup người dùng đưa trong `<slug>.assets/`.
- **BREAKING:** `ba-design` ghi tài liệu thiết kế ra `.howl/ba/design/<slug>.html` (sơ đồ module và tầng, `erDiagram`, `sequenceDiagram` cho API chính) và ADR ra `.howl/ba/adr/NNNN-<slug>.html`.
- **BREAKING:** frontmatter YAML của SRS và design (`title`, `type`, `size`, `created`, `status`, `srs`) chuyển thành thẻ `<meta name="howl:<key>">` trong `<head>`, đọc và ghi bằng `html-doc.mjs meta get|set` của howls-lib.
- Trang HTML được tạo bằng `html-doc.mjs new` và theo quy tắc `references/html-doc.md` của howls-lib, nên hai skill cần cài howls-lib.
- `ba-design`, `ba-ui` đọc SRS dạng `.html`; file `.md` của run cũ vẫn được đọc và sửa như trước.

### Removed

- Template `SRS.template.md`, `DESIGN.template.md` (của `ba-design`), `ADR.template.md`; thay bằng bản `.template.html` tương ứng. `DESIGN.md` của `ba-ui` vẫn là Markdown.

## [4.0.0] - 2026-12-04

### Added

- `ba-srs`: hỗ trợ mục tuỳ chọn `## Technical notes & Test seams` ngay trong `.howl/ba/srs/<slug>.md` cho tính năng cỡ M / CRUD 1 module theo đúng layout sẵn có của repo (không cần viết file `design/<slug>.md` trùng lặp).
- Hỗ trợ đọc ghi chú khám phá dùng chung `context.md` (do PM tạo ở Bước 0.5) trước khi tự mở thêm tệp nguồn.

### Changed

- **BREAKING:** đặt `disable-model-invocation: true` (+ `agents/openai.yaml`) cho `ba-design` và `ba-ui` để giảm always-loaded context load (PM gọi qua đường dẫn `file:` trong brief `BA-<slug>` hoặc người dùng gọi trực tiếp `/ba-design`, `/ba-ui`).
- `ba-design`: cấm sao chép lại bảng Fields / Endpoints của SRS (chỉ trỏ về `SRS §3 / §8` và ghi phần chênh lệch kỹ thuật); bỏ qua file design riêng cho cỡ M / CRUD 1 module.
- `ba-ui`: ghi nhận chạy gộp cùng một brief `BA-<slug>` trên pane `ba` (`agy` `auto-neon`).
- Rút gọn `description` của `ba-srs` xuống ≤ 240 ký tự.

## [3.1.1] - 2026-11-24

### Changed

- README: account agy gọi bằng `howl agy` thay cho `hag`.

## [3.1.0] - 2026-11-18

Đợt hấp thu điểm mạnh từ bộ skill của Matt Pocock (sau benchmark N4 + N6 trên ecommune) và cô đọng: mỗi luật một chủ.

### Added

- `ba-srs`: bảng `## Terms` trong SRS (thuật ngữ, định nghĩa, từ cần tránh), chỉ cho thuật ngữ riêng của dự án có từ đồng nghĩa hoặc dễ nhầm.
- `ba-design`: mục `## Test seams` trong design: mỗi luồng một điểm đặt test cao nhất, phụ thuộc nào chạy thật tại máy, một dòng "bắt được gì / sót gì"; duyệt ở Gate 1.

### Changed

- `ba-srs`: câu hỏi mở chỉ gồm quyết định (sự kiện thì tự tra), đánh số, mỗi câu kèm `Recommended: <trả lời> — <lý do>`; bỏ trần 3 câu. "Open decisions" của `ba-design` theo cùng định dạng.
- `ba-design`: chỉ viết ADR khi quyết định khó đảo ngược, gây bất ngờ nếu thiếu ngữ cảnh và là một đánh đổi thật (cả ba); ADR được dài 1–3 câu. Sáu tình huống cũ còn là nơi cần xem, không còn bắt buộc.
- Mã lỗi: `403` chỉ khi bản ghi trong phạm vi nhưng thiếu quyền; ngoài phạm vi là `404` (trước đây hai dòng mâu thuẫn).
- Chuỗi 7 bước ghi phía server trỏ về `dev-review` `references/security.md`; `allowedActions`, `version`, trường audit có một chủ là `workflow-security.md`.
- Mô tả của 3 skill rút từ ~860–960 xuống ≤ 450 ký tự; bỏ các mục "When to use" và "Previous / next phase" lặp mô tả.

### Fixed

- Bản nháp trong run `pm-orchestrate` được ghi ngay ra file với `status: draft` (riêng `DESIGN.md` là diff chưa commit), Gate 1 duyệt; chỉ khi dùng độc lập mới chờ người dùng đồng ý rồi ghi.
- `ba-srs`: SRS cho thay đổi nhỏ giữ mục Interfaces khi có thêm / đổi interface (ví dụ cờ CLI) và giữ Change log; "không cần SRS" chỉ áp cho thay đổi không đổi hành vi.
- `ba-design`: có đường đi khi không có codebase map; bảng contract có dạng cho CLI và event; thay đổi không deploy thì ghi lệnh kiểm sau merge thay cho chuỗi sau deploy.

## [3.0.2] - 2026-11-13

### Changed

- Link cài đặt và link repo trỏ về GitHub (`github.com/howls-skills`, nguồn chuẩn); scm là bản dự phòng.
- `ba-design`: quy tắc 8 ghi rõ chuỗi kiểm tra sau deploy do `devops-monitor check <env> <slug>` chạy sau mỗi lần deploy.

## [3.0.1] - 2026-10-12

### Changed

- README: thêm hướng dẫn cài bằng `npx skills` cho claude, codex, agy (project và global, kèm cấu hình agy global).

## [3.0.0] - 2026-10-09

### Changed

- **BREAKING:** `ba-ui` ghi file design UI ở `.howl/ba/DESIGN.md` thay cho `DESIGN.md` ở gốc repo; repo cũ còn `DESIGN.md` ở gốc thì `ba-ui` hỏi một lần rồi `git mv` vào `.howl/ba/` (giữ nguyên nội dung); có cả hai thì báo và dùng bản trong `.howl/ba/`.

## [2.1.0] - 2026-10-09

### Added

- Skill `ba-ui`: nơi duy nhất viết `DESIGN.md` ở gốc repo (nguồn sự thật UI). Lệnh `design init` (tạo file rỗng từ `DESIGN.template.md`, không ghi đè file có sẵn), `design add-screen <name> <slot> <components...>` (thêm dòng Screens kèm SRS ref + chỉ component/token màn hình đó cần mà chưa có), `design set <section>.<key> <value>`, `design sync <path|mockup|brief>` (repo đã có UI: chỉ trích token/component đang dùng). File bắt đầu rỗng, mỗi dòng trỏ tới màn hình dùng nó; dùng lại token có sẵn trong code/mockup trước khi tạo mới; luôn hiện diff trước khi ghi; trong run `pm-orchestrate` phần thêm được duyệt ở Gate 1 cùng SRS; dev thiếu token/component thì báo PM để `ba-ui` bổ sung.

### Changed

- `ba-design`: mục "Not for" trỏ thiết kế giao diện / `DESIGN.md` sang `ba-ui`.

## [2.0.0] - 2026-10-07

### Changed

- Đổi tên skill theo vai (`<vai>-<chức năng>`):

  | Cũ | Mới |
  |---|---|
  | `ba-spec` | `ba-srs` |
  | `dev-architecture` (howls-dev) | `ba-design` |

- `ba-srs` có 2 lệnh: `read <file>` đọc hiểu SRS / PRD có sẵn (trích nguyên văn, chỗ thiếu thành câu hỏi mở), `write <yêu cầu>` viết SRS từ yêu cầu; output chuyển từ `.howl/ba/specs/<slug>.md` sang `.howl/ba/srs/<slug>.md`, template đổi thành `SRS.template.md`.
- Bước tiếp theo trỏ sang tên mới: `ba-design` → Gate 1 (`pm-orchestrate`) → `dev-implement`, `tester-testcase`.
- Mỗi skill đọc trước override dự án `.claude/skills/<skill>-x-*/SKILL.md` nếu có; luật trong override thắng.

### Added

- Skill `ba-design` (chuyển từ `dev-architecture` của howls-dev, nay BA sở hữu): tài liệu thiết kế `.howl/ba/design/<slug>.md` (bố cục + cây thư mục, phân tầng, data model bảng/cột/khoá có nguồn từ SRS, bảng API + mã lỗi, chuỗi kiểm tra sau deploy) theo `DESIGN.template.md`; ADR chuyển sang `.howl/ba/adr/NNNN-<slug>.md`. Dev chỉ đọc, không sửa.

### Removed

- Skill `ba-test-cases` (lệnh `cases`, `audit`, output `.howl/ba/test-cases/`): test case từ SRS và audit độ phủ chuyển sang `tester-testcase` của howls-tester.

## [1.0.0] - 2026-10-06

### Added

- Skill `ba-spec`: biến yêu cầu nghiệp vụ thành spec ≤ 1 trang ở `.howl/ba/specs/<slug>.md` — intent, boundaries (Always / Ask first / Never / Source), entity + bảng trường bắt buộc có nguồn, vòng đời trạng thái tách riêng từng aggregate, transition (role, dữ liệu bắt buộc, audit event), ma trận role → capability, interface theo loại dự án có (endpoint, màn hình, lệnh CLI, event), I/O matrix, ≤ 8 acceptance Given/When/Then, ≤ 3 câu hỏi mở; spec nhỏ chỉ giữ các mục cần thiết.
- Reference `workflow-security` (state machine duyệt, vòng đời tách riêng, role theo capability, `allowedActions` + `version`, audit append-only, trình tự ghi phía server, ràng buộc toàn vẹn) và `status-vocabulary` (bảng trạng thái chuẩn, nhãn, color role) — `ba-spec` là nơi duy nhất sở hữu.
- Skill `ba-test-cases`: `cases <spec>` sinh tài liệu test case `.howl/ba/test-cases/<slug>.md` từ acceptance, transition, ma trận quyền, I/O matrix (mỗi hành vi một `TC-n`, có nguồn, mức unit / integration / e2e, case thủ công tuỳ chọn); `audit <spec>` báo các dòng spec chưa có case theo mức block / should / nit. Không viết code test (thuộc `dev-tdd` của howls-dev).
