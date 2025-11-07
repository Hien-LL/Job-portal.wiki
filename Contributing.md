# Contributing

Cảm ơn bạn muốn đóng góp cho Job-portal! Vui lòng làm theo hướng dẫn dưới đây.

Quy tắc chung
- Mở issue trước nếu muốn thay đổi lớn (feature, breaking change).
- Tạo branch từ main: `feature/<mô-tả-ngắn>` hoặc `fix/<mô-tả-ngắn>`.
- Viết commit rõ ràng: `feat: thêm chức năng tìm kiếm nâng cao` hoặc `fix: sửa lỗi đăng ký`.

Hướng dẫn dev
1. Fork repository (nếu không có quyền ghi trực tiếp).
2. Clone fork / repo:
```bash
git clone https://github.com/<your-username>/Job-portal.git
git checkout -b feature/some-feature
```
3. Cài đặt và chạy test.
4. Push branch và tạo PR về repo gốc.

Code style
- JavaScript: tuân theo ESLint config (nếu repo có)
- Java: tuân theo style guide của dự án (Checkstyle / Google Java Style)
- Viết unit test cho thay đổi quan trọng

Pull Request
- Mô tả ngắn gọn mục đích PR
- Liên kết issue (nếu có)
- Nêu các bước để reviewer chạy thử
- Tag reviewer hoặc team liên quan

Issue template
- Mô tả vấn đề
- Các bước tái tạo
- Kết quả mong đợi và thực tế
- Log/error nếu có

Liên hệ
- Thêm hướng dẫn liên hệ maintainer nếu cần (email, GitHub handle)