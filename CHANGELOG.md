# Changelog

Format theo [Keep a Changelog](https://keepachangelog.com), version theo [Semantic Versioning](https://semver.org).

## [1.0.0] - 2026-10-06

### Added

- Skill `ba-spec`: biến yêu cầu nghiệp vụ thành spec ≤ 1 trang ở `.howl/ba/specs/<slug>.md` — intent, boundaries (Always / Ask first / Never / Source), entity + bảng trường bắt buộc có nguồn, vòng đời trạng thái tách riêng từng aggregate, transition (role, dữ liệu bắt buộc, audit event), ma trận role → capability, interface theo loại dự án có (endpoint, màn hình, lệnh CLI, event), I/O matrix, ≤ 8 acceptance Given/When/Then, ≤ 3 câu hỏi mở; spec nhỏ chỉ giữ các mục cần thiết.
- Reference `workflow-security` (state machine duyệt, vòng đời tách riêng, role theo capability, `allowedActions` + `version`, audit append-only, trình tự ghi phía server, ràng buộc toàn vẹn) và `status-vocabulary` (bảng trạng thái chuẩn, nhãn, color role) — `ba-spec` là nơi duy nhất sở hữu.
- Skill `ba-test-cases`: `cases <spec>` sinh tài liệu test case `.howl/ba/test-cases/<slug>.md` từ acceptance, transition, ma trận quyền, I/O matrix (mỗi hành vi một `TC-n`, có nguồn, mức unit / integration / e2e, case thủ công tuỳ chọn); `audit <spec>` báo các dòng spec chưa có case theo mức block / should / nit. Không viết code test (thuộc `dev-tdd` của howls-dev).
