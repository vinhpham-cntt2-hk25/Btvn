# Trả lời bài N4 – Ba thẻ số liệu và hộp vé

## Kích thước các thẻ

| Kích thước màn hình | Thẻ | Chiều rộng | Chiều cao |
|---|---|---:|---:|
| 390 px | Thẻ 1 | 171 px | 109.2 px |
| 390 px | Thẻ 2 | 171 px | 109.2 px |
| 390 px | Thẻ 3 | 358 px | 86.8 px |
| 1280 px | Thẻ 1 | 405.3 px | 86.8 px |
| 1280 px | Thẻ 2 | 405.3 px | 86.8 px |
| 1280 px | Thẻ 3 | 405.3 px | 86.8 px |

## Giải thích

`.stats` dùng `display: flex`, `flex-wrap: wrap` và `gap: 1rem` để các thẻ nằm cùng hàng khi còn chỗ, tự xuống dòng khi không đủ chỗ. Mỗi `.stat-card` có `flex: 1 1 10rem`, nghĩa là có thể giãn, có thể co và có kích thước cơ sở 10rem. Vì vậy các thẻ trên cùng một hàng nhận phần không gian còn lại như nhau.

Các thẻ cùng hàng cao bằng nhau vì Flexbox mặc định dùng `align-items: stretch` trên trục ngang. Chiều cao của các thẻ được kéo bằng chiều cao của thẻ cao nhất trong cùng hàng, nên không cần đặt `height` riêng.

`.ticket-box` dùng `display: flex` và `flex-direction: column` để xếp các mục theo cột. `justify-content: space-between` đẩy tiêu đề lên trên và nút xuống dưới; `align-items: flex-start` giữ nút chỉ rộng theo nội dung thay vì giãn ngang. Hộp vé có `height: 14rem`.
