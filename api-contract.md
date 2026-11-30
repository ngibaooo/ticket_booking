# API CONTRACT – TICKET BOOKING SYSTEM

## 1. Tổng quan

Hệ thống sử dụng RESTful API để trao đổi dữ liệu giữa Frontend và Backend.

| Thành phần | Quy ước |
|---|---|
| Kiến trúc | RESTful API |
| Protocol | HTTP trong môi trường triển khai hiện tại |
| Data format | JSON (trừ API trả ảnh QR) |
| API prefix | `/api/v1` |
| Authentication | JWT Bearer Token |
| Database | PostgreSQL |
| Cache / temporary seat hold | Redis |

### 1.1. Authentication

Các API yêu cầu xác thực sử dụng Header:

```http
Authorization: Bearer <access_token>
```

### 1.2. Response format

Các API thành công trả trực tiếp DTO, danh sách hoặc đối tượng phân trang `Page` của Spring Data. Source hiện tại **không** bọc mọi response trong cấu trúc `{ "success": true, "message": "...", "data": ... }`.

Ví dụ response đăng nhập:

```json
{
  "accessToken": "<jwt_token>",
  "tokenType": "Bearer",
  "user": {
    "id": 1,
    "fullName": "Nguyen Van A",
    "email": "user@example.com",
    "phone": "0901234567",
    "role": "CUSTOMER",
    "status": "ACTIVE",
    "createdAt": "2026-11-15T10:00:00"
  }
}
```

Một số API trả `204 No Content` nên không có response body, ví dụ giữ ghế, giải phóng ghế và cập nhật giá ghế sự kiện.

### 1.3. HTTP Status Code

| Status Code | Ý nghĩa / trường hợp |
|---|---|
| 200 | OK – Truy vấn hoặc cập nhật thành công |
| 201 | Created – Đăng ký, tạo sự kiện, tạo ghế hoặc xác nhận booking thành công |
| 204 | No Content – Thao tác thành công nhưng không trả body |
| 400 | Bad Request – Request không hợp lệ hoặc vi phạm validation/nghiệp vụ được ánh xạ thành 400 |
| 401 | Unauthorized – Chưa xác thực hoặc thông tin đăng nhập không hợp lệ |
| 403 | Forbidden – Không có quyền truy cập |
| 404 | Not Found – Không tìm thấy tài nguyên |
| 409 | Conflict – Xung đột dữ liệu hoặc nghiệp vụ |
| 500 | Internal Server Error – Lỗi hệ thống không được xử lý cụ thể |

Lưu ý: source hiện tại không định nghĩa luồng xử lý HTTP `422` riêng trong `GlobalExceptionHandler`.

### 1.4. Error response

Các exception do `GlobalExceptionHandler` xử lý có cấu trúc:

```json
{
  "timestamp": "2026-11-15T10:00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/v1/bookings/1/hold-seats",
  "validationErrors": {
    "eventSeatIds": "Seat list must not be empty"
  }
}
```

`validationErrors` có thể là `null` nếu lỗi không phải validation. Lỗi xác thực/phân quyền ở Spring Security được xử lý tại Security Filter Chain.

---

## 2. Authentication API

| Method | Endpoint | Quyền | Chức năng |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Public | Đăng ký tài khoản |
| POST | `/api/v1/auth/login` | Public | Đăng nhập |
| GET | `/api/v1/auth/me` | CUSTOMER / ADMIN | Lấy thông tin người dùng hiện tại |

### Register – POST `/api/v1/auth/register`

Request:

```json
{
  "fullName": "Nguyen Van A",
  "email": "user@example.com",
  "password": "Password123",
  "phone": "0901234567"
}
```

Response: `201 Created`, trả trực tiếp `UserResponse` (không bao gồm password).

Các validation chính:
- `fullName`: bắt buộc, tối đa 100 ký tự.
- `email`: bắt buộc, đúng định dạng email, tối đa 150 ký tự.
- `password`: bắt buộc, từ 8 đến 72 ký tự.
- `phone`: không bắt buộc, tối đa 20 ký tự.

