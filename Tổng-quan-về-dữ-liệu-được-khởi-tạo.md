***
#### 1.  Tạo tài khoản cho các nhân viên trong bảng Nhân Viên. Tên tài khoản trùng với mã nhân viên. Tạo ít nhất 5 tài khoản cho mỗi vị trí: trưởng dự án, trưởng phòng, trưởng chi nhánh, nhân viên, giám đốc và ít nhất 5 dòng cho các bảng dữ liệu còn lại.
***
# **Policy_01_1412356**
# Tạo User: 
### Câu lệnh tạo User:  
>`CREATE USER <USER NAME> IDENTIFIED BY <PASSWORD>;`
* Ví dụ từ mã nguồn:
>`CREATE USER TP001002 IDENTIFIED BY 001002;`
## Tài khoản người dùng
* Tài khoản quản trị dữ liệu: atbmhtttdba.
* Các tài khoản Giám Đốc: GD000001, GD000002, GD000003, GD000004, GD000005.
* Các tài khoản Trưởng Phòng: TP001002, TP002002, TP003002, TP004002, TP005002.
* Các tài khoản Trưởng Chi Nhánh: TC001001, TC002001, TC003001, TC004001, TC005001.
* Các tài khoản Trưởng Dự Án: TD001103, TD002103, TD003103, TD004103, TD005103.
* Các tài khoản Nhân Viên: NV001004, NV002004, NV003004, NV004004, NV005004.

## Chi nhánh
* Có 5 chi nhánh với mã lần lượt là: 001, 002, 003, 004, 005.

## Phòng ban
* Mỗi chi nhánh có 2 phòng ban với mã lần lượt là xxx0, xxx1. Trong đó, xxx là mã chi nhánh mà phòng ban đó thuộc về.

## Các bảng khác
* Các bảng Dự Án, Chi Tiêu và Phân Công có 5 dòng dữ liệu.  

