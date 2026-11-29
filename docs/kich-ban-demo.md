# Kịch bản demo DS03 — Gogo (Ride-Hailing Microservices)

Thời lượng demo: **6 phút 30 giây**, trong khung 5–7 phút. Kịch bản phủ đủ 9 kịch bản bắt buộc ở mục 7.4 của đề bài. Phần phụ lục ở cuối file chỉ dùng khi vấn đáp.

| Thời điểm | Nội dung | Người trình bày | Kịch bản đề 7.4 |
| --- | --- | --- | --- |
| 0:00 – 0:30 | Kiến trúc trên Eureka | TV1 | 1 |
| 0:30 – 2:00 | Một chuyến đi trên web | TV1 | 2, 3, 4, 5 |
| 2:00 – 2:50 | Script: lướt kịch bản 1–5 | TV2 | 1–5 |
| 2:50 – 3:40 | Script: hai khách cùng giữ một tài xế | TV2 | 6 |
| 3:40 – 6:30 | Script: dừng service, Retry/DLQ/bù trừ, khởi động lại | Huy | 7, 8, 9 |

Phân công theo phần code mỗi người viết:

- **TV1 (Nguyễn Duy Thắng):** User, Driver, Gateway, Eureka, web.
- **TV2:** Trip, Matching.
- **Huy:** Payment, Notification.

**Nếu chỉ được 5 phút:** bỏ phần web (0:30 – 2:00) và nói chậm hơn ở kịch bản 1–5 của script. Script đã phủ đủ 9 kịch bản.

---

## Chuẩn bị (xong trước khi tới lượt nhóm)

Demo 6 phút không có thời gian đăng nhập hay gõ địa chỉ. Mọi thứ dưới đây phải sẵn sàng trên màn hình trước khi bắt đầu.

1. **Khởi động hệ thống** (trước giờ demo 30 phút), tại thư mục gốc repo:

   ```powershell
   docker compose -f deploy/docker-compose.yml --env-file .env --profile scale up --build -d --wait
   npm ci --prefix trip-service
   npm --prefix frontend run dev
   ```

   Chờ đủ 17 container `healthy`, sau đó thêm khoảng 30 giây để các service đăng ký với Eureka.

2. **Tập dượt một lần** bằng `node scripts/demo-walkthrough.js --auto`. Thấy dòng "ĐẠT CẢ 9 KỊCH BẢN" là được. Lần chạy thử ngày 27/11 đạt 9/9 trong 2 phút 23 giây.

3. **Tắt tài xế ảo** nếu `simulate-drivers.js` đang chạy (bấm Ctrl+C). Nếu để chạy, Matching có thể ghép khách với tài xế ảo, mà tài xế ảo thì không bấm nhận cuốc.

4. **Mở sẵn 4 cửa sổ hoặc tab** theo thứ tự trình chiếu:

   | # | Cửa sổ | Trạng thái sẵn |
   | --- | --- | --- |
   | 1 | Eureka http://localhost:8761 | Đã tải trang |
   | 2 | Web, cửa sổ ẩn danh: `driver1@ridehail.com` | Đã bấm **Bật nhận cuốc** |
   | 3 | Web, cửa sổ thường: `passenger1@ridehail.com` | Đã chọn điểm đón cạnh vị trí tài xế và điểm đến; đã thấy giá và 3 tuyến; **chưa bấm Đặt xe** |
   | 4 | Terminal tại thư mục gốc repo | Đã gõ sẵn `node scripts/demo-walkthrough.js`, chưa Enter |

   Mật khẩu của các tài khoản: `Password@123`. Nên xếp cửa sổ 2 và 3 cạnh nhau trên cùng một màn hình.

5. **RabbitMQ Management** http://localhost:15672 (`guest`/`guest`), tab *Queues*: mở sẵn ở tab bên cạnh, chỉ dùng nếu thầy hỏi.