Tài khoản đăng ký mới được gán role `CUSTOMER`.

### Login – POST `/api/v1/auth/login`

Request:

```json
{
  "email": "user@example.com",
  "password": "Password123"
}
```

Response: `200 OK`, trả `LoginResponse` gồm `accessToken`, `tokenType`, `user`. DTO hiện tại không có trường `expiresIn`.

### Get Current User – GET `/api/v1/auth/me`

Yêu cầu JWT. Trả thông tin tài khoản hiện tại dưới dạng `UserResponse`.

---

## 3. User API

| Method | Endpoint | Quyền | Chức năng |
|---|---|---|---|
| PUT | `/api/v1/users/me` | CUSTOMER / ADMIN | Cập nhật thông tin cá nhân |
| GET | `/api/v1/admin/users` | ADMIN | Xem danh sách người dùng |
| PUT | `/api/v1/admin/users/{id}/status` | ADMIN | Cập nhật trạng thái tài khoản |

**Không có** `GET /api/v1/users/me` trong source hiện tại. Để lấy thông tin người dùng hiện tại, sử dụng `GET /api/v1/auth/me`.

### Update Profile – PUT `/api/v1/users/me`

Request:

```json
{
  "fullName": "Nguyen Van B",
  "phone": "0912345678"
}
```

Các trường được cập nhật theo `UpdateUserRequest`. `phone`, nếu có, phải gồm đúng 10 chữ số và bắt đầu bằng `0`.

### Get Users – GET `/api/v1/admin/users`

Hỗ trợ phân trang theo `Pageable` của Spring Data. Mặc định:
- `page = 0`
- `size = 10`
- `sort = createdAt,desc`

Ví dụ:

```http
GET /api/v1/admin/users?page=0&size=10&sort=createdAt,desc
```

### Update User Status – PUT `/api/v1/admin/users/{id}/status`

Request:

```json
{
  "status": "LOCKED"
}
```

Giá trị hợp lệ theo enum: `ACTIVE`, `INACTIVE`, `LOCKED`.

---

## 4. Event API

| Method | Endpoint | Quyền | Chức năng |
|---|---|---|---|
| GET | `/api/v1/events` | Public | Lấy danh sách sự kiện |
| GET | `/api/v1/events/{id}` | Public | Xem chi tiết sự kiện |
| GET | `/api/v1/events/{eventId}/seats` | Public | Xem sơ đồ và trạng thái ghế |
| GET | `/api/v1/admin/events` | ADMIN | Admin lấy danh sách sự kiện |
| GET | `/api/v1/admin/events/{id}` | ADMIN | Admin xem chi tiết sự kiện |
| POST | `/api/v1/admin/events` | ADMIN | Tạo sự kiện |
| PATCH | `/api/v1/admin/events/{id}` | ADMIN | Cập nhật thông tin sự kiện |
| PATCH | `/api/v1/admin/events/{id}/status` | ADMIN | Cập nhật trạng thái sự kiện |
| GET | `/api/v1/admin/events/{eventId}/seats/prices` | ADMIN | Xem giá ghế theo hạng |
| PUT | `/api/v1/admin/events/{eventId}/seats/prices` | ADMIN | Thiết lập giá ghế của sự kiện |

### List Events – GET `/api/v1/events`

Các query parameter được hỗ trợ:

| Parameter | Mặc định | Mô tả |
|---|---|---|
| `keyword` | Không có | Tìm theo tên sự kiện |
| `status` | Không có | Lọc theo `EventStatus` |
| `venueId` | Không có | Lọc theo địa điểm |
| `page` | `0` | Trang bắt đầu từ 0 |
| `size` | `10` | Số phần tử mỗi trang, tối đa 100 |
| `sortBy` | `startTime` | `startTime`, `createdAt` hoặc `eventName` |
| `direction` | `ASC` | `ASC` hoặc `DESC` |

