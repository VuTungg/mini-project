# Nhật ký sử dụng AI

| Hạng mục                                    | Quyết định | Lý do                                                                    | Bằng chứng                                                                                       |
| ------------------------------------------- | ---------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `aria-label` trên `<nav>`                   | Loại bỏ    | Môn học không dùng ARIA; vai trò vùng đã có từ thẻ ngữ nghĩa `nav`.      | Báo cáo chấm báo lỗi thuộc tính `aria-label` ở `<nav>` trong `index.html`.                       |
| Thuộc tính `width`, `height` trên `img`     | Sửa        | Thêm số nguyên đúng tỷ lệ `480x480` và `480x300` để trình duyệt giữ chỗ. | Báo cáo chấm báo thiếu `width`, `height` số nguyên trên `img.hero-image` và `img.project-image`. |
| `calc()` và `*::before, *::after` trong CSS | Loại bỏ    | Thay bằng `flex-basis` số nguyên và bộ chọn `*` theo phạm vi Session 12. | Báo cáo chấm gắn cờ `calc()`, `*::before`, `*::after` trong `css/style.css`.                     |
| `display: flex` cho `.project-card`         | Giữ        | Dàn cột linh hoạt và đẩy nút `Xem dự án` sát đáy thẻ.                    | Kiểm tra `kiem_tra.py` đạt mục thẻ dự án có hệ số giãn từ 1 và căn đều.                          |

## Câu lệnh đã gửi AI

Rà soát báo cáo chấm cho Portfolio của Vũ Nam Tùng, sửa HTML và CSS theo phạm vi Session 12, bổ sung Bằng chứng cho nhat_ky_ai.md và mục Lý do cho lua_chon_ky_thuat.md.