6. **Hạn mức Google Routes** chỉ đủ cho khoảng 15–25 lần đặt trên web mỗi ngày, hồi lại lúc 15:00. Vì vậy:
   - Hôm demo chỉ đặt thử trên web 1–2 lần.
   - Nếu web báo "trip-service trả về lỗi", xóa `GOOGLE_ROUTES_API_KEY` trong `.env` rồi chạy `docker compose -f deploy/docker-compose.yml --env-file .env up -d --no-deps trip_service`. Giá sẽ tính theo đường chim bay, luồng đặt xe vẫn chạy đủ, nhưng không có 3 tuyến.

---

## 0:00 – 0:30 · Kiến trúc (TV1)

Màn hình: Eureka.

> Hệ thống gồm 6 microservice nghiệp vụ: User, Driver, Trip, Matching, Payment, Notification. Driver chạy 2 instance. Mỗi service có database PostgreSQL riêng.
>
> Các service gọi nhau đồng bộ bằng REST qua API Gateway, Gateway tìm service qua Eureka. Giao tiếp bất đồng bộ đi qua RabbitMQ. Redis lưu vị trí tài xế.

## 0:30 – 2:00 · Một chuyến đi trên web (TV1)

Màn hình: cửa sổ khách (3) và cửa sổ tài xế (2) cạnh nhau.

| Giây | Thao tác | Câu nói |
| --- | --- | --- |
| 0:30 | Chỉ vào cửa sổ tài xế đang trực tuyến | "Tài xế đã bật nhận cuốc: trạng thái AVAILABLE, vị trí GPS lưu trong Redis GEO." *(KB2)* |
| 0:40 | Chỉ vào giá và 3 tuyến đường bên khách | "Giá do server tính theo quãng đường thật, giờ cao điểm và thời tiết, rồi khóa theo mã báo giá. Client không sửa được giá." |
| 0:55 | Bấm **Đặt xe** | "Khách gửi yêu cầu đặt xe." *(KB3)* |
| 1:05 | Cửa sổ tài xế hiện cuốc mới | "Matching tìm tài xế gần nhất và giữ tài xế này; tài xế có 60 giây để trả lời." *(KB4)* |
| 1:15 | Tài xế bấm **Nhận cuốc** | "Tài xế nhận chuyến và được dẫn đường." *(KB5)* |
| 1:30 | Bấm **Đã đón khách**, rồi **Hoàn thành chuyến** | "Hoàn thành chuyến thì Payment thu tiền, Trip xác nhận, Notification báo cho khách." |
| 1:45 | Bên khách mở chuông thông báo | "Phía sau mấy lần bấm này là một Saga đi qua 5 service. Bây giờ bạn TV2 chạy script để xem từng bước của Saga đó và các tình huống lỗi." |

## 2:00 – 6:30 · Script 9 kịch bản (TV2, rồi Huy)

Bấm Enter ở terminal. Sau mỗi kịch bản, script dừng chờ Enter. Mỗi kịch bản in `✔` cho từng điểm kiểm tra.

### 2:00 – 2:50 · Kịch bản 1–5 (TV2)

Bấm Enter liên tục, mỗi kịch bản chỉ nói một câu. Cả 5 kịch bản chạy hết khoảng 26 giây.

- **KB1:** "Đủ 7 service đã đăng ký Eureka. Gateway gắn Correlation ID cho mỗi request."
- **KB2:** "Tài xế AVAILABLE và tìm thấy được qua Redis GEO."
- **KB3:** "Event `trip.requested` được ghi vào outbox cùng transaction với chuyến. Payment khóa tiền cước trong ngân hàng ảo."
- **KB4:** "Matching ghép đúng tài xế gần nhất trong vài mili giây. Tài xế chuyển RESERVED."
- **KB5:** "Thanh toán SUCCESS đúng số tiền đã báo giá, khách nhận thông báo."

### 2:50 – 3:40 · Kịch bản 6: hai khách cùng giữ một tài xế (TV2)

