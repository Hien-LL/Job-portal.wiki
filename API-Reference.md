# API Reference

Tổng quan template API — cập nhật theo controller thực tế trong code.

Base URL
- Dev: http://localhost:8080/api
- Prod: https://api.your-domain.com/api

Xác thực
- POST /api/auth/register
  - Body: { name, email, password }
  - Response: 201 Created, { id, name, email }

- POST /api/auth/login
  - Body: { email, password }
  - Response: 200 OK, { token, user }

- GET /api/auth/me
  - Header: Authorization: Bearer <token>
  - Response: 200 OK, thông tin user

Người dùng (Users)
- GET /api/users/:id
- PUT /api/users/:id
- DELETE /api/users/:id

Tin tuyển dụng (Jobs)
- GET /api/jobs
  - Query: query, location, page, limit, sort
  - Response: { items: [...], total, page, limit }

- GET /api/jobs/:id
  - Response: job object

- POST /api/jobs
  - Auth required (employer)
  - Body: { title, description, location, salaryRange, tags, deadline }

- PUT /api/jobs/:id
  - Auth required (owner / employer)

- DELETE /api/jobs/:id
  - Auth required (owner / employer)

Ứng tuyển (Applications)
- POST /api/jobs/:id/apply
  - multipart/form-data (file resume) hoặc JSON (link CV)
- GET /api/users/:id/applications
- PUT /api/applications/:id/status (employer để cập nhật trạng thái)

File upload
- POST /api/uploads
  - multipart/form-data, field name ví dụ `file` hoặc `resume`
  - Response: URL hoặc file metadata

Quy ước lỗi
- 4xx: lỗi client (validation, unauthorized)
- 5xx: lỗi server

Ghi chú
- Kiểm tra các controller trong /server để copy chính xác endpoint, request/response schema và quyền truy cập.