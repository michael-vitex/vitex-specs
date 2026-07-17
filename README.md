# Project Docs Template

Template chuẩn để quản lý tài liệu dự án (BA / PM / QA) bằng Git, dùng chung cho các dự án tại Vitex.

## Mục đích

- Tài liệu dự án là Markdown, version control bằng Git — không còn tình trạng file rải rác, mất version, không biết ai sửa gì
- Chuẩn hoá template cho từng role, mỗi dự án mới không phải làm lại từ đầu
- Tối ưu để làm việc cùng AI (Claude Code, Cursor...) — AI đọc context từ chính repo để hỗ trợ soạn thảo, review tài liệu

## Cấu trúc

```
.
├── CLAUDE.md                   # Hướng dẫn AI cách xử lý repo này
├── _templates/                 # Template gốc theo role — KHÔNG sửa trực tiếp
│   ├── BA/
│   │   ├── BRD.md
│   │   ├── SRS.md               # Master/Overview
│   │   └── SRS/
│   │       └── FR-001-*.md      # Chi tiết từng chức năng
│   ├── PM/
│   │   ├── project-overview.md  # Tổng quan dự án — đầu mối chung cho mọi role
│   │   └── master-plan.md
│   └── QA/
├── _guidelines/
│   ├── how-to-git.md            # Hướng dẫn dùng Git cho BA/Tester
│   └── naming-convention.md     # Quy tắc đặt tên file
└── docs/                        # Tài liệu thật của dự án
    ├── BA/
    ├── PM/
    │   └── project-overview.md  # Tổng quan dự án (PM điền đầu tiên khi khởi tạo)
    └── QA/
```

## Bắt đầu dự án mới

1. Clone repo này về làm base cho dự án mới (xem `_guidelines/how-to-git.md` nếu chưa quen Git)
2. Copy `_templates/PM/project-overview.md` sang `docs/PM/project-overview.md` và điền trước — đây là đầu mối tổng quan cho cả BA/PM/Dev
3. Copy file cần dùng từ `_templates/[role]/` sang `docs/[role]/`, đổi tên theo `naming-convention.md`
4. Điền nội dung theo hướng dẫn trong từng template
5. Commit và push như bình thường

## Template version

Version hiện tại: `v1.0`

Nếu dự án của bạn đang dùng bản cũ hơn và muốn sync template mới, xem hướng dẫn trong `_guidelines/how-to-git.md`.

## Role & tài liệu phụ trách

| Role | Tài liệu |
|---|---|
| Cấp dự án | Project Overview (PM khởi tạo, mọi role đọc) |
| BA | BRD, SRS (Master + chi tiết theo từng FR) |
| PM | Master Plan |
| QA | Test Plan, Test Case, Test Report |
