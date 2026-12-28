# Phân tích lỗi: cước giao theo khối lượng GHN

## 1. Bảng tra chín kiện

| Khối lượng (g) | `bisect_right(LIMITS, w)` | `bisect_left(LIMITS, w)` | Cước mã hiện tại (đ) | Cước đúng (đ) |
|---:|---:|---:|---:|---:|
| 350 | 0 | 0 | 22.000 | 22.000 |
| 500 | 1 | 0 | 27.000 | 22.000 |
| 501 | 1 | 1 | 27.000 | 27.000 |
| 1.000 | 2 | 1 | 33.000 | 27.000 |
| 2.000 | 3 | 2 | 45.000 | 33.000 |
| 5.000 | 4 | 3 | 60.000 | 45.000 |
| 7.200 | 4 | 4 | 60.000 | 60.000 |
| 0 | 0 | 0 | 22.000 | `Khối lượng không hợp lệ: 0` |
| -50 | 0 | 0 | 22.000 | `Khối lượng không hợp lệ: -50` |

Hai cột chỉ số là kết quả tra trên `LIMITS = [500, 1000, 2000, 5000]`. Mã cũ dùng `bisect_right` và chưa kiểm tra khối lượng không dương.

## 2. Vì sao kiện 500 g lên mức trên

`bisect_right(a, x)` trả về vị trí chèn `x` sau tất cả phần tử bằng `x`. Với `LIMITS = [500, 1000, 2000, 5000]` và `x = 500`, hàm trả về chỉ số `1`, vì vị trí chèn nằm sau phần tử `500`. `FEES[1]` là `27.000` đồng nên kiện đúng 500 g bị tính lên mức kế tiếp. Trong khi đó, quy định “đến 500 g” bao gồm cả 500 g nên phải chọn `FEES[0]`.

## 3. Vì sao một số kiện không bị ảnh hưởng và kiểm thử trước không phát hiện lỗi

Với 350 g, 501 g và 7.200 g, giá trị không bằng bất kỳ phần tử nào trong `LIMITS`. Khi `x` không có trong danh sách, `bisect_left` và `bisect_right` trả về cùng một vị trí chèn, do đó kết quả tra cước không khác nhau. Đợt kiểm thử trước chỉ dùng các khối lượng nằm giữa hoặc ngoài ngưỡng, không thử đúng 500, 1.000, 2.000 và 5.000 g nên không phát hiện lỗi. Ngoài ra, kiểm thử thiếu 0 và số âm nên không phát hiện việc cân lỗi vẫn được tính cước.

## 4. Chọn `bisect_left` hay `bisect_right`

Bảng GHN quy định mỗi mức là “đến” ngưỡng và gồm cả ngưỡng. Vì vậy, giá trị bằng ngưỡng phải thuộc mức thấp hơn. `bisect_left` chèn trước phần tử bằng `x`, trả về chỉ số của mức thấp hơn khi `x` đúng bằng ngưỡng. Bài xếp loại điểm dùng `bisect_right` khi giá trị bằng mốc cần được xếp sang nhóm bắt đầu từ mốc đó. Quy tắc chung: nếu giá trị bằng ngưỡng thuộc nhóm bên trái/thấp hơn thì dùng `bisect_left`; nếu thuộc nhóm bên phải/cao hơn thì dùng `bisect_right`.

## 5. Chặn khối lượng không dương

Cần thêm đoạn sau ở đầu hàm `shipping_fee`, trước lệnh tra `FEES`:

```python
if weight <= 0:
    return f"Khối lượng không hợp lệ: {weight}"
```

Điều kiện này trả về đúng thông báo theo dữ liệu đầu vào và ngăn khối lượng 0 hoặc âm được xem như kiện thuộc mức cước đầu tiên. Phải kiểm tra trước khi tra bảng để dữ liệu không hợp lệ không đi vào logic tính cước.

## 6. Nếu đổi quy tắc thành “từ 500 g trở lên tính 27.000 đồng”

Khi đó, kiện đúng 500 g phải thuộc mức bắt đầu từ 500 g, tức nhóm cao hơn. Có thể dùng `bisect_right`, vì hàm chèn sau phần tử bằng ngưỡng và trả về chỉ số mức mới. Kiện 500 g khi đó tính 27.000 đồng. Quy tắc mới này khác với quy tắc hiện tại “đến 500 g” bao gồm cả 500 g.

## 7. Độ phức tạp

Gọi `k` là số ngưỡng trong `LIMITS` (tương ứng có `k + 1` mức cước). Kiểm tra `weight <= 0` mất `O(1)`. Tìm vị trí bằng `bisect_left` trên danh sách đã sắp xếp mất `O(log k)`, truy cập phần tử `FEES` mất `O(1)`. Vì vậy, tổng thời gian của `shipping_fee` là `O(log k)`. Nếu dùng chuỗi `if ... elif` kiểm tra lần lượt tối đa `k` ngưỡng thì trường hợp xấu nhất mất `O(k)`; trường hợp tìm thấy ở nhánh đầu có thể là `O(1)`.

## 8. Bộ dữ liệu thử

Bộ dữ liệu gồm từng ngưỡng, từng ngưỡng cộng 1 g, 1 g, 0 g và một số âm. Kết quả thực tế dưới đây được đối chiếu sau khi sửa hàm và chạy chương trình:

| Khối lượng (g) | Kết quả mong đợi | Kết quả chạy thực tế |
|---:|---:|---:|
| 500 | 22.000 | 22.000 |
| 501 | 27.000 | 27.000 |
| 1.000 | 27.000 | 27.000 |
| 1.001 | 33.000 | 33.000 |
| 2.000 | 33.000 | 33.000 |
| 2.001 | 45.000 | 45.000 |
| 5.000 | 45.000 | 45.000 |
| 5.001 | 60.000 | 60.000 |
| 1 | 22.000 | 22.000 |
| 0 | `Khối lượng không hợp lệ: 0` | `Khối lượng không hợp lệ: 0` |
| -1 | `Khối lượng không hợp lệ: -1` | `Khối lượng không hợp lệ: -1` |

Kết quả kiểm thử tự động: `4 passed`.

## 9. Cách chạy

```bash
python tinh_cuoc.py
pytest -q
```
