# Architecture

Mô tả kiến trúc cao cấp của Job-portal. Cập nhật khi có thiết kế chính xác hơn.

Thành phần chính
- Frontend (JavaScript + HTML)
  - SPA hoặc MPA, client-side routing, form validation
- Backend (Java)
  - REST API (Spring Boot hoặc framework tương tự)
  - Layers: Controller -> Service -> Repository
- Database
  - Thông thường Postgres / MySQL (quan hệ) hoặc MongoDB (document)
  - Bảng: users, jobs, applications, companies, tags, audit_logs
- Authentication
  - JWT hoặc session-based
- File storage
  - Local storage hoặc S3 cho CV/logo
- Email / Notification
  - SMTP hoặc dịch vụ bên thứ ba (SendGrid, Mailgun)
- Background worker (tùy chọn)
  - Xử lý gửi email, job matching, import/exports

Luồng dữ liệu (ví dụ)
User -> Frontend -> Backend API -> Database / Storage

Chu trình tạo tin tuyển dụng
1. Employer gửi POST /api/jobs (kèm token)
2. Backend xác thực, validate payload
3. Lưu job vào DB, lưu file (nếu có) lên storage
4. Trả về object job

Triển khai gợi ý
- Containerize frontend, backend, DB (Docker)
- CI/CD build image và deploy (GitHub Actions / Jenkins)
- Environment variables + secrets manager (Vault / GitHub Secrets)
- Scaling: tách service, load balancer, autoscaling cho backend

Sơ đồ (ASCII)
+-----------+     HTTPS     +-----------+     SQL     +----------+
| Frontend  | <---------->  | Backend   | <---------> | Database |
| (JS/HTML) |               | (Java API)|             | (Postgres)|
+-----------+               +-----------+             +----------+
         \                      \
          \                      -> Storage (S3 / disk)
           \
            -> Third-party (Email, OAuth, Analytics)