Ví dụ:

```http
GET /api/v1/events?keyword=Music&page=0&size=10&sortBy=startTime&direction=ASC
```

### Create Event – POST `/api/v1/admin/events`

Request:

```json
{
  "venueId": 1,
  "eventName": "Music Festival 2026",
  "description": "Annual music festival",
  "startTime": "2026-12-20T19:00:00",
  "endTime": "2026-12-20T22:00:00",
  "saleStartTime": "2026-12-01T08:00:00",
  "saleEndTime": "2026-12-19T23:00:00",
  "bannerUrl": "https://example.com/banner.jpg",
  "seatPrices": {
    "standardPrice": 750000,
    "vipPrice": 1200000
  }
}
```

Response: `201 Created`, trả trực tiếp `EventResponse`.

Sự kiện mới mặc định có trạng thái `DRAFT`. Backend tạo danh sách `EVENT_SEATS` từ các ghế đang hoạt động thuộc địa điểm tổ chức.

### Update Event – PATCH `/api/v1/admin/events/{id}`

Cập nhật một phần thông tin sự kiện. Các trường trong `UpdateEventRequest` có thể được bỏ qua nếu không cần thay đổi.

### Update Event Status – PATCH `/api/v1/admin/events/{id}/status`

Request:

```json
{
  "status": "UPCOMING"
}
```

Các chuyển trạng thái được hỗ trợ:
- `DRAFT` → `UPCOMING`
- `UPCOMING` → `OPEN`
- `OPEN` → `CLOSED`
- `CLOSED` → `COMPLETED`

Không hỗ trợ chuyển trạng thái từ `COMPLETED` hoặc `CANCELLED`; source hiện tại cũng không có chuyển trạng thái admin sang `CANCELLED`.

Khi chuyển sang `OPEN`, Backend kiểm tra thời gian bán vé. Khi chuyển sang `COMPLETED`, Backend kiểm tra thời gian kết thúc sự kiện.

### Get Event Seat Prices – GET `/api/v1/admin/events/{eventId}/seats/prices`

Response:

```json
{
  "standardPrice": 750000,
  "vipPrice": 1200000
}
```

### Update Event Seat Prices – PUT `/api/v1/admin/events/{eventId}/seats/prices`

Request:

```json
{
  "standardPrice": 750000,
  "vipPrice": 1200000
}
```

Response: `204 No Content`.

### Event Seats – GET `/api/v1/events/{eventId}/seats`

Response được ánh xạ từ `EventSeatsResponse`:

```json
{
  "eventId": 1,
  "eventName": "Music Festival 2026",
  "seats": [
    {
      "id": 101,
      "seatId": 1,
      "seatNumber": "A01",
      "rowName": "A",
      "seatType": "STANDARD",
      "positionX": 1,
      "positionY": 1,
      "price": 150000,
      "status": "AVAILABLE",
      "isActive": true,
      "isHeld": false
    }
  ]
}
```

Lưu ý:
- `id` là ID của `EVENT_SEATS` (eventSeatId), còn `seatId` là ID ghế vật lý trong `SEATS`.
- `status` trong PostgreSQL chỉ có `AVAILABLE` hoặc `BOOKED`.
- `isHeld` là thông tin giữ ghế tạm thời được kiểm tra từ Redis. Không có trạng thái `HELD` trong enum `EventSeatStatus`.

---

## 5. Booking API

