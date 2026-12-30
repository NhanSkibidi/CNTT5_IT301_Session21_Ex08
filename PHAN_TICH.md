# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Doanh thu: `[42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`.

Mảng cộng dồn: `[0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`.

Mã cũ với ngày 3 đến 5 tính `prefix[5] - prefix[3] = 266 - 131 = 135`, tương ứng doanh thu `revenue[3:5]`, tức ngày 4 và 5 (60 + 75), bỏ ngày 3.

## 2. Đổi ngày sang vị trí

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` | `prefix[5] - prefix[2] = 266 - 80 = 186` |
| ngày first_day đến last_day | `revenue[first_day - 1:last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

Với khoảng một ngày, công thức cũ trừ `prefix[d] - prefix[d] = 0`, nên mọi ngày ra 0. Với ngày 1: `period_total(prefix, 1, 1)` dùng `prefix[1] - prefix[0] = 42 - 0 = 42`.

## 4. Không truy cập ngoài mảng

Với `1 <= first_day <= last_day <= n`, chỉ số dưới `first_day - 1` thuộc `[0,n-1]`, chỉ số trên `last_day` thuộc `[1,n]`. Prefix dài `n+1`, chỉ số hợp lệ từ 0 đến n. Khi `first_day=1`, phép trừ dùng `prefix[0]`, giá trị sentinel 0.

## 5. Vì sao chậm

Trong `answer_all` cũ, dòng gọi `build_prefix(revenue)` nằm trong vòng lặp câu hỏi nên dựng lại q lần. Với 20.000 ngày và 20.000 câu hỏi, khoảng 400.000.000 phép cộng để dựng prefix (cộng thêm 20.000 phép trừ truy vấn). Sau khi đưa bước dựng ra ngoài vòng lặp: 20.000 phép cộng để dựng một lần và 20.000 phép trừ để trả lời.

## 6. Khi dữ liệu thay đổi

Nếu doanh thu ngày nào thay đổi sau khi dựng prefix, mảng cộng dồn cũ không còn phản ánh dữ liệu mới; câu trả lời sẽ sai. Cần dựng lại prefix hoặc dùng cấu trúc dữ liệu hỗ trợ cập nhật.

## 7. Độ phức tạp trước và sau khi sửa

Trước sửa: `answer_all` là O(nq), do dựng prefix O(n) cho mỗi câu hỏi; truy vấn mỗi câu O(1). Sau sửa: dựng prefix O(n), trả q câu O(q), tổng O(n+q), bộ nhớ prefix O(n).

## 8. Bộ dữ liệu thử

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Ngày 1 đến 1 | 42 triệu | 42 triệu |
| Ngày 10 đến 10 | 63 triệu | 63 triệu |
| Ngày 1 đến 10 | 550 triệu | 550 triệu |
| Ngày 3 đến 4 | 111 triệu (51+60) | 111 triệu |
| Danh sách câu hỏi rỗng | `[]` | `[]` |
