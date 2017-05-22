## 1. Policy_9.1_1412356
***


## 1.1 Tạo policy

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

## 1.2 Tạo các thành phần policy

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

# 2. Policy_9.2_1412405_1412592
***

## 2.1 Tạo nhãn
Một nhãn dữ liệu bất kỳ đều có cú pháp sau LEVEL : COMPARTMENT1,...COMPARTMENTn : GROUP1,...,GROUPn
Nhãn sẽ quyết định người dùng có được truy xuất vào nó hay không bằng cách so sách nhãn của dữ liệu và nhãn của session user

Câu lệnh tạo nhãn:
`BEGIN`

`sa_label_admin.create_label` 

`(policy_name => 'ACCESS_LOCATIONS',`

`label_tag => 10000,` 

`label_value => 'PUB');`

`END;`

## 2.2 Áp dụng policy lên bảng dữ liệu
Theo yêu cầu đề Trưởng chi nhánh được phép truy xuất tất cả dữ liệu chi tiêu của dự án của tất cả các phòng ban thuộc quyền quản lý của mình nên ta thực hiện cài chính sách lên bảng CHITIEU

`BEGIN` 

`sa_policy_admin.apply_table_policy`

` (policy_name     => 'duan_ols',`

` schema_name      => 'atbmhtttdba',` 

`table_name       => 'CHITIEU',` 

`table_options    => 'NO_CONTROL');` 

`END;`

Đầu tiên ta gán mọi dòng dữ liệu nhãn 'GH'

`UPDATE hr.locations SET ols_column = char_to_label ('duan_ols', 'GH'); `

Sau đó ta gán nhãn GH:NS cho những chi tiêu thuộc dự án của phòng nhân sự, nhãn GH:KH cho những chi tiêu thuộc dự án phòng kế hoạch, nhãn GH:KT cho những chi tiêu thuộc dự án phòng kế toán

`UPDATE atbmhtttdba.CHITIEU`

`SET olscol = char_to_label ('duan_ols', 'GH:NS')`

`WHERE duan IN (SELECT maDA FROM atbmhtttdba.DUAN WHERE phongchutri LIKE '%1');`

## 2.3 Gắn label cho user

Đối tượng truy cập bảng CHITIEU là trưởng chi nhánh nên ta sẽ gắn label cho những user nào là trưởng chi nhánh.
Ví dụ:
`BEGIN sa_user_admin.set_user_labels `

`(policy_name => 'duan_ols', `

`user_name       => 'TC003001', `

`max_read_label => 'BM:NS', `

`max_write_label => 'BM:NS', `

`min_write_label => 'GH', `

`def_label   => 'BM:NS', `

`row_label  => 'BM:NS'); `

`END; `

Ở đây TC003001 là trưởng chi nhánh thuộc phòng ban nhân sự nên nhãn max_read_label cao nhất đọc được những dữ liệu bí mật nhưng chỉ thuộc phòng ban nhân sự. Khi select trên bảng dữ liệu, nhãn của TC003001 sẽ được so sánh với nhãn từng dòng trong bảng CHITIEU. Do session level của TC003001 cao hơn hoặc bằng data label và compartment của user chứa toàn bộ compartment của data label nên những dòng dữ liệu thỏa sẽ được lọc hiển thị

# 3. Policy_9.3_1412356

## 3.1 Áp dụng policy lên bảng dữ liệu
Theo yêu cầu đề Trưởng chi nhánh Hà Nội được phép truy xuất dữ liệu của chi nhánh Hà Nội và tất cả các chi nhánh khác nên ta thực hiện cài chính sách lên bảng DUAN

`BEGIN` 

`sa_policy_admin.apply_table_policy`

` (policy_name     => 'duan_ols',`

` schema_name      => 'atbmhtttdba',` 

`table_name       => 'DUAN',` 

`table_options    => 'NO_CONTROL');` 

`END;`

Đầu tiên ta gán mọi dòng dữ liệu nhãn 'GH'

`UPDATE hr.locations SET ols_column = char_to_label ('duan_ols', 'GH'); `

Sau đó ta gán nhãn GH:TPHCM cho những dự án của chi nhánh TP Hồ Chí Minh, nhãn GH:HN cho những dự án của chi nhánh Hà Nội, nhãn GH:DN cho những dự án thuộc chi nhánh Đà Nẵng

`UPDATE atbmhtttdba.DUAN`

`SET olscol = char_to_label ('duan_ols','GH::TPHCM')`

`WHERE phongchutri LIKE '001%'; `

## 3.2 Gắn label cho user

Đối tượng truy cập bảng DUAN là trưởng chi nhánh nên ta sẽ gắn label cho những user nào là trưởng chi nhánh.
Ví dụ:
`BEGIN sa_user_admin.set_user_labels `

`(policy_name => 'duan_ols', `

`user_name       => 'TC002001', `

`max_read_label => 'BM::TCT', `

`max_write_label => 'BM::TCT', `

`min_write_label => 'GH', `

`def_label   => 'BM::TCT'); `

`END;`

Ở đây do Trưởng chi nhánh Hà Nội có quyền truy cập dữ liệu của các chi nhánh còn lại nên nhãn max_read_label phải lớn hơn nhãn của các dòng dữ liệu trong bảng DUAN 






