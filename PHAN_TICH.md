# Phân tích lỗi bộ đối chiếu ghép dịch vụ

## 1. Bộ 2: `[480]`, voucher `960`

Hai vòng lặp của `brute` cũ chạy như sau:

- Vòng ngoài `i = 0`, vòng trong `j = 0` và gặp `480 + 480 = 960`, trả `(0, 0)` dù chỉ có một phần tử.
- Dòng sai là `for j in range(i, len(prices))`: nó cho phép `j == i`, thực chất ghép một giá với chính nó. Sau sửa, vòng trong dùng `range(i + 1, len(prices))`.

Bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai vì mọi kết luận của bộ đối chiếu đều dựa trên nó. Một `brute` sai có thể làm hàm đúng bị từ chối hoặc làm hàm sai bị chấp nhận.

## 2. Bộ 5: `[400, 100, 500, 200]`, voucher `600`

Sau sửa, `brute` trả cặp đầu tiên `(0, 3)` vì `400 + 200 = 600`. `find_hash` khi duyệt tới phần tử cuối `200` tìm thấy `need = 400` trong `seen`, nên trả `(0, 3)`. Cả hai đều đúng.

Dòng cũ `return result == brute(prices, budget)` trong `is_valid` so trực tiếp hai cặp. Với bài toán có nhiều đáp án, `find_hash` có thể hợp lệ nhưng không trùng cặp đầu của `brute`; ở đây dù find_hash trùng `(0, 3)` thì logic vẫn sai về nguyên tắc. Kết quả bị báo sai chủ yếu do mô hình đối chiếu bị ép phải giống duy nhất một cặp.

## 3. Ba điều kiện hợp lệ

1. Chỉ số đầu nằm trong list và nhỏ hơn chỉ số sau: `0 <= i < j < len(prices)`. Điều này loại cặp ngoài phạm vi, ví dụ `(1, 4)` trên list có 4 phần tử, và cặp đảo thứ tự/vị trí trùng `(3, 0)` hoặc `(0, 0)`.
2. Hai chỉ số phải khác nhau và hai phần tử phải là hai giá riêng, không ghép một phần tử với chính nó. Ví dụ `(-1, 1)` có vị trí âm.
3. Tổng hai giá bằng voucher: `prices[i] + prices[j] == budget`. Ví dụ `(0, 1)` trong `[400, 100, 500, 200]` có tổng `500` thay vì `600`.

## 4. Không có cặp và nhánh lỗi

Khi không có cặp, `is_valid` vẫn phải gọi `brute` để xác định danh sách thực tế không có đáp án. Nếu không biết kết quả của bản đối chiếu, việc trả `None` không thể được chứng minh là đúng.

Hàm cần kiểm tra trả `(0, 1)` cho list rỗng bị bắt ở nhánh kiểm tra `0 <= i < j < len(prices)`: điều kiện `j < len(prices)` với `len(prices) == 0` thất bại.

## 5. Vì sao `adjacent_only` qua bộ 4, 5 nhưng sai bộ 6

- Bộ 4 `[150, 320, 480, 250, 600, 410]`, voucher `730`: cặp kề `(2, 3)` là `480 + 250 = 730`, nên `adjacent_only` qua bộ 4.
- Bộ 5 cặp kề `400 + 100 = 500` không bằng 600 và `100 + 500=600` kề nhau ở `(1,2)`, nên hàm tìm đúng và qua.
- Bộ 6 `[100, 500, 300, 400]`, voucher `500`: cặp đúng không kề nhau là `(0,3)` với `100+400=500`; `adjacent_only` không xét được nên trả `None` và sai.

Nếu bỏ bộ 6, `adjacent_only` có vẻ đạt mọi bộ dù không phải hàm tìm hai giá tổng quát. Đây là ví dụ thiếu dữ liệu sẽ che giấu lỗi.

## 6. Hai bộ dữ liệu bổ sung

- Bắt hàm trả thứ tự ngược `(j, i)`: `[400, 100, 500, 200]`, budget `600`, kết quả `(3, 0)` bị loại vì `i < j` bị vi phạm.
- Bắt hàm ghép một giá với chính nó: `[480]`, budget `960`, kết quả `(0, 0)` bị loại; cũng có thể dùng `[480,480]`, budget `960` để phân biệt giá trùng hai phần tử.

## 7. Chi phí và giới hạn dữ liệu

Với `m` bộ, mỗi bộ tối đa `n` giá, `brute` có hai vòng lặp nên chi phí chậm nhất là `O(m n²)`, bộ nhớ thêm `O(1)`. Không nhớ kết quả trung gian. Bộ đối chiếu chỉ dùng dữ liệu nhỏ vì mục tiêu là bắt sai logic nhanh, kết quả có thể xác minh tay và thời gian chạy không tăng theo dữ liệu lớn. Hiệu năng thực tế nằm ở benchmark riêng.

## 8. Kết quả sau sửa

Với các cặp đúng là "(đáp án hợp lệ)" chứ không ép trùng, kết quả là:

- `find_hash: đạt mọi bộ`
- `adjacent_only: sai ở bộ 6`
- Hàm luôn trả `None`: sai ở bộ `3, 4, 5, 6` (trừ bộ 1, 2 không có cặp)
