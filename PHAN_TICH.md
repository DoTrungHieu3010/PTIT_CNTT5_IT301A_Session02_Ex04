# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output
| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| normalize(complexity) | str | str chuẩn trong SUPPORTED | sai cách viết vẫn chuẩn hóa; không hỗ trợ trả về None |
| estimate_steps(complexity, n) | str, int | int (ít nhất 1) | n = 1 trả về 1; n <= 0 hoặc không hỗ trợ trả về None |
| growth_ratio(complexity, n1, n2) | str, int, int | float (làm tròn 1 chữ số) | một bên là None thì trả về None |
| fits_window(complexity, n, steps_per_second, seconds) | str, int, int, int | str báo Kịp hoặc Không kịp | không hỗ trợ hoặc n <= 0 thì trả về chuỗi báo lỗi |

## 2. Các bước chuẩn hóa
1. Bỏ khoảng trắng
2. Đổi sang chữ thường
3. Đổi 2 thành ^2 rồi đối chiếu sang SUPPORTED

| Cách viết | Sau bước 1 | Sau bước 2 | Kết quả |
|---|---|---|---|
| o(log N) | o(logN) | o(logn) | O(log n) |
| O( nlog n ) | O(nlogn) | o(nlogn) | O(nlog n) |
| O(n^2) | O(n^2) | o(n^2) | O(n^2) |

## 3. Mã giả của estimate_steps; vì sao dùng halvings
norm = normalize(complexity)
nếu norm là None hoặc n <= 0: trả về None
tính steps theo bảng (O(1) là 1, O(log n) là halvings(n), O(n) là n, O(n log n) là n * halvings(n), O(n^2) là n * n)
trả về max(1, steps)

Dùng halvings vì chỉ chia nguyên cho 2 nên chính xác, không bị lẻ như float

## 4. growth_ratio của O(n) và O(log n)
O(n) có số bước bằng n nên tỉ lệ luôn là n2 / n1
O(log n) tăng rất chậm (n gấp đôi mới tăng 1 bước) nên tỉ lệ chia ra luôn gần 1

## 5. Độ phức tạp
| Hàm | Thời gian | Lý do |
|---|---|---|
| halvings | O(log n) | mỗi lần chia đôi n |
| estimate_steps | O(log n) | chỉ chạy halvings khi có log, còn lại O(1) |

Ước lượng O(n^2) với n = 2.000.000 chạy tức thì vì chỉ làm đúng 1 phép nhân n * n chứ không chạy vòng lặp thật
