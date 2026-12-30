# Phân tích và thiết kế: lọc lượt bấm lặp khi đặt phòng

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `first_repeat_brute` | `records`, `k` | `(i, j)` với `j` nhỏ nhất, `0 < j - i <= k`, `i` gần `j` nhất; hoặc `None` | `k < 0`: `ValueError("k không được âm")`; `k == 0` hoặc rỗng: `None` |
| `first_repeat` | `records`, `k` | Như trên, duyệt 1 lượt bằng từ điển | `k < 0`: `ValueError("k không được âm")`; `k == 0` hoặc rỗng: `None` |
| `repeats_within` | `records`, `k` | `list` các vị trí `j` (tăng dần) bị bấm lặp | `k < 0`: `ValueError("k không được âm")`; `k == 0` hoặc rỗng: `[]` |
| `clean` | `records`, `k` | `list` mới chỉ gồm bản ghi hợp lệ, giữ nguyên thứ tự | `k < 0`: `ValueError("k không được âm")`; `k == 0`: bản sao list gốc; rỗng: `[]` (không sửa list gốc) |

## 2. Giải pháp 1: vét cạn (các bước, chạy tay k = 2)

- Ý tưởng: Với mỗi bản ghi `j`, dò ngược lại tối đa `k` bản ghi phía trước (`j-1` về `max(0, j-k)`), gặp khóa trùng đầu tiên thì trả `(i, j)`.
- Các bước:
  - B1: Kiểm tra `k < 0` → báo `ValueError`; `k == 0` hoặc rỗng → trả `None`.
  - B2: Duyệt `j` từ `0` đến `n-1`, tính `kj = key_of(records[j])`.
  - B3: Duyệt `i` từ `j-1` lùi về `max(0, j-k)`. Nếu `key_of(records[i]) == kj` thì trả `(i, j)`.
  - B4: Hết vòng lặp không thấy → trả `None`.
- Chạy tay trên 9 bản ghi với `k = 2`:
  - `j=0`: không có `i` phía trước.
  - `j=1`: so `i=0` (khác khóa).
  - `j=2`: so `i=1` (khác), so `i=0` (trùng `("KH07", "P204", "12/03")`) → trả `(0, 2)` và dừng (nếu tìm tất cả thì tiếp tục: `j=3..7` không trùng trong 2 bước trước, `j=8` trùng `i=7`).

## 3. Giải pháp 2: từ điển khóa → vị trí gần nhất (các bước, chạy tay k = 2)

- **Ý tưởng**: Duyệt 1 lượt, dùng dict `last_seen` nhớ `khóa → chỉ số xuất hiện gần nhất`.
- **Các bước**:
  - B1: Kiểm tra `k < 0` → báo `ValueError`; `k == 0` hoặc rỗng → trả `None` / `[]`.
  - B2: Khởi tạo `last_seen = {}`, `repeats = []`.
  - B3: Với mỗi `j, record`, tính `key = key_of(record)`.
  - B4: Nếu `key in last_seen` và `j - last_seen[key] <= k` thì ghi nhận lặp (`j` hoặc `(last_seen[key], j)`).
  - B5: Luôn cập nhật `last_seen[key] = j`.

| j | Khóa | last_seen[khóa] trước khi xét | j - vị trí | Bấm lặp? |
|---|---|---|---|---|
| 0 | `("KH07", "P204", "12/03")` | Chưa có | - | Không |
| 1 | `("KH11", "P101", "12/03")` | Chưa có | - | Không |
| 2 | `("KH07", "P204", "12/03")` | 0 | 2 - 0 = 2 <= 2 | Có |
| 3 | `("KH20", "P305", "13/03")` | Chưa có | - | Không |
| 4 | `("KH11", "P101", "12/03")` | 1 | 4 - 1 = 3 > 2 | Không |
| 5 | `("KH07", "P204", "14/03")` | Chưa có | - | Không |
| 6 | `("KH20", "P305", "13/03")` | 3 | 6 - 3 = 3 > 2 | Không |
| 7 | `("KH07", "P204", "12/03")` | 2 | 7 - 2 = 5 > 2 | Không |
| 8 | `("KH07", "P204", "12/03")` | 7 | 8 - 7 = 1 <= 2 | Có |

