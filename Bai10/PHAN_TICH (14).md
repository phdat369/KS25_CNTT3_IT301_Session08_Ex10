# Phân tích và thiết kế: lịch sử "Nghe gần đây"

## 1. Input / Output

| Chức năng                 | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ                                          | Trả về trong các bẫy                                                                                                                               |
| --------------------------- | ---------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `record(code, title)`     | str                          | Trả về mã bài hát và tên bài hát                      | Bài đã có: Đã đưa lên đầu: ...; bài đang ở đầu: Bài ... đang ở đầu lịch sử.; vượt limit: thêm thông báo bỏ bài cũ nhất |
| `remove_song(code)`       | str                          | Đã xóa khỏi lịch sử                                      | Không tìm thấy mã bài hát                                                                                                                        |
| `to_lines()`              |                              | List[str] chứa các bài từ mới đến cũ, đánh số từ 1 | Lịch sử đang trống                                                                                                                                 |
| `to_lines_oldest_first()` |                              | List[str] chứa các bài từ mới đến cũ, đánh số từ 1 | Lịch sử đang trống                                                                                                                                 |

## 2. Giải pháp

Cách tổ chức mã để không lặp các đoạn sửa liên kết:

Nên xây dựng hai phương thức hỗ trợ bên trong lớp RecentHistory:

1. _detach(node)

Gỡ một Node khỏi vị trí hiện tại.

Kiểm tra Node có Node phía trước hay không.

Kiểm tra Node có Node phía sau hay không.

Cập nhật head, tail, prev, next phù hợp.

Giảm size đi 1

2. _add_first(node)

Đưa một Node có sẵn lên đầu danh sách.

Nếu danh sách đang trống, cho head và tail cùng trỏ đến Node đó.

Nếu danh sách có bài, nối Node mới với head cũ.

Cập nhật head và tăng size lên 1

Hình vẽ bốn trường hợp gỡ node và các liên kết phải sửa:

| Trường hợp  | Liên kết phải sửa                                              |
| -------------- | ------------------------------------------------------------------ |
| Node ở đầu  | head = B<br /> B.prev = None<br />A.prev = None<br />A.next = None |
| Node ở giữa  | A.next = C<br />C.prev = A<br />B.prev = None<br /> B.next = None  |
| Node ở cuối  | tail = B<br />B.next = None<br /> C.prev = None<br />C.next = None |
| Node duy nhất | head = None<br />tail = None<br />A.prev = None<br />A.next = None |

## 3. Mã giả của record (đủ bốn nhánh)

Bước 1: Chuẩn hóa dữ liệu

Chuyển code thành chữ hoa và bỏ khoảng trắng hai đầu.

Bỏ khoảng trắng hai đầu của title.

Tạo chuỗi value = code + " - " + title.

Bước 2: Tìm bài trong lịch sử

Duyệt danh sách từ head theo next.

So sánh mã bài trong dữ liệu Node với code cần tìm.

Nhánh 1: Bài đã tồn tại và đang ở đầu

Nếu tìm thấy Node và Node đó chính là head:

Không thay đổi danh sách.

Trả về Bài MÃ_BÀI đang ở đầu lịch sử.

Nhánh 2: Bài đã tồn tại nhưng không ở đầu

Gọi _detach(node) để gỡ Node khỏi vị trí cũ.

Gọi _add_first(node) để đưa chính Node đó lên đầu.

Không tạo Node mới.

size cuối cùng không thay đổi.

Trả về Đã đưa lên đầu: MÃ_BÀI - TÊN_BÀI.

Nhánh 3: Bài chưa tồn tại và lịch sử chưa vượt giới hạn

Tạo Node mới chứa value.

Gọi _add_first(node) để thêm vào đầu danh sách.

Trả về Đã ghi: MÃ_BÀI - TÊN_BÀI.

Nhánh 4: Bài chưa tồn tại và lịch sử vượt giới hạn

Tạo Node mới chứa value.

Gọi _add_first(node).

Nếu size > limit:

Lưu lại dữ liệu của tail.

Gỡ Node cuối bằng _detach(tail).

Trả về thông báo ghi bài mới kèm bài cũ nhất bị bỏ.

Nếu chưa vượt giới hạn thì chỉ trả về thông báo ghi bài mới.

## 4. Big-O thời gian (n là số bài trong lịch sử)

| Chức năng               | Big-O | Lý do                                                  |
| ------------------------- | ----- | ------------------------------------------------------- |
| `record`                | O(n)  | Phải duyệt cả danh sách                             |
| `remove_song`           | O(n)  | Phải duyệt cả danh sách để tìm bài cần xóa    |
| `to_lines`              | O(n)  | Duyệt từ head đến tail, mỗi Node đi qua một lần |
| `to_lines_oldest_first` | O(n)  | Duyệt từ tail về head, mỗi Node đi qua một lần   |

Trong `record`: bước O(n) là Duyệt từ head theo next để tìm bài có mã trùng với code, bước O(1) là Gỡ Node bằng _detach(), thêm Node vào đầu bằng _add_first(), kiểm tra và xóa bài cũ nhất ở tail
