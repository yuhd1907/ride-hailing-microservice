# Gogo: Hệ thống gọi xe theo kiến trúc microservice

Hệ thống gọi xe mô phỏng Grab và Uber, xây dựng cho đề tài **DS03** của học phần **Các hệ thống phân tán**. Hành khách đặt xe, hệ thống tìm và giữ tài xế ở gần, tài xế nhận và hoàn thành chuyến, tiền được thu qua ngân hàng mô phỏng và cả hai bên nhận thông báo.

Hệ thống gồm sáu microservice nghiệp vụ (User, Driver, Trip, Matching, Payment, Notification), API Gateway, Eureka Server và giao diện web Gogo. Mỗi service có database PostgreSQL riêng, giao tiếp đồng bộ bằng REST và bất đồng bộ qua RabbitMQ, toàn bộ chạy bằng Docker Compose.

## Mục lục

- [Demo](#demo)
- [Tính năng chính](#tính-năng-chính)
- [Kiến trúc](#kiến-trúc)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Yêu cầu cài đặt](#yêu-cầu-cài-đặt)
- [Cài đặt và chạy](#cài-đặt-và-chạy)
- [Cấu hình](#cấu-hình)
- [Cách sử dụng](#cách-sử-dụng)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Kiểm thử](#kiểm-thử)
- [Giám sát](#giám-sát)
- [Tài liệu liên quan](#tài-liệu-liên-quan)
- [Quy ước đóng góp](#quy-ước-đóng-góp)
- [Thành viên](#thành-viên)
- [Giấy phép](#giấy-phép)

## Demo

Script trình diễn chạy đủ chín kịch bản bắt buộc của đề bằng lời gọi thật qua Gateway: khởi động service, tài xế sẵn sàng, đặt xe, ghép tài xế, nhận và hoàn thành chuyến, hai khách tranh một tài xế, dừng service giữa luồng, retry/DLQ/bù trừ, khởi động lại và xử lý thông điệp tồn.

```powershell
node scripts/demo-walkthrough.js          # dừng trước mỗi kịch bản, bấm Enter để chạy
node scripts/demo-walkthrough.js --auto   # chạy liền một mạch (khoảng 2–3 phút)
```

Kịch bản thuyết trình theo từng phút nằm ở [docs/kich-ban-demo.md](docs/kich-ban-demo.md).

## Tính năng chính

**Nghiệp vụ**

- Đăng ký, đăng nhập, đăng xuất (thu hồi JWT), phân quyền hành khách và tài xế.
- Tài xế khai báo xe, bật/tắt nhận chuyến, gửi vị trí GPS; tìm tài xế gần điểm đón bằng Redis GEO.
- Báo giá theo quãng đường thật (Google Routes), khóa giá theo `quoteId`, giá động theo giờ cao điểm, đêm khuya, cuối tuần, thời tiết, ngày lễ, vùng và cung cầu.
- Ghép tài xế theo khoảng cách và loại xe; tài xế nhận hoặc từ chối, hết 60 giây không trả lời thì ghép người khác.
- Vòng đời chuyến đầy đủ, hành khách hủy trước khi tài xế nhận, tài xế hủy có lý do.
- Ngân hàng mô phỏng: giữ tiền khi đặt, thu tiền khi hoàn thành, tiền mặt, nạp/rút, ví tài xế, tip.
- Mã giảm giá, đánh giá tài xế, chỉ số và bản đồ nhu cầu cho tài xế, thông báo, trung tâm hỗ trợ.
- Web chọn một trong ba tuyến đường kèm tình trạng giao thông, dẫn đường từng bước cho tài xế.

**Cơ chế phân tán**

- Giữ tài xế bằng câu `UPDATE` có điều kiện: hai yêu cầu đồng thời thì đúng một bên thắng, bên kia nhận `409`.
- Saga dạng choreography kèm hành động bù trừ; transactional outbox và publisher confirm.
- Chống trùng bằng `eventId` (`processed_events`) và ràng buộc nghiệp vụ; retry 3 lần; Dead-Letter Queue có replay.
- Correlation ID xuyên suốt request, event và log; circuit breaker ở Gateway; hai instance Driver sau load balancer.
- Giám sát bằng Prometheus, Grafana, Loki và Zipkin.

## Kiến trúc

```mermaid
flowchart TD
    Web[Web Gogo - Next.js BFF] --> Gateway[API Gateway]
    Gateway -. Tra cứu service .-> Eureka[Eureka Server]
    Gateway --> User[User Service]
    Gateway --> Driver[Driver Service x2]
    Gateway --> Trip[Trip Service]
    Gateway --> Matching[Matching Service]
    Gateway --> Payment[Payment Service]
    Gateway --> Notification[Notification Service]
    Gateway --> Redis[(Redis)]
    User --> Redis
    Driver --> Redis
    Trip --> Redis
    Matching -- REST /internal --> Driver
    Trip --> MQ[[RabbitMQ - rideflow.events]]
    Matching --> MQ
    Payment --> MQ
    MQ --> Notification
```

- Mỗi service nghiệp vụ dùng một database PostgreSQL riêng (`user_db`, `driver_db`, `trip_db`, `matching_db`, `payment_db`, `notification_db`); không service nào đọc database của service khác.
- Gateway định tuyến bằng `lb://<SERVICE-NAME>` qua Eureka và Spring Cloud LoadBalancer. Khi một service dừng, nó hủy đăng ký Eureka và Gateway trả `503` cho tới khi service chạy lại.
- Sự kiện đi qua topic exchange `rideflow.events`, routing key là loại event, mỗi consumer có queue riêng; thông điệp lỗi chuyển sang `<queue>.dlq` qua exchange `rideflow.dlx`. Định dạng event ở [docs/event-schema.md](docs/event-schema.md).
- ID người dùng, tài xế, chuyến (`tripId`) và lượt giữ tài xế (`reservationId`) dùng UUID.

**Circuit breaker.** Gateway bọc mọi route `lb://` bằng Resilience4j, mỗi service một breaker. Một lần gọi bị tính là lỗi khi không kết nối được, không có instance, quá 5 giây không trả lời, hoặc service trả `500/502/503/504`. Từ 5 lần gọi trở lên trong 10 lần gần nhất mà có ít nhất 50% lỗi thì breaker mở: Gateway trả `503` kèm `{"service": ..., "circuitState": "OPEN"}` mà không gọi service. Sau 10 giây breaker sang `HALF_OPEN`, cho 3 lần gọi thử. Xem trạng thái tại `GET /actuator/circuitbreakers` của Gateway.

**Saga thanh toán.** Khi đặt chuyến, Payment giữ tiền rồi phát `payment.authorized` (thiếu tiền thì `payment.authorization_failed` và chuyến `FAILED`). Khi chuyến hoàn thành, Trip phát `trip.completed`; Payment thu tiền, lưu payment cùng event kết quả vào outbox rồi phát `payment.succeeded` hoặc `payment.failed`. Thanh toán thất bại thì Trip bù trừ (nhả tài xế, chuyến `CANCELLED`) và phát `trip.compensated`. Chi tiết ở [docs/saga.md](docs/saga.md).

| Cơ chế | Cách làm |
| --- | --- |
| Chống trùng | Bảng `processed_events` theo `eventId`; `UNIQUE(idempotency_key = tripId)` cho payment |
| Retry | Consumer thử lại 3 lần (chờ 1 giây rồi 2 giây) |
| Dead-letter queue | `<queue>.dlq` qua exchange `rideflow.dlx`; xem và replay bằng `/internal/payments/dlq`, `/internal/notifications/dlq` |
| Publish tin cậy | Outbox `outbox_events` + publisher confirm |

## Công nghệ sử dụng

| Nhóm | Công nghệ |
| --- | --- |
| Dịch vụ Java | Java 17, Spring Boot 3, Spring Data JPA, Flyway, Spring AMQP, Gradle Wrapper |
| Dịch vụ Node.js | Node.js 22, Express, `pg`, `amqplib`, `eureka-js-client` |
| Cổng, khám phá dịch vụ | Spring Cloud Gateway, Eureka, Spring Cloud LoadBalancer, Resilience4j |
| Lưu trữ | PostgreSQL 16, Redis (GEO, blacklist JWT, rate limit, cache giá) |
| Hàng đợi | RabbitMQ |
| Giao diện | Next.js 14, React 18, TypeScript, Tailwind CSS, Google Maps và Routes API |
| Triển khai, giám sát | Docker Compose, Prometheus, Grafana, Loki, Promtail, Zipkin |

## Yêu cầu cài đặt

- Docker và Docker Compose (Docker Desktop trên Windows). Nên cấp cho Docker từ 5 GB RAM nếu bật nhóm giám sát.
- Node.js 18.17 trở lên: chạy web và các script JavaScript. Trip và Matching tự build trong Docker nên không cần Node.js để chạy backend.
- JDK 17: chỉ cần khi build hoặc chạy kiểm thử Java trên máy.
- Khóa Google Maps Platform (tùy chọn): để có bản đồ, quãng đường thật và ba tuyến đường. Không có khóa thì hệ thống ước tính theo đường chim bay.

## Cài đặt và chạy

Các lệnh chạy tại thư mục gốc repository.

**1. Tạo file cấu hình**

```powershell
Copy-Item .env.example .env                     # Linux/macOS: cp .env.example .env
Copy-Item frontend/.env.example frontend/.env.local
```

Bắt buộc điền `JWT_SECRET` trong `.env` (chuỗi ngẫu nhiên ít nhất 64 byte; Gateway và User Service dùng chung). Xem thêm phần [Cấu hình](#cấu-hình).

**2. Khởi động backend**

File compose nằm trong `deploy/`, nên lệnh phải kèm `-f deploy/docker-compose.yml --env-file .env`:

```bash
docker compose -f deploy/docker-compose.yml --env-file .env --profile scale up --build -d
docker compose -f deploy/docker-compose.yml --env-file .env ps
```

`--profile scale` chạy thêm Driver instance thứ hai (cổng 18082). Khi đủ 17 container healthy, chờ thêm khoảng 30 giây để các service đăng ký xong với Eureka; trong lúc đó Gateway có thể trả `503`. Dashboard Eureka tại http://localhost:8761 hiển thị bảy tên service, `DRIVER-SERVICE` có 2 instance.

Để gõ ngắn trong PowerShell, đặt trước `$env:COMPOSE_FILE = "deploy/docker-compose.yml"` và `$env:COMPOSE_ENV_FILES = ".env"`, sau đó chỉ cần `docker compose up --build -d`.

**3. Chạy giao diện web**

```powershell
npm --prefix frontend install
npm --prefix frontend run dev     # http://localhost:3001
```

Máy khác trong cùng mạng LAN truy cập bằng `http://<IP-máy-chạy>:3001`. Trình duyệt chỉ cho lấy vị trí GPS trên HTTPS hoặc trên địa chỉ được đánh dấu tin cậy.

**4. Kiểm tra nhanh**

```bash
curl http://localhost:8080/ping
curl http://localhost:8080/users/ping
curl http://localhost:8080/drivers/ping
```

Các endpoint trả `UP` khi service hoạt động. Các route `/trips/ping`, `/matching/ping`, `/payments/ping`, `/notifications/ping` cần Bearer token; `/ping` của Trip và Matching kiểm tra cả PostgreSQL và RabbitMQ.

**5. Dừng hệ thống**

```bash
docker compose -f deploy/docker-compose.yml --env-file .env down
```

Nếu PowerShell báo `Unable to connect to the remote server` trong khi `curl.exe http://127.0.0.1:8080/ping` vẫn chạy, máy đang dùng proxy hệ thống; tắt cho cửa sổ hiện tại bằng `[System.Net.WebRequest]::DefaultWebProxy = New-Object System.Net.WebProxy`.

## Cấu hình

Không commit `.env` và `frontend/.env.local`; cả hai đã nằm trong `.gitignore`.

| Biến | File | Ý nghĩa |
| --- | --- | --- |
| `JWT_SECRET` | `.env` | Khóa ký JWT, bắt buộc |
| `JWT_EXPIRATION_MS` | `.env` | Thời hạn token |
| `GOOGLE_ROUTES_API_KEY` | `.env` | Trip lấy quãng đường, thời gian; để trống thì ước tính đường chim bay |
| `GOOGLE_WEATHER_API_KEY` | `.env` | Hệ số giá khi trời mưa; để trống thì hệ số bằng 1 |
| `*_DB_NAME`, `*_DB_USER`, `*_DB_PASSWORD`, `*_PORT` | `.env` | Database và cổng của từng service |
| `RABBITMQ_DEFAULT_USER`, `RABBITMQ_DEFAULT_PASS` | `.env` | Tài khoản RabbitMQ |
| `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD` | `.env` | Tài khoản quản trị Grafana |
| `GATEWAY_URL` | `frontend/.env.local` | Địa chỉ Gateway mà máy chủ Next.js chuyển tiếp tới |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`, `NEXT_PUBLIC_GOOGLE_MAP_ID` | `frontend/.env.local` | Bản đồ, tìm địa chỉ và tuyến đường trên web |
| `NEXT_PUBLIC_EUREKA_URL`, `NEXT_PUBLIC_GRAFANA_URL`, `NEXT_PUBLIC_ZIPKIN_URL`, `NEXT_PUBLIC_RABBITMQ_URL` | `frontend/.env.local` | Liên kết tới các trang quản trị trên console |

Khóa Google Routes có hạn mức theo ngày. Khi vượt hạn mức, xóa giá trị `GOOGLE_ROUTES_API_KEY` rồi chạy lại `trip_service` để dùng ước tính đường chim bay.

## Cách sử dụng

**Tài khoản mẫu** (nạp từ [scripts/seed-data.sql](scripts/seed-data.sql) khi tạo volume PostgreSQL mới), mật khẩu chung `Password@123`:

| Email | Vai trò | Số dư ngân hàng mô phỏng |
| --- | --- | --- |
| `passenger1@ridehail.com` | Hành khách | 1.000.000 VND |
| `passenger2@ridehail.com` | Hành khách | 30.000 VND |
| `driver1@ridehail.com` | Tài xế | |

Tài khoản hành khách mới đăng ký có sẵn 500.000 VND. Để có thêm tài xế quanh một vị trí:

```powershell
node scripts/simulate-drivers.js --address "96A Trần Phú, Hà Đông" --count 5 --radius 1.5
node scripts/simulate-drivers.js --lat 20.9809 --lng 105.7875 --count 5 --radius 1.5
```

Cách dùng `--address` cần khóa Google Maps trong `frontend/.env.local`; nếu không có khóa thì truyền thẳng tọa độ. Bấm Ctrl+C để cho các tài xế ảo tắt nhận chuyến rồi thoát.

**Giao diện web** tại http://localhost:3001:

| Đường dẫn | Dành cho |
| --- | --- |
| `/khach-hang` | Hành khách: đặt xe, chuyến đi, thanh toán, ngân hàng, thông báo, trợ giúp |
| `/tai-xe` | Tài xế: nhận chuyến, dẫn đường, phương tiện, thu nhập, ví, hiệu suất |
| `/console` | Nhóm phát triển: tài khoản, kịch bản phân tán, nhật ký request |

**API qua Gateway** tại `http://localhost:8080` (trừ đăng ký, đăng nhập, cần header `Authorization: Bearer <token>`):

| Nhóm | Endpoint tiêu biểu |
| --- | --- |
| Xác thực | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout` |
| Hồ sơ | `GET /users/me`, `PUT /users/me`, `PUT /users/me/password`, `/users/me/emergency-contacts` |
| Tài xế | `POST /drivers`, `GET /drivers/me`, `POST /drivers/me/go-online`, `POST /drivers/me/location`, `GET /drivers/available?lat=..&lng=..&radius=3` |
| Chuyến đi | `POST /trips/estimate`, `POST /trips`, `GET /trips/me`, `GET /trips/{id}`, `POST /trips/{id}/accept`, `/reject`, `/cancel`, `/complete` |
| Thanh toán | `GET /payments/me`, `GET /payments/trips/{tripId}`, `GET /payments/bank/me`, `POST /payments/bank/me/topup`, `POST /payments/trips/{tripId}/cash-confirm` |
| Thông báo | `GET /notifications/me` |

Tiền tố `/internal/**` bị Gateway chặn từ bên ngoài; các service gọi trực tiếp nhau qua đây để phối hợp.

Ví dụ PowerShell lấy token rồi ping sáu service:

```powershell
$body = @{ email = "passenger1@ridehail.com"; password = "Password@123" } | ConvertTo-Json
$login = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8080/auth/login -ContentType "application/json" -Body $body
$h = @{ Authorization = "Bearer $($login.token)"; "X-Correlation-ID" = "demo-1" }
foreach ($p in "users", "drivers", "trips", "matching", "payments", "notifications") {
  "$p : " + (Invoke-WebRequest "http://127.0.0.1:8080/$p/ping" -Headers $h -UseBasicParsing).Content
}
```

## Cấu trúc thư mục

```text
api-gateway/           Gateway: JWT filter, chặn /internal, rate limit, circuit breaker, route
eureka-server/         Service discovery
user-service/          Tài khoản, xác thực, hồ sơ người dùng
driver-service/        Tài xế, vị trí, giữ tài xế
trip-service/          Chuyến đi, báo giá, giá động, voucher, đánh giá (Node.js)
matching-service/      Ghép tài xế (Node.js)
payment-service/       Ngân hàng mô phỏng, thanh toán, outbox, Saga phía thanh toán
notification-service/  Nhận event và lưu, gửi thông báo
frontend/              Web Gogo (Next.js): trang hành khách, tài xế và console kiểm thử
deploy/                docker-compose.yml và cấu hình giám sát (deploy/observability)
docs/                  Tài liệu thiết kế, hợp đồng event, kịch bản demo, minh chứng kiểm thử
tests/                 Kiểm thử tích hợp, Redis GEO, tương tranh, bảo mật
scripts/               Dữ liệu mẫu, demo, giả lập tài xế, các script kiểm tra
.env.example           Mẫu cấu hình môi trường
```

Kiểm thử Java của từng module nằm trong `<module>/src/test/java/`.

## Kiểm thử

**Kiểm thử đơn vị**

```powershell
.\gradlew.bat build               # sáu module Java: build, test, kiểm tra định dạng (Linux/macOS: sh ./gradlew build)
npm --prefix trip-service ci
npm --prefix trip-service test        # kiểm thử Node.js của Trip (Saga, ghép xe, giá động)
npm --prefix matching-service ci
npm --prefix matching-service test    # kiểm thử Node.js của Matching
```

**Kiểm thử tích hợp** (cần hệ thống đang chạy):

```powershell
java tests/VerifyCore.java               # ping, health, route, migration, xác thực, vị trí, giữ tài xế
node tests/test-security.js              # phân quyền theo vai trò và chủ sở hữu, dữ liệu sai trả 400, token đã đăng xuất bị từ chối
node tests/test-concurrency.js           # hai instance cùng giữ một tài xế: một 200, một 409
node scripts/test-load-balancing.js      # chia tải giữa hai instance Driver
node scripts/check-driver-reject.js      # tài xế từ chối, Matching ghép người khác
node scripts/check-circuit-breaker.js    # tự dừng rồi bật lại driver_service_1, khoảng 2–3 phút
.\tests\phase2-payment-notification.ps1  # Saga thanh toán và thông báo
node scripts/demo-walkthrough.js --auto  # chín kịch bản bắt buộc
```

`test-concurrency.js` và `test-load-balancing.js` cần profile `scale`. `test-redis-geo.js` cần biến `AUTH_TOKEN` là JWT lấy từ `POST /auth/login`. Kết quả các lần kiểm thử được lưu trong [docs/evidence](docs/evidence).

## Giám sát

Nhóm giám sát là tùy chọn, bật bằng `--profile observability` và cần thêm khoảng 700 MB RAM. Với Docker Desktop dùng WSL 2, nên nâng RAM lên khoảng 5 GB bằng file `%USERPROFILE%\.wslconfig` gồm hai dòng `[wsl2]` và `memory=5GB`, rồi chạy `wsl --shutdown`; nếu thiếu RAM, request có thể chậm quá 5 giây và làm circuit breaker mở.

```powershell
docker compose -f deploy/docker-compose.yml --env-file .env --profile scale --profile observability up -d
```

| Công cụ | Địa chỉ | Dùng để |
| --- | --- | --- |
| Grafana | http://localhost:3000 | Dashboard "RideFlow - Giám sát service": instance, circuit breaker, số request, lỗi 5xx, p95, bộ nhớ, log; tìm log theo correlationId |
| Prometheus | http://localhost:9090 | Thu metrics mỗi 15 giây, tự tìm instance qua Eureka |
| Loki + Promtail | qua Grafana | Gom log JSON của mọi container |
| Zipkin | http://localhost:9411 | Trace qua nhiều service, tìm theo tag `correlationId` |
| RabbitMQ Management | http://localhost:15672 | Queue, DLQ (mặc định `guest`/`guest`) |

Service Java mở `/actuator/prometheus`; Trip và Matching mở `/metrics`. Năm service Java gửi span sang Zipkin; Trip và Matching chưa gửi span, dùng correlationId để nối. Kiểm tra cấu hình bằng `node scripts/check-observability.js` và `node scripts/check-tracing.js`.

Lần theo một request trong log: `docker compose -f deploy/docker-compose.yml --env-file .env logs | Select-String "<correlation-id>"`.

## Tài liệu liên quan

- [Hợp đồng event RabbitMQ](docs/event-schema.md)
- [Saga thanh toán và thông báo](docs/saga.md), [Saga ghép xe](docs/saga-trip-matching.md)
- [Giá động, khóa báo giá, cấu hình Routes và Weather](docs/dynamic-pricing.md)
- [Thiết kế Trip và Matching](docs/phase3-trip-matching.md)
- [Kịch bản trình diễn](docs/kich-ban-demo.md)
- [Giao diện web](frontend/README.md)
- [Minh chứng kiểm thử](docs/evidence)

## Quy ước đóng góp

- Làm trên nhánh `feature/<tên>`, mở Pull Request vào `develop`; `develop` được merge vào `main` khi ổn định.
- Định dạng code theo [docs/CODE_STYLE.md](docs/CODE_STYLE.md); chạy `.\gradlew.bat format` trước khi commit code Java.
- Commit theo [docs/COMMIT_CONVENTION.md](docs/COMMIT_CONVENTION.md).
- Không commit `.env`, `frontend/.env.local` hay bất kỳ khóa API nào.

## Thành viên

| Thành viên | Phụ trách |
| --- | --- |
| Nguyễn Duy Thắng | User Service, Driver Service, API Gateway, Eureka, web Gogo |
| Bùi Quang Thắng | Trip Service, Matching Service |
| Đỗ Ngọc Huy | Payment Service, Notification Service |

## Giấy phép

Dự án phục vụ mục đích học tập trong học phần Các hệ thống phân tán và chưa áp dụng giấy phép mã nguồn mở.
