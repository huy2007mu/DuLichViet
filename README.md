# 🌏 MÂY VIỆT – NỀN TẢNG DU LỊCH VÀ ĐẶT TOUR TRỰC TUYẾN

**Việt Nam đẹp lắm. Mình đi thôi!**

Mây Việt là website du lịch trực tuyến được xây dựng nhằm mang đến trải nghiệm khám phá điểm đến, tìm kiếm hành trình và đặt tour thuận tiện. Hệ thống kết hợp nền tảng giới thiệu tour, quản lý đặt tour, chăm sóc khách hàng và các tính năng tương tác thành viên.

- **Website thực tế:** https://tuanv.id.vn/
- **Mã nguồn GitHub:** https://github.com/huy2007mu/DuLichViet
- **Tên dự án:** DuLichViet – Mây Việt
- **Nhóm thực hiện:** Huy – Tuấn – Trường
- **Mô hình phát triển:** PHP thuần, MVC kết hợp OOP.

---

## ✨ 1. TỔNG QUAN DỰ ÁN

Mây Việt hướng đến việc giải quyết những khó khăn thường gặp khi tìm kiếm và lựa chọn tour du lịch: thông tin phân tán, khó so sánh lịch trình, thiếu thông tin về chi phí và quy trình đặt tour chưa thuận tiện.

Website cung cấp một nền tảng tập trung giúp khách hàng khám phá các điểm đến trong nước và quốc tế, tham khảo thông tin tour, lựa chọn ngày khởi hành và quản lý hành trình của mình.

Đồng thời, hệ thống quản trị hỗ trợ quản lý tour, điểm đến, khách hàng, đơn đặt tour, voucher và các hoạt động tương tác trên website.

## 🚀 2. CÁC CHỨC NĂNG NỔI BẬT

### 2.1. Dành cho khách hàng

**Khám phá và tìm kiếm du lịch**
- Trang chủ giới thiệu thương hiệu Mây Việt với giao diện xanh – trắng.
- Tìm kiếm tour theo tên tour và điểm đến.
- Lọc tour theo khu vực: Miền Bắc, Miền Trung, Miền Nam, Biển đảo và Nước ngoài.
- Lọc theo ngân sách, sắp xếp tour và khám phá các chương trình nổi bật.
- Xem thông tin chi tiết tour, hình ảnh, thời gian, phương tiện, điểm khởi hành và lịch trình.
- Khám phá các điểm đến du lịch được giới thiệu trên hệ thống.

**Đặt tour trực tuyến**
- Đăng ký, đăng nhập và quản lý tài khoản.
- Thêm tour vào giỏ tour.
- Lựa chọn số lượng khách và ngày khởi hành.
- Áp dụng mã giảm giá và voucher.
- Xác nhận thông tin đặt tour.
- Theo dõi lịch sử và trạng thái đơn đặt tour.
- Hỗ trợ hủy đơn theo quy trình của hệ thống.

**Trải nghiệm và chăm sóc khách hàng**
- Lưu danh sách tour yêu thích.
- Đánh giá tour sau khi hoàn thành.
- Tra cứu cẩm nang du lịch và thông tin điểm đến.
- Kết nối hỗ trợ khách hàng qua Hotline, Zalo và Messenger.
- Nhận các chương trình ưu đãi theo điểm đến quan tâm.

**Hệ thống thành viên và trò chơi**
- Mini-game du lịch tích hợp trên website.
- Hệ thống cây thành tích và ghi nhận hoạt động.
- Bảng xếp hạng thành viên.
- Phân hạng thành viên Explorer, Traveler và Globetrotter.
- Tích lũy điểm thưởng theo điều kiện của hệ thống.
- Nhận voucher cá nhân hóa thông qua hoạt động và thành tích.

### 2.2. Dành cho Quản trị viên (Admin)

