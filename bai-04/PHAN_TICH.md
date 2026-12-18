# Phân tích lỗi: bảng tài xế tự mở rộng

## 1. Chạy tay kịch bản (mã hiện tại)

| Lệnh put | _size | _capacity | load_factor() | Gọi _resize? |
|---|---|---|---|---|
| `put("TX1001", "Tài xế 1")` | 1 | 8 | 0 | Không (`0 < 0.75`) |
| `put("TX1002", "Tài xế 2")` | 2 | 8 | 0 | Không (`0 < 0.75`) |
| `put("TX1003", "Tài xế 3")` | 3 | 8 | 0 | Không (`0 < 0.75`) |
| `put("TX1004", "Tài xế 4")` | 4 | 8 | 0 | Không (`0 < 0.75`) |
| `put("TX1005", "Tài xế 5")` | 5 | 8 | 0 | Không (`0 < 0.75`) |
| `put("TX1006", "Tài xế 6")` | 6 | 8 | 0 | Không (`0 < 0.75`) |
| `put("TX1007", "Tài xế 7")` | 7 | 8 | 0 | Không (`0 < 0.75`) |
| `put("TX1008", "Tài xế 8")` | 24 | 32 | 0 | **Có** (`8 // 8 = 1 >= 0.75`; bên trong `_resize` lại kích hoạt `_resize` lần 2 khi `16 // 16 = 1 >= 0.75`) |
| `put("TX1009", "Tài xế 9")` | 25 | 32 | 0 | Không (`25 // 32 = 0`) |
| `put("TX1010", "Tài xế 10")` | 26 | 32 | 0 | Không (`26 // 32 = 0`) |
| `put("TX1011", "Tài xế 11")` | 27 | 32 | 0 | Không (`27 // 32 = 0`) |
| `put("TX1012", "Tài xế 12")` | 28 | 32 | 0 | Không (`28 // 32 = 0`) |
| `put("TX1013", "Tài xế 13")` | 29 | 32 | 0 | Không (`29 // 32 = 0`) |

## 2. Phép chia trong load_factor và lần mở rộng đầu

- Trong mã hiện tại, `load_factor()` dùng phép chia lấy phần nguyên `self._size // self._capacity`. Vì `0 <= _size <= _capacity` trước khi mở rộng, thương số nguyên chỉ có thể là `0` (khi `_size < _capacity`) hoặc `1` (khi `_size == _capacity`).
- Với điều kiện `>= 0.75`, bảng 8 ô trong mã hiện tại chỉ đạt ngưỡng khi `load_factor()` bằng `1`, tức là ở **tài xế thứ 8** (`TX1008`), thay vì tài xế thứ 7 (`7 / 8 = 0.875`).

## 3. put bên trong _resize

- Mỗi lần `self.put(pair[0], pair[1])` chạy bên trong `_resize`, vì `_buckets` vừa được tạo mới toàn ô rỗng nên khóa luôn được xem là khóa mới và `self._size += 1` lại chạy thêm một lần cho từng cặp cũ.
- Sau lần mở rộng đầu tiên (bắt đầu ở tài xế thứ 8 khi `_size = 8`, `_capacity = 8`):
  - `_resize()` lần 1 tăng `_capacity` lên `16` và gọi `self.put` cho 8 cặp cũ, làm `_size` tăng từ `8` lên `16`.
  - Ở cặp thứ 8 được chèn lại, `_size == 16` và `_capacity == 16` nên `16 // 16 = 1 >= 0.75`, kích hoạt `_resize()` lần 2 ngay trong lúc `_resize()` lần 1 chưa kết thúc!
  - `_resize()` lần 2 tăng `_capacity` lên `32` và gọi `self.put` cho 8 cặp đó thêm một lần nữa, đẩy `_size` từ `16` lên **`24`**.
- Chuỗi gọi lồng nhau:

```text
put("TX1008") [_size=8, _capacity=8, 8//8=1 >= 0.75]
  └── _resize() [_capacity -> 16]
        ├── self.put(cặp 1..7) [_size -> 9..15]
        └── self.put(cặp 8)    [_size -> 16, 16//16=1 >= 0.75]
              └── _resize() [_capacity -> 32]
                    └── self.put(cặp 1..8) [_size -> 17..24]
```

## 4. Chỉ sửa phép chia thì còn lỗi gì

