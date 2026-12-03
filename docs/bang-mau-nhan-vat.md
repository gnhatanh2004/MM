# Mystic Messenger — Character Color Palette

## 1. Màu nhận diện nhân vật

Các mã HEX dưới đây là màu tham khảo dựa trên màu trái tim của từng nhân vật, không phải mã HEX chính thức do Cheritz công bố.

| Character | Heart Color | HEX |
|---|---|---|
| Zen | Silver Grey – Xám bạc | #C0C0C0 |
| Yoosung | Green – Xanh lá | #65B849 |
| Jaehee | Golden Yellow – Vàng kim | #E5BA36 |
| Jumin | Purple – Tím | #7960B5 |
| 707 | Red – Đỏ | #E33939 |
| V | Mint Teal – Xanh bạc hà | #52C5B8 |
| Saeran / Ray | Magenta – Hồng tím | #D64291 |

## 2. Palette sử dụng cho website

Phong cách muted color, giảm độ bão hòa để phù hợp với giao diện cinematic scrollytelling của RFA: The Little Gift Project.

| Character | Background | Dialogue BG | Accent | Text |
|---|---|---|---|---|
| Zen | #ECEDEF | #DEE0E5 | #969BA7 | #30333B |
| Yoosung | #253329 | #304637 | #8EBB91 | #E2F0E4 |
| Jaehee | #F3EAD5 | #E9D9B6 | #B39347 | #493B25 |
| Jumin | #292438 | #3B314F | #A798CC | #EDE6F7 |
| 707 | #351F26 | #4C2932 | #E06C70 | #F8E4E4 |
| V | #DFEEEB | #C8E2DD | #529E96 | #294D4A |
| Saeran | #F0E1EB | #E8C9DC | #B66A98 | #59334C |

## 3. Quy tắc áp dụng UI

- Background: màu nền chính của toàn bộ phân cảnh nhân vật.
- Dialogue BG: màu nền khung hội thoại.
- Accent: màu viền, icon, chi tiết trang trí và chữ tên nhân vật dạng outline.
- Text: màu chữ chính, ưu tiên khả năng đọc.
- Zen, Jaehee, V, Saeran sử dụng nền sáng.
- Yoosung, Jumin, 707 sử dụng nền tối.
- Tên nhân vật dạng outline cỡ lớn sử dụng Accent với opacity khoảng 35–55%.
- Có thể bổ sung radial gradient nhẹ để tạo chiều sâu cho background.
- Giữ nguyên layout, typography và animation hiện tại; chỉ cập nhật hệ màu theo từng nhân vật.
- Kiểm tra độ tương phản chữ, icon và khung hội thoại trên mobile trước khi chốt.

## 4. CSS theme variables

```css
[data-character="zen"] {
  --character-bg: #ECEDEF;
  --dialogue-bg: #DEE0E5;
  --character-accent: #969BA7;
  --character-text: #30333B;
}
[data-character="yoosung"] {
  --character-bg: #253329;
  --dialogue-bg: #304637;
  --character-accent: #8EBB91;
  --character-text: #E2F0E4;
}
[data-character="jaehee"] {
  --character-bg: #F3EAD5;
  --dialogue-bg: #E9D9B6;
  --character-accent: #B39347;
  --character-text: #493B25;
}
[data-character="jumin"] {
  --character-bg: #292438;
  --dialogue-bg: #3B314F;
  --character-accent: #A798CC;
  --character-text: #EDE6F7;
}
[data-character="seven"] {
  --character-bg: #351F26;
  --dialogue-bg: #4C2932;
  --character-accent: #E06C70;
  --character-text: #F8E4E4;
}
[data-character="v"] {
  --character-bg: #DFEEEB;
  --dialogue-bg: #C8E2DD;
  --character-accent: #529E96;
  --character-text: #294D4A;
}
[data-character="saeran"] {
  --character-bg: #F0E1EB;
  --dialogue-bg: #E8C9DC;
  --character-accent: #B66A98;
  --character-text: #59334C;
}
```

Các selector và tên biến CSS là đề xuất; điều chỉnh theo codebase hiện tại. Palette website là thiết kế đề xuất, không phải màu chính thức hoặc màu được trích xuất chính xác từ screenshot.
