# Naming Convention

## Định dạng ngày tháng

Toàn bộ tài liệu dùng format: **`DD/MM/YYYY`**

Ví dụ: `17/07/2026`

## Đặt tên file tài liệu

Dùng chữ thường, nối bằng dấu gạch ngang `-`, không dấu, không khoảng trắng.

| Loại tài liệu | Format tên file | Ví dụ |
|---|---|---|
| Project Overview | `project-overview.md` | `project-overview.md` |
| BRD | `BRD.md` | `BRD.md` |
| SRS (Master) | `SRS.md` | `SRS.md` |
| SRS (chi tiết từng chức năng) | `FR-[số]-ten-chuc-nang.md` | `FR-001-dang-nhap.md` |
| Meeting memo | `YYYY-MM-DD-ten-cuoc-hop.md` *(dùng ISO format riêng cho tên file để sort đúng thứ tự)* | `2026-07-17-kickoff-meeting.md` |
| Master Plan | `master-plan.md` | `master-plan.md` |
| Sprint Plan | `sprint-[số]-plan.md` | `sprint-01-plan.md` |
| Sprint Report | `sprint-[số]-report.md` | `sprint-01-report.md` |
| Test Plan | `test-plan.md` | `test-plan.md` |
| Test Case | `TC-[module]-[số].md` hoặc theo file nhóm | `TC-auth-001.md` |
| Test Report | `test-report-sprint-[số].md` | `test-report-sprint-01.md` |

**Lưu ý:** tên file dùng `YYYY-MM-DD` (không phải `DD/MM/YYYY`) là ngoại lệ duy nhất — vì hệ điều hành sort file theo tên, dùng ISO format thì file mới nhất luôn nằm cuối danh sách. Format `DD/MM/YYYY` chỉ áp dụng **bên trong nội dung tài liệu**, không dùng để đặt tên file.

## Quy tắc đặt ID

| Loại | Format | Ví dụ |
|---|---|---|
| Business Requirement (BRD) | `BR-[3 số]` | `BR-001`, `BR-002` |
| Functional Requirement (SRS) | `FR-[3 số]` | `FR-001`, `FR-002` |
| Test Case | `TC-[module]-[3 số]` | `TC-auth-001` |

ID đánh số tăng dần, **không tái sử dụng số cũ** kể cả khi requirement bị xoá/huỷ — để tránh nhầm lẫn khi tra cứu lịch sử.

## Quy tắc commit message

Format: `[Role] Hành động - mô tả ngắn gọn`

```
[BA] Update SRS - thêm flow thanh toán
[PM] Create sprint-02-plan
[QA] Add test cases - module đăng nhập
```

**Role** viết hoa: `BA`, `PM`, `QA`, `DEV` (nếu có liên quan)

**Hành động** dùng động từ tiếng Anh ngắn gọn: `Create`, `Update`, `Fix`, `Remove`

## Đặt tên branch (nếu dùng)

Format: `draft/ten-tai-lieu` hoặc `[role]/ten-tai-lieu`

```
draft/brd-v2
ba/srs-fr-005
```

## Đặt tên folder dự án khi tạo mới

Format: `[ten-du-an]-docs`, chữ thường, gạch ngang.

```
fitcert-docs
dumino-docs
```