1. **Dashboard tổng quan:** Theo dõi tình hình hoạt động và các thông tin thống kê của hệ thống.
2. **Quản lý điểm đến:** Thêm, sửa, xóa và cập nhật thông tin danh mục điểm đến.
3. **Quản lý tour:** Quản lý thông tin tour, giá, lịch trình, thời gian, phương tiện và hình ảnh.
4. **Quản lý đơn đặt tour:** Xem thông tin đặt tour, kiểm tra và cập nhật trạng thái đơn hàng.
5. **Quản lý khách hàng:** Theo dõi tài khoản, thông tin và lịch sử hoạt động của khách hàng.
6. **Quản lý voucher:** Tạo và quản lý các chương trình mã giảm giá.
7. **Quản lý đánh giá:** Theo dõi và quản lý nội dung đánh giá tour.
8. **Quản lý tour yêu thích:** Theo dõi dữ liệu tour được khách hàng quan tâm.
9. **Quản lý tài khoản:** Quản lý tài khoản và quyền truy cập hệ thống.
10. **Quản lý nội dung:** Hỗ trợ cập nhật nội dung cẩm nang và thông tin giới thiệu du lịch.
11. **Theo dõi thành viên:** Quản lý hoạt động, điểm thưởng và các chương trình thành tích.

*Phạm vi từng chức năng quản trị được triển khai theo các màn hình và quyền thực tế của hệ thống.*

---

## 🛠️ 3. CÔNG NGHỆ SỬ DỤNG

| Thành phần | Công nghệ |
|---|---|
| Backend | PHP 8+ |
| Kiến trúc | MVC kết hợp lập trình hướng đối tượng (OOP) |
| Cơ sở dữ liệu | MySQL |
| Kết nối CSDL | PDO, Prepared Statements |
| Frontend | HTML5, CSS3, JavaScript |
| Giao diện | CSS tùy chỉnh, thiết kế responsive |
| Xử lý dữ liệu | PHP và MySQL |
| Quản lý mã nguồn | Git, GitHub |
| Môi trường phát triển | XAMPP / Laragon |
| Triển khai | Hosting và tên miền tuanv.id.vn |

---

## 📂 4. CẤU TRÚC THƯ MỤC CHÍNH

| Thư mục / Tệp | Chức năng |
|---|---|
| `assets/` | Chứa hình ảnh, CSS, JavaScript và tài nguyên giao diện |
| `assets/img/` | Hình ảnh banner, điểm đến, tour và logo |
| `assets/uploads/` | Lưu trữ hình ảnh được tải lên |
| `configs/` | Cấu hình hệ thống, kết nối và các hàm hỗ trợ |
| `controllers/` | Xử lý nghiệp vụ và điều hướng chức năng |
| `models/` | Truy vấn và thao tác dữ liệu với MySQL |
| `views/` | Giao diện hiển thị của website |
| `views/client/` | Giao diện dành cho khách hàng |
| `views/admin/` | Giao diện quản trị |
| `views/auth/` | Giao diện đăng nhập và đăng ký |
| `routes/` | Khai báo và xử lý các tuyến đường |
| `database/` | Chứa tệp SQL khởi tạo cơ sở dữ liệu |
| `index.php` | Điểm khởi chạy chính của ứng dụng |

---

## ⚙️ 5. HƯỚNG DẪN CÀI ĐẶT LOCAL

### Yêu cầu môi trường

- PHP 8.0 trở lên.
- MySQL.
- Apache (XAMPP hoặc Laragon).
- Trình duyệt Chrome, Edge hoặc Firefox.
- Extension PHP: `pdo_mysql`, `mbstring`.

### Các bước cài đặt

**Bước 1: Tải mã nguồn**

```bash
git clone https://github.com/huy2007mu/DuLichViet.git
```

**Bước 2: Đưa thư mục dự án vào môi trường máy chủ**

- XAMPP: `C:\xampp\htdocs\DuLichViet`
- Laragon: `C:\laragon\www\DuLichViet`

**Bước 3: Khởi tạo cơ sở dữ liệu**

Mở phpMyAdmin, chọn Import và nhập tệp:

```text
database/du_lich_viet.sql
```

Cơ sở dữ liệu được sử dụng: `du_lich_viet`.

**Bước 4: Cấu hình kết nối**

Mở tệp:

```text
configs/env.php
```

Kiểm tra và cập nhật các thông số:

- `BASE_URL`
- `DB_USERNAME`
- `DB_PASSWORD`

**Bước 5: Khởi động hệ thống**

Bật Apache và MySQL trong XAMPP hoặc Laragon.

Truy cập website:

```text
http://localhost/DuLichViet/
```

### Tài khoản kiểm thử

| Vai trò | Email | Mật khẩu |
|---|---|---|
| Admin -> admin@gmail.com | 123456 |
| Khách hàng -> khachhang@gmail.com | 123456 |

*Đây là tài khoản demo được ghi trong tài liệu dự án. Nên thay đổi mật khẩu trước khi triển khai sử dụng thực tế.*

