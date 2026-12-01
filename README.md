# [https://github.com/vinhce/Web_Quan_Ly_San_Bong](https://github.com/vinhce/Web_Quan_Ly_San_Bong) đây là bài mẫu bài của tôi [https://github.com/huy2007mu/DuLichViet](https://github.com/huy2007mu/DuLichViet)   bài củ tôi đang thiếu phần này (

# Sân Bóng Pro

Website đặt sân bóng đá trực tuyến tích hợp thanh toán cọc **VietQR (SePay)** và cổng quản trị vận hành **11 phân hệ**.

- **Trang web thực tế:** [https://fxzioyr.id.vn](https://fxzioyr.id.vn) (`v20261124_v142`)
- **Mã nguồn GitHub:** [github.com/vinhce/Web_Quan_Ly_San_Bong](https://github.com/vinhce/Web_Quan_Ly_San_Bong)

---

## Tính năng nổi bật

### Dành cho Khách hàng

- **Tìm & xem sân trực quan:** Danh mục **26 sân bóng** (9 sân 5 người, 10 sân 7 người, 7 sân 11 người) kèm bảng giá theo khung giờ và dự báo thời tiết.
- **Đặt sân & Gói cố định:** Chọn nhanh theo **7 khung giờ liên tiếp (2 tiếng/ca, `05:30–22:30`)** tự động chống đặt trùng giờ; hỗ trợ gói cố định **4 / 8 / 12 tuần** (giảm 5%–15%) và đăng ký danh sách chờ.
- **Thanh toán cọc tự động:** Quét mã **VietQR SePay** đặt cọc 30% và tự động xác nhận đơn qua webhook ngân hàng.
- **Tiện ích sau đặt sân:** Phát hành vé QR Check-in, xem lịch sử đặt sân tiếng Việt rõ ràng, chọn voucher 1 chạm, tích điểm đổi quà, chia tiền đội bóng, tìm đối ghép kèo và đặt lại mật khẩu.

### Dành cho Quản trị (`/portal-admin` — Nhân viên / Quản lý / Chủ sân)

1. **Tổng quan & Đang chơi:** Theo dõi doanh thu, tỷ lệ lấp đầy sân và quét mã QR Check-in tại quầy.
2. **Lịch đặt sân Timeline:** Xem lịch cả ngày, xử lý bù giờ, đổi sân, gọi thêm dịch vụ và duyệt tin ghép kèo.
3. **Đặt sân tại quầy:** Đặt lịch trực tiếp cho khách và bán nước/dịch vụ kèm theo dõi tồn kho.
4. **Quản lý sân bóng:** Bật/tắt trạng thái 26 sân, lập lịch bảo trì và phản hồi đánh giá khách hàng.
5. **Bảng giá & Voucher:** Cấu hình giá giờ thường/cao điểm/cuối tuần, chính sách gói tuần và mã khuyến mãi.
6. **Khách & Hội viên:** Tra cứu SĐT nhanh, lọc hội viên VIP, xem lịch sử đặt sân và điều chỉnh điểm thưởng.
7. **Duyệt cọc VietQR:** Duyệt biên lai chuyển khoản và đối soát giao dịch ngân hàng từ SePay.
8. **Chốt ca / Giao ca:** Mở ca, kiểm đếm tiền mặt và xác minh chênh lệch khi bàn giao ca trực.
9. **Báo cáo doanh thu:** Thống kê dòng tiền, biểu đồ doanh thu, sổ chi phí và xuất báo cáo CSV.
10. **Cài đặt hệ thống:** Cấu hình tỷ lệ cọc, ngân hàng nhận tiền, nhân sự, thông báo và sao lưu dữ liệu.
11. **Nhật ký Admin:** Theo dõi lịch sử thao tác quản trị theo 6 nhóm màu, hậu kiểm và tìm kiếm nhanh tiếng Việt không dấu.

---

## Công nghệ sử dụng

- **Backend:** PHP 8.1+ (PDO, Transaction chống trùng lịch đặt).
- **Cơ sở dữ liệu:** MySQL 8.0+ (`quan_ly_san_bong`) với **24 file migration (`001`..\`023\`)** tự động đồng bộ cấu trúc.
- **Frontend:** HTML5 Clean URLs, **Tailwind CSS build cục bộ** và JavaScript ES6 thuần (không phụ thuộc CDN ngoài).
- **Tích hợp bên ngoài:** Cổng thanh toán VietQR SePay API v2 và dự báo thời tiết Open-Meteo.

---

## Cấu trúc thư mục chính

| **Thư mục / Tệp**             | **Chức năng**                                                               |
| ----------------------------- | --------------------------------------------------------------------------- |
| `index.html`, `html/`         | Trang chủ và các trang giao diện dành cho khách hàng                        |
| `portal-admin/`               | Giao diện cổng quản trị 11 phân hệ theo phân quyền                          |
| `api/`                        | Hệ thống API xử lý đặt sân, thanh toán, quản trị và nhật ký                 |
| `css/`, `js/`                 | Mã nguồn giao diện Tailwind CSS cục bộ và JavaScript ES6                    |
| `database/`                   | Kịch bản khởi tạo CSDL (`schema.sql`) và 24 file migration (`001`..\`023\`) |
| `cron/`, `tests/`, `scripts/` | Tác vụ tự động định kỳ, bộ kiểm thử và công cụ build/triển khai             |

---

## Hướng dẫn cài đặt nhanh (Local)

Yêu cầu môi trường: **PHP 8.1+**, **MySQL 8.0+**, Apache (Laragon/XAMPP) và **Node.js** (khi cần build JS/CSS hoặc chạy test giao diện).

1. Sao chép file cấu hình môi trường và điền thông số DB/SePay:

   cp .env.example .env
2. Khởi tạo cơ sở dữ liệu từ `database/schema.sql`:

   mysql -u root -p < database/schema.sql
3. Đưa mã nguồn vào thư mục web (ví dụ `C:\laragon\www\Quan_Ly_San_Bong`).
4. Mở trình duyệt truy cập `http://localhost/Quan_Ly_San_Bong/`.

### Lệnh kiểm thử & build thường dùng

\# Kiểm thử an ninh, cấu hình & cú pháp PHP/JS php tests/security_hardening_test.php  # Đóng gói lại js/app.js sau khi sửa JS dùng chung node scripts/build_app_bundle.js  # Cập nhật phiên bản cache-busting trên HTML & Portal Admin node scripts/bump_version.js 20261124_v142

---

## Tài liệu kỹ thuật chi tiết

- Tổng quan tính năng & phạm vi: [PRD.md](https://github.com/vinhce/Web_Quan_Ly_San_Bong/blob/main/PRD.md)
- Kiến trúc hệ thống, CSDL & API: [ARCHITECTURE.md](https://github.com/vinhce/Web_Quan_Ly_San_Bong/blob/main/ARCHITECTURE.md)
- Quy chuẩn giao diện UI/UX: [DESIGN.md](https://github.com/vinhce/Web_Quan_Ly_San_Bong/blob/main/DESIGN.md)
- Nhật ký phát hành & danh sách task: [PROGRESS.md](https://github.com/vinhce/Web_Quan_Ly_San_Bong/blob/main/PROGRESS.md) · [TASKS.md](https://github.com/vinhce/Web_Quan_Ly_San_Bong/blob/main/TASKS.md) · [docs/TIEN_DO.md](https://github.com/vinhce/Web_Quan_Ly_San_Bong/blob/main/docs/TIEN_DO.md)
- Tài chính, đối soát 3 nguồn, RBAC & nhật ký Admin (Tab 5, 7–11): [docs/NGUOI_3_TAI_CHINH_BAO_MAT.md](https://github.com/vinhce/Web_Quan_Ly_San_Bong/blob/main/docs/NGUOI_3_TAI_CHINH_BAO_MAT.md)

---

© 2026 **Sân Bóng Pro**.)  làm hay hơn và phia thành 3 người làm sao cho 3 người làm ngang nhau có phân chia công việc dõ dàng

Dự án được phát triển theo mô hình **PHP MVC – OOP**, kết hợp hệ thống quản trị dành cho Admin nhằm hỗ trợ quản lý tour, điểm đến, khách hàng, đơn đặt tour và hoạt động kinh doanh.

---

## 1. Tổng quan dự án

- **Tên dự án:** Du Lịch Việt
- **Lĩnh vực:** Du lịch – Thương mại điện tử
- **Loại sản phẩm:** Website đặt tour du lịch trực tuyến
- **Kiến trúc:** MVC – Object Oriented Programming
- **Backend:** PHP thuần
- **Cơ sở dữ liệu:** MySQL
- **Môi trường phát triển:** XAMPP / Laragon
- **Mã nguồn:** [https://github.com/huy2007mu/DuLichViet](https://github.com/huy2007mu/DuLichViet)

### Mục tiêu

- Số hóa quy trình tìm kiếm và đặt tour du lịch.
- Cung cấp thông tin hành trình rõ ràng, trực quan.
- Giúp khách hàng chủ động lựa chọn ngày khởi hành và số lượng người.
- Hỗ trợ doanh nghiệp quản lý tour và đơn đặt tour tập trung.
- Tối ưu trải nghiệm khách hàng thông qua voucher, đánh giá và tour yêu thích.

---

## 2. Các chức năng nổi bật

### Dành cho khách hàng

1. **Khám phá du lịch:** Trang chủ với banner, điểm đến nổi bật, tour phổ biến, chương trình khuyến mãi và thư viện hình ảnh.
2. **Tìm kiếm tour:** Tìm kiếm, lọc theo điểm đến, ngân sách và sắp xếp tour.
3. **Chi tiết hành trình:** Xem mô tả tour, thời gian, phương tiện, điểm khởi hành và lịch trình.
4. **Tài khoản cá nhân:** Đăng ký, đăng nhập và quản lý thông tin khách hàng.
5. **Giỏ tour:** Lựa chọn và quản lý các tour trước khi đặt.
6. **Đặt tour trực tuyến:** Chọn ngày khởi hành, số lượng khách và thông tin liên hệ.
7. **Voucher:** Áp dụng mã giảm giá cho đơn đặt tour.
8. **Theo dõi đơn hàng:** Xem trạng thái và lịch sử đặt tour, hỗ trợ hủy đơn theo quy định.
9. **Đánh giá tour:** Gửi nhận xét sau khi hoàn thành chuyến đi.
10. **Tour yêu thích:** Lưu lại những hành trình muốn tham khảo.

### Dành cho quản trị viên (Admin)

1. **Dashboard:** Theo dõi tổng quan hoạt động hệ thống.
2. **Quản lý điểm đến:** Thêm, sửa, xóa và cập nhật thông tin địa điểm.
3. **Quản lý tour:** Quản lý thông tin, giá, thời gian, lịch trình và phương tiện.
4. **Quản lý hình ảnh:** Upload và cập nhật hình ảnh tour.
5. **Quản lý đơn đặt tour:** Tra cứu đơn hàng và cập nhật trạng thái.
6. **Quản lý voucher:** Tạo và quản lý mã khuyến mãi.
7. **Quản lý đánh giá:** Theo dõi và quản lý phản hồi của khách hàng.
8. **Quản lý yêu thích:** Theo dõi dữ liệu tour được khách hàng quan tâm.
9. **Quản lý tài khoản:** Quản lý tài khoản và vai trò người dùng.

---

## 3. Điểm nổi bật và định hướng phát triển

### Trải nghiệm du lịch

- Giao diện du lịch hiện đại, sử dụng hình ảnh điểm đến trực quan.
- Phân loại hành trình theo khu vực Bắc – Trung – Nam và du lịch biển đảo.
- Thông tin tour được trình bày theo lịch trình, thời gian và phương tiện.
- Hỗ trợ đặt tour theo ngày khởi hành thay vì chỉ chọn sản phẩm thông thường.

### Cá nhân hóa trải nghiệm

- Lưu tour yêu thích.
- Sử dụng mã giảm giá.
- Theo dõi lịch sử đặt tour.
- Đánh giá chất lượng hành trình.

### Định hướng nâng cấp

- Tích hợp cổng thanh toán trực tuyến.
- Gửi email xác nhận và thông báo trạng thái đơn.
- Tự động quản lý số chỗ còn lại theo từng ngày khởi hành.
- Xây dựng hệ thống thành viên và tích điểm.
- Bổ sung báo cáo doanh thu chuyên sâu.

*Các nội dung trong định hướng nâng cấp chỉ được công bố là tính năng chính thức sau khi đã triển khai và kiểm thử.*

---

## 4. Công nghệ sử dụng

| Thành phần       | Công nghệ               |
| ---------------- | ----------------------- |
| Backend          | PHP 8+                  |
| Kiến trúc        | MVC – OOP               |
| Database         | MySQL                   |
| Kết nối dữ liệu  | PDO                     |
| Frontend         | HTML5, CSS3, JavaScript |
| Xử lý giao diện  | PHP Views               |
| Môi trường       | XAMPP / Laragon         |
| Quản lý mã nguồn | Git & GitHub            |

---

## 5. Cấu trúc thư mục

| Thư mục / Tệp  | Chức năng                                          |
| -------------- | -------------------------------------------------- |
| `assets/`      | Hình ảnh, tài nguyên giao diện và ảnh upload       |
| `configs/`     | Cấu hình hệ thống, kết nối cơ sở dữ liệu và helper |
| `controllers/` | Xử lý nghiệp vụ và điều hướng                      |
| `models/`      | Truy vấn và thao tác dữ liệu                       |
| `views/`       | Giao diện khách hàng, Admin và xác thực            |
| `routes/`      | Định tuyến các chức năng                           |
| `database/`    | Cơ sở dữ liệu và dữ liệu mẫu                       |
| `index.php`    | Điểm khởi chạy ứng dụng                            |

---

## 6. Phân công công việc nhóm

Dự án được thực hiện bởi 3 thành viên. Mỗi thành viên chịu trách nhiệm một phân hệ độc lập, bao gồm thiết kế giao diện, xử lý nghiệp vụ, kết nối dữ liệu và kiểm thử.

### Thành viên 1 – HUY

**Phụ trách: Giao diện và hệ thống khách hàng**

- Xây dựng giao diện trang chủ.
- Xây dựng trang tìm kiếm và lọc tour.
- Xây dựng trang chi tiết tour.
- Xây dựng chức năng đăng ký, đăng nhập.
- Quản lý hồ sơ khách hàng.
- Xây dựng danh sách tour yêu thích.
- Tối ưu giao diện responsive và trải nghiệm người dùng.

**Sản phẩm bàn giao:** Phân hệ khách hàng hoàn chỉnh, giao diện trực quan và các chức năng tương tác.

### Thành viên 2 – TUẤN

**Phụ trách: Quản lý dữ liệu và hệ thống quản trị tour**

- Thiết kế và quản lý cấu trúc cơ sở dữ liệu.
- Xây dựng chức năng quản lý tour.
- Quản lý danh mục và điểm đến.
- Quản lý hình ảnh và upload ảnh tour.
- Xây dựng giao diện Dashboard Admin.
- Quản lý tài khoản và vai trò quản trị.
- Kiểm tra tính chính xác và đồng bộ dữ liệu.

**Sản phẩm bàn giao:** Phân hệ quản trị tour, quản lý điểm đến, dữ liệu và Dashboard.

### Thành viên 3 – TRƯỜNG

**Phụ trách: Đặt tour và quản lý vận hành**

- Xây dựng chức năng giỏ tour.
- Xử lý quy trình đặt tour.
- Quản lý ngày khởi hành và số lượng khách.
- Xây dựng chức năng áp dụng voucher.
- Quản lý đơn đặt tour và trạng thái đơn.
- Xây dựng chức năng đánh giá tour.
- Xử lý quy trình hủy đơn và kiểm tra dữ liệu đặt tour.

**Sản phẩm bàn giao:** Phân hệ đặt tour, voucher, quản lý đơn hàng và đánh giá.

### Công việc chung

- Thống nhất kiến trúc và quy chuẩn lập trình.
- Thiết kế giao diện tổng thể.
- Tích hợp các phân hệ.
- Kiểm thử chức năng và xử lý lỗi.
- Viết báo cáo, tài liệu hướng dẫn.
- Chuẩn bị nội dung thuyết trình và demo sản phẩm.

**Tỷ lệ đóng góp mục tiêu:**

- Huy: 33,33%.
- Tuấn: 33,33%.
- Trường: 33,34%.

---

## 7. Hướng dẫn cài đặt

### Yêu cầu môi trường

- PHP 8.0 trở lên.
- MySQL.
- XAMPP hoặc Laragon.
- Trình duyệt Chrome, Edge hoặc Firefox.
- Bật extension `pdo_mysql` và `mbstring`.

### Các bước cài đặt

**Bước 1:** Clone dự án:

```bash
git clone https://github.com/huy2007mu/DuLichViet.git
```

**Bước 2:** Đưa thư mục `DuLichViet` vào:

- XAMPP: `htdocs/`
- Laragon: `www/`

**Bước 3:** Mở phpMyAdmin và import:

```text
database/du_lich_viet.sql
```

Cơ sở dữ liệu mẫu có tên `du_lich_viet`.

**Bước 4:** Kiểm tra cấu hình trong:

```text
configs/env.php
```

Cập nhật thông tin kết nối MySQL và `BASE_URL` phù hợp với máy tính.

**Bước 5:** Truy cập website:

```text
http://localhost/DuLichViet/
```

### Tài khoản demo

| Vai trò    | Email                                              | Mật khẩu |
| ---------- | -------------------------------------------------- | -------- |
| Admin      | [admin@gmail.com](mailto\:admin@gmail.com)         | 123456   |
| Khách hàng | [khachhang@gmail.com](mailto\:khachhang@gmail.com) | 123456   |

*Chỉ sử dụng tài khoản demo cho môi trường học tập. Không sử dụng mật khẩu mẫu khi triển khai thực tế.*

---

## 8. Tài liệu dự án

- Mã nguồn: [https://github.com/huy2007mu/DuLichViet](https://github.com/huy2007mu/DuLichViet)
- Hướng dẫn cài đặt: `HUONG_DAN_CAI_DAT.md`
- Hướng dẫn giao diện: `HUONG_DAN_GIAO_DIEN_MOI.txt`
- Hướng dẫn hình ảnh: `HUONG_DAN_ANH_THUC_TE.txt`

---

## 9. Kết luận

DuLichViet hướng tới xây dựng một nền tảng du lịch trực tuyến giúp kết nối khách hàng với các hành trình du lịch, đơn giản hóa quy trình tìm kiếm và đặt tour, đồng thời hỗ trợ doanh nghiệp quản lý hoạt động kinh doanh tập trung.

Thông qua dự án, ba thành viên có cơ hội vận dụng kiến thức lập trình PHP, mô hình MVC, cơ sở dữ liệu MySQL, thiết kế giao diện và làm việc nhóm trong quy trình phát triển một sản phẩm website thực tế.

---

**© 2026 DU LỊCH VIỆT – Nền tảng khám phá và đặt tour du lịch trực tuyến.**
