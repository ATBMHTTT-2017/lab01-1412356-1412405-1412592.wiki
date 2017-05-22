# 2. Áp dụng policy lên bảng dữ liệu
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

# 3. Gắn label cho user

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

