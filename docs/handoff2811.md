# Bàn giao 28/11/2026: trang quà Mystic Messenger (others/MM)

Viết cho phiên làm việc tiếp theo. Đọc file này trước, rồi đọc `prompt.md` (bản 18, §15 có nhật ký thay đổi đầy đủ).

## 1. Dự án là gì

- Trang web quà tặng cá nhân, phi thương mại, tặng một fan Mystic Messenger (người nhận chưa quen, mở bằng điện thoại tại buổi gặp mặt fan ngày 13.12.2026). Chủ dự án ký bút danh "Nân Trà".
- **Một trang duy nhất:** `prototype/index.html` (khoảng 450KB, HTML/CSS/JS tĩnh, GSAP 3.12.5 + ScrollTrigger từ cdnjs). Các file `prototype/section-nhan-vat.html`, `section-jumin.html` là bản cũ, không cập nhật nữa.
- **Mạch trang:** màn chờ "Chạm để mở" → thẻ mời → phòng chat RFA (chạy theo thời gian, khoá cuộn tới khi xong) → 7 trang nhân vật (Zen, Yoosung, Jaehee, Jumin, 707, V, Saeran; mỗi người có trang tên + lời nhắn EN rồi VI + cảnh + hiệu ứng thêm + nhạc riêng) → thư của người tặng `#letter` → phần kết `#ending`.

## 2. Quy tắc làm việc (bắt buộc)

- Trả lời chủ dự án bằng tiếng Việt. Chủ dự án xem trên iPhone qua link tunnel.
- **MM là việc riêng: không `git add`/commit thư mục `others/MM`.**
- Thư mục chỉ chứa toàn file hoặc toàn thư mục con, không trộn.
- Mỗi lần sửa phải cập nhật `docs/prompt.md` (tăng số bản, ghi §15) và các md liên quan (`ASSETS.md`, `loi-nhan-nhap.md`, README trong `assets/...`).
- Chủ dự án thích chạy nhiều agent song song cho việc lớn.
- Hỏi trước khi làm bước trên trình duyệt với trang ngoài (kiểm tra trên localhost thì đã được phép). Không vượt CAPTCHA/kiểm tra chống bot. Tải file từ internet phải hỏi trước (nêu tên file, nguồn, dung lượng).
- Hình vẽ trong trang là tự vẽ (SVG/CSS). Ảnh của game (avatar, sticker) do chủ dự án tự lưu, dùng nội bộ.
- Người nhận chưa rõ giới tính: không dùng từ gắn giới. Xưng hô trong thư: Zen anh/em, Yoosung tớ/cậu, Jaehee tôi/cậu, Jumin tôi/em, 707 anh/em, V tôi/em, Saeran tôi/em. Giao diện và lời dẫn gọi người đọc là "bạn".
- **Tiền đề mới (28/11):** người đọc là **người lạ vừa vào phòng chat RFA**, không phải "thêm một MC".

## 3. Môi trường đang chạy

- Máy chủ tĩnh: `python -m http.server 8765 --bind 127.0.0.1` chạy trong thư mục `others/MM`. Trang: http://127.0.0.1:8765/prototype/index.html
- Tunnel Cloudflare tạm: https://mathematics-roller-segment-windsor.trycloudflare.com/prototype/index.html. Tunnel làm thư mục MM truy cập công khai được, nên **phải tắt khi chủ dự án nói đã xong**. Link sẽ đổi nếu khởi động lại.
- **Hook đọc file đang lỗi:** công cụ Read báo không tìm thấy `others/file to md/script/tomd.py`. Tạm đọc file bằng `sed -n`/`grep` trong Bash. Đã báo chủ dự án.

## 4. Đã làm trong ngày 28/11 (bản 17 → 18)