Kịch bản này đề nhấn mạnh. Bấm Enter, chạy mất 2 giây, sau đó chỉ vào hai dòng `HTTP 200` và `HTTP 409`.

> Hai yêu cầu giữ cùng một tài xế được gửi đồng thời tới hai instance Driver khác nhau. Đúng một yêu cầu thắng, yêu cầu kia nhận 409.
>
> Khóa trong bộ nhớ không dùng được, vì hai instance là hai tiến trình riêng. Nên việc giữ tài xế là một câu `UPDATE ... WHERE status = 'AVAILABLE'` nguyên tử trên database của Driver: chỉ một transaction cập nhật được dòng đó.
>
> Bên thua thì Matching chọn tài xế khác. Một tài xế không bao giờ được gán cho hai chuyến.

### 3:40 – 4:30 · Kịch bản 7: dừng service giữa luồng (Huy)

Bấm Enter. Script tự chạy `docker compose stop notification_service` rồi cho tài xế hoàn thành chuyến. Chạy mất khoảng 17 giây.

> Notification đã bị dừng, nhưng chuyến vẫn thanh toán xong và CONFIRMED: Notification chết không chặn Saga.
>
> Thông báo không mất. Nó nằm trong queue RabbitMQ, có message đang chờ và 0 consumer.

### 4:30 – 5:20 · Kịch bản 8: Retry, DLQ và bù trừ (Huy)

Bấm Enter. Chạy mất khoảng 13 giây.

> Em bật lỗi giả lập cho cổng thanh toán. Payment thử lại 3 lần, giãn cách 1 giây rồi 2 giây. Hết lượt thì message vào Dead-Letter Queue, chuyến vẫn chờ thanh toán chứ không mất. Sửa lỗi xong thì replay DLQ, chuyến CONFIRMED.
>
> Phần bù trừ của Saga: khách đặt chuyến đắt hơn số dư. Payment từ chối khóa tiền, Trip chuyển FAILED, không giữ tài xế nào và không trừ tiền của khách.

### 5:20 – 6:30 · Kịch bản 9: khởi động lại, xử lý message tồn (Huy)

Bấm Enter. Kịch bản này chạy khoảng 80 giây, vì phải chờ Notification khởi động lại. Nói trong lúc chờ:

> Có 5 message đang tồn trong queue. Bây giờ Notification được khởi động lại.
>
> Queue là durable, message là persistent, và consumer chỉ ack sau khi xử lý xong. Vì vậy service dừng không làm mất message, chạy lại thì xử lý tiếp.

Khi script in thông báo của khách B, nói tiếp:

> Khách B nhận được thông báo của chuyến bị gián đoạn ở kịch bản 7.
>
> Cuối cùng, chống trùng: em gửi lại đúng event `trip.completed` cũ, cùng `eventId`. Payment tra bảng `processed_events` và bỏ qua, nên chuyến vẫn chỉ có 1 payment và khách không bị trừ tiền hai lần.

Màn hình kết thúc ở bảng **"ĐẠT CẢ 9 KỊCH BẢN"**.

---

## Phụ lục — dùng khi vấn đáp

### Bằng chứng cho các yêu cầu kỹ thuật bắt buộc (7.3)

| Yêu cầu | Ở đâu | Đã thấy ở |
| --- | --- | --- |
| REST | Client → Gateway → service; Matching → Driver `/internal/drivers/{id}/reserve` | Mọi bước |
| Message Queue | RabbitMQ, exchange `rideflow.events`, mỗi consumer một queue | KB7, KB9 |
| Event ID / Idempotency Key | `eventId` trong mỗi event, bảng `processed_events`; giữ tài xế theo `reservationId` | KB9 |
| Retry | Payment retry 3 lần có backoff; outbox của Trip publish lại tới khi broker xác nhận | KB8 |
| Deduplication | `processed_events` ở Payment và Notification | KB9 |
| DLQ | `payment-service.trip.completed.dlq` + API replay | KB8 |
| Correlation ID | Gateway sinh `X-Correlation-ID`, truyền qua header và envelope của event | Mỗi kịch bản in lệnh tra log theo ID này |
| Saga / bù trừ | Choreography: Trip → Payment (khóa tiền) → Matching → Driver → Payment (thu tiền) → Notification | KB8; xem [saga.md](saga.md) |

