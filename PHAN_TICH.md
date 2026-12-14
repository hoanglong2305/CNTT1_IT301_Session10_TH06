# Phân tích và thiết kế: màn hình bếp Jollibee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem màn hình | "1" (str) | Từng đơn <mã> \| <món> và Đang hiện <k>/6 đơn | Màn hình trống: chỉ in Đang hiện 0/6 đơn |
| 2. Thêm đơn | "2", tên món (str, 1–40 ký tự sau strip) | - Còn chỗ (**Bẫy 2**): Đã thêm <mã>: <món>.<br>- Đủ 6 đơn (**Bẫy 1**): thêm dòng <mã cũ nhất> rời màn hình. | **Bẫy 4** (rỗng, chỉ khoảng trắng, > 40 ký tự): Lỗi: Tên món phải có từ 1 đến 40 ký tự (không tăng issued) |
| 3. Bếp làm xong đơn | "3", mã đơn (str, strip().upper()) | Xóa đơn khỏi màn hình, in Đã xong <mã>: <món>. | **Bẫy 4** (mã không có trên màn hình): Lỗi: Đơn <MÃ> không có trên màn hình |
| 4. Đo 3 cách giữ N đơn | "4" (str) | Bảng n \| del items[0] (ms) \| cắt lát (ms) \| deque (ms) cho N = 1000, 2000, 4000 (m = 20000) | **Bẫy 3** (m < N): giữ đủ m phần tử đúng thứ tự |
| 5. Thoát | "5" (str) | Bếp đóng ca. Tạm biệt! và kết thúc | EOFError / KeyboardInterrupt: in lời tạm biệt rồi thoát |
| Nhập menu sai | Chuỗi khác "1"–"5" (str) | — | **Bẫy 4**: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo board = make_board() (5 đơn JB001–JB005, deque(maxlen=6)).
2. Lặp menu cho đến khi chọn 5:
   - In menu, đọc choice.
   - 1: duyệt board.orders in danh sách đơn và số lượng <k>/6.
   - 2: nhập tên món → gọi add_order (kiểm tra 1–40 ký tự → tăng issued → lưu orders[0] nếu đã đủ 6 → append) → in kết quả hoặc Lỗi: ....
   - 3: nhập mã đơn → gọi finish (chuẩn hóa chữ hoa → tìm và remove) → in kết quả hoặc Lỗi: ....
   - 4: gọi bench_window((1000, 2000, 4000)) bằng timeit → in bảng kết quả.
   - 5: in Bếp đóng ca. Tạm biệt! và thoát.
   - Khác: báo lựa chọn không hợp lệ, lặp lại menu.

## 3. Ba cách giữ N phần tử gần nhất

| Cách | Mỗi lần thêm (Big-O theo N) | m lần thêm |
|---|---|---|
| del items[0] | $O(N)$ | $O(m \cdot N)$ |
| cắt lát | $O(N)$ | $O(m \cdot N)$ |
| deque(maxlen) | $O(1)$ | $O(m)$ |

Phiên bản Python, máy đo: Python 3.14.5, Windows 11 (AMD64), m = 20.000.

| N | del items[0] (ms) | cắt lát (ms) | deque (ms) |
|---|---|---|---|
| 1.000 | 7.2 | 40.7 | 0.6 |
| 2.000 | 13.2 | 78.6 | 0.6 |
| 4.000 | 25.5 | 134.0 | 0.6 |

Khi $N$ gấp đôi:
- del items[0]: tăng ~1,8–1,9 lần (gần 2 lần — tuyến tính theo $N$).
- cắt lát: tăng ~1,7–1,9 lần (gần 2 lần) và chậm hơn del 5–6 lần vì mỗi vòng đều tạo list mới.
- deque(maxlen): tăng ~1,0 lần (gần như không đổi ở mức 0.6 ms).

## 4. finish và kết luận

- **Với màn hình 6 đơn:** finish dùng remove trên deque có độ phức tạp $O(N)$, nhưng $N = 6$ cố định nên tối đa chỉ duyệt và dịch 6 phần tử — tương đương $O(1)$, rất nhanh và code gọn.
- **Nếu $N = 100.000$:** remove trên deque phải quét và dịch hàng chục nghìn phần tử mỗi lần gọi, gây chậm rõ rệt. Khi đó nên dùng OrderedDict (hoặc dict Python 3.7+) để thêm, đẩy đơn cũ nhất và xóa theo mã đều đạt $O(1)$.
- **Kết luận cho Jollibee:** Dùng deque(maxlen=6) cho màn hình bếp tại cửa hàng; thay list bằng deque(maxlen=N) cho hệ thống báo cáo giữ $N$ sự kiện gần nhất để giảm từ $O(m \cdot N)$ xuống $O(m)$.
