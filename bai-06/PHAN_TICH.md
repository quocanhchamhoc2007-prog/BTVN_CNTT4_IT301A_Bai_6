# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?
Phương thức add_first() thêm một node mới vào đầu danh sách và tăng size thêm 1.
Vì vậy, số bài tăng từ 4 lên 5 dù thực tế danh sách chỉ có 4 node.
Cách sửa: Sau khi gỡ node khỏi danh sách, cần thêm:
playlist.size -= 1
Để khi gọi add_first(), số bài được tăng lại và giữ nguyên bằng 4.

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm
Ở lần gọi thứ hai, ZM004 đang là node cuối danh sách: 
Khi thực hiện lệnh:
prev.next = prev.next.next
Node ZM004 bị tách khỏi danh sách, nhưng playlist.tail vẫn trỏ tới node ZM004 cũ.
Lúc này, tail không còn trỏ tới node cuối thực tế của danh sách.
Cách sửa: Khi node cần gỡ chính là tail, cần cập nhật tail về node đứng trước nó:
playlist.tail = prev

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?
Ở lần gọi thứ ba, ZM004 đã nằm ở đầu danh sách.
Tuy nhiên, vòng lặp:

prev = playlist.head
while prev.next is not None:
chỉ kiểm tra prev.next.value, tức là kiểm tra các node đứng sau head, không kiểm tra trực tiếp node head.
Vì vậy, chương trình không phát hiện ZM004 đã ở đầu.
Vòng lặp kết thúc mà không gỡ được node cũ. Sau đó, chương trình vẫn gọi:
playlist.add_first(code)
Kết quả là một node ZM004 mới được thêm vào đầu, trong khi node ZM004 cũ vẫn còn trong danh sách

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?
ZM999 không tồn tại trong danh sách.
Vòng lặp while lần lượt duyệt các node cho đến node cuối cùng. Khi prev.next bằng None, điều kiện vòng lặp sai và vòng lặp kết thúc.
Tuy nhiên, chương trình cũ không kiểm tra xem đã tìm thấy bài hay chưa.
Sau khi vòng lặp kết thúc, chương trình vẫn thực hiện:
playlist.add_first(code)
return True
Do đó, ZM999 vẫn được thêm vào danh sách dù không tồn tại trước đó và hàm luôn trả về True.

## 5. Vì sao ZM005 không xuất hiện?
Ở lần gọi thứ hai, khi gỡ ZM004, chương trình không cập nhật playlist.tail.
Vì vậy, tail vẫn trỏ tới node ZM004 cũ đã bị tách khỏi danh sách.
Khi gọi:
playlist.add_last("ZM005")
Phương thức add_last() sử dụng tail để nối node mới vào cuối danh sách.
Do tail đang trỏ sai node, ZM005 được nối vào node ZM004 cũ thay vì node cuối thực tế đang được liên kết từ head.
Vì vậy, khi duyệt danh sách từ head, không thể nhìn thấy ZM005.
## 6. Vì sao danh sách rỗng báo AttributeError?
Khi danh sách rỗng:
playlist.head is None
Nhưng chương trình vẫn thực hiện:
prev = playlist.head
while prev.next is not None:
Lúc này prev bằng None, nên không thể truy cập thuộc tính next.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng |Không thực hiện thao tác, vì không có node để tìm kiếm. | False|
| Bài đã ở đầu | Giữ nguyên danh sách, không cần gỡ và thêm lại.| true |
| Bài ở giữa |Gỡ node khỏi vị trí cũ, giảm size, sau đó thêm node lên đầu. | true|
| Bài ở cuối | Cập nhật tail về node đứng trước, gỡ node, giảm size, sau đó thêm node lên đầu.|True |
| Không có bài | Giữ nguyên danh sách, không thêm node mới.|False |

## 8. Big-O thời gian của play_now và lý do
Độ phức tạp thời gian của hàm play_now là:
O(n) với n là số node trong danh sách phát.
Kiểm tra danh sách rỗng và bài ở đầu: O(1).
Duyệt danh sách để tìm bài cần phát: O(n) trong trường hợp xấu nhất, khi phải duyệt toàn bộ danh sách.
Gỡ node và cập nhật các liên kết: O(1) sau khi đã tìm được node và node đứng trước.
Thêm node lên đầu: O(1).