| Việc | Trạng thái | Ghi chú |
|---|---|---|
| Sticker trong chat chào mừng | Xong khung, **chờ file** | Chỉ 2 sticker: sau tin Zen "Vậy thì phải chào đón…" (`assets/stickers/03-zen.*`, chọn Zen Sticker 08) và sau tin 707 "Bảy lời nhắn cực kỳ đặc biệt!" (`04-707.*`, hình là Jaehee Sticker 01, **người gửi vẫn là 707**). Trang tự tìm .png/.gif/.webp/.jpg, chưa có thì hiện khung chờ. Link 2 sticker trong `assets/stickers/README.md`. |
| Tin Yoosung trong chat | Xong | "Thật hả?! Có người lạ vào phòng chat sao?" |
| Polaroid của V | Xong | Bỏ nút máy ảnh; 4 tấm tự chụp lần lượt sau cue `shutter`; cả 4 là khung ảnh thật `assets/characters/v/photo-1..4.jpg` (đã có ảnh chủ dự án gửi: cúc trắng, trời xanh có đèn đường và trăng non, tàu dừa, hoàng hôn; cắt vuông 480px). |
| Giọng đọc lá thư | Xong code, **chờ file** | Tự phát khi thư vừa mở (qua Web Audio, giải mã từ cú bấm mở thư để iPhone không chặn), không còn thanh phát, chỉ có dòng "Lời chúc đang phát". Dừng khi rời thư/phần kết, tắt âm, đổi tab; quay lại đọc tiếp. File: `assets/voice/letter/letter.mp3`. Mốc `data-t` 0/14/30/46 trên đoạn thư là số giả. |
| Bỏ ghi công | Xong | Bỏ cả dòng "Món quà này tới từ Nân Trà :3" và disclaimer ở phần kết. Giữ dòng hệ thống "Mọi người đã rời phòng chat. Hẹn gặp lại ♥". |
| "Về lại từ đầu" | Xong | Nút trên header và nút ở phần kết tải lại cả trang như mở link mới; tải lại trình duyệt cũng về đầu trang (`history.scrollRestoration = 'manual'`, bỏ `#…`, `pageshow` persisted thì reload). |
| 7 tim ở phần kết | Xong code, **chờ file** | Chạm tim phát giọng nhân vật `assets/voice/connect/<id>.mp3` (zen, yoosung, jaehee, jumin, seven, v, saeran); thiếu file thì phát nốt nhạc. Đủ 7 tim: vòng xoay, tim xoắn vào giữa, loé sáng, huy hiệu RFA trong khung vàng viền đôi ("Rika’s Fundraising Association" · "Chào mừng bạn gia nhập RFA" · "13.12.2026"), tim quay chậm quanh. |
| Viết lại 7 lời nhắn | Xong, **chờ chủ dự án đọc duyệt** | Mỗi người một agent phân tích tính cách rồi viết EN + VI, giữ nguyên chỗ gắn hiệu ứng (cue). Bản nháp + phân tích trong `docs/loi-nhan-nhap.md`. Không còn chữ "MC" trong 7 thư. Dòng terminal 707 đổi "phát hiện vị khách dễ thương". |
| Sổ lịch Jaehee | Xong | Vòng khoanh chuyển sang mục "Xem video của Zen" (đoạn 3, cue `jaeheex-ring`) cho khớp thư mới; dòng cuối "Gặp cậu ♥". |
| Sửa lỗi bản 17 | Xong | Dấu `}` thừa sau CSS phần kết làm cả khối màu của thư bị bỏ qua (phong bì đen); 4 dòng CSS lạc của nút máy ảnh V. Đã quét lại: CSS cân ngoặc, không còn khai báo lạc. |

## 5. Đang chờ chủ dự án

1. **Ảnh avatar Zen "bị lỗi":** chưa rõ chỗ nào. Đã kiểm `assets/avatars/Zen.webp` tải bình thường. Hai khả năng đã hỏi lại: (1) khung ảnh nhân vật mờ sau chữ ghi "chờ ảnh default.png" (Zen chưa có `assets/characters/zen/default.png`), (2) avatar nhỏ trong bong bóng "Zen đã gửi một ảnh" đang là vòng tròn có ngôi sao (`.zenx-av`, addon Zen) chứ chưa phải ảnh Zen. Chờ chủ dự án trả lời hoặc gửi ảnh chụp màn hình.
2. **Tải 2 sticker:** ảnh gốc có trên máy chủ ảnh công khai của Fandom, chưa tải vì chờ chủ dự án đồng ý. Máy chủ trả về dạng webp; nếu được đồng ý thì lưu `assets/stickers/04-707.webp` (khoảng 24KB) và `03-zen.webp` (khoảng 10KB). Đường dẫn: `https://static.wikia.nocookie.net/mystic-messenger/images/d/df/Jaehee_Sticker_01.gif` và `.../images/f/ff/Zen_Sticker_08.gif`. Trang wiki thì bị Cloudflare chặn, không vượt.
3. **3 chỗ còn chữ "MC" ngoài 7 thư:** thẻ mời "Gửi một MC ẩn danh", tiêu đề thư cuối "Gửi bạn, một MC đáng yêu,", dòng phần kết "Từ một MC, gửi một MC." Đã hỏi có đổi không.
4. Đọc duyệt 7 lời nhắn mới.
5. File còn thiếu: `assets/characters/zen/selfie.jpg` (ảnh trong bong bóng selfie), `assets/voice/letter/letter.mp3` + mốc `data-t` thật, `assets/voice/connect/*.mp3`, 2 sticker, ảnh nhân vật `default.png` của những người chưa có.
6. Thư thật của người tặng (thư trong `#letter` vẫn là bản nháp, ký "Nân Trà").
7. Kiểm trên iPhone thật: nhạc Jumin (đã sửa bằng 2 thẻ audio dùng lại), giọng thư tự phát, hiệu ứng chạm.

