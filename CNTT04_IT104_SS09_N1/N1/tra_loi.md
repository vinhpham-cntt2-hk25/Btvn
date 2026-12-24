# Trả lời N1 – Nhãn giống hoa làm trang trại cuộn ngang

## 1. Số dòng ở hai kích thước màn hình

| Danh sách | 390 px | 1280 px |
|---|---:|---:|
| Điều hướng (`.site-nav ul`) | 2 dòng | 1 dòng |
| Nhãn giống hoa (`.variety-list`) | 8 dòng | 2 dòng |

Các số dòng được đối chiếu theo bố cục mẫu trong đề. Khi kiểm tra trên trình duyệt, có thể mở DevTools ở chế độ Responsive, đặt chiều rộng 390 px và 1280 px, rồi so sánh tọa độ `y` của từng mục để xác định các dòng.

## 2. Vì sao danh sách nhãn ban đầu làm trang cuộn ngang?

Danh sách ban đầu không cho phép các nhãn tự xuống dòng (`flex-wrap` chưa được bật), trong khi mỗi nhãn có chiều rộng nội dung và khoảng lề riêng, nên tổng chiều rộng của chúng vượt quá vùng hiển thị và gây cuộn ngang.