## 4. Phần việc lặp thừa; vì sao luôn cập nhật vị trí

- Lặp thừa của vét cạn: Với mỗi `j`, phải tính lại `key_of(records[i])` và so sánh lặp đi lặp lại với tối đa `k` bản ghi trước đó.
- Thông tin cần ghi nhớ để bỏ lặp thừa: Vị trí gần nhất (`last_seen[key]`) của mỗi khóa chuẩn hóa.
- Vì sao luôn cập nhật sau mỗi bản ghi (kể cả bấm lặp): Nếu khóa xuất hiện liên tiếp (ví dụ `0, 5, 7` với `k = 3`, hoặc `4` lần liên tiếp với `k = 1`), bản ghi sau phải so khoảng cách với lần bấm gần nhất chứ không phải lần đầu tiên; nếu không cập nhật ở bản ghi lặp thì các lần lặp kế tiếp sẽ tính sai khoảng cách.

## 5. Bảng so sánh

| Tiêu chí | Vét cạn | Từ điển |
|---|---|---|
| Thời gian | O(n · k) | O(n) |
| Bộ nhớ phụ | O(1) | O(n) (số khóa khác nhau) |
| Dễ đọc | Rất dễ đọc | Dễ đọc |
| Dễ kiểm thử | Tốt làm bản đối chiếu | Dễ kiểm thử |
| Phù hợp 200.000 bản ghi | Không (quá chậm) | Có (xong dưới 2 giây) |

Ước lượng vét cạn (`n = 200.000`, `k = 150.000`): khoảng n x k ~ 2 x 10^5 x 1,5 x 10^5 = 3 x 10^10 phép so (có thể lên tới hàng chục giây hoặc phút).
Lựa chọn và lý do: Dùng Từ điển cho bản chạy thật vì đạt O(n), đáp ứng tốt giới hạn 2 giây với 200.000 bản ghi. Dùng **Vét cạn** làm hàm đối chiếu trong kiểm thử tự động.

## 6. Bộ dữ liệu thử

| Đầu vào | Mong đợi | Vét cạn | Từ điển |
|---|---|---|---|
| `a = [("K","P","1"), ("X1","P","1"), ("X2","P","1"), ("X3","P","1"), ("X4","P","1"), ("K","P","1"), ("Y","P","1"), ("K","P","1")]`, `k = 3` (Bẫy 1) | `first_repeat = (5, 7)`, `repeats = [7]` | `(5, 7)` | `(5, 7)` / `[7]` |
| `[("KH07","P204","12/03"), ("KH07","P204","14/03")]`, `k = 5` (Bẫy 2) | `None` / `[]` | `None` | `None` / `[]` |
| `[("KH07","P204","12/03"), ("kh07 "," p204","12/03")]`, `k = 1` | `(0, 1)` / `[1]` | `(0, 1)` | `(0, 1)` / `[1]` |
| `[]`, `k = 3` (Bẫy 3: rỗng) | `None` / `[]` | `None` | `None` / `[]` |
| `[("K","P","1")] * 3`, `k = 0` (Bẫy 3: `k=0`) | `None` / `[]` | `None` | `None` / `[]` |
| `records`, `k = -1` (Bẫy 3: `k<0`) | `ValueError("k không được âm")` | Báo lỗi đúng | Báo lỗi đúng |
| `clean(RECORDS, 3)` (Bẫy 4) | Trả list mới 5 phần tử, `RECORDS` không đổi | — | Đúng (giữ nguyên gốc) |
| 200.000 bản ghi, `k = 150.000` (Bẫy 5) | `len(repeats_within) == 50000`, `< 2s` | Quá giờ | Đạt `< 2s` |
