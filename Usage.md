# Usage

Sau khi cài đặt, hướng dẫn nhanh để chạy và dùng ứng dụng.

Khởi động (ví dụ)
1. Khởi database.
2. Chạy backend:
   - `cd server && ./mvnw spring-boot:run`
3. Chạy frontend:
   - `cd client && npm run dev`
4. Mở trình duyệt: http://localhost:3000 (hoặc port frontend cấu hình)

Luồng dùng chính
- Đăng ký / đăng nhập
- Nhà tuyển dụng: tạo, chỉnh sửa, xoá tin tuyển dụng; quản lý hồ sơ ứng tuyển
- Người tìm việc: tìm kiếm, lọc, ứng tuyển kèm CV
- Quản trị: quản lý người dùng, dữ liệu mẫu

Ví dụ API (thay base URL và token theo dự án)

Đăng ký
```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com","password":"StrongPass123"}'
```

Đăng nhập
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"StrongPass123"}'
# Response: { token, user }
```

Tạo việc làm (yêu cầu auth)
```bash
curl -X POST http://localhost:8080/api/jobs \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"Frontend Developer","description":"...","location":"Remote","salaryRange":"$50k-$70k"}'
```

Tìm kiếm việc
```bash
curl "http://localhost:8080/api/jobs?query=developer&location=remote&page=1&limit=20"
```

Upload CV (multipart/form-data)
- Trường file thường là `resume` — xác thực lại tên trường trong backend.

Công cụ quản trị
- Migration, seed data, cron job (nếu có)
- Kiểm tra logs: backend logs để debug lỗi

Ghi chú
- Thay đổi endpoint theo controller thực tế trong thư mục server.