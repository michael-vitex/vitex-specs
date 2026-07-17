---
document_type: Project-Overview
project: [Tên dự án]
version: 1.0
owner: [Tên PM phụ trách]
status: draft
last_updated: [DD/MM/YYYY]
---

<!--
File này là ĐẦU MỐI TỔNG QUAN của dự án — dành cho MỌI role (BA/PM/Dev/QA) đọc
đầu tiên để nắm nhanh dự án là gì và tìm đường tới các tài liệu chi tiết.

Nguyên tắc: đây là bản TỔNG QUAN, KHÔNG chép lại chi tiết. Mỗi mục chỉ tóm tắt
1-vài dòng rồi trỏ link ra tài liệu gốc (BRD / SRS / Master Plan) để tránh trùng
lặp và mâu thuẫn. Thiếu thông tin thì để [TBD], không tự bịa.
-->

# Tổng quan dự án: [Tên dự án]

## 1. Thông tin chung

| Mục | Nội dung |
|---|---|
| Tên dự án | [Tên dự án] |
| Khách hàng | [Tên khách hàng] |
| Loại dự án | [Web / Mobile / API / khác] |
| PM phụ trách | [Tên PM] |
| Ngày bắt đầu | [DD/MM/YYYY] |
| Trạng thái | [Khởi tạo / Đang chạy / Bảo trì / Hoàn thành] |

## 2. Mục tiêu & bối cảnh

<!-- 2-4 câu: dự án giải quyết vấn đề gì, đạt mục tiêu kinh doanh nào. Chi tiết đầy đủ xem BRD. -->

Chi tiết: [BRD](../BA/BRD.md) mục 2 (Bối cảnh) & mục 3 (Yêu cầu nghiệp vụ).

## 3. Phạm vi tóm tắt

- **In-scope:** [tóm tắt 1-2 dòng những gì SẼ làm]
- **Out-of-scope:** [tóm tắt 1-2 dòng những gì KHÔNG làm]

Chi tiết đầy đủ: [BRD](../BA/BRD.md) mục 4 (Phạm vi giải pháp).

## 4. Các bên liên quan

| Tên | Vai trò | Bên (Nội bộ / Khách hàng) |
|---|---|---|
| | | |

<!-- Chỉ liệt kê đầu mối chính. Danh sách team đầy đủ + allocation xem Master Plan. -->

## 5. Tech stack & ngữ cảnh kỹ thuật

<!-- Phần này giúp Dev (và AI hỗ trợ code) nắm nhanh môi trường kỹ thuật. Chưa chốt thì để [TBD]. -->

| Thành phần | Công nghệ / Ghi chú |
|---|---|
| Frontend | [TBD] |
| Backend | [TBD] |
| Database | [TBD] |
| Hạ tầng / Hosting | [TBD] |
| Tích hợp bên thứ ba | [TBD — VD: cổng thanh toán, SSO, API ngoài] |
| Repo source code | [Link tới repo code — repo này chỉ chứa tài liệu] |

Ràng buộc kỹ thuật chi tiết: [SRS](../BA/SRS.md) mục 2.3.

## 6. Timeline & milestone chính

| Milestone | Ngày dự kiến | Trạng thái |
|---|---|---|
| | [DD/MM/YYYY] | [Chưa bắt đầu / Đang chạy / Hoàn thành] |

Kế hoạch chi tiết (nguồn lực, timeline): [Master Plan](./master-plan.md).

## 7. Danh mục tài liệu (Index)

<!-- Đây là phần "đầu mối": mọi role vào đây để tìm đúng tài liệu cần đọc. -->

| Tài liệu | Vị trí | Phụ trách |
|---|---|---|
| BRD | [docs/BA/BRD.md](../BA/BRD.md) | BA |
| SRS (Master) | [docs/BA/SRS.md](../BA/SRS.md) | BA |
| SRS chi tiết (FR) | [docs/BA/SRS/](../BA/SRS/) | BA |
| Master Plan | [docs/PM/master-plan.md](./master-plan.md) | PM |
| Tài liệu QA | [docs/QA/](../QA/) | QA |
| Naming convention | [_guidelines/naming-convention.md](../../_guidelines/naming-convention.md) | Chung |
| Hướng dẫn Git | [_guidelines/how-to-git.md](../../_guidelines/how-to-git.md) | Chung |

## 8. Ghi chú / Changelog

| Version | Ngày | Người sửa | Thay đổi |
|---|---|---|---|
| 1.0 | [DD/MM/YYYY] | [Tên] | Khởi tạo tài liệu tổng quan |