---

## 👥 6. PHÂN CÔNG CÔNG VIỆC NHÓM

Dự án được thực hiện bởi 3 thành viên. Công việc được phân chia theo các nhóm nghiệp vụ, mỗi thành viên chịu trách nhiệm phát triển giao diện, xử lý nghiệp vụ, kết nối dữ liệu và kiểm thử module của mình.

### Thành viên 1 – HUY

**Phụ trách: Hệ thống Tour và Điểm đến**

- Phân tích nghiệp vụ quản lý tour du lịch.
- Thiết kế giao diện trang chủ và danh sách tour.
- Xây dựng chức năng tìm kiếm, lọc và sắp xếp tour.
- Phát triển trang chi tiết tour và lịch trình.
- Xây dựng chức năng quản lý tour trong Admin.
- Phát triển quản lý danh mục và điểm đến.
- Kiểm thử, sửa lỗi và hoàn thiện module được giao.

### Thành viên 2 – TUẤN

**Phụ trách: Hệ thống Tài khoản và Đặt tour**

- Phân tích quy trình đặt tour trực tuyến.
- Xây dựng chức năng đăng ký, đăng nhập và đăng xuất.
- Phát triển giỏ tour và quản lý số lượng khách.
- Xây dựng chức năng áp dụng voucher.
- Xử lý thông tin khách hàng và ngày khởi hành.
- Phát triển theo dõi, xem chi tiết và hủy đơn.
- Xây dựng phần quản lý đơn đặt tour trong Admin.
- Kiểm thử và hoàn thiện quy trình đặt tour.

### Thành viên 3 – TRƯỜNG

**Phụ trách: Hệ thống Thành viên và Quản trị**

- Phân tích nghiệp vụ quản lý thành viên.
- Xây dựng chức năng quản lý hồ sơ tài khoản.
- Phát triển đánh giá tour và danh sách yêu thích.
- Xây dựng cẩm nang và nội dung hỗ trợ khách hàng.
- Phát triển mini-game và hệ thống thành tích.
- Xây dựng bảng xếp hạng và hạng thành viên.
- Phát triển dashboard và quản lý tài khoản Admin.
- Kiểm thử và hoàn thiện các chức năng thành viên.

### Công việc phối hợp

- Thống nhất thiết kế giao diện và cấu trúc cơ sở dữ liệu.
- Kết nối các module thành một hệ thống thống nhất.
- Kiểm thử tích hợp và xử lý lỗi phát sinh.
- Kiểm tra tính tương thích trên các trình duyệt.
- Hoàn thiện tài liệu kỹ thuật, báo cáo và slide.
- Tham gia demo và thuyết trình sản phẩm.

---

## 📚 7. TÀI LIỆU DỰ ÁN

- **Mã nguồn:** https://github.com/huy2007mu/DuLichViet
- **Website triển khai:** https://tuanv.id.vn/
- **Hướng dẫn cài đặt:** [HUONG_DAN_CAI_DAT.md](https://github.com/huy2007mu/DuLichViet/blob/main/HUONG_DAN_CAI_DAT.md)
- **Hướng dẫn giao diện:** [HUONG_DAN_GIAO_DIEN_MOI.txt](https://github.com/huy2007mu/DuLichViet/blob/main/HUONG_DAN_GIAO_DIEN_MOI.txt)

---

## 🎯 8. MỤC TIÊU VÀ ĐỊNH HƯỚNG PHÁT TRIỂN

Mây Việt hướng đến việc xây dựng một nền tảng du lịch trực tuyến thân thiện, dễ sử dụng và hỗ trợ khách hàng trong quá trình lựa chọn hành trình.

Các định hướng phát triển tiếp theo:

- Hoàn thiện giao diện trên điện thoại và máy tính bảng.
- Nâng cấp hệ thống tìm kiếm và gợi ý tour.
- Tối ưu tốc độ tải trang và trải nghiệm người dùng.
- Tăng cường bảo mật tài khoản và dữ liệu khách hàng.
- Nghiên cứu tích hợp cổng thanh toán trực tuyến.
- Mở rộng hệ thống chăm sóc khách hàng và quản lý tour.
- Phát triển các chương trình ưu đãi và tích điểm thành viên.

---

## © 2026 MÂY VIỆT

**Mây Việt – Đi để cảm nhận, về để nhớ thương.**

Dự án được xây dựng và phát triển bởi nhóm Huy – Tuấn – Trường.
