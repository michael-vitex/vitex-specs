---
document_type: SRS-Master
project: [Tên dự án]
version: 1.0
author: [Tên BA]
status: draft
last_updated: [DD/MM/YYYY]
related_brd: [Link hoặc path tới BRD.md tương ứng]
---

<!--
File này là bản TỔNG QUAN. Chi tiết từng chức năng nằm ở file riêng trong folder SRS/,
đặt tên theo dạng FR-001-ten-chuc-nang.md, link tại mục 3 bên dưới.

Khi cần đọc/sửa chi tiết 1 chức năng cụ thể, LUÔN vào đúng file trong SRS/,
không thêm nội dung chi tiết (flow, business rule...) vào file Master này.
-->

# 1. Giới thiệu

## 1.1 Mục đích
<!-- Tài liệu này mô tả yêu cầu hệ thống ở mức nào, dành cho ai đọc (dev, tester) -->

## 1.2 Phạm vi hệ thống
<!-- Hệ thống/module nào được mô tả trong tài liệu này -->

## 1.3 Định nghĩa & viết tắt
<!-- Thuật ngữ kỹ thuật, viết tắt cần giải thích -->

# 2. Mô tả tổng quan hệ thống

## 2.1 Kiến trúc tổng quan (nếu có)
<!-- Sơ đồ hoặc mô tả kiến trúc ở mức cao, không cần chi tiết implement -->

## 2.2 Đối tượng người dùng (User roles)

| Role | Mô tả | Quyền hạn chính |
|---|---|---|
| | | |

## 2.3 Ràng buộc kỹ thuật
<!-- Công nghệ bắt buộc, tích hợp hệ thống khác, giới hạn hạ tầng... -->

# 3. Yêu cầu chức năng (Functional Requirements)
<!-- Đây là danh sách + link, KHÔNG viết chi tiết ở đây. Chi tiết nằm ở file riêng trong SRS/ -->

| ID | Tên chức năng | Mô tả ngắn | Liên kết BRD | Priority | Chi tiết |
|---|---|---|---|---|---|
| FR-001 | | | BR-001 | Must / Should / Could | [FR-001](./SRS/FR-001-ten-chuc-nang.md) |

# 4. Yêu cầu phi chức năng (Non-functional Requirements)

## 4.1 Performance
<!-- Thời gian phản hồi, số lượng user đồng thời... -->

## 4.2 Security
<!-- Yêu cầu bảo mật, phân quyền, mã hoá dữ liệu... -->

## 4.3 Usability
<!-- Yêu cầu về trải nghiệm người dùng, đa ngôn ngữ, accessibility... -->

## 4.4 Khác
<!-- Availability, scalability, compatibility... -->

# 5. Giao diện (nếu áp dụng)

## 5.1 UI mockup / wireframe
<!-- Link tới Figma hoặc file design -->

## 5.2 API interface
<!-- Không viết chi tiết API spec ở đây — chỉ link tới tài liệu API riêng (Swagger/Postman) do dev maintain -->

# 6. Ma trận truy vết (Traceability Matrix)
<!-- Tập trung vào việc kết nối các requirement với nhau: BRD -> SRS. Test case được quản lý bên trong từng file FR riêng, không lặp lại ở đây -->

| BR-ID (từ BRD) | FR-ID (chi tiết tại SRS/) |
|---|---|
| BR-001 | FR-001 |

# 7. Phụ lục
<!-- Tài liệu tham khảo, thay đổi lịch sử nếu cần -->
