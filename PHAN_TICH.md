# Phân tích lỗi: hàng chờ đóng gói

## 1. Chuỗi nút sau ba lần `enqueue` ở mã hiện tại

Khi hàng rỗng, lần thêm TK101 đặt cả `head` lẫn `tail` vào nút TK101. Lần thêm TK102 nối nút mới sau TK101, nhưng mã không cập nhật `tail`. Lần thêm TK103 lại ghi đè liên kết sau TK101:

```text
head, tail
   |
   v
[TK101] -> [TK103] -> None

[TK102]   (không còn được nối từ head)
```

TK102 bị mất khỏi chuỗi mà hàng đợi duyệt được vì `tail` vẫn ở TK101 và `tail.next = node` ghi đè liên kết cũ.

## 2. Sửa `enqueue` và `peek`

Sau khi gắn nút mới (hoặc đặt `head` nếu hàng đang rỗng), `tail` phải luôn được cập nhật tới nút đó. Khi hàng không rỗng, liên kết mới được thêm bằng `self.tail.next = node`; sau cả hai nhánh, đặt `self.tail = node`.

Khi `enqueue` được sửa, ba nút được nối đúng thứ tự TK101 → TK102 → TK103. `peek()` cũ vẫn trả `self.tail.value`, tức TK103, trong khi đơn đầu hàng là nút `head`. Vì vậy, `peek()` cần trả `self.head.value`, đồng thời báo `IndexError("hàng đợi rỗng")` nếu `head` là `None`.

## 3. Hàng rỗng rồi thêm hai đơn

Sau khi lấy TK101 và TK102, chỉ còn TK103:

| Bước | `head` | `tail` | Chuỗi nút |
|---|---|---|---|
| Trước khi lấy TK103 | TK103 | TK103 | TK103 → None |
| Sau khi lấy TK103, đã sửa `dequeue` | `None` | `None` | Rỗng |
| Sau khi thêm TK104 | TK104 | TK104 | TK104 → None |

Nếu `dequeue` không đặt `tail` về `None`, `tail` vẫn tham chiếu nút TK103. Khi thêm TK104, hàng đợi sẽ nối nó vào sau nút cũ thay vì nhận biết hàng rỗng và đặt lại `head`; do đó `head` vẫn là `None`, khiến đơn mới không thể lấy ra.

## 4. Sửa `dequeue`; ý nghĩa của `tail is None`

Sau khi chuyển `head` sang nút kế tiếp, nếu `head` đã là `None` thì nút vừa lấy là nút cuối cùng. Cần đặt `self.tail = None` để cả hai đầu cùng phản ánh trạng thái rỗng. `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng và đặt nút mới làm cả `head` lẫn `tail`.

## 5. Độ phức tạp

| Thao tác | Big-O |
|---|---|
| `enqueue` | O(1) |
| `dequeue` | O(1) |
| `peek` | O(1) |
| `size` | O(1) |

Nếu không giữ `tail`, mỗi lần thêm phải đi từ `head` đến nút cuối để nối nút mới, nên `enqueue` tốn O(n).

## 6. Bộ dữ liệu kiểm thử

| Dữ liệu / thao tác | Kết quả mong đợi |
|---|---|
| Hàng một đơn: enqueue A, rồi dequeue | Trả A; `head` và `tail` đều `None`, kích thước bằng 0 |
| Lấy hết rồi thêm lại: enqueue A, dequeue, enqueue X, enqueue Y | Lần lượt dequeue được X rồi Y |
| `peek()` khi hàng rỗng | Báo `IndexError("hàng đợi rỗng")` |
| Thêm xen kẽ: enqueue A, enqueue B, dequeue, enqueue C, dequeue, dequeue | Lần lượt trả A, B, C |

## 7. Vì sao test kiểm tra `q.tail is None` sau khi lấy hết?

`dequeue()` có thể trả về giá trị đúng nhưng vẫn để `tail` trỏ tới nút đã lấy. Khi ấy hàng đợi có vẻ rỗng qua `head`, nhưng trạng thái hai đầu không nhất quán. Lần `enqueue` sau có thể nối vào nút cũ mà không cập nhật `head`, làm đơn mới không thể được lấy ra. Kiểm tra `tail is None` xác nhận invariant của hàng rỗng, không chỉ xác nhận giá trị trả về.
