# Troubleshooting

Các lỗi thường gặp và cách khắc phục.

1. Backend không khởi động
- Kiểm tra Java version (java -version)
- Kiểm tra port đã được dùng chưa
- Xem logs: `./mvnw spring-boot:run` logs hoặc file log trong target
- Kiểm tra biến môi trường thiết yếu (DATABASE_URL, JWT_SECRET)

2. Frontend không build / lỗi dependency
- Xoá node_modules và cài lại:
```bash
rm -rf node_modules
npm install
```
- Kiểm tra phiên bản Node hỗ trợ

3. Lỗi kết nối database
- Kiểm tra chuỗi kết nối DATABASE_URL
- DB đang chạy chưa (docker ps / systemctl status)
- Kiểm tra user và quyền truy cập tới DB

4. Lỗi upload file
- Kiểm tra cấu hình storage (local path hoặc S3 keys)
- Kiểm tra giới hạn kích thước request (server config)

5. Lỗi CORS
- Bổ sung domain frontend vào cấu hình CORS trên backend (FRONTEND_URL / CORS_ORIGINS)

6. Lỗi authentication / token
- Kiểm tra secret JWT có đồng nhất giữa frontend & backend (nếu backend tạo token)
- Xem thời gian hết hạn token và đồng bộ thời gian hệ thống

7. Lỗi khi chạy tests
- Chạy từng test với verbose để biết chi tiết
- Chạy clean build:
```bash
# backend (maven)
./mvnw clean test
# frontend
npm test -- --verbose
```

Nếu gặp lỗi khác
- Kiểm tra logs server & browser console
- Tạo issue kèm log chi tiết, bước tái tạo, và môi trường (OS, Node, Java versions)