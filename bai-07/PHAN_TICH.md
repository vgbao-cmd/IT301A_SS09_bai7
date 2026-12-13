# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| Khởi tạo | `[]` | — |
| `add("YC01")` | `[YC01]` | `None` |
| `add("YC02")` | `[YC01, YC02]` | `None` |
| `add("YC03")` | `[YC01, YC02, YC03]` | `None` |
| `add_urgent("GAP1")` | `[YC01, YC02, YC03, GAP1]` | `None` |
| `serve()` lượt 1 | `[YC01, YC02, YC03]` | `GAP1` |
| `serve()` lượt 2 | `[YC01, YC02]` | `YC03` |
| `serve()` lượt 3 | `[YC01]` | `YC02` |
| `add("YC04")` | `[YC01, YC04]` | `None` |
| `serve()` lượt 4 | `[YC01]` | `YC04` |
| `serve()` lượt 5 | `[]` | `YC01` |
| `serve()` lượt 6 | `[]` | Không trả về; phát sinh `IndexError` |

ADT đang hoạt động là **ngăn xếp (LIFO)**: cả hai cách thêm đều dùng `append` ở bên phải, và `serve()` dùng `pop()` cũng ở bên phải. Lỗi ở lượt 6 xảy ra khi Python đang tính các đối số cho lệnh `print` thứ hai, nên lệnh đó và dòng in lịch sử đều không chạy.

## 2. Vì sao GAP1 vẫn ra đầu tiên

`GAP1` được thêm cuối cùng trước lượt phục vụ đầu tiên, nên nằm đúng đầu bên phải mà `pop()` lấy ra. Đây là hệ quả của LIFO, không phải do có ưu tiên. Nếu gọi `add("X")` ngay sau `add_urgent("GAP1")` và trước lượt phục vụ đầu tiên, `X` nằm bên phải `GAP1` và sẽ được phục vụ trước.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

Quy ước đầu hàng ở bên trái. Giữ `add()` dùng `append()` để xếp yêu cầu thường vào cuối, đổi `add_urgent()` sang `appendleft()` và đổi `serve()` sang `popleft()` khi có yêu cầu. Yêu cầu thường được phục vụ theo FIFO; yêu cầu gấp chen vào đầu hàng. Nếu thêm `G1` rồi `G2` trước khi phục vụ, đầu hàng là `[G2, G1, ...]`, nên `G2` ra trước. Điều này đúng đặc tả: yêu cầu gấp đến sau đứng trước yêu cầu gấp đến trước.

## 4. Hàng rỗng

`serve()` kiểm tra `if not self.waiting:` và trả `None` trước khi lấy phần tử. Không ghi `None` vào `recent`: không có yêu cầu nào thực sự được phục vụ, và ghi `None` có thể đẩy một mã hợp lệ ra khỏi lịch sử. Giao diện có thể dùng giá trị `None` để hiện “Không còn yêu cầu”.

## 5. recent với maxlen

Với `deque(maxlen=3)` và `appendleft()`, mã mới nhất nằm bên trái. Nếu đã đủ ba mã, khi thêm mã mới, deque tự bỏ mã cũ nhất ở bên phải. Ví dụ, từ `[C, B, A]`, thêm `D` cho kết quả `[D, C, B]`, bỏ `A`.

Nếu đổi sang `append()`, mã mới nhất nằm bên phải và mã cũ nhất tự bị bỏ ở bên trái. Khi đó `recent_list()` cần trả `list(reversed(self.recent))` để vẫn hiển thị mã mới nhất trước.

## 6. Bộ dữ liệu thử

Mỗi bộ dữ liệu bắt đầu với một `SupportDesk` mới. Cột “Gần nhất” là kết quả của `recent_list()` sau chuỗi thao tác.

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: gọi `serve()` ngay | Trả `None`; gần nhất `[]` | Khớp |
| Chỉ có yêu cầu gấp: thêm gấp `G1`, `G2`, rồi phục vụ hai lượt | Phục vụ `[G2, G1]`; gần nhất `[G1, G2]` | Khớp |
| Thêm thường `A`, `B`, `C`, `D`, `E`, rồi phục vụ năm lượt | Phục vụ `[A, B, C, D, E]`; gần nhất `[E, D, C]` | Khớp |
| Thêm thường `A`, `B`; phục vụ; thêm thường `C`; phục vụ; thêm gấp `G`; phục vụ ba lượt | Phục vụ `[A, B, G, C, None]`; gần nhất `[C, G, B]` | Khớp |

## 7. Độ phức tạp sau khi sửa

| Thao tác | Thời gian | Lý do |
|---|---|---|
| `add(code)` | O(1) | Một lần `append()` ở cuối deque. |
| `add_urgent(code)` | O(1) | Một lần `appendleft()` ở đầu deque. |
| `serve()` | O(1) | Kiểm tra rỗng; nếu có yêu cầu, gọi `popleft()` và cập nhật `recent` bằng `appendleft()`. |
| `recent_list()` | O(1) | Tạo danh sách từ tối đa ba mã. Nếu giới hạn là biến `k`, chi phí là O(r) với `r` là số mã hiện có trong lịch sử (`r ≤ k`). |
