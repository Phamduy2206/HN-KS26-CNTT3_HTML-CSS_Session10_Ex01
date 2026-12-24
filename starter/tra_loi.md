## 1. Số dòng của danh sách điều hướng và danh sách nhãn (đo theo tọa độ `y`)

| Danh sách | Bề rộng 390 px | Bề rộng 1280 px |
|---|---|---|
| Điều hướng (`.site-nav ul`) | 2 dòng (3 liên kết dòng đầu, 1 liên kết dòng sau) | 1 dòng |
| Nhãn giống hoa (`.variety-list`) | ~4 dòng (kiểm tra lại giá trị `y` thực tế trong DevTools) | 2 dòng (hoặc 1 dòng tùy độ rộng khung hiển thị) |

## 2. Vì sao danh sách nhãn lúc đầu làm trang cuộn ngang?

Do `.variety-list` bật `display: flex` nhưng thiếu `flex-wrap: wrap` nên giá trị mặc định là `nowrap`, ép cả tám thẻ `<li>` nằm trên một hàng duy nhất vượt quá chiều rộng màn hình điện thoại và làm trang bị cuộn ngang.