| Method | Endpoint | Quyền | Chức năng |
|---|---|---|---|
| POST | `/api/v1/bookings/{eventId}/hold-seats` | CUSTOMER | Giữ ghế |
| DELETE | `/api/v1/bookings/{eventId}/hold-seats` | CUSTOMER | Giải phóng ghế đang giữ |
| GET | `/api/v1/bookings/hold-seats?eventId={eventId}` | CUSTOMER | Lấy danh sách ID ghế đang giữ |
| POST | `/api/v1/bookings/{eventId}/confirm-booking` | CUSTOMER | Xác nhận đặt vé |
| GET | `/api/v1/bookings` | CUSTOMER | Xem lịch sử đơn của mình |
| GET | `/api/v1/bookings/{id}` | CUSTOMER | Xem chi tiết đơn của mình |
| PUT | `/api/v1/bookings/{id}/cancel` | CUSTOMER | Hủy đơn đặt vé |
| GET | `/api/v1/admin/bookings` | ADMIN | Xem danh sách đơn đặt vé |
| GET | `/api/v1/admin/bookings/{id}` | ADMIN | Xem chi tiết đơn đặt vé |

### Hold Seats – POST `/api/v1/bookings/{eventId}/hold-seats`

Request:

```json
{
  "eventSeatIds": [101, 102, 103]
}
```

Quy tắc request:
- `eventSeatIds` không được rỗng.
- Tối đa 10 ghế trong một request.
- Mỗi ID phải khác `null` và lớn hơn 0.

Response: `204 No Content` (không có response body).

Redis quản lý trạng thái giữ ghế tạm thời với TTL 300 giây (5 phút).

### Get My Held Seats – GET `/api/v1/bookings/hold-seats?eventId={eventId}`

Ví dụ:

```http
GET /api/v1/bookings/hold-seats?eventId=1
```

Response là tập ID `EVENT_SEATS` mà người dùng hiện tại đang giữ, ví dụ:

```json
[101, 102, 103]
```

Nếu không có ghế đang giữ, tập kết quả rỗng.

### Release Held Seats – DELETE `/api/v1/bookings/{eventId}/hold-seats`

Request:

```json
{
  "eventSeatIds": [101, 102]
}
```

Response: `204 No Content`.

Backend chỉ giải phóng các Redis hold thuộc đúng người dùng đang xác thực.

### Confirm Booking – POST `/api/v1/bookings/{eventId}/confirm-booking`

Request:

```json
{
  "eventSeatIds": [101, 102, 103]
}
```

Response: `201 Created`, trả trực tiếp `BookingResponse`, gồm thông tin booking và danh sách tickets:

```json
{
  "id": 501,
  "bookingCode": "BK-EXAMPLE",
  "userId": 1,
  "eventId": 1,
  "eventName": "Music Festival 2026",
  "totalAmount": 450000,
  "status": "CONFIRMED",
  "createdAt": "2026-11-15T10:00:00",
  "tickets": [
    {
      "id": 1001,
      "bookingDetailId": 2001,
      "ticketCode": "TK-EXAMPLE",
      "eventSeatId": 101,
      "seatNumber": "A01",
      "price": 150000,
      "status": "VALID",
      "issuedAt": "2026-11-15T10:00:00",
      "usedAt": null
    }
  ]
}
```

Backend xác minh quyền giữ ghế, sau đó ghi Booking, BookingDetails và Tickets trong PostgreSQL transaction. Giá và tổng tiền được Backend tính từ dữ liệu trong cơ sở dữ liệu.

### Get My Bookings – GET `/api/v1/bookings`

Trả về `Page<BookingHistoryResponse>`. Hỗ trợ tham số phân trang của Spring Data `Pageable`; mặc định `size = 10`, sắp xếp `createdAt` giảm dần.

Ví dụ:

```http
GET /api/v1/bookings?page=0&size=10&sort=createdAt,desc
```

### Get Booking Detail – GET `/api/v1/bookings/{id}`

Chỉ trả về booking thuộc người dùng đang đăng nhập. Trả trực tiếp `BookingResponse`.

### Cancel Booking – PUT `/api/v1/bookings/{id}/cancel`

Không cần Request Body. Trả về `BookingResponse` sau khi hủy thành công.

Khi hủy đơn hợp lệ:
- Booking chuyển từ `CONFIRMED` sang `CANCELLED`.
- Ticket chưa sử dụng chuyển từ `VALID` sang `VOID`.
- EventSeat tương ứng được chuyển từ `BOOKED` sang `AVAILABLE`.

