# CLAUDE.md

## Về repo này

Đây là repo quản lý **tài liệu dự án** (BRD, SRS, Master Plan, Test Plan, Test Case, Test Report...), **KHÔNG phải source code**. Người dùng chính là BA, PM, Tester — không phải dev thuần túy.

Mục tiêu: dùng AI để hỗ trợ soạn thảo, review, và giữ tài liệu nhất quán theo template chuẩn của Vitex.

## Cấu trúc thư mục

```
_templates/     # Template gốc theo role, KHÔNG được sửa trực tiếp khi làm dự án thật
_guidelines/     # Quy tắc dùng Git, naming convention
docs/            # Tài liệu thật của dự án, chia theo role: BA / PM / QA
```

## Khi được yêu cầu viết hoặc sửa tài liệu

- Luôn lấy file tương ứng trong `_templates/[role]/` làm base, không tự bịa cấu trúc mới
- Nếu template không đủ cho nhu cầu (VD: BRD cần thêm section đặc thù), hỏi lại user trước khi tự ý thêm section
- Tài liệu mới tạo ra thì đặt đúng vị trí trong `docs/[role]/`, tuân theo naming convention ở `_guidelines/naming-convention.md`
- Giữ format Markdown chuẩn: heading rõ ràng, table cho dữ liệu có cấu trúc, không viết đoạn văn dài lan man
- File SRS chi tiết theo từng chức năng (FR-xxx) nằm trong `docs/BA/SRS/`, KHÔNG viết nội dung chi tiết vào file `SRS.md` master — file master chỉ chứa danh sách + link

## Khi review tài liệu

- Check đã đủ section bắt buộc theo template chưa
- Flag nếu phát hiện mâu thuẫn với tài liệu khác trong `docs/` (VD: SRS mô tả flow khác với BRD, Test Plan không cover hết scope trong SRS)
- Không tự động "sửa cho đẹp" nội dung nghiệp vụ — chỉ báo lỗi/thiếu, để người dùng quyết định

## Không được làm

- Không tự bịa số liệu, deadline, tên người, tên khách hàng nếu user không cung cấp — nếu thiếu thông tin thì để `[TBD]` hoặc hỏi lại
- Không tự đổi tên file đã tồn tại trong `docs/`
- Không sửa file trong `_templates/` trừ khi user yêu cầu rõ ràng là đang cập nhật template gốc
- Không xoá nội dung cũ trong tài liệu khi update — dùng cách đánh dấu version/changelog thay vì ghi đè im lặng

## Khi export tài liệu (PDF/HTML cho client)

- Giữ nguyên file `.md` gốc trong repo, file export chỉ là bản tạm để gửi ra ngoài
- Không commit file PDF/HTML export vào repo trừ khi user yêu cầu lưu lại làm bản chính thức

## Định dạng ngày tháng

- Toàn bộ tài liệu dùng format `DD/MM/YYYY`
