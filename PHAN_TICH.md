# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

- Trong lần gọi đầu `play_now(playlist, "ZM003")`, lệnh `prev.next = prev.next.next` gỡ node `"ZM003"` khỏi liên kết nhưng **không giảm `playlist.size`**.
- Sau đó hàm gọi `playlist.add_first("ZM003")`, dòng `self.size += 1` bên trong `add_first` làm `size` tăng từ `4` lên **`5`**.
- Thiếu dòng **`playlist.size -= 1`** khi gỡ node cũ (hoặc nối trực tiếp chính node đã gỡ lên `head` mà không gọi `add_first`, giúp giữ nguyên `size`).

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

- Ở lần gọi thứ hai `play_now(playlist, "ZM004")`, `"ZM004"` đang là node cuối (`playlist.tail`). Sau khi gỡ bằng `prev.next = prev.next.next` (`ZM002.next = None`), **`playlist.tail` vẫn trỏ tới node `"ZM004"` cũ đã bị tách khỏi chuỗi**.
- Lệnh cần thêm ngay khi gỡ (trước khi tách liên kết):

```python
if target is playlist.tail:
    playlist.tail = prev
```

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

- Vòng lặp `while prev.next is not None:` bắt đầu từ `prev = playlist.head` và chỉ kiểm tra `prev.next.value`, nên **không bao giờ xét tới node `head`**.
- Khi `"ZM004"` đang ở `head`, vòng lặp duyệt hết phần đuôi mà không thấy, thoát khỏi vòng lặp rồi vẫn chạy tiếp `playlist.add_first("ZM004")`, tạo thêm một node `"ZM004"` nữa ở đầu danh sách -> thành **hai bài `ZM004`**.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

- Khi tìm `"ZM999"`, vòng `while` chạy tới cuối chuỗi (`prev.next is None`) rồi kết thúc bình thường mà không có cơ chế phát hiện "không tìm thấy".
- Ngay sau vòng `while`, code vẫn thực thi `playlist.add_first("ZM999")` (chèn bài lạ vào đầu danh sách) và luôn thực hiện `return True`.

## 5. Vì sao ZM005 không xuất hiện?

- Do lần gọi thứ hai không cập nhật `tail` về `"ZM002"`, con trỏ `playlist.tail` vẫn kẹt ở **node `"ZM004"` cũ đã bị cắt khỏi danh sách từ `head`**.
- Khi gọi `playlist.add_last("ZM005")`, phương thức nối `"ZM005"` vào sau node `"ZM004"` bị cô lập đó (chứ không nối sau `"ZM002"`), nên khi duyệt từ `head` (`ZM004 -> ZM003 -> ZM001 -> ZM002 -> None`) sẽ không thấy `"ZM005"`.

## 6. Vì sao danh sách rỗng báo AttributeError?

- Trên danh sách rỗng, `playlist.head` bằng `None`, nên `prev = playlist.head` gán `prev = None`.
- Dòng `while prev.next is not None:` lập tức truy cập `None.next`, làm Python ném lỗi `AttributeError: 'NoneType' object has no attribute 'next'`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Kiểm tra `playlist.head is None`, không đụng vào con trỏ `.next` | `False` |
| Bài đã ở đầu | Kiểm tra `playlist.head.value == code`, giữ nguyên danh sách | `True` |
| Bài ở giữa | Tách `target = prev.next` khỏi vị trí cũ (`prev.next = target.next`), nối `target` lên đầu (`target.next = playlist.head`, `playlist.head = target`), giữ nguyên `tail` và `size` | `True` |
| Bài ở cuối | Tách `target` khỏi cuối (`prev.next = None`), cập nhật `playlist.tail = prev`, rồi đưa `target` lên `head`, giữ nguyên `size` | `True` |
| Không có bài | Duyệt hết danh sách không thấy `code`, giữ nguyên danh sách | `False` |

## 8. Big-O thời gian của play_now và lý do

- **Big-O thời gian:** **`O(n)`** (với `n` là số bài trong danh sách).
- **Lý do:** Phần quyết định chi phí là vòng lặp duyệt tuần tự từ `head` để tìm node đứng trước `code` (trường hợp xấu nhất khi bài nằm ở cuối hoặc không có trong danh sách phải xét qua toàn bộ `n` node). Sau khi xác định được `prev`, các thao tác tách node, cập nhật `tail` và đưa lên `head` đều chỉ tốn `O(1)`.
