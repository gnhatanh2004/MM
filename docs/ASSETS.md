# Asset: khảo sát ảnh nhân vật trên wiki (28/11/2026)

> Chưa tải file nào về. Kích thước lấy từ metadata của API wiki.
> Danh sách đầy đủ 2266 ảnh kèm kích thước (file tạm, có thể bị dọn): `C:\Users\anhtn\AppData\Local\Temp\claude\95fdd7bec21bf76d\001b69d4-1b44-4f0d-adbd-be25c38ba69b\scratchpad\allimages.json`

## Cách lấy file gốc

CDN mặc định trả về WebP. Muốn lấy PNG gốc thì thêm `?format=original`:

```
https://static.wikia.nocookie.net/mystic-messenger/images/<đường dẫn>/revision/latest?format=original
```

Ví dụ: `.../images/7/73/U_idle.png/revision/latest?format=original`

- Trang wiki (fandom.com) chặn truy cập tự động, nhưng CDN ảnh thì truy cập thẳng được.
- Chưa kiểm được các file PNG có nền trong suốt hay không.

## Tình trạng theo nhân vật

| Nhân vật | Bộ biểu cảm cùng canvas? | Bộ nên dùng | Ghi chú |
|---|---|---|---|
| Zen | **Không có** | — | Chỉ có: ảnh từ web chính thức đã xoá nền (`f/f1/Zen_01.png`, 472×822); bộ Christmas lệch kích thước; bản render do fan vẽ (không dùng) |
| Yoosung | Không (chỉ khác trang phục) | `Yoosung_sprite_*` 445×1020 | default `7/71`, default2 `5/5b`, party `4/47`, christmas `9/92`, ae `a/a4` |
| Jaehee | **Có**, 10 biểu cảm | `N_*` 325×788 | smile `7/76`, sad `a/ab`, surprised `9/9a`, blush `2/2e`, serious `7/7b`, pissed `e/e7` |
| Jumin | **Có** | `H_*` 389×830 | idle `7/78`, smile `d/dd`, shock `a/a4`, worried `7/76`, sigh `b/b3`, angry `6/6d`. Không trộn với `Side_*` (389×818) |
| 707 | **Không có** | — | Chỉ có sprite lúc nhỏ, ảnh web chính thức `e/e4/707_01.png` (560×581), và bản render do fan vẽ |
| V | **Có** | `C_*` 320×974 | talk `7/73`, smirk `b/b2`, worried `0/0a`, frown `b/bd`, cry `5/5f`. Không trộn với `Front_*` (485×1020) |
| Saeran | **Có**, 4 bộ trang phục | **Đã chốt: bản mặc suit `S_*` (Black Suit) 329×846** | Bộ S không có file "idle": dùng S_stare `2/2a` làm mặc định và kiểm các biểu cảm còn lại khi tải. Bộ áo trắng `W_*`, Ray `R_*`, Unknown `U_*` không dùng |

**Avatar chat:**
- File JPEG 76×76 tên theo nhân vật, ví dụ `4/46/Zen.jpg`. Saeran có bản PNG.
- Bộ `Default_*` PNG 256×256: g = Zen, y = Yoosung, j = Jaehee, h = Jumin, s = 707. V không có file `Default_`.

## Ảnh hưởng tới plan

- Plan đề xuất làm thử khung nhân vật với **707 hoặc Zen**, nhưng **cả hai đều không có bộ biểu cảm**. Nếu muốn thử luôn cơ chế đổi biểu cảm, nên làm thử với **Jaehee, Jumin hoặc V**.
- Zen và 707 sẽ chỉ có 1 sprite. Theo plan §8.7, như vậy vẫn chạy được.
- Chỉ crossfade giữa các file **cùng một bộ**. Khác bộ là khác canvas, ảnh sẽ nhảy vị trí.

## Giấy phép (trích nguyên văn từ wiki)

- Đầu các trang Gallery: "All images uploaded to this page belong to Cheritz, the developers of Mystic Messenger. Cheritz has also given us (the Mystic Messenger Wiki) their permission to upload their images onto the page."
- Lời cho phép này chỉ nói về chính wiki, không nói gì về việc bên thứ ba dùng lại ảnh.
- Các file sprite biểu cảm upload năm 2024 có trang file trống: không mô tả, không gắn template giấy phép.
- Giấy phép CC-BY-SA của Fandom áp dụng cho phần chữ của wiki.
- Plan §14.5: asset chưa rõ quyền thì không đưa lên bản công khai.

