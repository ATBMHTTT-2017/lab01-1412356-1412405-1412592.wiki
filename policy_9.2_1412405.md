
# 1. Tạo nhãn
Một nhãn dữ liệu bất kỳ đều có cú pháp sau LEVEL : COMPARTMENT1,...COMPARTMENTn : GROUP1,...,GROUPn
Nhãn sẽ quyết định người dùng có được truy xuất vào nó hay không bằng cách so sách nhãn của dữ liệu và nhãn của session user

Câu lệnh tạo nhãn:
`BEGIN`

`sa_label_admin.create_label` 

`(policy_name => 'ACCESS_LOCATIONS',`

`label_tag => 10000,` 

`label_value => 'PUB');`

`END;`

# 2. Áp dụng policy lên bảng dữ liệu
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

# 3. Gắn label cho user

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