Nếu chỉ sửa `//` thành `/` trong `load_factor()` mà giữ nguyên `>= 0.75` và giữ `_resize()` gọi `self.put(...)`, kết quả chạy kịch bản 13 tài xế là:

```text
Sau  6 tài xế: 32 ô, size 18, hệ số tải 0.5625
Sau  7 tài xế: 32 ô, size 19, hệ số tải 0.59375
Sau 13 tài xế: 64 ô, size 37, hệ số tải 0.578125
Tra đúng: 13/13
```

**Lỗi còn lại:**
1. `_size` vẫn bị đếm sai (gấp nhiều lần thực tế: 18 thay vì 6, 37 thay vì 13) do `_resize()` gọi `self.put()` làm tăng `_size` và kích hoạt mở rộng dây chuyền.
2. Điều kiện `>= 0.75` khiến bảng mở rộng ngay ở tài xế thứ 6 (`6 / 8 = 0.75`), sớm hơn đặc tả (`> 0.75`).

## 5. > 0.75 hay >= 0.75

- Đặc tả yêu cầu hệ số tải **lớn hơn 0.75** (`>`).
- Với `>= 0.75`, bảng 8 ô mở rộng ngay ở **tài xế thứ 6** (`6 / 8 = 0.75`); còn với `> 0.75`, bảng mở rộng ở **tài xế thứ 7** (`7 / 8 = 0.875`).
- Khi thử nghiệm với **1.000 tài xế**:
  - Dùng `> 0.75`: `_capacity = 2048`, `_size = 1000`, `load_factor = 0.48828125`.
  - Dùng `>= 0.75`: `_capacity = 2048`, `_size = 1000`, `load_factor = 0.48828125`.
  - Hai điều kiện cho **số ô cuối cùng bằng nhau (2.048 ô)** vì cả hai đều vượt ngưỡng trước 1.000 tài xế (ở 769 với `>` và 768 với `>=`) để lên 2.048 ô, và `1000 / 2048 = 0.48828125 < 0.75`.

## 6. Số lần mở rộng và số cặp băm lại với 100 tài xế

Sau khi sửa đúng đặc tả, với 100 tài xế:
- Bảng mở rộng **5 lần**, tại các tài xế thứ: **7** (8→16), **13** (16→32), **25** (32→64), **49** (64→128) và **97** (128→256).
- Tổng số cặp được băm lại qua 5 lần mở rộng: `7 + 13 + 25 + 49 + 97 = 191` cặp.

## 7. Gấp đôi hay cộng thêm 8 ô

- **Gấp đôi số ô** giúp chi phí trung bình (amortized) cho mỗi lần `put` là $O(1)$, vì khoảng cách giữa các lần mở rộng tăng theo cấp số nhân và tổng số cặp phải băm lại sau $n$ lần thêm chỉ tỉ lệ với $n$.
- Nếu **cộng thêm cố định 8 ô**, số lần mở rộng tăng tuyến tính theo $n$, mỗi lần phải băm lại toàn bộ số cặp hiện có nên tổng chi phí băm lại là $O(n^2)$ (rất chậm khi dữ liệu lớn).
- Với **1.000 tài xế**:
  - Gấp đôi số ô: mở rộng **8 lần** (cuối cùng 2.048 ô).
  - Cộng thêm 8 ô mỗi lần: mở rộng **166 lần** (cuối cùng 1.336 ô).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Thêm 6 tài xế (`TX1001`..`TX1006`) | `_capacity == 8`, `size() == 6`, `load_factor() == 0.75` | Đạt (`8 ô, size 6, hệ số tải 0.75`) |
| Thêm 7 tài xế (`TX1001`..`TX1007`) | `_capacity == 16`, `size() == 7`, `load_factor() == 0.4375` | Đạt (`16 ô, size 7, hệ số tải 0.4375`) |
| Thêm 6 tài xế, rồi cập nhật tên `TX1001` 20 lần | `_capacity == 8`, `size() == 6`, `get("TX1001")` trả tên mới | Đạt (`test_cap_nhat_khong_mo_rong` PASS) |
| Thêm 100 tài xế (`TX1001`..`TX1100`) | `_capacity == 256`, `size() == 100`, mọi cặp ở đúng `_index(key)` và `get` đúng 100/100 | Đạt (`test_mo_rong_giu_du_cap_va_dung_o` PASS) |
| Tra mã không tồn tại (vd `get("TX9999")` hoặc `get("TX9999", "Không có")`) | Trả về `None` (hoặc giá trị `default` truyền vào) | Đạt |