Không cho phép hủy booking đã có vé được sử dụng theo quy tắc nghiệp vụ.

### Admin Booking APIs

`GET /api/v1/admin/bookings` hỗ trợ `page` (mặc định 0) và `size` (mặc định 10), trả `Page<BookingHistoryResponse>`.

`GET /api/v1/admin/bookings/{id}` trả chi tiết booking dưới dạng `BookingResponse`.

---

## 6. Ticket API

| Method | Endpoint | Quyền | Chức năng |
|---|---|---|---|
| GET | `/api/v1/tickets` | CUSTOMER | Xem danh sách vé của mình |
| GET | `/api/v1/tickets/{id}` | CUSTOMER | Xem chi tiết vé của mình |
| GET | `/api/v1/tickets/{id}/qr` | CUSTOMER | Lấy ảnh QR của vé |
| POST | `/api/v1/admin/tickets/validate` | ADMIN | Kiểm tra và xác nhận sử dụng vé |

### Get My Tickets – GET `/api/v1/tickets`

Trả về `Page<TicketResponse>`. Tham số:
- `page`: mặc định `0`.
- `size`: mặc định `10`.

Danh sách vé được sắp xếp theo `issuedAt` giảm dần.

### Get Ticket QR – GET `/api/v1/tickets/{id}/qr`

Backend tạo mã QR từ `ticketCode` bằng thư viện ZXing.

Response:
```http
Content-Type: image/png
```

Body là dữ liệu ảnh PNG, không phải JSON.

### Validate Ticket – POST `/api/v1/admin/tickets/validate`

Request:

```json
{
  "ticketCode": "TK-EXAMPLE"
}
```

Controller trả `TicketResponse`. Backend kiểm tra vé và cập nhật trạng thái vé hợp lệ sang `USED`, ghi nhận thời điểm sử dụng. Vé `USED` hoặc `VOID` không được sử dụng lại.

---

## 7. Venue API

| Method | Endpoint | Quyền | Chức năng |
|---|---|---|---|
| GET | `/api/v1/venues` | Public | Lấy danh sách địa điểm |
| GET | `/api/v1/venues/{id}` | Public | Xem chi tiết địa điểm |
| GET | `/api/v1/admin/venues` | ADMIN | Xem danh sách địa điểm |
| POST | `/api/v1/admin/venues` | ADMIN | Tạo địa điểm |
| PUT | `/api/v1/admin/venues/{id}` | ADMIN | Cập nhật địa điểm |
| GET | `/api/v1/admin/venues/{venueId}/seats` | ADMIN | Xem danh sách ghế vật lý |
| POST | `/api/v1/admin/venues/{venueId}/seats` | ADMIN | Thêm ghế vật lý |
| PUT | `/api/v1/admin/venues/{venueId}/seats/{seatId}` | ADMIN | Cập nhật ghế vật lý |
| DELETE | `/api/v1/admin/venues/{venueId}/seats/{seatId}` | ADMIN | Xóa/vô hiệu hóa ghế vật lý |

### Create Venue – POST `/api/v1/admin/venues`

Request:

```json
{
  "venueName": "City Stadium",
  "address": "Ho Chi Minh City",
  "description": "Large event venue",
  "capacity": 1000
}
```

### Create Seat – POST `/api/v1/admin/venues/{venueId}/seats`

Request:

```json
{
  "seatNumber": "A01",
  "rowName": "A",
  "seatType": "STANDARD",
  "positionX": 1,
  "positionY": 1
}
```

Response: `201 Created`, trả `SeatResponse`.

### Delete Seat – DELETE `/api/v1/admin/venues/{venueId}/seats/{seatId}`

Response: `204 No Content`.

Ghế chỉ được xóa khi chưa được sử dụng trong sự kiện; nếu đã được sử dụng, nghiệp vụ chuyển ghế sang `isActive = false`.

### Venue Detail – GET `/api/v1/venues/{id}`

