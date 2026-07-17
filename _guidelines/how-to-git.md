# Hướng dẫn dùng Git cho BA/Tester

Tài liệu này dành cho người **chưa quen Git**. Không cần hiểu sâu, chỉ cần biết đúng vài thao tác cơ bản là đủ dùng hàng ngày.

## Cài đặt ban đầu (làm 1 lần)

1. Cài **Git**: [git-scm.com](https://git-scm.com/downloads)
2. Cài **VS Code** (hoặc Cursor/Claude Code nếu đã dùng AI để hỗ trợ viết doc): [code.visualstudio.com](https://code.visualstudio.com/)
3. Tạo tài khoản GitHub hoặc GitLab (tuỳ dự án bạn tham gia dùng platform nào)
4. Nếu chưa quen thao tác dòng lệnh, có thể cài thêm **GitHub Desktop** ([desktop.github.com](https://desktop.github.com/)) — giao diện kéo-thả, không cần gõ lệnh

## Vòng lặp làm việc hàng ngày

Chỉ cần nhớ 4 bước này:

### 1. Pull — lấy bản mới nhất trước khi làm việc

Luôn làm bước này đầu tiên, tránh làm việc trên bản cũ.

```bash
git pull
```

*(Dùng GitHub Desktop thì bấm nút "Fetch origin" / "Pull")*

### 2. Edit — sửa file bình thường

Mở file `.md` bằng VS Code (hoặc Obsidian/Typora nếu quen giao diện giống Word hơn), sửa nội dung như soạn thảo văn bản thông thường.

### 3. Commit — lưu lại thay đổi kèm mô tả ngắn

```bash
git add .
git commit -m "[BA] Update SRS - thêm flow thanh toán"
```

*(Dùng GitHub Desktop: viết mô tả ở ô "Summary" rồi bấm "Commit to main")*

Xem thêm quy tắc viết commit message ở `naming-convention.md`.

### 4. Push — đẩy thay đổi lên repo chung

```bash
git push
```

*(Dùng GitHub Desktop thì bấm "Push origin")*

## Một số tình huống thường gặp

### "Tôi sửa xong nhưng push bị báo lỗi"

Thường là do có người khác đã push trước bạn. Chạy `git pull` lại trước, nếu có xung đột (conflict) thì báo cho PM/Lead hỗ trợ, đừng tự ý xoá nội dung của người khác.

### "Tôi lỡ sửa nhầm, muốn quay lại bản cũ"

Đừng tự sửa tay để "trả về như cũ" — báo Lead hoặc người rành Git hỗ trợ dùng lịch sử commit để khôi phục, nhanh và an toàn hơn.

### "Tôi muốn thử sửa mà chưa chắc đúng, sợ ảnh hưởng người khác"

Tạo nhánh (branch) riêng trước khi sửa:

```bash
git checkout -b draft/ten-tai-lieu
```

Sửa xong, push lên nhánh này, rồi tạo **Pull Request (PR)** để người khác review trước khi gộp vào `main`. Xem mẫu PR có sẵn ở `.github/PULL_REQUEST_TEMPLATE.md`.

## Sync template mới khi có bản cập nhật

Khi `README.md` của dự án bạn ghi version cũ hơn version mới nhất ở repo gốc (`vitex-project-docs-template`):

1. Vào repo gốc, xem các file trong `_templates/` đã thay đổi gì so với bản bạn đang dùng
2. Copy thủ công phần thay đổi vào `_templates/` của dự án bạn (không copy đè nguyên `docs/` vì đó là nội dung thật đã điền)
3. Cập nhật lại số version trong `README.md` của dự án

*(Dự án nhỏ/pilot thì làm tay là đủ. Nếu sau này số lượng dự án tăng lên, sẽ cân nhắc viết script tự động hoá bước này.)*

## Không nên làm

- Không commit file lớn (ảnh, video, file Excel/Word phức tạp) trực tiếp vào repo — nếu cần, link ra Google Drive/Confluence
- Không tự ý sửa file trong `_templates/` khi đang làm dự án thật — chỉ sửa file trong `docs/`
- Không push thẳng lên `main` nếu tài liệu cần được review trước — dùng branch + PR
