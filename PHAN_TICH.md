# Phân tích lỗi: bảng Flash Sale

## 1. Chạy tay thêm 89

Ban đầu `board = [49, 79, 99, 99, 149]`, `price = 89`.
Sau `board.append(89)`: `board = [49, 79, 99, 99, 149, 89]`, khởi tạo `j = len(board) - 2 = 6 - 2 = 4`.

| j | So sánh | Dịch? | board |
|---|---|---|---|
| 4 | `4 > 0` (Đúng) và `149 >= 89` (Đúng) | Có (`board[5] = 149`) | `[49, 79, 99, 99, 149, 149]` |
| 3 | `3 > 0` (Đúng) và `99 >= 89` (Đúng) | Có (`board[4] = 99`) | `[49, 79, 99, 99, 99, 149]` |
| 2 | `2 > 0` (Đúng) và `99 >= 89` (Đúng) | Có (`board[3] = 99`, ghi đè giá trị 99 cũ) | `[49, 79, 99, 99, 99, 149]` |
| 1 | `1 > 0` (Đúng) và `79 >= 89` (Sai) | Không (dừng vòng `while`) | `[49, 79, 99, 99, 99, 149]` |

- **Ô được đặt giá mới:** `board[j + 1] = board[2] = 89` → `board = [49, 79, 89, 99, 99, 149]`.
- **Giá trị trả về:** hàm thực hiện `return j`, nên trả về `1` (sai, vì vị trí thật của `89` là `2`).

## 2. Thêm 29

Khi thêm `29` vào bảng `[49, 79, 89, 99, 99, 99, 149]` (ngay sau bước thêm `89` và `99`):
- Sau `board.append(29)`: `board = [49, 79, 89, 99, 99, 99, 149, 29]`, `j = 6`.
- Các bước `j = 6, 5, 4, 3, 2, 1` đều có `j > 0` và `board[j] >= 29` đúng, nên lần lượt dịch `149, 99, 99, 99, 89, 79` sang phải một ô.
- Khi giảm tới **`j = 0`**: điều kiện `j > 0` (`0 > 0`) **sai ngay**, nên Python ngắt mạch và **dừng vòng `while` mà không hề so sánh `board[0]` (`49`) với `29`**.
- Sau đó lệnh `board[j + 1] = price` đặt `29` vào `board[1]`, tạo thành `[49, 29, 79, 89, 99, 99, 99, 149]`.
- **Lý do `29` không lên được ô `0`:** dòng 6 viết `j > 0` thay vì `j >= 0`, nên phần tử ở chỉ số `0` không bao giờ được xét để dịch sang ô `1`.

## 3. Thêm 99 khi đã có hai món 99

Chạy trên bảng sau bước thêm `89`: `[49, 79, 89, 99, 99, 149]` (hai món `99` cũ nằm ở chỉ số `3` và `4`), thêm `price = 99`:
- Sau `board.append(99)`, `j = 5`: `149 >= 99` (dịch sang ô `6`); `j = 4`: `99 >= 99` (dịch `99` cũ thứ hai sang ô `5`); `j = 3`: `99 >= 99` (dịch `99` cũ thứ nhất sang ô `4`); `j = 2`: `89 >= 99` sai nên dừng.
- **Vị trí thực tế trong mã lỗi:** món `99` mới được đặt ở **chỉ số `3`** (đứng *trước* cả hai món `99` cũ ở ô `4` và `5`), và do lỗi `return j` nên hàm trả về `2`.
- **Vị trí đúng theo quy tắc của đề:** phải đặt ở **chỉ số `5`** (đứng *sau* hai món `99` cũ ở ô `3` và `4`, trước `149` ở ô `6`).
- **Dòng gây khác biệt:** **dòng 6** (`while j > 0 and board[j] >= price:`). Toán tử `>=` khiến vòng lặp dịch cả các món có giá bằng `price` sang phải. Sửa thành `>` để chỉ dịch các món đắt hơn chặt.

## 4. Lỗi vị trí trả về

- **Dòng gây lỗi:** **dòng 10** (`return j`).
- **Nguyên nhân:** ở dòng 9, giá trị mới được gán vào ô trống `board[j + 1]`, nhưng dòng 10 lại trả về `j`, nên vị trí trả về luôn nhỏ hơn chỉ số thật đúng `1` đơn vị.
- **Vì sao bảng trống trả về `-1`:** với `board = []` và `price = 59`, lệnh `board.append(59)` làm `len(board) == 1`. Sau đó `j = len(board) - 2 = 1 - 2 = -1`. Điều kiện `j > 0` sai nên vòng `while` không chạy; dòng 9 gán đúng `board[-1 + 1] = board[0] = 59`, còn dòng 10 trả về `j = -1`. Sửa thành `return j + 1` sẽ trả về `0`.

