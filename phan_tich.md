# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 - Xem toàn bộ | Lựa chọn `1` (str) | Mã giao dịch, loại, số tiền và số dư sau mỗi giao dịch | Sổ quỹ chưa có giao dịch nếu sổ rỗng |
| 1 - Xem gần nhất | Lựa chọn `2` (str), số giao dịch `k` (int) | In tối đa `k` giao dịch mới nhất trước | `Lỗi: Số giao dịch phải là số nguyên dương` nếu nhập không phải số nguyên hoặc `k <= 0` |
| 2 - Ghi giao dịch | Loại giao dịch (str), số tiền (str) | In mã giao dịch mới và số dư sau khi ghi | `Lỗi: Loại giao dịch phải là THU hoặc CHI`; `Lỗi: Số tiền phải là số nguyên dương`; `Lỗi: Không đủ tiền trong quỹ: số dư ...` |
| 3 - Tổng thu, chi | Lựa chọn `1` (str) | In tổng thu, tổng chi và số dư cuối | Không có bẫy dữ liệu |
| 3 - Top khoản chi | Lựa chọn `2` (str) | In tối đa 3 khoản chi lớn nhất theo thứ tự giảm dần | `Chưa có khoản chi nào.` nếu chưa có giao dịch CHI |
| 4 - Đo hiệu năng | Không cần dữ liệu nhập | In thời gian tính số dư và kích thước list sổ với 20.000, 40.000 và 80.000 giao dịch | Không có bẫy dữ liệu |
| Menu chính, menu phụ | Lựa chọn (str) | Thực hiện chức năng tương ứng | `Lựa chọn không hợp lệ.` hoặc `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo sổ quỹ bằng `make_book()`.
2. Hiển thị menu chính gồm 5 chức năng.
3. Người dùng nhập lựa chọn:
   - `1`: Mở menu xem sổ quỹ.
     - `1`: Duyệt sổ một lượt và in từng giao dịch kèm số dư sau giao dịch.
     - `2`: Nhập số lượng `k`, lấy tối đa `k` giao dịch cuối sổ và in theo thứ tự mới nhất trước.
   - `2`: Nhập loại giao dịch và số tiền. Gọi `add_tx()` để kiểm tra dữ liệu. Nếu hợp lệ, thêm giao dịch vào cuối sổ; nếu không hợp lệ, in lỗi và giữ nguyên sổ.
   - `3`: Mở menu báo cáo.
     - `1`: Gọi `totals()` để tính tổng thu, tổng chi và số dư cuối.
     - `2`: Gọi `top_expenses()` để lấy 3 khoản chi lớn nhất.
   - `4`: Gọi `benchmark()` để đo thời gian tính số dư và kích thước list sổ.
   - `5`: In số dư cuối ca và kết thúc chương trình.
4. Nếu lựa chọn không hợp lệ, thông báo lỗi và quay lại menu chính hoặc menu phụ.
5. Các chức năng nghiệp vụ được đặt trong `so_quy.py`; phần nhập xuất và menu được đặt trong `main.py`.

## 3. Hai cách tính số dư từng dòng

Gọi `n` là số giao dịch trong sổ.

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | 1 + 2 + ... + n = n(n + 1) / 2 | O(n²) | 800.020.000 lượt xử lý giao dịch |
| Một lượt duyệt | n lượt xử lý giao dịch | O(n) | 40.000 lượt xử lý giao dịch |

**Giải thích:**

- Cách cộng lại từ đầu tính số dư bằng cách duyệt từ giao dịch đầu tiên đến giao dịch hiện tại. Khi tính đến giao dịch thứ `n`, chương trình phải duyệt lại toàn bộ các giao dịch trước đó.
- Cách một lượt duyệt chỉ giữ một biến số dư hiện tại. Mỗi giao dịch được xử lý đúng một lần rồi lưu số dư vào danh sách kết quả.
- Với 40.000 giao dịch, cách thứ nhất cần xử lý khoảng 800 triệu lượt giao dịch, trong khi cách thứ hai chỉ cần 40.000 lượt.
- Vì vậy, `running_balances()` sử dụng cách một lượt duyệt để đạt độ phức tạp thời gian O(n).

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Điền phiên bản Python và thông tin máy sau khi chạy chương trình trên máy cá nhân.

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | Chưa đo | Chưa đo |
| 40.000 | Chưa đo | Chưa đo |
| 80.000 | Chưa đo | Chưa đo |

**Nhận xét:**

- Khi số giao dịch tăng gấp đôi, thời gian tính số dư của thuật toán O(n) dự kiến cũng tăng gần gấp đôi.
- Kích thước list sổ tăng theo số lượng phần tử được lưu trữ.
- `sys.getsizeof(book)` chỉ đo kích thước trực tiếp của đối tượng list, không bao gồm toàn bộ bộ nhớ của các list giao dịch và những đối tượng nằm bên trong.
- Thời gian thực tế phụ thuộc vào cấu hình máy, phiên bản Python và tình trạng hệ thống khi đo.
- Cần chạy chức năng 4 trên máy cá nhân để lấy số đo thực tế, không sử dụng số liệu giả định thay cho kết quả đo.
