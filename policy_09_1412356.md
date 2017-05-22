# 1.Tạo policy

Để sử dụng Oracle Label Security cần phải thiết lập vì mặc định OLS không được bật sẵn. Sau đó ta unlock tài khoản lbacsys để tạo chính sách. Cú pháp như sau:

`CONN lbacsys/lbacsys; `

` BEGIN SA_SYSDBA.CREATE_POLICY `

`( policy_name => 'ACCESS_LOCATIONS', `

`column_name => 'OLS_COLUMN'); `

`END; `

Với policy_name là tên chính sách, column_name là tên cột sẽ được tạo để lưu nhãn trên dữ liệu. Khi chính sách được tạo ra Oracle sẽ tự động tạo ra 1 role quản trị riêng cho chính sách đó và gán role này cho lbacsys. Trong bài làm ta có sec_admin là user quản lý chính sách nên ta cần phải cấp quyền:

`GRANT access_locations_dba TO sec_admin; 
 `

Package dùng để tạo ra các thành phần của nhãn 

`GRANT execute ON sa_components TO sec_admin; `
 
Package dùng để tạo các nhãn 

`GRANT execute ON sa_label_admin TO sec_admin; `
 
Package dùng để gán chính sách cho các table/schema 

`GRANT execute ON sa_policy_admin TO sec_admin; `

Và cấp quyền cho hr_sec - user quản lý quyền truy xuất dữ liệu của các user

`GRANT access_locations_dba TO hr_sec; `
 
Package dùng để gán các label cho user 

`GRANT execute ON sa_user_admin TO hr_sec; `

# 2. Tạo các thành phần policy

Thành phần của policy gồm 3 phần: 

1. Level: thể hiện mức độ nhạy cảm của dữ liệu
2. Compartment: phân loại dữ liệu theo lĩnh vực, chuyên ngành, dự án
3. Group: xác định những tổ chức, cơ quan, bộ phận quản lý hoặc sở hữu dữ liệu 

Câu lệnh tạo level

`BEGIN sa_components.create_level `

`(policy_name => 'ACCESS_LOCATIONS', `

`long_name  => 'PUBLIC', `

`short_name  => 'PUB', `

`level_num  => 1000); `

`END; `

Câu lệnh tạo compartment 

`BEGIN     
sa_components.create_compartment 
(policy_name   => 'ACCESS_LOCATIONS', 
long_name      => 'SALES_MARKETING', 
short_name     => 'SM', 
comp_num       => 2000); 
END;`

Câu lệnh tạo group:

`BEGIN   
sa_components.create_group   
(policy_name => 'ACCESS_LOCATIONS', 
long_name  => 'CORPORATE', 
short_name  => 'CORP', 
group_num  => 10, 
parent_name => NULL); 
END; `
