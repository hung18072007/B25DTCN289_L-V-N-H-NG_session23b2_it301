# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)
- Mảng cộng dồn của 10 ngày mẫu: [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550].
- Với ngày 3 đến 5, mã hiện tại trừ prefix[5] - prefix[3] = 266 - 131 = 135, thực chất chỉ cộng doanh thu ngày 4 và ngày 5 (bỏ sót ngày 3).

## 2. Đổi ngày sang vị trí

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | revenue[2:5] | prefix[5] - prefix[2] |
| ngày first_day đến last_day | revenue[first_day - 1:last_day] | prefix[last_day] - prefix[first_day - 1] |

## 3. Khoảng một ngày
- Mọi khoảng một ngày (first_day == last_day) đều ra 0 vì mã cũ lấy prefix[day] - prefix[day] = 0.
- Sau khi sửa, period_total(prefix, 1, 1) trừ prefix[1] - prefix[0] = 42 - 0 = 42.

## 4. Không truy cập ngoài mảng
- Mảng prefix dài n + 1 (chỉ số từ 0 đến n). Khi 1 <= first_day <= last_day <= n thì first_day - 1 nằm từ 0 đến n - 1 và last_day nằm từ 1 đến n, nên cả hai chỉ số luôn hợp lệ.
- Khi first_day = 1, phần tử đầu tiên prefix[0] (bằng 0) được dùng làm số bị trừ.

## 5. Vì sao chậm
- Dòng prefix = build_prefix(revenue) nằm bên trong vòng lặp for của answer_all làm dựng lại mảng cộng dồn cho từng câu hỏi.
- Với 20.000 câu hỏi trên 20.000 ngày:
  - Mã hiện tại thực hiện khoảng 20.000 * 20.000 = 400.000.000 (400 triệu) phép cộng.
  - Sau khi sửa (đưa build_prefix ra ngoài vòng lặp), chỉ thực hiện đúng 20.000 phép cộng.

## 6. Khi dữ liệu thay đổi
- Nếu doanh thu một ngày trong revenue bị sửa sau khi đã dựng prefix, các câu trả lời dùng prefix cũ sẽ bị sai vì prefix không tự cập nhật theo; muốn đúng phải dựng lại mảng cộng dồn mới.

## 7. Độ phức tạp trước và sau khi sửa
- Trước khi sửa: thời gian O(q * n), bộ nhớ phụ O(n) (mỗi câu hỏi mất O(n) dựng lại prefix).
- Sau khi sửa: thời gian O(n + q), bộ nhớ phụ O(n) (dựng prefix một lần mất O(n), mỗi câu hỏi mất O(1)).

## 8. Bộ dữ liệu thử

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: (1, 1) | 42 | 42 triệu đồng |
| Một ngày cuối: (10, 10) | 63 | 63 triệu đồng |
| Cả kỳ: (1, 10) | 550 | 550 triệu đồng |
| Hai ngày liền nhau: (4, 5) | 60 + 75 = 135 | 135 triệu đồng |
| Danh sách câu hỏi rỗng: [] | [] | [] |
