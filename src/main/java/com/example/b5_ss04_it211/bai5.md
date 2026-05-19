# Phần 1 – Thiết kế API Spec

| Method | Endpoint | Mô tả | Request Body / Param | Response |
|---|---|---|---|---|
| GET | `/api/v1/trips` | Lấy danh sách tất cả chuyến xe | Không có | Danh sách chuyến xe |
| GET | `/api/v1/trips/{tripId}` | Lấy chi tiết chuyến xe theo ID | `tripId` (`@PathVariable`) | Thông tin chuyến xe |
| GET | `/api/v1/trips/search?from=HaNoi&to=HCM` | Tìm chuyến xe theo tuyến đường | `from`, `to` (`@RequestParam`) | Danh sách chuyến xe phù hợp |
| POST | `/api/v1/trips/{tripId}/tickets` | Đặt vé mới cho chuyến xe | Thông tin hành khách | Vé đã tạo |
| DELETE | `/api/v1/tickets/{ticketId}` | Hủy vé đã đặt | `ticketId` (`@PathVariable`) | Thông báo hủy thành công |
| PUT | `/api/v1/tickets/{ticketId}` | Cập nhật thông tin hành khách | Họ tên, số điện thoại | Vé sau khi cập nhật |

---

# Phần 2 – Giải thích thiết kế

## 1. GET `/api/v1/trips`
Dùng `GET` vì chỉ lấy dữ liệu, không thay đổi dữ liệu trên server.

---

## 2. GET `/api/v1/trips/{tripId}`
Dùng `GET` + `@PathVariable` vì `tripId` là định danh của một chuyến xe cụ thể.

---

## 3. GET `/api/v1/trips/search`
Dùng `GET` + `@RequestParam` vì đây là chức năng tìm kiếm/lọc dữ liệu.

Ví dụ:

```http
/api/v1/trips/search?from=HaNoi&to=HCM
```

---

## 4. POST `/api/v1/trips/{tripId}/tickets`
Dùng `POST` vì đang tạo mới vé đặt xe.

Phân vân giữa `POST` và `PUT`, nhưng chọn `POST` vì:
- Server tự sinh `ticketId`
- Client không biết trước ID vé

---

## 5. DELETE `/api/v1/tickets/{ticketId}`
Dùng `DELETE` vì chức năng là xóa/hủy vé.

---

## 6. PUT `/api/v1/tickets/{ticketId}`
Dùng `PUT` vì cập nhật thông tin của vé đã tồn tại.