## 6. Bản đồ code trong trang

- Dấu mốc để ghép: CSS `/*@scenes-css*/`, `/*@addons-css*/`, `/*@sections-css*/`; JS `/*@scenes-js*/`, `/*@addons-js*/`, `/*@sections-js*/`; HTML `<!--@after-sections-->`.
- Addon từng người nằm giữa `/*addon:<id>*/ … /*end-addon:<id>*/` (cả CSS và JS). Section thư/kết: `/*section:letter*/`, `/*section:ending*/`. Lưu ý chuỗi `/*section:ending*/` xuất hiện **2 lần** (CSS và JS): khi thay bằng script phải neo thêm `\n` hoặc 2 dấu cách đầu dòng.
- Âm thanh: object `audio` (2 thẻ `<audio>` luân phiên qua Web Audio; `unlock`, `prime`, `play`, `hold`, `duck`, `tone`, `set`). Giọng thư và giọng tim phát bằng `AudioBufferSourceNode` nối vào `audio.master`.
- Cue: `data-cue="a b"` trên `<p class="reveal">`, chỉ số đoạn EN và VI giống nhau. Bảng cue hiện tại: Zen `zenx-selfie`(1) `spotlight`(2); Yoosung `stars`(3) `party`(4); Jaehee `jaeheex-t1`(1) `steam jaeheex-t2`(2) `jaeheex-ring`(3) `jaeheex-t3`(4) `jaeheex-latte`(6); Jumin `cat`(2) `sneeze`(3); 707 `hack`(1) `chips`(3) `ship`(4); V `develop`(2) `shutter`(3); Saeran `icecream`(6) `sunrise`(7). Đánh số từ 1.
- Ảnh/âm thanh chờ file đều tự dò nhiều đuôi rồi hiện khung chờ nếu thiếu, nên console sẽ có dòng 404 mạng. Đó không phải lỗi script.

## 7. Cách kiểm sau khi sửa

1. Tách JS: lấy `<script>` cuối trang ra file rồi `node --check`.
2. **Kiểm cân ngoặc CSS** trong `<style>` (bỏ comment rồi đếm `{`/`}`, không được âm), và quét dòng khai báo nằm ngoài quy tắc. Hai lỗi bản 17 đều do script ghép/xoá CSS để sót.
3. Chrome (localhost): nhét trang vào iframe rộng 390px để xem như điện thoại; bỏ khoá cuộn bằng `document.documentElement.classList.remove('is-locked')` và ẩn `#invite` để nhảy thẳng tới section cần xem. Âm thanh cần một cú bấm thật (dùng click của công cụ, không dùng `.click()` trong JS). Tab nền bị Chrome giảm tốc nên hoạt cảnh trông chậm.
4. Nếu thử bằng file giả (vd giọng đọc) thì xoá ngay sau khi thử.

## 8. Bản sao lưu (thư mục tạm của phiên trước, có thể đã bị dọn)

Thư mục: `C:\Users\anhtn\AppData\Local\Temp\claude\95fdd7bec21bf76d\001b69d4-1b44-4f0d-adbd-be25c38ba69b\scratchpad\`

`section-00-01.pre-r17.html` (trước bản 17), `section-00-01.pre-ending2.html` (trước khi ghép phần kết mới), `section-00-01.pre-letters.html` (trước khi thay 7 lời nhắn). Script đã dùng: `r17_letter.py`, `r17_misc.py`, `letters/apply.py` (ghép thư từ `letters/<id>.md` vào trang).
