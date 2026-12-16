# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 thứ tự) | Chọn thứ tự 1 hoặc 2 (str) | 1: in lịch sử từ mới nhất về cũ nhất (to_text_backward); 2: in từ cũ nhất tới mới nhất (to_text); sau đó in `<n> mục` | Lịch sử rỗng in `None` và `0 mục`; chọn thứ tự sai in: Lựa chọn không hợp lệ. |
| 2 | Tên phim (str) | Đã ghi `<tên>` vào lịch sử. Nếu vượt 6 mục in thêm: Đã bỏ mục cũ nhất: `<tên cũ>`. | Tên trống hoặc dài hơn 40 ký tự in: Lỗi: Tên phim phải có từ 1 đến 40 ký tự (lịch sử giữ nguyên) |
| 3 | Không cần nhập | Đã xóa `<tên>` khỏi lịch sử. | Lịch sử rỗng in: Lỗi: Lịch sử xem đang trống |
| 4 | Tên phim cũ (str) | Đã nhập `<tên>` vào đầu lịch sử. | Tên sai in: Lỗi: Tên phim phải có từ 1 đến 40 ký tự; đã đủ 6 mục in: Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ |
| Menu chính | Lựa chọn 1-5 (str) | Chạy đúng chức năng; chọn 5 in Hẹn gặp lại trên Galaxy Play! rồi dừng | Nhập sai (chữ, số ngoài 1-5, Enter trống) in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo lịch sử mẫu gồm 4 mục bằng `make_history()` (head là mục cũ nhất, tail là mục vừa xem).
2. Lặp vô hạn (`while True`):
   - In menu chính 1-5 và đọc lựa chọn từ người dùng.
   - Chọn 1: hiện menu phụ (1 mới nhất trước, 2 cũ nhất trước) rồi gọi `to_text_backward()` hoặc `to_text()`, in thêm `<size> mục`.
   - Chọn 2: nhập tên phim, gọi `watch()` để kiểm tra tên, thêm vào cuối (`add_last`), nếu `size > 6` thì gọi `remove_first()` bỏ mục cũ nhất; sai báo `ValueError` thì in `Lỗi: ...`.
   - Chọn 3: gọi `undo_last()` xóa node `tail` bằng `remove_last()`; lịch sử rỗng thì bắt lỗi và in `Lỗi: Lịch sử xem đang trống`.
   - Chọn 4: nhập tên phim cũ, gọi `import_old()` kiểm tra tên trước rồi kiểm tra chưa đủ 6 mục mới `add_first()`.
   - Chọn 5: in lời chào rồi `break` thoát chương trình.
   - Nhập khác 1-5: báo lựa chọn không hợp lệ và quay lại menu.

## 3. Sơ đồ prev, next

### Trường hợp có 3 node (`size = 3`):

Trước khi xóa:
```text
           head                     tail
            |                        |
None <- [A] <-> [B] <-> [C] -> None
```

Sau `remove_first()` (xóa `A`, `size = 2`):
```text
           head          tail
            |             |
None <- [B] <-> [C] -> None
```
(`head` dời sang `B`, gán `head.prev = None`, `tail` vẫn ở `C`.)

Sau `remove_last()` từ trạng thái 3 node (xóa `C`, `size = 2`):
```text
           head          tail
            |             |
None <- [A] <-> [B] -> None
```
(`tail` lùi về `B`, gán `tail.next = None`, `head` vẫn ở `A`.)

### Trường hợp có 1 node (`size = 1`):

Trước khi xóa:
```text
        head, tail
            |
None <- [A] -> None
```

Sau `remove_first()` hoặc `remove_last()` (xóa node duy nhất `A`, `size = 0`):
```text
head = None, tail = None
```
(Cả `head` và `tail` đều về `None`, không truy cập `.prev` hay `.next` trên `None`.)

## 4. Danh sách đơn và danh sách đôi

| Thao tác | Danh sách đơn (Big-O) | Danh sách đôi (Big-O) | Ghi chú |
|---|---|---|---|
| `add_first` | O(1) | O(1) | Chỉ tạo node mới và nối vào `head` |
| `add_last` | O(1) | O(1) | Có con trỏ `tail` nên nối thẳng vào cuối |
| `remove_first` | O(1) | O(1) | Dời `head = head.next` (danh sách đôi gán thêm `head.prev = None`) |
| `remove_last` | O(n) | O(1) | Danh sách đơn phải duyệt từ `head` để tìm node đứng ngay trước `tail`; danh sách đôi lùi thẳng qua `tail.prev` |
| In mới nhất trước (từ cuối về đầu) | O(n) (phải đảo hoặc dùng bộ nhớ phụ O(n)) | O(n) (duyệt ngược trực tiếp) | Danh sách đôi đi thẳng từ `tail` theo `prev`, không cần đảo ngược danh sách |

Bộ nhớ thêm mỗi node: danh sách liên kết đôi cần lưu thêm 1 con trỏ `prev` ở mỗi node so với danh sách liên kết đơn (tốn thêm khoảng 1 tham chiếu mỗi node), đổi lại xóa ở cuối đạt O(1) và duyệt ngược từ `tail` làm trực tiếp được.
