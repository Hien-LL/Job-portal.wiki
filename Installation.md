# Installation

Trang này hướng dẫn cách cài đặt và chạy Job-portal trên máy local. Điều chỉnh các bước theo cấu trúc thực tế của repo.

Yêu cầu trước
- Node.js (v14+)
- npm hoặc yarn
- Java JDK (11+)
- Maven hoặc Gradle (nếu backend Java dùng)
- Database (Postgres / MySQL / MongoDB) — hoặc Docker để chạy DB
- Git

Clone repository
```bash
git clone https://github.com/Hien-LL/Job-portal.git
cd Job-portal
```

Cấu trúc dự án (ví dụ)
- /client hoặc /frontend — mã JavaScript + HTML
- /server hoặc /backend — mã Java (Spring Boot / Jakarta)
- /docs — tài liệu

Frontend (ví dụ)
```bash
cd client
npm install
# chạy dev
npm run dev
# build production
npm run build
```

Backend (ví dụ Spring Boot + Maven)
```bash
cd server
# build
./mvnw clean package
# chạy
./mvnw spring-boot:run
# hoặc chạy jar
java -jar target/job-portal-backend.jar
```

Backend (ví dụ Gradle)
```bash
cd server
./gradlew bootRun
```

Biến môi trường (ví dụ .env)
- DATABASE_URL hoặc DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASS
- JWT_SECRET
- PORT
- FRONTEND_URL / CORS_ORIGINS

Ví dụ .env
```
DATABASE_URL=postgres://user:pass@localhost:5432/jobportal
JWT_SECRET=thay-bang-secret-an-toan
PORT=8080
```

Cài đặt database
- Tạo database
- Chạy migration (nếu repo có Flyway/Liquibase hoặc script)
- Ví dụ: `./mvnw flyway:migrate` hoặc script SQL trong thư mục migrations

Chạy test
- Frontend: `npm test` (trong client)
- Backend: `./mvnw test` hoặc `./gradlew test` (trong server)

Docker (tùy có sẵn Dockerfile / docker-compose)
- Nếu repo có docker-compose.yml:
```bash
docker-compose up --build
```

Ghi chú
- Điều chỉnh các lệnh nếu cấu trúc repo khác.
- Nếu cần, mình có thể tạo hướng dẫn chi tiết theo chính xác cấu trúc thư mục trong repo.