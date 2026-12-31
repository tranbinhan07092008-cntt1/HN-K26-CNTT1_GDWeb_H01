# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:** Trần Bình An
- **Lớp:** CNTT1
- **Link repository:** https://github.com/tranbinhan07092008-cntt1/HN-K26-CNTT1_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Cả 3
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
  - [Dán link chia sẻ cuộc trò chuyện của bạn vào đây]

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2–5) | Ở mọi bề rộng màn hình (320px – 1400px), mọi hình ảnh đều bị kéo giãn 100% và ép cứng chiều cao 300px khiến ảnh bị méo, mất tỉ lệ gốc. | Đổi thành `max-width: 100%; height: auto;` để ảnh không vượt quá khung chứa và giữ đúng tỉ lệ. |
| 2 | `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` (dòng 12–26) | Ở bề rộng từ 1024px trở lên (như 1280px), khối thẻ chỉ hiển thị 3 thẻ mỗi hàng thay vì 4 thẻ do quy tắc 768px viết bên dưới ghi đè lên quy tắc 1024px. | Đảo thứ tự truy vấn: đặt `@media (min-width: 768px)` lên trước `@media (min-width: 1024px)`. |
| 3 | `.card { flex-basis: 25%; }` trong `@media (min-width: 1024px)` (dòng 14) | Ở bề rộng từ 1024px trở lên, 4 thẻ (4 × 25% = 100%) cộng thêm khoảng cách `gap: 1rem` bị vượt quá chiều rộng hàng nên thẻ thứ 4 bị rớt xuống dòng dưới, chỉ còn 3 thẻ mỗi hàng. | Đổi `flex-basis: 25%;` thành `flex-basis: 23%;` theo đúng yêu cầu Mục 4.7. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 2 | 171.4px | Không |
| 768px | 3 | 219.03px | Không |
| 1280px | 4 | 276px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo thực tế khi kiểm tra trên DevTools ở cả 3 mức màn hình (390px, 768px, 1280px) đều khớp với yêu cầu của Mục 4.7, bố cục hiển thị đúng số thẻ mỗi hàng và không xuất hiện thanh cuộn ngang.
