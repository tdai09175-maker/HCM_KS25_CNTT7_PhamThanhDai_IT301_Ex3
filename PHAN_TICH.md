# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không nhập | In từng sản phẩm theo thứ tự danh mục, cuối dòng `Có <n> sản phẩm` | Không có |
| 2. Lọc theo giá | Chọn 1-4; giá nhập là chuỗi số nguyên, cho phép dấu chấm | Menu phụ và danh sách kết quả; cuối dòng `Có <n> sản phẩm` | Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; khoảng ngược: `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; lựa chọn sai: `Lỗi: Lựa chọn lọc phải từ 1 đến 4` |
| 3. Gợi ý theo ngân sách | Ngân sách là chuỗi giá hợp lệ | `Vừa túi tiền nhất: ...` và `Rẻ nhất vượt ngân sách: ...` | Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; không có sản phẩm phù hợp thì in `không có` |
| 4. Thêm sản phẩm | Giá, mã `NK` + 4 chữ số, tên 1-40 ký tự | `Đã thêm <mã> ở vị trí <i>` (`i` từ 1) | Giá sai; mã sai; mã trùng; tên sai, theo các thông báo của đề |
| 5. Thoát | Không nhập | `Danh mục có <n> sản phẩm. Tạm biệt!` | Không có |
| Menu chính sai | Chuỗi tùy ý | Không có | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. `main()` tạo danh mục và tập mã, sau đó lặp hiện menu chính.
2. Chọn `1`: gọi `show_rows()` để in toàn bộ danh mục.
3. Chọn `2`: gọi `filter_menu()`; nhập cách lọc:
   - `1`: nhập từ/đến, kiểm tra giá, gọi `in_range()`, in kết quả.
   - `2`: nhập mức giá, kiểm tra giá, gọi `below()`, in kết quả.
   - `3`: nhập mức giá, kiểm tra giá, gọi `at_least()`, in kết quả.
   - `4`: quay lại menu chính.
   - Khác: in lỗi lựa chọn.
4. Chọn `3`: nhập ngân sách, kiểm tra giá, gọi `suggest()`, in sản phẩm đắt nhất không quá ngân sách và sản phẩm rẻ nhất vượt ngân sách.
5. Chọn `4`: nhập giá/mã/tên, gọi `add_product()`; hàm kiểm tra dữ liệu, chèn đúng vị trí, cập nhật tập mã và trả vị trí từ 0.
6. Chọn `5`: in tổng số sản phẩm hiện có rồi thoát.
7. Mọi `ValueError` được bắt và in dưới dạng `Lỗi: <thông báo>`; lỗi không làm dừng chương trình.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

Danh mục có 8 bộ, index từ 0:

| index | giá | mã |
|---:|---:|---|
| 0 | 2.490.000 | NK1007 |
| 1 | 3.990.000 | NK1002 |
| 2 | 3.990.000 | NK1005 |
| 3 | 6.490.000 | NK1001 |
| 4 | 8.990.000 | NK1004 |
| 5 | 8.990.000 | NK1008 |
| 6 | 12.990.000 | NK1003 |
| 7 | 24.990.000 | NK1006 |

Để tối ưu truy vấn trên danh mục lớn, cài đặt cache danh sách giá bằng `_prices(catalog)` rồi tìm trên danh sách số nguyên. Về mặt logic, `bisect_left(catalog, (giá,))` trả vị trí đầu tiên mà bộ có giá không nhỏ hơn `giá`; tuple `(giá,)` là tiền tố ngắn hơn của bộ `(giá, mã, tên)`, nên các bộ cùng giá vẫn đứng sau mốc và mốc bắt đầu đúng nhóm cùng giá. Cache giá cho cùng kết quả vị trí nhưng so sánh số nguyên nhanh hơn.

| Mốc | `bisect_left(..., (mốc,))` | `bisect_left(..., (mốc + 1,))` | Ý nghĩa |
|---:|---:|---:|---|
| 3.990.000 | 1 | 3 | Nhóm giá 3.990.000 nằm tại index 1-2 |
| 4.000.000 | 3 | 3 | Không có giá trong khoảng này; vị trí chèn là 3 |
| 8.990.000 | 4 | 6 | Nhóm giá 8.990.000 nằm tại index 4-5 |
| 9.000.000 | 6 | 6 | Không có giá trong khoảng này; vị trí chèn là 6 |

`in_range(low, high)` dùng mốc đầu `bisect_left(prices, low)` và mốc cuối `bisect_left(prices, high + 1)`; lát cắt danh mục `[start:end]` lấy cả hai đầu. `below(price)` dùng `bisect_left(prices, price)` làm mốc cuối; `at_least(price)` dùng cùng mốc làm đầu lát cắt. `suggest()` cũng dùng mốc `budget + 1`.

## 4. Mốc "giá đến + 1"

Giá đến phải được tính inclusive. Nếu dùng `bisect_left(prices, high + 1)`, vị trí trả về là ngay sau mọi giá `<= high`. Dùng `high + 1` tránh phải xử lý riêng các giá trùng nhau. Tương đương logic với `bisect_left(catalog, (high + 1,))`.

`bisect_right(catalog, (giá đến,))` sai vì tuple `(giá đến,)` là tiền tố của từng bộ `(giá đến, mã, tên)`. Khi so sánh, tuple ngắn hơn được xem là nhỏ hơn tuple dài, nên `bisect_right` có thể dừng trước nhóm cùng giá thay vì sau nhóm đó. Vì vậy không dùng `bisect_right` với tuple tiền tố; dùng `bisect_left(prices, high + 1)` hoặc `bisect_left(catalog, (high + 1,))`.

## 5. Big-O

- `_prices(catalog)` tạo cache danh sách giá lần đầu là `O(n)`; lần sau lấy cache là `O(1)`. `in_range`, `below`, `at_least`: một hoặc hai lần tìm nhị phân `O(log n)`, rồi lát cắt sao chép kết quả `O(k)`. Tổng sau khi cache là `O(log n + k)`.
- `suggest`: một lần `bisect_left` trên danh sách giá cache, `O(log n)`; truy cập hai phần tử kết quả là `O(1)`.
- `add_product`: `bisect_left` `O(log n)`; `list.insert()` dịch phần tử phía sau nên `O(n)`. Cập nhật tập mã là `O(1)` trung bình. Tổng `O(n)`.
- Các truy vấn không dùng vòng lặp `for`/`while` và không gọi `sort()`/`sorted()`.
