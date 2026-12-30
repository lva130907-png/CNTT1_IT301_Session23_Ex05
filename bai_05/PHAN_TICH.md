# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---:|---|---:|---|
| 0 | 900 | [900] | -200 | Không |
| 1 | 350 | [900, 350] | 350 | Có |

## 2. Lỗi ghép một đơn với chính nó

Do thêm khoản tiền vào `seen` trước khi tra cứu nên đơn hiện tại có thể ghép với chính nó

Vi phạm nguyên tắc tra trước, ghi sau ở bước B4 và B5

Khoản 1500 và 1600 không lỗi vì số tiền cần tìm đã có ở vị trí đứng trước

## 3. Vì sao một vòng lặp mà vẫn O(n²)

`need in seen` với list phải duyệt từng phần tử, mỗi lần tra có độ phức tạp O(n)

Với 60.000 đơn có khoảng 1.799.970.000 phép so sánh

Tổng độ phức tạp là O(n²)

## 4. Ghi gì vào từ điển

Dùng `seen[amounts[j]] = j` để lưu số tiền làm khóa và vị trí đơn làm giá trị

Giúp tra cứu trung bình O(1) và trả về đúng vị trí đơn trong sổ

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---:|---|---:|---|
| 0 | 900 | {} | -200 | Không |
| 1 | 350 | {900: 0} | 350 | Không |
| 2 | 1250 | {900: 0, 350: 1} | -550 | Không |
| 3 | 600 | {900: 0, 350: 1, 1250: 2} | 100 | Không |
| 4 | 350 | {900: 0, 350: 1, 1250: 2, 600: 3} | 350 | Có |

Hàm dừng tại j = 4 và trả về `((1, 4), 5)`

## 6. Sổ có nhiều đơn cùng số tiền

Tại j = 4, `seen[350] = 1` vì từ điển lưu vị trí xuất hiện đầu tiên

Nếu có ba đơn 350, hàm trả về cặp `(0, 1)` khi chuyển khoản bằng 700

## 7. Độ phức tạp, so với hai con trỏ

- Thời gian trung bình O(n)
- Bộ nhớ phụ O(n)
- Không dùng hai con trỏ vì phải sắp xếp sổ, làm mất vị trí gốc của đơn hàng
- Dùng từ điển giúp giữ nguyên thứ tự và tìm kiếm nhanh

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]`, transfer = 1500 | `(None, 0)` | `(None, 0)` |
| `[900]`, transfer = 1800 | `(None, 1)` | `(None, 1)` |
| `[350, 350]`, transfer = 700 | `((0, 1), 2)` | `((0, 1), 2)` |
| `[900]`, transfer = 1800 | `(None, 1)` | `(None, 1)` |
| `[100, 200, 400]`, transfer = 1000 | `(None, 3)` | `(None, 3)` |