## Sổ ghi asset (điền khi đưa file vào site)

| File | Loại | Nhân vật | Nguồn gốc | Tác giả | Giấy phép / quyền | Chỉnh sửa | Credit |
|---|---|---|---|---|---|---|---|
| `avatars/Zen.webp` | Avatar chat 200px | Zen | Ảnh avatar trong game (chủ dự án tự lưu) | Cheritz | Dùng nội bộ, repo private | Không | Cheritz |
| `avatars/Yoosung.webp` | Avatar chat 200px | Yoosung | Ảnh avatar trong game (chủ dự án tự lưu) | Cheritz | Dùng nội bộ, repo private | Không | Cheritz |
| `avatars/Jaehee.webp` | Avatar chat 200px | Jaehee | Ảnh avatar trong game (chủ dự án tự lưu) | Cheritz | Dùng nội bộ, repo private | Không | Cheritz |
| `avatars/Jumin.webp` | Avatar chat 200px | Jumin | Ảnh avatar trong game (chủ dự án tự lưu) | Cheritz | Dùng nội bộ, repo private | Không | Cheritz |
| `avatars/707.webp` | Avatar chat 200px | 707 | Ảnh avatar trong game (chủ dự án tự lưu) | Cheritz | Dùng nội bộ, repo private | Không | Cheritz |
| `avatars/V.webp` | Avatar chat 200px | V | Ảnh avatar trong game (chủ dự án tự lưu) | Cheritz | Dùng nội bộ, repo private | Không | Cheritz |
| `avatars/Unknown.svg` | Avatar chat SVG | Saeran | Tự vẽ (nền đen, hình người xám kiểu ảnh mặc định Facebook) | Dự án | Tự làm | — | — |
| `characters/zen/selfie.jpg` | **Chờ chủ dự án đặt.** Ảnh Zen gửi trong bong bóng selfie (khung dọc 4:5, nhận cả .png/.webp) | Zen | (chưa có) | — | — | — | — |
| `characters/v/photo-1.jpg` … `photo-4.jpg` | Ảnh trong polaroid của V, cắt vuông 480px (28/11): 1 hoa cúc trắng "Hôm nay, 13.12", 2 trời xanh đèn đường trăng non "Khoảnh khắc nhỏ", 3 tàu dừa "Gió nhẹ", 4 hoàng hôn "Một ngày đẹp" | V | Ảnh chủ dự án tự chụp | Chủ dự án | Tự làm | — | — |
| `stickers/03-zen.gif`, `stickers/04-707.gif` | **Chờ chủ dự án đặt.** Sticker trong chat chào mừng (nền trong, vuông); link 2 sticker đã chọn ở `assets/stickers/README.md` | Zen, 707 | Sticker trong game (chủ dự án tự lưu) | Cheritz | Dùng nội bộ, repo private | Không | Cheritz |
| `voice/connect/<id>.mp3` (zen, yoosung, jaehee, jumin, seven, v, saeran) | **Chờ chủ dự án đặt.** Giọng nhân vật khi chạm tim ở phần kết (vài giây) | 7 người | (chưa có) | — | — | — | — |
| `voice/cat/meow-1.wav`, `meow-2.wav`, `meow-3.wav` | Tiếng mèo khi chạm chân mèo dưới thư Jumin (0,9–1,4s) | Jumin (Elizabeth) | meow-1: OpenGameArt "Kitten Mew"; meow-2, 3: Wikimedia Commons "Meow of a pleading cat" (link trong `assets/voice/cat/README.md`) | Người đăng trên OpenGameArt / Commons | meow-1 CC0; meow-2, 3 phạm vi công cộng | Cắt đoạn, chuẩn hoá âm lượng | Không bắt buộc |
| `voice/sneeze/achoo.wav` | Tiếng hắt xì cùng chữ "Achoo!" (cue `sneeze`, thư Jumin) | Zen | OpenGameArt "Genuine Sneeze Sound" | Người đăng trên OpenGameArt | CC0 | Cắt 0,8s, chuẩn hoá | Không bắt buộc |
