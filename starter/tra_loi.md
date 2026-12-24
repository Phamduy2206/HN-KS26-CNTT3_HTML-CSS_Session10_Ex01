**Số dòng của danh sách điều hướng và danh sách nhãn ở 390 px và 1280 px.**

| Kích thước màn hình | Danh sách điều hướng (`.site-nav ul`) | Danh sách nhãn (`.variety-list`) |
| :---: | :---: | :---: |
| 390 px | 2 dòng | 7 dòng |
| 1280 px | 1 dòng | 2 dòng |

**Vì sao danh sách nhãn lúc đầu làm trang cuộn ngang?**

Vì danh sách nhãn lúc đầu chưa có`flex-wrap: wrap`, nên tổng chiều rộng các nhãn vượt quá chiều rộng màn hình và làm trang xuất hiện thanh cuộn ngang.