**Bảo mật (4.5):**

- JWT kèm blacklist khi đăng xuất; phân quyền theo vai trò PASSENGER/DRIVER.
- Gateway chặn `/internal/**` và header `X-User-Id` giả mạo.
- Giới hạn tần suất request bằng Redis.
- Mật khẩu lưu bằng BCrypt; secret nằm trong `.env`, không đưa lên Git.
- Cách chứng minh: `/console/scenarios` có sẵn các mục để chạy.

**Tính năng nâng cao (7.5):**

- API Gateway + Eureka, Driver chạy 2 instance.
- Circuit breaker: xem trạng thái ở `/console`, hoặc chạy `node scripts/check-circuit-breaker.js`.
- Outbox.
- Giá động; xem [dynamic-pricing.md](dynamic-pricing.md).
- Redis GEO.
- Grafana/Zipkin: bật bằng `--profile observability`.

### Câu hỏi thường gặp

- **Sao không dùng Redis lock để giữ tài xế?**
  Database của Driver là nguồn sự thật duy nhất. Một câu `UPDATE` có điều kiện đã nguyên tử, không cần thêm hạ tầng, và không có rủi ro khóa hết hạn giữa chừng.

- **Mô hình nhất quán là gì?**
  - Trạng thái tài xế: nhất quán mạnh, vì chỉ có một nguồn là `driver_db`.
  - Giữa các service: nhất quán cuối cùng, thông qua event và Saga.

- **Service chết thì message có mất không?**
  - Phía gửi dùng outbox: event nằm trong database cùng transaction, publisher gửi lại tới khi broker xác nhận.
  - Phía nhận: queue durable, consumer ack sau khi xử lý xong.

- **Message trùng hoặc đến sai thứ tự?**
  - Trùng: chặn bằng `eventId` trong `processed_events`.
  - Sai thứ tự: Trip chỉ chấp nhận chuyển trạng thái hợp lệ. Event không hợp lệ bị từ chối và đưa vào DLQ, trạng thái chuyến không bị hỏng.

- **Phát hiện service chết bằng cách nào?**
  - Eureka dùng heartbeat và lease.
  - Docker có healthcheck.
  - Circuit breaker ở Gateway mở khi tỷ lệ lỗi từ 50% trở lên.
  - Tài xế không gửi GPS quá 300 giây thì không còn được ghép.

- **Tài xế không trả lời thì sao?**
  Việc giữ tài xế là một lease 60 giây. Hết hạn thì Driver tự nhả, Trip đưa chuyến về MATCHING và Matching ghép người khác. Hết tài xế thì chuyến chuyển FAILED và tiền được mở khóa (bù trừ).

### Sự cố khi demo

| Triệu chứng | Xử lý |
| --- | --- |
| Gateway trả 503 ngay sau khi khởi động | Chờ 30 giây để service đăng ký Eureka |
| Web báo "trip-service trả về lỗi" | Hết hạn mức Google Routes: xem mục 6 của phần Chuẩn bị, hoặc bỏ phần web và chạy thẳng script |
| Khách không được ghép với `driver1` | Tài xế ảo còn online, hoặc điểm đón cách tài xế quá 5 km |
| KB6 chỉ chạy trên 1 instance | Thiếu `--profile scale` khi khởi động |
| Script lỗi giữa chừng | Chạy lại `node scripts/demo-walkthrough.js`. Script tự dọn khi thoát, mỗi lần chạy tạo dữ liệu mới |
