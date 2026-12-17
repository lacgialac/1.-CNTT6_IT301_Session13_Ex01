# PHÂN TÍCH LỖI – DriverTable (danh bạ tài xế Xanh SM)

Mã `_index` hiện tại có **hai lỗi** so với đặc tả:
1. `h = h + ord(ch)` (thiếu `h * 31`): mọi hoán vị của cùng các ký tự cho cùng `h`.
2. `return h % 8` (số 8 cố định): chỉ số luôn trong 0..7, không dùng số ô của bảng.

## 1. Chạy tay `_index("TX1001")` và `_index("TX1010")` (mã hiện tại)

`ord('T') = 84`, `ord('X') = 88`, `ord('0') = 48`, `ord('1') = 49`.

| Ký tự | TX1001: h | TX1010: h |
|---|---|---|
| T | 84 | 84 |
| X | 172 | 172 |
| 1 | 221 | 221 |
| 0 | 269 | 269 |
| 0 (TX1001) / 1 (TX1010) | 317 | 318 |
| 1 (TX1001) / 0 (TX1010) | **366** | **366** |

Hai mã chỉ khác thứ tự hai chữ số cuối nên cùng tập ký tự; phép **cộng giao hoán** nên tổng như nhau: `h = 366`, `366 % 8 = 6` → cùng ô 6. Hàm băm chỉ cộng mã ký tự thì vị trí ký tự không ảnh hưởng.

## 2. Khoảng giá trị của `h` và số ô tối đa có thể dùng

Mã `TX` + 5 chữ số: `h = 84 + 88 + (tổng mã 5 chữ số) = 172 + (240 + tổng 5 chữ số)`. Tổng 5 chữ số từ 0 đến 45 nên **h ∈ [412, 457]**, tức chỉ có **46** giá trị `h` khác nhau (với TX10000–TX29999 chỉ còn 38 giá trị, 413..450). Ngoài ra `% 8` ép chỉ số vào 0..7 nên **dù bảng có 32.768 ô thì tối đa chỉ 8 ô được dùng**. (Nếu chỉ sửa lỗi `% 8` mà chưa nhân 31 thì tối đa 46 ô, vẫn rất dồn.)

## 3. Dòng gây ra ô 8 trở đi luôn rỗng và cách sửa

Dòng `return h % 8`. Sửa: chia cho số ô của chính bảng:

```python
return h % self._capacity
```

và nhân 31 ở dòng cộng:

```python
h = h * 31 + ord(ch)
```

## 4. Chạy tay hàm băm đúng đặc tả trên bảng 16 ô (ghi `h % 16` sau mỗi ký tự)

Vì `(h*31 + c) % 16 = ((h % 16)*31 + c) % 16`, có thể giữ số nhỏ. Dùng 31 % 16 = 15.

| Ký tự | TX1001: h % 16 | TX1010: h % 16 |
|---|---|---|
| T | 4 | 4 |
| X | 4 | 4 |
| 1 | 13 | 13 |
| 0 | 3 | 3 |
| 0 (TX1001) / 1 (TX1010) | 13 | 14 |
| 1 (TX1001) / 0 (TX1010) | **4** | **2** |

TX1001 → ô 4, TX1010 → ô 2: **không còn chung ô**. (Giá trị đầy đủ `h`: TX1001 = 2.487.625.956, TX1010 = 2.487.625.986.) Kết quả kịch bản: TX2100 → ô 3, đúng với "4 2 3" của đề.

## 5. 20.000 tài xế (TX10000 … TX29999), bảng 32.768 ô

| | Ô đang dùng | Ô dài nhất | Số cặp phải so sánh trung bình mỗi `get` |
|---|---|---|---|
| Mã hiện tại (cộng, `% 8`) | 8 | **2.506** cặp | ≈ **1.250** |
| Sau khi sửa | 7.982 | **7** cặp | ≈ **2,2** |

Số so sánh trung bình tính bằng Σ k(k+1)/2 / n trên các ô (tra một khóa có trong bảng). Mã cũ gần như tìm tuần tự trong list: O(n). Sau khi sửa rải gần đều nên mỗi `get` gần O(1) (độ dài chuỗi trung bình ≈ 20.000 / 32.768 ≈ 0,6).

## 6. Vì sao `put`/`get` vẫn trả đúng tên dù hàm băm kém?

`put` và `get` đều gọi cùng `_index`, nên cùng một mã luôn vào cùng một ô, và trong ô chúng so sánh nguyên mã (`pair[0] == code`). Hàm băm xấu chỉ làm **nhiều mã dồn vào một ô**, không làm mất hay lẫn mã. Lỗi hàm băm ảnh hưởng **tốc độ** (chuỗi dài, mỗi lần tra O(n)), **không ảnh hưởng tính đúng**. Đó là lý do test chức năng thông thường vẫn xanh.

## 7. Bốn bộ dữ liệu thử (bảng 16 ô, hàm băm đúng)

| Bộ | Thao tác | Kết quả mong đợi |
|---|---|---|
| Hai mã hoán vị chữ số | `_index("TX1001")`, `_index("TX1010")` | `4` và `2` (khác nhau); mã cũ cho `6` và `6` |
| Mã có chỉ số ≥ 8 | `_index("TX1005")`, `_index("TX1006")` | `8` và `9` (mã cũ ra 2 và 3 vì bị ép dưới 8); `used_buckets()` có thể > 8 |
| Mã không có trong bảng | `get("TX9999")` và `get("TX9999", "không có")` | `None` và `"không có"` |
| Cập nhật tên mã đã có | `put("TX1001", "A")`, `put("TX1001", "B")`, `get("TX1001")`, `_size` | `"B"`; `_size` chỉ tăng 1 lần (không thêm cặp mới) |

## 8. Tăng số ô từ 16 lên 32 nhưng quên sửa `return`

Nếu vẫn `return h % 8` thì chỉ số luôn trong 0..7: **16 ô mới (và cả các ô 8..15 cũ) không bao giờ được dùng**, 24/32 ô luôn rỗng. Tốn bộ nhớ mà không giảm độ dài chuỗi, tốc độ tra không cải thiện. Phải dùng `self._capacity` (hoặc `len(self._buckets)`) để khi đổi số ô hàm băm tự theo.