Trả `VenueDetailResponse`, bao gồm thông tin địa điểm, danh sách ghế và danh sách sự kiện theo DTO hiện tại.

---

## 8. Quy tắc nghiệp vụ và phân quyền chung

### 8.1. Phân quyền

| Vai trò | Quyền |
|---|---|
| Guest | Xem danh sách/chi tiết sự kiện, sơ đồ ghế và địa điểm công khai |
| CUSTOMER | Các quyền của Guest, giữ ghế, đặt vé, xem/hủy đơn và xem vé của bản thân |
| ADMIN | Quản lý người dùng, địa điểm, ghế, sự kiện, booking và xác thực vé |

Các API `/api/v1/admin/**` yêu cầu role `ADMIN`. Các API còn lại, ngoại trừ các endpoint public được cấu hình, yêu cầu xác thực.

### 8.2. Quy tắc dữ liệu

- Backend lấy User ID từ JWT, không tin tưởng User ID do Frontend gửi.
- Không trả về mật khẩu hoặc password hash.
- Giá vé và tổng tiền do Backend tính toán.
- Redis giữ ghế tạm thời trong 300 giây.
- PostgreSQL lưu trạng thái ghế `AVAILABLE` hoặc `BOOKED`; không lưu `HELD`.
- Trạng thái giữ tạm thời được phản ánh qua trường `isHeld` trong response sơ đồ ghế.
- Một EventSeat chỉ được đặt thành công một lần.
- Mỗi BookingDetail tương ứng với một Ticket.
- Mỗi Ticket có `ticketCode` duy nhất để tạo QR.
- Khi hủy Booking hợp lệ, các Ticket chưa sử dụng chuyển thành `VOID`.

### 8.3. Enum chính

| Domain | Giá trị |
|---|---|
| User role | `CUSTOMER`, `ADMIN` |
| User status | `ACTIVE`, `INACTIVE`, `LOCKED` |
| Venue status | `ACTIVE`, `INACTIVE` |
| Event | `DRAFT`, `UPCOMING`, `OPEN`, `CLOSED`, `COMPLETED`, `CANCELLED` |
| Event seat | `AVAILABLE`, `BOOKED` |
| Booking | `CONFIRMED`, `CANCELLED`, `COMPLETED` |
| Ticket | `VALID`, `USED`, `VOID` |
| Seat type | `STANDARD`, `VIP` |

### 8.4. Một số lỗi nghiệp vụ phổ biến

| Tình huống | HTTP Status dự kiến theo exception mapping |
|---|---|
| Dữ liệu request không hợp lệ | 400 |
| Không tìm thấy tài nguyên | 404 |
| Email đã tồn tại / xung đột nghiệp vụ | 409 |
| Sai thông tin đăng nhập | 401 |
| Không có quyền truy cập | 403 |
| Lỗi không mong đợi | 500 |

HTTP status thực tế phụ thuộc exception được ném ra trong từng luồng service và cấu hình Spring Security.

---

## 9. Ghi chú đồng bộ Frontend – Backend

- `eventSeatId` được gửi trong request Booking; trong response sơ đồ ghế, ID này được serialize với tên trường `id`, còn `seatId` là ID ghế vật lý.
- Hold và Confirm đều nhận `eventId` qua path variable, còn danh sách ghế nằm trong body `eventSeatIds`.
- Release Hold cũng nhận danh sách `eventSeatIds` trong body.
- API kiểm tra ghế đang giữ trả về tập ID (`Set<Long>`), không trả object `heldSeats`.
- API giữ ghế và giải phóng ghế trả `204 No Content`.
- API xác nhận booking trả `201 Created` và `BookingResponse`.
- API danh sách sử dụng kiểu phân trang Spring Data `Page`.

**Lưu ý:** Các JSON mẫu trong tài liệu nhằm minh họa cấu trúc DTO. Dữ liệu mẫu, mã booking và ticket là ví dụ; response thực tế phụ thuộc dữ liệu trong cơ sở dữ liệu.