## 5. Danh sách lỗi và dữ liệu làm lộ

Có tất cả **3 lỗi**:

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Viết `j > 0` thay vì `j >= 0` (bỏ sót ô `0`) | Dòng 6 | `board = [49]`, `price = 29` (1 phần tử, nhỏ hơn `board[0]`): vòng lặp dừng ở `j = 0`, không dịch `49`, kết quả sai `[49, 29]` thay vì `[29, 49]`. |
| Viết `board[j] >= price` thay vì `board[j] > price` (dịch cả món cùng giá) | Dòng 6 | **Xét riêng lỗi này** (khi đã sửa `j >= 0`): `board = [99]`, `price = 99` → trả về vị trí `0` (trước `99` cũ) thay vì `1`. **Trên mã gốc chưa sửa `j > 0`:** `board = [49, 99]`, `price = 99` (cần 2 phần tử để `j = 1 > 0` vào được vòng lặp) → món mới bị đặt ở ô `1` thay vì ô `2`. |
| Viết `return j` thay vì `return j + 1` (trả về lệch `-1`) | Dòng 10 | `board = []`, `price = 59` (bảng rỗng) → trả về `-1` thay vì `0` (bảng có phần tử cũng lộ, ví dụ `board = [49]`, `price = 59` → trả về `0` thay vì `1`). |

## 6. Số phép so sánh khi thêm một món

Xét sau khi sửa (`while j >= 0 and board[j] > price:`), đếm phép so sánh giá `board[j] > price` trên bảng có `n` món:
- **Nếu `n = 0` (bảng trống):** `j = -1`, điều kiện `j >= 0` sai ngay nên tốn **`0` phép so sánh**.
- **Nếu `n >= 1`:**
  - **Ít nhất `1` phép so sánh:** xảy ra khi `price >= board[n - 1]` (món mới đắt nhất hoặc bằng món đắt nhất hiện có). Phép so sánh đầu tiên `board[n - 1] > price` cho kết quả `False`, vòng lặp dừng ngay và không dịch phần tử nào.
  - **Nhiều nhất `n` phép so sánh:** xảy ra khi `price < board[0]` (món mới rẻ hơn chặt tất cả `n` món hiện có). Vòng lặp phải duyệt và dịch toàn bộ `n` phần tử từ `j = n - 1` xuống `j = 0`, rồi dừng khi `j = -1`.

## 7. So với xếp lại cả bảng

Khi bảng `n` món đã xếp tăng dần sẵn và thêm 1 món mới vào cuối (tổng `n + 1` phần tử):
- **Chèn một lượt (`insert_sorted`):** chỉ xét phần tử mới ở chỉ số `n`, tốn từ **`1` đến `n`** phép so sánh.
- **Thêm vào cuối rồi gọi lại `insertion_sort` cho cả bảng:** vòng ngoài vẫn duyệt qua `n - 1` lượt đầu (`i = 1..n-1`) dù phần đó đã xếp sẵn, tốn thêm **`n - 1` phép so sánh thừa** (tổng cộng **`n` đến `2n - 1`** phép so sánh).
- **Lợi ích:** cách chèn một lượt tiết kiệm được đúng **`n - 1` phép so sánh** cho mỗi lần thêm món mới (đặc biệt rõ rệt khi món mới nằm gần cuối bảng hoặc khi bảng Flash Sale lớn có hàng chục nghìn món: thêm món đắt nhất chỉ tốn `1` phép so sánh thay vì `n`).

## 8. Bộ dữ liệu thử

| Dữ liệu | board và vị trí mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bảng trống: `board = []`, `price = 59` | `[59]`, vị trí `0` | `[59]`, vị trí `0` |
| Giá rẻ nhất: `board = [49, 79, 99]`, `price = 29` | `[29, 49, 79, 99]`, vị trí `0` | `[29, 49, 79, 99]`, vị trí `0` |
| Giá đắt nhất: `board = [49, 79, 99]`, `price = 199` | `[49, 79, 99, 199]`, vị trí `3` | `[49, 79, 99, 199]`, vị trí `3` |
| Giá trùng: `board = [49, 99, 99, 149]`, `price = 99` | `[49, 99, 99, 99, 149]`, vị trí `3` | `[49, 99, 99, 99, 149]`, vị trí `3` |
| Giá ở giữa: `board = [49, 79, 99, 149]`, `price = 89` | `[49, 79, 89, 99, 149]`, vị trí `2` | `[49, 79, 89, 99, 149]`, vị trí `2` |