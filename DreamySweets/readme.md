# 🍰 DreamySweets - Hệ Thống Quản Lý Bán Bánh Ngọt

> **Đồ án môn học:** Lập trình Web
> **Giảng viên hướng dẫn:** ThS. Vũ Phú Lộc
> **Trường:** Đại học Công Thương TP. HCM (HUIT)
> **Nhóm:** 08

**DreamySweets** là hệ thống thương mại điện tử chuyên kinh doanh bánh ngọt, được xây dựng theo kiến trúc **ASP.NET MVC 5** kết hợp **Web API**. Hệ thống sử dụng cơ chế **RESTful API** để trao đổi dữ liệu linh hoạt giữa Client và Server.

---

## 👥 Thành Viên Nhóm
* **Phạm Ngọc Thiên Lý** - 2001230497
* **Nguyễn Văn Thành** - 2001216150
* **Lê Lưu Gia Khang** - 2001230372

---

## 🚀 Công Nghệ Sử Dụng

### Backend (Mô hình Web API)
* **Core Framework:** ASP.NET MVC 5 (.NET Framework 4.7.2).
* **API Service:** **ASP.NET Web API 2** (Xây dựng các Controller API chuẩn RESTful).
* **Language:** C#.
* **Database Access:** Entity Framework 6 (Database First - EDMX).

### Database
* **Hệ quản trị:** SQL Server.
* **Tables:** Quản lý toàn diện (`Products`, `AppUser`, `Orders`, `Voucher`, `Category`...).

### Frontend (Client Side)
* **Interface:** Bootstrap 5, HTML5, CSS3.
* **Data Interaction:**
    * **Fetch API:** Sử dụng `fetch()` để gọi dữ liệu không đồng bộ (Asynchronous) từ Web API (Hiển thị sản phẩm, xử lý Voucher, Giỏ hàng).
    * **jQuery:** Xử lý sự kiện và hiệu ứng giao diện.

---

## ✨ Chức Năng Chính

### 1. Hệ Thống RESTful API (Backend)
* **Product API:** Cung cấp dữ liệu JSON danh sách sản phẩm, chi tiết sản phẩm cho Frontend.
* **Voucher API:** Xử lý kiểm tra, áp dụng mã giảm giá và tính toán đơn hàng.
* **Category API:** Quản lý danh mục sản phẩm.

### 2. Phía Người Dùng (Client)
* **Tài khoản:** Đăng ký/Đăng nhập (Secure Hash SHA-256).
* **Mua sắm:**
    * Hiển thị sản phẩm động thông qua việc gọi API.
    * Tìm kiếm & Gợi ý sản phẩm (Autocomplete).
    * Giỏ hàng & Đặt hàng Online.

### 3. Phía Quản Trị (Admin)
* **Quản lý dữ liệu:** CRUD (Thêm/Sửa/Xóa) Sản phẩm, Danh mục, Voucher thông qua giao diện Admin gọi xuống Service.
* **Thống kê:** Dashboard theo dõi doanh thu và đơn hàng.

---
Copyright © 2025 - Nhóm 08 LTW HUIT