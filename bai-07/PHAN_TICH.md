# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| Khởi tạo | `deque()` | - |
| `add("YC01")` | `["YC01"]` | - |
| `add("YC02")` | `["YC01", "YC02"]` | - |
| `add("YC03")` | `["YC01", "YC02", "YC03"]` | - |
| `add_urgent("GAP1")` | `["YC01", "YC02", "YC03", "GAP1"]` | - |
| `serve()` lần 1 | `["YC01", "YC02", "YC03"]` | `"GAP1"` |
| `serve()` lần 2 | `["YC01", "YC02"]` | `"YC03"` |
| `serve()` lần 3 | `["YC01"]` | `"YC02"` |
| `add("YC04")` | `["YC01", "YC04"]` | - |
| `serve()` lần 4 | `["YC01"]` | `"YC04"` |
| `serve()` lần 5 | `[]` | `"YC01"` |
| `serve()` lần 6 | `[]` | `IndexError` |

ADT đang hoạt động: **ngăn xếp (Stack)**. Mã hiện tại dùng `append` để thêm và `pop` để lấy; do đó phần tử được thêm sau cùng bị lấy ra trước. Nó không phải hàng đợi vì hai thao tác không lấy ở hai đầu hàng theo thứ tự FIFO.

## 2. Vì sao GAP1 vẫn ra đầu tiên

GAP1 là phần tử được thêm sau cùng bằng `append`. `serve()` dùng `pop()` nên phần tử bên phải cùng (GAP1) bị lấy ra đầu tiên. Đây là hiệu ứng ngẫu nhiên giống LIFO, không phải cơ chế yêu cầu gấp.

Nếu thêm yêu cầu thường `"YC04"` sau GAP1, deque hiện tại là `["YC01", "YC02", "YC03", "GAP1", "YC04"]`; `serve()` trả `"YC04"`, tức yêu cầu vừa gọi sau GAP1 được phục vụ trước.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

`add` dùng `append(code)` để xếp thường ở cuối. `add_urgent` dùng `appendleft(code)` để đưa gấp lên đầu. `serve` dùng `popleft()` để phục vụ phần tử ở đầu trái.

Với hai yêu cầu gấp `G1` rồi `G2` sau yêu cầu thường `["A", "B"]`:

- sau `G1`: `["G1", "A", "B"]`
- sau `G2`: `["G2", "G1", "A", "B"]`
- thứ tự phục vụ: `"G2", "G1", "A", "B"`

Kết quả đúng vì yêu cầu gấp đến sau đứng trước yêu cầu gấp đến trước.

## 4. Hàng rỗng

`serve()` kiểm tra `if not self.waiting` rồi trả `None`. Không gọi `popleft()` trên deque rỗng nên không bị `IndexError`.

Không ghi `None` vào `recent`, vì `recent` phải chỉ lưu mã yêu cầu đã được phục vụ thật. Nếu ghi `None`, màn hình gần nhất sẽ bị nhiễm kết quả không hợp lệ.

## 5. recent với maxlen

`recent = deque(maxlen=3)` và dùng `appendleft(code)` nên phần tử mới nhất nằm bên trái.

Khi đã có `["C", "B", "A"]` và thêm `"D"` bằng `appendleft`, kết quả là `["D", "C", "B"]`; mã `"A"` cũ nhất tự bị bỏ.

Nếu dùng `append(code)` thay vì `appendleft`, phần tử mới được thêm vào bên phải. Sau các mã `A`, `B`, `C`, `D`, deque là `["B", "C", "D"]`; `recent_list()` phải trả `list(reversed(self.recent))` để vẫn cho kết quả mới nhất trước.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: tạo desk, gọi `serve()` hai lần | `[None, None]`; `recent_list() == []` | Đúng |
| Chỉ có yêu cầu gấp: `G1`, `G2`; phục vụ cả hai | `["G2", "G1"]`; recent là `["G1", "G2"]` nếu ban đầu chưa có yêu cầu khác | Đúng |
| Phục vụ 5 lượt: thêm `A, B, C, D, E`, gọi `serve()` 5 lần | `["A", "B", "C", "D", "E"]`; `recent_list() == ["E", "D", "C"]` | Đúng |
| Xen kẽ thêm và phục vụ: thường `A, B`; gấp `G1`; phục vụ 1; thêm gấp `G2` và thường `C`; phục vụ tới rỗng | `["G1", "G2", "A", "B", "C", None]`; recent `["C", "B", "A"]` | Đúng |

## 7. Độ phức tạp

| Thao tác | Big-O |
|---|---|
| `add(code)` | O(1) |
| `add_urgent(code)` | O(1) |
| `serve()` | O(1) |
| `recent_list()` | O(k), với `k = min(số phần tử đã phục vụ, 3)` |
