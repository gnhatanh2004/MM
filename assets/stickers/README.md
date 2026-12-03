# Sticker trong phòng chat mở đầu

Trang tự tìm `assets/stickers/<tên>.png` (hoặc `.gif`, `.webp`, `.jpg`). Chưa có file thì hiện khung chờ viền nét đứt ghi tên file.

| Vị trí | Người gửi | Tên file |
|---|---|---|
| Sau "Vậy thì phải chào đón cho thật đàng hoàng chứ." | Zen | `03-zen.webp` (đã có 29/11: sticker động chủ dự án gửi, cắt gọn, nền trong, làm nét bằng Real-ESRGAN anime, 396×405. Voice: "Zen Star Wink Emoji", câu "My face is a work of art~": `assets/voice/sticker/zen-sticker.mp3` (chủ dự án quay từ game, 30/11)) |
| Sau "Bảy lời nhắn cực kỳ đặc biệt!" của 707 | Jaehee (trả lời bằng sticker) | `04-jaehee.webp` (đã có 29/11: sticker động chủ dự án gửi, cắt gọn, nền trong, làm nét bằng Real-ESRGAN anime, 378×396; voice: `assets/voice/sticker/jaehee-sticker.mp3` (đã gắn 30/11). Blog mysticmessengeraudio.tumblr.com gọi là "Jaehee Remove Glasses Emoji" (ảnh bìa khớp sticker), câu thoại "I've ordered Zen's DVD." = "젠 씨의 DVD를 주문했습니다.", file 2.65s; wiki fandom ghi "Jaehee Sticker 01 / Wow" là nhầm) |

## Lưu ý

- Ảnh vuông, nền trong (png/gif), khoảng 200–300px là đủ nét; khung hiển thị rộng 96–132px.
- Thêm/bớt sticker: trong `prototype/index.html`, chép hoặc xoá một dòng `<li class="msg msg--sticker" … data-sticker="TÊN">`, đổi người gửi và TÊN.
- Giọng sticker: thêm `data-voice="TÊN_GIỌNG"` vào dòng sticker và đặt `assets/voice/sticker/TÊN_GIỌNG.mp3`, trang tự phát khi sticker hiện.
