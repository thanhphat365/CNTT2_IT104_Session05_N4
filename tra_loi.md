# Trả lời bài N4

## 1. Số tệp phông ở thẻ Network (lọc Font, tắt bộ nhớ đệm)

| Trang | Số tệp tải về | Tên các tệp |
|---|---|---|
| index.html | 5 | ... |
| dat-lich.html | 2 | ... |

## 2. Rendered Fonts

| Phần tử | Rendered Fonts |
|---|---|
| `h1` của index.html | Literata |
| `h1` của dat-lich.html | Literata |
| Liên kết "Đặt lịch đo" | Lexend |
| Ô "Kiểu áo" (th) | Lexend |
| Nhãn "Họ tên" | Lexend |
| Ô nhập "Họ tên" (input) | Arial |

Ô nhập "Họ tên" dùng Arial, khác nhãn (Lexend), vì `input` không kế thừa `font-family` từ `body`: bảng kiểu mặc định của trình duyệt đã gán sẵn phông riêng cho `input`, và giá trị gán trực tiếp thắng giá trị kế thừa. Nhãn là phần tử thường, không có phông riêng nên kế thừa Lexend từ `body`.