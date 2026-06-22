# Accounting-Programming-Project

## Giới thiệu
Dự án được thực hiện trong học phần Lập trình Kế toán Nâng cao nhằm xây dựng hệ thống quản lý bán hàng mô phỏng quy trình hoạt động của Bách Hóa Xanh.

Ứng dụng được phát triển bằng C# WinForms kết hợp SQL Server, hỗ trợ quản lý hàng hóa, khách hàng, nhân viên, hóa đơn, bill bán hàng và phân quyền người dùng.

---

## Mục tiêu dự án

- Xây dựng hệ thống quản lý bán hàng trên nền tảng WinForms.
- Thiết kế cơ sở dữ liệu phục vụ nghiệp vụ kế toán bán hàng.
- Thực hiện quy trình lập Bill và xuất Hóa đơn.
- Quản lý thông tin khách hàng, nhân viên và hàng hóa.
- Áp dụng xử lý ràng buộc toàn vẹn dữ liệu (RBTV).
- Xây dựng hệ thống đăng nhập và phân quyền.

---

## Công nghệ sử dụng

- C#
- WinForms
- .NET Framework
- SQL Server
- Visual Studio

---

## Chức năng chính

### Quản lý danh mục

- Quản lý hàng hóa
- Quản lý loại hàng
- Quản lý chi nhánh
- Quản lý thuế VAT

### Quản lý bán hàng

- Lập Bill bán hàng
- Quản lý hóa đơn (Invoice)
- Quản lý chi tiết hóa đơn
- Tìm kiếm và tra cứu giao dịch

### Quản lý khách hàng

- Thêm, sửa, xóa khách hàng
- Tìm kiếm khách hàng
- Quản lý thông tin khách hàng

### Quản lý nhân viên

- Quản lý hồ sơ nhân viên
- Theo dõi nhân viên lập Bill/Hóa đơn

### Quản lý tài khoản

- Đăng nhập hệ thống
- Đổi mật khẩu
- Phân quyền người dùng

---

## Điểm nổi bật

### Xử lý ràng buộc toàn vẹn dữ liệu (RBTV)

Khi ngừng kinh doanh hoặc xóa một sản phẩm, hệ thống tự động kiểm tra:

- Tồn kho còn lại
- Chi tiết Bill liên quan
- Chi tiết Hóa đơn liên quan

Người dùng phải xử lý toàn bộ dữ liệu liên quan trước khi sản phẩm được phép xóa khỏi hệ thống.

### Quản lý Bill và Invoice

Hệ thống mô phỏng đúng quy trình bán hàng thực tế:

Bill → Thanh toán → Invoice

- Bill dùng để kiểm tra hàng hóa và tổng tiền.
- Invoice được phát hành sau khi khách hàng hoàn tất thanh toán.

---

## Cơ sở dữ liệu

Các nhóm dữ liệu chính:

- Hàng hóa
- Khách hàng
- Nhân viên
- Hóa đơn
- Bill bán hàng
- Tồn kho
- Thuế VAT
- Tài khoản và phân quyền

---

## Kết quả đạt được

- Hoàn thiện ứng dụng quản lý bán hàng bằng WinForms.
- Thiết kế và triển khai cơ sở dữ liệu SQL Server.
- Xây dựng quy trình lập Bill và xuất Hóa đơn.
- Áp dụng RBTV trong xử lý dữ liệu.
- Hoàn thiện chức năng đăng nhập và phân quyền người dùng.

---

## Tác giả

**Nguyễn Thị Hồng Trang**  
MSSV: 2321004105

Trường Đại học Tài chính – Marketing (UFM)
