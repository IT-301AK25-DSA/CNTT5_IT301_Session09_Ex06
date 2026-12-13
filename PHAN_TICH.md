# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Mã cũ chỉ gán `self.tail = node` trong nhánh rỗng, nhánh còn lại chỉ nối `self.tail.next = node` mà **không cập nhật tail**:

```python
if self.tail is None:
    self.head = node
    self.tail = node
else:
    self.tail.next = node      # thiếu self.tail = node
```

| Bước | head | tail | Ghi chú |
|---|---|---|---|
| `enqueue("TK101")` | TK101 | TK101 | hàng rỗng, đúng |
| `enqueue("TK102")` | TK101 | TK101 (sai) | TK101→TK102, nhưng tail vẫn ở TK101 |
| `enqueue("TK103")` | TK101 | TK101 (sai) | ghi vào `tail.next` tức TK101.next → **TK101→TK103**, TK102 bị ghi đè |

Chuỗi thực tế: `head → TK101 → TK103 → None`, còn `tail` trỏ về TK101 (nút đầu, không phải nút cuối).

TK102 bị mất vì lần `enqueue` thứ ba ghi đè đúng ô `next` của TK101 — ô mà TK102 đang nằm ở đó — do tail không được dời về TK102 sau lần thêm thứ hai.

Hệ quả dây chuyền: `dequeue()` trả TK101, rồi TK103, lúc này `head = None` nhưng `tail` vẫn là TK101 và `_size = 1`. Lần `dequeue` thứ ba thấy `head is None` nên báo `IndexError("hàng đợi rỗng")` **trong khi `size()` vẫn báo còn đơn** — đúng hiện tượng nhân viên phản ánh.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

Sửa `enqueue`: đưa `self.tail = node` ra ngoài `if`, để **cả hai** trường hợp tail đều trỏ tới nút mới.

```python
def enqueue(self, order):
    node = Node(order)
    if self.tail is None:
        self.head = node
    else:
        self.tail.next = node
    self.tail = node
    self._size += 1
```

Sau khi sửa `enqueue`, chuỗi nút đúng là `TK101→TK102→TK103` với `head = TK101`, `tail = TK103`. Nhưng `peek()` cũ trả `self.tail.value` — tức **đơn cuối hàng** (TK103), không phải đầu hàng. Vì thế màn hình "Đơn tiếp theo" hiện đơn vừa vào thay vì đơn đứng đầu. Sửa:

```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    return self.head.value      # đầu hàng là head
```

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue` và `peek`, **chưa** sửa `dequeue` (dequeue vẫn không đưa tail về `None`).

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| sau 3 `enqueue` | TK101 | TK103 | TK101→TK102→TK103 |
| `dequeue` → TK101 | TK102 | TK103 | TK102→TK103 |
| `dequeue` → TK102 | TK103 | TK103 | TK103 |
| `dequeue` → TK103 | `None` | TK103 (sai: còn trỏ nút cũ) | rỗng |
| `enqueue("TK104")` | `None` | TK104 | head=None, TK104 (mồ côi) |
| `enqueue("TK105")` | `None` | TK105 | TK104→TK105, head=None |
| `dequeue()` | — | — | `IndexError("hàng đợi rỗng")` dù `size() = 2` |

Sau lần `dequeue` lấy TK103, `head = None` nhưng `tail` **vẫn trỏ TK103** thay vì `None`. Vì `tail is not None`, `enqueue("TK104")` đi vào nhánh `else` và gắn nút mới vào sau TK103 — nút đã bị bỏ khỏi hàng. Chuỗi mới `TK104→TK105` treo lơ lửng, `head` vẫn `None`, nên không đơn nào lấy ra được: "hàng vừa rỗng mà có đơn mới vào thì đơn đó không đóng gói được".

## 4. Sửa dequeue; tail is None

```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    value = self.head.value
    self.head = self.head.next
    if self.head is None:       # vừa lấy nút cuối cùng
        self.tail = None        # tail cũng phải về None
    self._size -= 1
    return value
```

`enqueue` dựa vào `tail is None` để nhận biết hàng rỗng vì bất biến của hàng đợi là **`head is None` ⟺ `tail is None`**. Khi hàng rỗng thật, cả hai đều `None`, và chỉ lúc đó mới được tạo nút đầu tiên. Nếu `tail` còn trỏ nút cũ, `enqueue` tưởng hàng còn phần tử, nối vào chuỗi đã chết — đó chính là lỗi ở mục 3. Dùng `tail` (chứ không phải `head`) để kiểm tra rỗng là để chọn đúng nhánh gắn nút: nhánh rỗng phải gán cả `head` và `tail`, nhánh thường chỉ nối sau tail, vẫn O(1).

## 5. Big-O; nếu không có tail

| Thao tác | Thời gian | Ghi chú |
|---|---|---|
| `enqueue` | O(1) | nối sau tail, không duyệt chuỗi |
| `dequeue` | O(1) | lấy ở head |
| `peek` | O(1) | đọc head |
| `size` | O(1) | biến đếm `_size` |

Bộ nhớ phụ: O(1) cho mỗi thao tác (chỉ vài tham chiếu); cả hàng chờ tốn O(n) cho n nút.

Nếu **không có `tail`**, `enqueue` phải duyệt từ `head` tới nút cuối để nối vào → **O(n)** mỗi lần thêm, và thêm n đơn tốn O(n²).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: `enqueue("A")` rồi `peek`, `dequeue` | `peek` = "A", `dequeue` = "A", `size` = 0, `tail is None` | ✓ |
| Lấy hết rồi thêm lại: A,B → dequeue hết → enqueue X,Y | `tail is None` sau khi hết; dequeue ra X rồi Y | ✓ |
| `peek` khi rỗng | `IndexError("hàng đợi rỗng")` | ✓ |
| Thêm xen kẽ lấy: enqueue A,B → dequeue A → enqueue C → dequeue B,C | A rồi B rồi C, `size` về 0 | ✓ |

## 7. Vì sao test kiểm tra `q.tail is None` dù kết quả dequeue vẫn đúng?

Vì `dequeue` vẫn **trả về đúng giá trị** dù tail còn cũ: nó chỉ đọc `head` rồi dời `head`. Lỗi tail không làm sai kết quả trả về của lần lấy cuối, nó làm hỏng **trạng thái** của hàng — và chỉ bộc lộ ở lần `enqueue` kế tiếp. Nếu test chỉ so kết quả `dequeue`, lỗi sẽ lọt và chỉ nổ ở một ca khác (đúng kiểu "khó thấy" mà đề mô tả). Kiểm tra `q.tail is None` ngay sau khi lấy hết là kiểm tra **bất biến** tại đúng điểm hỏng, nên bắt được lỗi sớm và chỉ đích danh nguyên nhân.

## Kết luận

- Ba lỗi: `enqueue` không cập nhật `tail` (làm mất TK102, tail trỏ sai), `peek` trả `tail.value` thay vì `head.value`, `dequeue` không đưa `tail` về `None` khi lấy nút cuối (hàng rỗng không dùng lại được).
- Bản sửa chỉ thêm/sửa đúng ba chỗ đó, giữ nguyên tên lớp, phương thức, thuộc tính, thông báo lỗi, vẫn dùng chuỗi nút (không dùng list).
- `python hang_dong_goi.py` in đúng 3 dòng yêu cầu; `pytest -q` xanh 4/4.
