# Lựa chọn kỹ thuật

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: Dùng Flexbox với `flex-wrap: wrap` và `gap: 24px` cho `.project-list`, đổi `flex-basis` theo từng khung và đặt `margin-top: auto` cho `.project-link`.
Lý do: Cách này giữ toàn bộ bố cục trong phạm vi Flexbox của môn học, tự dàn 1 thẻ ở 390px, 2 thẻ ở 768px và 4 thẻ từ 1024px mà vẫn ép nút Xem dự án thẳng hàng ở đáy mỗi thẻ dự án.

## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: Viết quy tắc gốc cho điện thoại 390px trước, tiếp theo là `@media (min-width: 768px)` và cuối cùng là `@media (min-width: 1024px)`.
Lý do: Thứ tự mobile-first khớp bản bàn giao thiết kế, giúp khung lớn chỉ ghi đè thuộc tính thay đổi, tránh trùng lặp mã nguồn và vượt qua kiểm tra thứ tự media query của bộ chấm tự động.

## 3. Cách căn giữa vùng nội dung và giữ tỷ lệ

Lựa chọn: Đặt `.container` với `max-width: 1152px`, `margin: 0 auto`, đệm ngang `16px` rồi `32px`, kết hợp `flex-basis` hợp lý cho `.skill-item` và khai báo `width`, `height` nguyên trên `<img>`.
Lý do: Vùng nội dung luôn nằm giữa màn hình mà nền từng vùng trải hết bề ngang, các thẻ kỹ năng lấp kín hàng theo 2, 3, 6 thẻ mỗi dòng, còn ảnh giữ đúng chỗ trước khi tải xong.
