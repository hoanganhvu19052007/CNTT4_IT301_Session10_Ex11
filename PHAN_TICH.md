# Phân tích và thiết kế: hàng chờ ưu tiên khách TikiNOW

## 1. Input / Output

| Hàm / phương thức | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add` | `code` (str, mã khách), `is_vip` (bool, mặc định `False`) | `True` khi thêm vào cuối hàng VIP hoặc hàng thường | Bẫy 4: mã đã chờ ở một trong hai hàng (kể cả đổi loại) → `False`, hai hàng giữ nguyên |
| `serve` | không có | `str`: mã khách được phục vụ tiếp theo, đồng thời bị lấy khỏi hàng | Bẫy 1: chỉ một loại khách → phục vụ loại đó liên tục; Bẫy 5: cả hai hàng rỗng → `None` |
| `waiting` | không có | `tuple[int, int]` = (số VIP đang chờ, số khách thường đang chờ) | Hàng rỗng → `(0, 0)`; mã trùng không làm đổi số đếm |
| `serve_all` | `desk` (`PriorityDesk`) | `list[str]` mã khách theo thứ tự được phục vụ, sau khi gọi thì hai hàng rỗng | Hàng rỗng → `[]`; chỉ VIP → đúng thứ tự gọi, không bị dừng sau 3 khách |

## 2. Thông tin lưu thêm; bảng điều kiện chọn hàng

Ngoài hai hàng `vip`, `normal`, cần lưu thêm:

- `vip_streak` (int): số khách VIP đã phục vụ liên tiếp kể từ lần phục vụ khách thường gần nhất.
- `waiting_codes` (set): các mã đang chờ, để kiểm tra trùng trong O(1) thay vì duyệt hai hàng.

Hằng số `VIP_STREAK = 3` là ngưỡng đổi lượt.

| VIP đang chờ | Thường đang chờ | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|
| Có | Có | < 3 | VIP đầu hàng, `vip_streak += 1` |
| Có | Có | >= 3 | Khách thường đầu hàng, `vip_streak = 0` |
| Có | Không | bất kỳ | VIP đầu hàng, `vip_streak += 1` (vẫn đếm tiếp, phục vụ bẫy 3) |
| Không | Có | bất kỳ | Khách thường đầu hàng, `vip_streak = 0` |
| Không | Không | bất kỳ | Trả `None`, không đổi gì |

Sau mỗi lần phục vụ, mã khách bị xóa khỏi `waiting_codes` để khách đó gọi lại được.

## 3. Chạy tay ví dụ và bẫy 3

**Ví dụ mục 2.4** (Thường: T1, T2. VIP: V1..V5):

| Lượt | Hàng VIP | Hàng thường | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|---|
| Bắt đầu | V1 V2 V3 V4 V5 | T1 T2 | 0 | |
| 1 | V2 V3 V4 V5 | T1 T2 | 1 | V1 |
| 2 | V3 V4 V5 | T1 T2 | 2 | V2 |
| 3 | V4 V5 | T1 T2 | 3 | V3 |
| 4 | V4 V5 | T2 | 0 (đã đủ 3, nhường thường, đếm lại) | T1 |
| 5 | V5 | T2 | 1 | V4 |
| 6 | (rỗng) | T2 | 2 | V5 |
| 7 | (rỗng) | (rỗng) | 0 (phục vụ thường nên đặt lại 0) | T2 |

Kết quả: `['V1', 'V2', 'V3', 'T1', 'V4', 'V5', 'T2']`.

**Bẫy 3** (VIP: V1, V2, V3, chưa có khách thường; sau đó T1 và V4 đến):

| Lượt | Hàng VIP | Hàng thường | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|---|
| Bắt đầu | V1 V2 V3 | (rỗng) | 0 | |
| 1 | V2 V3 | (rỗng) | 1 | V1 |
| 2 | V3 | (rỗng) | 2 | V2 |
| 3 | (rỗng) | (rỗng) | 3 | V3 |
| Thêm T1, V4 | V4 | T1 | 3 | |
| 4 | V4 | (rỗng) | 0 (đã >= 3 và có khách thường) | T1 |
| 5 | (rỗng) | (rỗng) | 1 | V4 |

Khách thường T1 vừa đến được phục vụ ngay ở lượt sau, không phải chờ thêm 3 VIP nữa.

## 4. Vì sao dùng deque

Hàng chờ cần lấy ở đầu (`popleft`) và thêm ở cuối (`append`). Với `deque` cả hai đều O(1). Với list, `pop(0)` phải dịch toàn bộ phần tử phía sau lên một vị trí nên tốn O(n); phục vụ 8.000 khách sẽ tốn O(n^2) tổng cộng và dễ vượt giới hạn 1 giây của test.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Thường T1, T2; VIP V1..V5 (bẫy 2, ví dụ 2.4) | `['V1','V2','V3','T1','V4','V5','T2']` | `['V1','V2','V3','T1','V4','V5','T2']` |
| Chỉ VIP V1..V4 (bẫy 1) | `['V1','V2','V3','V4']` | `['V1','V2','V3','V4']` |
| Chỉ thường T1, T2 (bẫy 1) | `['T1','T2']` | `['T1','T2']` |
| VIP V1..V3 phục vụ hết, rồi thêm T1, V4 (bẫy 3) | 3 lần serve: V1, V2, V3; `serve_all` sau đó: `['T1','V4']` | `['V1','V2','V3']`, rồi `['T1','V4']` |
| T1 thường, V1 VIP; thêm `T1`, `T1` (VIP), `V1` (bẫy 4) | ba lần `add` đều `False`; `waiting()` = `(1, 1)`; `serve_all` = `['V1','T1']` | `False False False`, `(1, 1)`, `['V1','T1']` |
| Desk rỗng (bẫy 5) | `serve()` = `None`, `waiting()` = `(0, 0)`, `serve_all` = `[]` | `None`, `(0, 0)`, `[]` |
| Phục vụ hết V1 rồi thêm T9 (bẫy 5) | `serve()` = `'T9'` | `'T9'` (test `test_them_sau_khi_rong` xanh) |
| 2.000 khách thường + 6.000 VIP (bẫy 5, hiệu năng) | 8.000 khách, đầu `['V0','V1','V2','T0','V3']`, cuối `'T1999'`, dưới 1 giây | Đúng (test `test_nhieu_khach` xanh, `pytest -q`: 8 passed) |

## 6. Độ phức tạp

Gọi v, t là số khách VIP và khách thường đang chờ.

| Thao tác | Thời gian | Giải thích |
|---|---|---|
| `add` (gồm kiểm tra trùng) | O(1) | Tra `set` O(1) trung bình, `append` vào deque O(1) |
| `serve` | O(1) | `popleft`, tăng/đặt lại biến đếm, xóa khỏi `set` đều O(1) |
| `waiting` | O(1) | `len` của deque là O(1) |
| `serve_all` | O(v + t) | Gọi `serve` đúng v + t lần, mỗi lần O(1) |

Bộ nhớ thêm: O(v + t) cho `set` mã đang chờ.

## 7. Đổi quy tắc thành "5 VIP rồi 2 khách thường"

Chỉ cần sửa hằng số `VIP_STREAK` từ 3 thành 5 cho phần "5 VIP". Phần "2 khách thường liên tiếp" thì code hiện tại chưa hỗ trợ, cần thêm một hằng số `NORMAL_BURST = 2` và một biến đếm `normal_served` (số khách thường đã phục vụ trong đợt nhường): khi `vip_streak >= VIP_STREAK` thì phục vụ khách thường, tăng `normal_served`; chỉ khi `normal_served == NORMAL_BURST` (hoặc hết khách thường) mới đặt `vip_streak = 0` và `normal_served = 0`. Các chỗ khác (`add`, `waiting`, `serve_all`, hai hàng) không phải sửa. Cách viết để đổi con số mà không đụng logic: luôn dùng hằng số `VIP_STREAK` (và `NORMAL_BURST`) ở đầu tệp, không viết số 3 hay 2 cứng trong thân hàm.