# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:**Dương Hoàng Anh
- **Lớp:** HN-KS26-CNTT3
- **Link repository:**https://github.com/DuongHoangAnh07022006/HN-KS26_CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/gZOcdduSpZms

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2–5) | Ở mọi bề rộng, mọi ảnh bị ép chiều cao cố định `300px` và rộng `100%`, làm méo tỉ lệ ảnh và không co giãn tự nhiên theo khung chứa. | Thay bằng `img { max-width: 100%; height: auto; }`. |
| 2 | `@media (min-width: 768)` (dòng 19) | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ khối `@media`; từ `768px` trở lên (cả `768px` và `1280px`), `.hero` và `.card` vẫn xếp dọc (`column`), `.hero-img` vẫn rộng `100%`. | Sửa thành `@media (min-width: 768px)`. |
| 3 | `.card { flex-basis: 50%; }` trong `@media (min-width: 1024px)` (dòng 33–37) | Từ `1024px` trở lên (ví dụ `1280px`), do `.card-list` có `gap: 1.25rem`, tổng `50% + 50% + 1.25rem > 100%` nên các thẻ bị rớt dòng, chỉ còn 1 thẻ mỗi hàng thay vì 2 thẻ. | Sửa thành `flex-basis: calc(50% - 0.625rem);` (trừ nửa khoảng cách `gap`). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | Không |
| 768px | 1 | 678px | Không |
| 1280px | 2 | 559px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch; các số đo ở cả 3 mức bề rộng (390px, 768px, 1280px) đều khớp với yêu cầu Mục 4.7 và không phát sinh cuộn ngang.
