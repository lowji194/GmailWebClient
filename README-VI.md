[![🇺🇸 English](https://img.shields.io/badge/Language-English-1e293b?style=flat-square)](README.md)

# Ứng Dụng Đọc Gmail

Ứng dụng Google Apps Script để đọc email từ Gmail (hộp thư đến và spam) qua giao diện HTML hoặc API, hỗ trợ lọc email theo tiêu đề/người gửi.
<p align="center">
  <img src="docs/screenshots/gmail-inbox.png" alt="Hộp thư với dữ liệu mẫu" width="800" />
</p>

## Cấu trúc file
- **`Code.gs`**: Chứa logic backend (xử lý API, lấy email, lọc email).
- **`index.html`**: Giao diện HTML để hiển thị email, yêu cầu mã PIN để xác thực.

## Chức năng và biến toàn cục
### Biến toàn cục
- `PIN = "123456"`: Mã PIN để xác thực yêu cầu HTML và API.
- `PIN_EXPIRY_DAYS = 30`: Thời hạn PIN (ngày, hiện chưa sử dụng trong logic).
- `filterEnabled = false`: Kiểm soát việc lọc email. Nếu `true`, loại bỏ email có tiêu đề như "Khuyến mãi", "Bản tin" hoặc người gửi như "no-reply@example.com", "marketing@example.com".

## Hướng dẫn sử dụng API
### Yêu cầu POST
- **URL**: Lấy từ Google Apps Script sau khi deploy (ví dụ: `https://script.google.com/macros/s/.../exec`).
- **Phương thức**: POST
- **Body JSON**:
  ```json
  {
    "pin": "123456",
    "limit": 10,
    "type": "inbox"
  }
  ```
  - `pin`: Mã PIN (phải khớp với `PIN`).
  - `limit`: Số lượng email tối đa (mặc định 100).
  - `type`: `"inbox"` (hộp thư đến) hoặc `"spam"` (thư rác).

### Phản hồi
- **Thành công**:
  ```json
  {
    "success": true,
    "data": [
      {
        "id": "msg-id",
        "from": "Người Gửi <sender@example.com>",
        "subject": "Tiêu đề",
        "date": "27-07-2025, 09:32",
        "snippet": "Nội dung xem trước...",
        "isUnread": false,
        "html": "<p>Nội dung HTML</p>"
      }
    ]
  }
  ```
- **Lỗi**:
  ```json
  {
    "success": false,
    "error": "Mã PIN không đúng"
  }
  ```

### Kiểm tra API
Sử dụng `curl` hoặc Postman:
```bash
curl -X POST https://script.google.com/macros/s/.../exec \
-H "Content-Type: application/json" \
-d '{"pin":"123456","limit":10,"type":"inbox"}'
```

## Hướng dẫn deploy
1. **Tạo dự án Google Apps Script**:
   - Truy cập [script.google.com](https://script.google.com).
   - Tạo dự án mới, tải lên `Code.gs` và `index.html`.
2. **Triển khai**:
   - Nhấn **Deploy > New deployment > Web app**.
   - Cấu hình:
     - **Execute as**: Me (tài khoản của bạn).
     - **Who has access**: Anyone (hoặc Anyone, even anonymous để truy cập không cần đăng nhập).
   - Nhấn **Deploy**, sao chép URL web app.
3. **Kiểm tra**:
   - Truy cập URL để xem giao diện HTML.
   - Gửi yêu cầu POST đến URL để kiểm tra API.

---

## 📫 Liên hệ

- 🌐 **Website:** [theloi.io.vn](https://theloi.io.vn)
- 💬 **Telegram:** [@theloi194](https://t.me/theloi194)
- 📌 **Facebook:** [Lowji194](https://facebook.com/Lowji194)

---

## ☕ Nếu bạn thấy dự án này hữu ích, một ly cà phê từ bạn sẽ là động lực tuyệt vời để mình tiếp tục phát triển thêm!

<div align="center">
<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/header-dark.svg?lang=vi"><img src="https://theloi.io.vn/pay/embed/header-light.svg?lang=vi" alt="Ủng hộ phát triển mã nguồn mở" width="100%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=banh-mi"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/banh-mi-dark.svg?lang=vi"><img src="https://theloi.io.vn/pay/embed/banh-mi-light.svg?lang=vi" alt="Mời cái bánh mì – 10.000đ" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=ca-phe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/ca-phe-dark.svg?lang=vi"><img src="https://theloi.io.vn/pay/embed/ca-phe-light.svg?lang=vi" alt="Mời cốc cà phê – 25.000đ" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=pho"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/pho-dark.svg?lang=vi"><img src="https://theloi.io.vn/pay/embed/pho-light.svg?lang=vi" alt="Mời bát phở – 50.000đ" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=bua-an"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/bua-an-dark.svg?lang=vi"><img src="https://theloi.io.vn/pay/embed/bua-an-light.svg?lang=vi" alt="Mời bữa ăn ngon – 100.000đ" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=tuy-tam"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/tuy-tam-dark.svg?lang=vi"><img src="https://theloi.io.vn/pay/embed/tuy-tam-light.svg?lang=vi" alt="Ủng hộ tùy tâm" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/footer-dark.svg?lang=vi"><img src="https://theloi.io.vn/pay/embed/footer-light.svg?lang=vi" alt="VietQR, PayPal và USDT" width="100%"></picture></a>
</div>
