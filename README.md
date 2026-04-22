
# BÁO CÁO CÔNG VIỆC: TRIỂN KHAI HỆ THỐNG VPS & REVERSE PROXY

Báo cáo này chi tiết quá trình thiết lập máy chủ VPS, cài đặt CyberPanel, triển khai đa nền tảng (PHP & Python) và cấu hình điều hướng dữ liệu qua Reverse Proxy.

---

## 🔑 1. THÔNG TIN QUẢN TRỊ (Dành cho Leader)

| Thành phần | Thông tin chi tiết |
| :--- | :--- |
| **IP VPS** | `221.132.21.142` (SSH Port: 22) |
| **CyberPanel URL** | `https://221.132.21.142:8090` |
| **Tài khoản admin** | `admin` |
| **Mật khẩu admin** | `92SbmrWvb1QXCPJs` |
| **Domain WordPress** | `wp.diemly.vietnix.tech` |
| **Domain Laravel** | `laravel.diemly.vietnix.tech` |

---

## 🧠 2. PHÂN TÍCH HỆ THỐNG

Dự án sử dụng **OpenLiteSpeed (OLS)** làm Web Server chính. OLS không chỉ phục vụ các file tĩnh và PHP (WordPress/Laravel) mà còn đóng vai trò là một **Reverse Proxy**.

* **Cơ chế:** Khi người dùng truy cập vào domain chính, OLS phục vụ website Laravel. Tuy nhiên, khi đường dẫn bắt đầu bằng `/api/`, OLS sẽ "ủy quyền" (proxy) yêu cầu đó cho một ứng dụng Python chạy ngầm tại cổng `5000`. Điều này giúp hệ thống bảo mật hơn và dễ dàng mở rộng.

---

## 🚀 3. HƯỚNG DẪN TRIỂN KHAI CHI TIẾT

### Bước 1: Cài đặt Hạ tầng (CyberPanel)
1. Truy cập SSH: `ssh root@221.132.21.142`.
2. Chạy lệnh cài đặt tự động:
   ```bash
   sh <(curl [https://cyberpanel.net/install.sh](https://cyberpanel.net/install.sh) || wget -O - [https://cyberpanel.net/install.sh](https://cyberpanel.net/install.sh))
   ```
3. Lựa chọn: Cài đặt **OpenLiteSpeed** và **Local MySQL**.

### Bước 2: Triển khai Website PHP (WordPress & Laravel)
1. **WordPress:** Tạo website trên CyberPanel, upload code vào `public_html`. Import Database bằng lệnh Terminal để tối ưu tốc độ:
   ```bash
   mysql wp_wordpress < /home/wp.diemly.vietnix.tech/public_html/db_wp_vps.sql
   ```
2. **Laravel:** Tương tự như WP, nhưng cần trỏ **Document Root** vào thư mục `/public` để bảo mật framework:
   ```bash
   sed -i 's|public_html$|public_html/public|' /usr/local/lsws/conf/vhosts/laravel.diemly.vietnix.tech/vhost.conf
   systemctl restart lsws
   ```

### Bước 3: Xây dựng Backend Python (FastAPI)
1. Cài đặt thư viện trong môi trường ảo: `pip install fastapi uvicorn`.
2. Tạo file `main.py` với route xử lý `/api/`:
   ```python
   from fastapi import FastAPI
   app = FastAPI()
   @app.get("/api/")
   def read_api():
       return {"message": "Kết nối Proxy thành công vào FastAPI Port 5000!"}
   ```
3. Đảm bảo ứng dụng chạy ngầm bằng dịch vụ hệ thống (`systemctl`).

### Bước 4: Cấu hình Reverse Proxy trong OpenLiteSpeed
Đây là bước kết nối hạ tầng. Chỉnh sửa file vHost của domain Laravel:
`nano /usr/local/lsws/conf/vhosts/laravel.diemly.vietnix.tech/vhost.conf`

Thêm cấu hình sau vào đầu file:
```apache
# 1. Định nghĩa trạm trung chuyển (ExtProcessor)
extprocessor proxy_fastapi {
  type                    proxy
  address                 127.0.0.1:5000
  maxConns                100
}

# 2. Định tuyến đường dẫn /api/ vào trạm trung chuyển
context /api/ {
  type                    proxy
  handler                 proxy_fastapi
  allowBrowse             1
}
```

---

## ✅ 4. KIỂM TRA & NGHIỆM THU
Sử dụng lệnh `curl` hoặc truy cập trình duyệt để xác nhận luồng dữ liệu:

```bash
curl -i [https://laravel.diemly.vietnix.tech/api/](https://laravel.diemly.vietnix.tech/api/)
```
**Kết quả mong đợi:**
- HTTP Status: `200 OK`
- Server: `LiteSpeed`
- Body: `{"message": "Kết nối Proxy thành công..."}`

---
*Thực hiện bởi: Huỳnh Ngọc Diễm Ly*

### Giải thích phương pháp thực hiện
Trong tài liệu trên, mình đã hệ thống lại các lệnh quan trọng nhất mà bạn đã thực hiện thành công. 
1.  **Tính thực tế:** Thay vì hướng dẫn trên giao diện web (dễ lỗi), mình dùng lệnh `sed` và chỉnh sửa trực tiếp file `.conf`, đây là cách làm của các kỹ sư hệ thống thực thụ.
2.  **Tính bảo mật:** Nhấn mạnh việc tách biệt Document Root của Laravel để Leader thấy bạn hiểu sâu về framework.
3.  **Tính kiểm chứng:** Đưa ra lệnh `curl` cụ thể để Leader có thể copy và kiểm tra ngay lập tức.
