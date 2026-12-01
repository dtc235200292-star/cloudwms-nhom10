
# CloudWMS – Hệ thống Quản lý Kho Vật tư – Thiết bị Văn phòng và Đặt hàng Trực tuyến trên Nền tảng Đám mây

Dự án đồ án **Nhóm 10** xây dựng giải pháp quản lý kho hàng, vật tư thiết bị văn phòng tích hợp cổng đặt hàng trực tuyến trên nền tảng điện toán đám mây.

- **Bản chạy thực tế (Live Demo):** https://cloudwms-nhom10.onrender.com
- **Kho mã nguồn (GitHub):** https://github.com/dtc235200292-star/cloudwms-nhom10
- **Công nghệ sử dụng:** Python 3.12, Django 5, Bootstrap 5, SQLite, Gunicorn, Render PaaS.

---

## 1. Tính năng nổi bật

- **Quản lý kho vật tư & thiết bị văn phòng:** Theo dõi danh mục sản phẩm, số lượng tồn kho, thông số kỹ thuật và hình ảnh minh họa trực quan.
- **Đặt hàng trực tuyến:** Hỗ trợ người dùng tìm kiếm vật tư, xem chi tiết sản phẩm và thực hiện đặt hàng trực tuyến nhanh chóng.
- **Phân quyền & Quản trị hệ thống:** Quản lý tài khoản người dùng (`accounts`), kiểm duyệt đơn hàng và cập nhật dữ liệu kho (`inventory`).
- **Giao diện tối ưu đa thiết bị (Responsive UI):** Thiết kế hiện đại, hiển thị cân đối trên cả màn hình máy tính (Desktop) và điện thoại di động (Mobile).

---

## 2. Cấu trúc thư mục dự án

```text
cloudwms-nhom10/
├── README.md                      # Tài liệu hướng dẫn vận hành và triển khai hệ thống
└── NHOM10/
    └── warehouse_full-master/
        └── warehouse_full-master/
            ├── accounts/          # Quản lý tài khoản, xác thực và phân quyền người dùng
            ├── config/            # Cấu hình lõi Django (settings.py, urls.py, wsgi.py)
            ├── inventory/         # Nghiệp vụ quản lý kho, danh mục sản phẩm và đặt hàng
            ├── media/products/    # Lưu trữ hình ảnh vật tư, thiết bị văn phòng
            ├── templates/         # Giao diện người dùng (base.html, home.html, ...)
            ├── db.sqlite3         # Cơ sở dữ liệu SQLite mặc định
            ├── manage.py          # Tệp điều khiển dòng lệnh Django
            └── requirements.txt   # Danh sách thư viện Python cần thiết
```

---

## 3. Hướng dẫn cài đặt và vận hành trên máy cục bộ (Local)

### Bước 1: Tải mã nguồn về máy
```bash
git clone [https://github.com/dtc235200292-star/cloudwms-nhom10.git](https://github.com/dtc235200292-star/cloudwms-nhom10.git)
cd cloudwms-nhom10/NHOM10/warehouse_full-master/warehouse_full-master
```

### Bước 2: Tạo môi trường ảo và cài đặt thư viện
```bash
python -m venv venv

# Kích hoạt môi trường ảo trên Windows:
venv\Scripts\activate

# Kích hoạt môi trường ảo trên macOS/Linux:
source venv/bin/activate

# Cài đặt các gói phụ thuộc:
pip install -r requirements.txt
```

### Bước 3: Khởi tạo cơ sở dữ liệu và chạy máy chủ
```bash
python manage.py migrate
python manage.py runserver
```
Mở trình duyệt và truy cập tại địa chỉ: `http://127.0.0.1:8000/` (Trang quản trị Django Admin: `http://127.0.0.1:8000/admin/`).

---

## 4. Hướng dẫn triển khai lên đám mây (Deploy trên Render PaaS)

Hệ thống được cấu hình triển khai tự động trên **Render Web Service** từ nhánh `main` của GitHub với các thông số chuẩn sau:

| Thông số cấu hình | Giá trị thiết lập trên Render |
| :--- | :--- |
| **Environment** | `Python 3` |
| **Branch** | `main` |
| **Root Directory** | `NHOM10/warehouse_full-master/warehouse_full-master` |
| **Build Command** | `pip install -r requirements.txt` |
| **Start Command** | `gunicorn config.wsgi:application --bind 0.0.0.0:$PORT` |
| **Auto-Deploy** | `On Commit` (Tự động cập nhật khi có commit mới lên GitHub) |

### Quy trình cập nhật phiên bản mới (CI/CD)
1. Chỉnh sửa mã nguồn (giao diện hoặc logic xử lý) và lưu (`Commit changes`) lên nhánh `main` trên GitHub.
2. Render tự động phát hiện commit mới, thực hiện cài đặt môi trường (`Build`) và khởi chạy máy chủ Gunicorn mở cổng `$PORT`.
3. Kiểm tra trạng thái **Deploy succeeded / Live** trên bảng điều khiển Render và tải lại trang web để nghiệm thu.

---

## 5. Thông tin nhóm thực hiện

- **Đơn vị thực hiện:** Nhóm 10
- **Tên đề tài:** Hệ thống Quản lý Kho Vật tư – Thiết bị Văn phòng và Đặt hàng Trực tuyến trên Nền tảng Đám mây
