# Phân tích và thiết kế: sao kê BIDV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem sao kê | Không | Danh sách giao dịch | Sổ rỗng không có dòng giao dịch |
| Thêm | Ngày, số tiền, nội dung (str) | Mã và vị trí chèn | Ngày phải có dạng YYYY-MM-DD; Số tiền phải là số nguyên khác 0, từ -500000000 đến 500000000; Nội dung phải có từ 1 đến 30 ký tự |
| Tra khoảng | Hai ngày (str) | Giao dịch, số lượng, tiền vào và ra | Khoảng ngày không hợp lệ: <từ> - <đến>; ngày sai báo lỗi; khoảng rỗng có 0 giao dịch và tổng 0đ |
| Đo | Không | Bảng thời gian 3 kích thước | Dùng cùng 200 khoảng ngày |
| Thoát | Không | Số giao dịch và lời chào | Lựa chọn sai báo lỗi và hiện lại menu |

## 2. Luồng chương trình

Tạo sổ mẫu → hiện menu → nhập lựa chọn → gọi hàm tương ứng → in kết quả → quay lại menu

Nếu có ValueError thì in Lỗi: kèm thông báo, nếu chọn 5 thì thoát

Khi thêm, kiểm tra toàn bộ dữ liệu trước khi chèn và tăng mã

## 3. Chọn bisect_left / bisect_right; bảng hai mốc

Dùng bisect_left tìm vị trí đầu tiên có ngày >= ngày đầu, bisect_right tìm vị trí đầu tiên có ngày > ngày cuối

| Khoảng ngày | i | j | j - i |
|---|---:|---:|---:|
| 01/12 - 05/12 | 0 | 6 | 6 |
| 05/12 - 05/12 | 3 | 6 | 3 |
| 06/12 - 07/12 | 6 | 6 | 0 |
| 01/11 - 30/11 | 0 | 0 | 0 |

Lấy rows[i:j] để giữ đủ giao dịch ở hai đầu

Thêm ngày 05/12 dùng bisect_right được vị trí 6, đứng sau các giao dịch cùng ngày

## 4. List dates song song

List dates giúp so sánh trực tiếp ngày, không cần tạo lại danh sách ngày mỗi lần tra hoặc so sánh cả tuple

Khi thêm phải chèn cùng vị trí vào hai list, tốn O(n) do dịch phần tử, bộ nhớ thêm O(n) cho dates

## 5. Số đo và Big-O

Phiên bản Python, máy đo: Python 3.13.5, môi trường kiểm thử, chưa đo trên MacBook cá nhân

| n | Duyệt cả sổ (ms) | Bisect (ms) |
|---:|---:|---:|
| 20000 | 359.24 | 0.69 |
| 40000 | 832.04 | 1.32 |
| 80000 | 2301.67 | 7.8 |

Đo bằng timeit với 200 khoảng ngày giống nhau, duyệt cả sổ tăng rõ khi n gấp đôi, bisect nhanh hơn nhiều nhưng số đo nhỏ có thể dao động

period_scan O(n), bounds O(log n), period và summary O(log n + k) với k là số giao dịch trong khoảng

Bộ kiểm tra gốc đạt 4/4 mục, gồm 20000 lần tra trên 200000 giao dịch trong giới hạn 2 giây
