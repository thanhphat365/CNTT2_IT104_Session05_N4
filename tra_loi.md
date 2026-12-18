# Trả lời bài N4

## 1. Số tệp phông ở thẻ Network (lọc Font, tắt bộ nhớ đệm)

| Trang | Số tệp tải về |
|---|---|
| index.html | 5 |
| dat-lich.html | 6 |

Tên các tệp của index.html:

1. or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2 (5,4 kB)
2. or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2 (22,0 kB)
3. wlpwgwvFAVdoq2_v-6QU.woff2 (39,7 kB)
4. wlpwgwvFAVdoq2_v9aQU4Wc.woff2 (34,5 kB)
5. wlpwgwvFAVdoq2_v9KQU4Wc.woff2 (13,9 kB)

Tên các tệp của dat-lich.html:

1. or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2 (5,4 kB)
2. or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J__WTFCW.woff2 (19,1 kB)
3. or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2 (22,0 kB)
4. wlpwgwvFAVdoq2_v-6QU.woff2 (39,7 kB)
5. wlpwgwvFAVdoq2_v9aQU4Wc.woff2 (34,5 kB)
6. wlpwgwvFAVdoq2_v9KQU4Wc.woff2 (13,9 kB)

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
