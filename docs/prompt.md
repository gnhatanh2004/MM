# PROMPT THI CÔNG — R.F.A: MÓN QUÀ NHỎ

> **29/11/2026:** tên nhóm viết **R.F.A** (có dấu chấm) ở mọi chỗ hiển thị (logo SVG, tiêu đề, thoại, thư). Bản `index.html` đã sửa: title, meta, nhãn thư mời, tiêu đề phòng chat, thoại Seven (EN/VI), thư cuối, huy hiệu (chữ trong emblem đổi cỡ 20, letter-spacing 1.5), aria-label, chuỗi đọc màn hình.

> **29/11/2026 (nút mở quà):** màn lời mời đổi nút "Mở quà" thành công tắc vuốt sang phải (`#openSlide`, núm quà `#openSound`). Kéo càng xa, huy hiệu càng xoay và sáng; thả quá 88% thì mở (chạy `openGift`), chưa tới thì núm bật về. Chạm không kéo thì thanh rung nhắc; Enter/Space mở thẳng (bàn phím, trình đọc màn hình). Có rung nhẹ trên điện thoại Android, tắt hiệu ứng khi prefers-reduced-motion.

> **29/11/2026 (bảy trái tim):** khi vuốt, mỗi 12% quãng thả một trái tim màu nhân vật (Zen, Yoosung, Jaehee, Jumin, 707, V, Saeran) bay từ núm lên vòng elip quanh huy hiệu; kéo ngược thì tim thu về. Vuốt hết: bảy tim co sát huy hiệu, xoay cùng huy hiệu một vòng (1,5s) rồi mới chạy hiệu ứng mở trang cũ. Tim nằm trong `.card` nên mờ theo thẻ. Bàn phím (Enter) chạy chậm 1,1s để tim bay lần lượt. Tắt khi prefers-reduced-motion.

> **29/11/2026 (thư đã chốt):** lời nhắn của **Zen** (vòng 17) và **Yoosung** (vòng 8) đã ghép vào trang, cả bản EN lẫn VI (bản chốt VI + bản EN dịch ở `docs/loi-nhan-final.md`). Cue: Zen đoạn 1 `zenx-selfie` (bỏ `spotlight`); Yoosung đoạn 1 `stars`, đoạn 7 `party` (tạm gắn lại). Chữ ký Yoosung có ★. Năm nhân vật còn lại (Jaehee, Jumin, 707, V, Saeran) giữ lời nhắn cũ, chưa chốt.

> **29/11/2026 (phòng chat):** sau tin 707 "Bảy lời nhắn cực kỳ đặc biệt!", sticker do **Jaehee** gửi (hiện "Jaehee đang nhập…" rồi sticker), file `assets/stickers/04-jaehee.(gif|png)`; trước đây là 707 gửi `04-707`.

> **29/11/2026 (selfie Zen):** tin "Zen đã gửi một ảnh" trước lá thư Zen dùng avatar thật `assets/avatars/Zen.webp` (thay ngôi sao); ảnh lỗi thì quay về ngôi sao.

> **29/11/2026 (ảnh nhân vật):** đã có ảnh toàn thân nền trong cho cả 7 người, lưu `assets/characters/<id>/default.png` (cắt sát viền trong suốt, chừa 4px). Tỉ lệ `--ratio` trên `figure.sprite` của `index.html` đổi theo ảnh mới: Zen 476/1528, Yoosung 305/1450, Jaehee 321/1493, Jumin 394/1519, 707 420/1475, V 367/1526, Saeran 310/1451. Ảnh Saeran là fan art của @puzz02 ("feel free to use"); chữ ký góc dưới phải đã xoá theo yêu cầu chủ dự án. `section-nhan-vat.html` và `section-jumin.html` dùng chung file nhưng chưa đổi tỉ lệ.

> **29/11/2026 (ảnh trên điện thoại):** màn hình ≤1023px đổi `.sprite{right:-8vw}` thành `right:4vw`. Ảnh mới đã cắt sát người nên đẩy ra mép sẽ cắt mất người (Yoosung, Jaehee bị che gần một phần tư). Đã thử khung 390px: cả 7 người nằm trọn, mép phải cách màn hình khoảng 4vw.

> **29/11/2026 (chibi phần kết):** chạm tim ở phần kết: chữ giữa vòng (`.end__core`) mờ đi ở lần chạm đầu, chibi của người đó (`assets/chibi/<id>.png`, tách từ video quay màn hình game, nền trong) bật lên giữa vòng, lắc qua lắc lại (`endRock`, tắt khi reduced-motion), có quầng màu nhân vật. Chạm tim khác thì chibi đổi. Đủ 7 người: chibi mờ cùng lúc với chữ giữa rồi huy hiệu hiện; sau đó chạm tim chỉ nghe lại giọng. Dòng chú thích: tên · câu thoại tiếng Anh trong game (`data-en`) · bản dịch (`data-vi`) · "Đã gặp n/7" (bỏ `data-line`). Câu EN của V và Saeran trong video chưa hiện hết, phần đuôi đang là bản dịch tạm từ tiếng Hàn, chờ chủ dự án xác nhận. Bản dịch theo xưng hô D5: Zen anh/em, Yoosung tớ/cậu, Jaehee tôi/cô, Jumin tôi/em, 707 anh/em, V tôi/em, Saeran tôi/em.

> **29/11/2026 (sticker Zen):** sticker của Zen trong phòng chat mở đầu là `assets/stickers/03-zen.webp` (ảnh động 2 khung chủ dự án gửi, cắt sát, nền trong, làm nét bằng Real-ESRGAN `realesrgan-x4plus-anime` chạy trên máy (màu và kênh trong suốt phóng riêng), thu về 396×405 cho màn hình điện thoại 3x, webp q92 ~73 KB). Sticker Jaehee là `assets/stickers/04-jaehee.webp` (cùng cách làm, 378×396, ~64 KB). Chủ dự án nhắc sticker Jaehee có voice đi kèm, đang tìm file; có file thì phát giọng khi sticker hiện.

> **29/11/2026 (ảnh selfie Zen):** ảnh Zen gửi lúc đọc thư (cue `zenx-selfie`) là `assets/characters/zen/selfie.webp`, ảnh chủ dự án gửi, cắt sẵn 4:5 (bỏ bớt mép trên/dưới, giữ điện thoại trong gương), 600×750.

> **29/11/2026 (chibi nét hơn):** 7 ảnh `assets/chibi/<id>.png` làm nét lại bằng Real-ESRGAN anime (màu và kênh trong suốt phóng riêng), cạnh dài 420px, PNG 116–184 KB; bản cũ ~140px sao lưu ngoài dự án. Đã thử: sau khi huy hiệu hiện, chạm tim vẫn phát giọng + đổi chú thích, không hiện chibi.

> **30/11/2026 (font thư):** chữ thư của 7 nhân vật (cả EN lẫn VI, `.note__body p`) đổi sang Times New Roman (biến `--f-letter`, dự phòng Times / Liberation Serif / Noto Serif cho máy không có TNR), weight 400. Cỡ: desktop 1.3rem / line-height 1.65; mobile 1.16rem / 1.6. EN và VI giờ cùng font, cùng cỡ (trước: EN Cormorant 1.42rem, VI Be Vietnam Pro 1.18rem). Chữ hoa đầu thư, tên ký, phụ đề giữ Cormorant.

> **30/11/2026 (thoại chốt Jaehee):** chủ dự án chốt bản **tiếng Việt** thư Jaehee (11 đoạn, xưng tôi/em theo chủ dự án, khác D5 tôi/cô) và phụ đề mới; bản tiếng Anh dịch theo bản Việt, đã ghép vào `index.html`. Cue: `jaeheex-t1` đoạn 1 (họp sáng), `steam` đoạn 2, `jaeheex-t3` đoạn 4 (xem video Zen), `jaeheex-latte` đoạn 8, `jaeheex-t2` đoạn 10 (đánh dấu 'duyệt hợp đồng' cho lạc quan, vì đoạn 2 nói hợp đồng còn 40 trang); bỏ cue `jaeheex-ring` (đã gỡ hiệu ứng).

> **30/11/2026 (thoại chốt Zen + Yoosung):** chủ dự án sửa và chốt bản **tiếng Việt** của Zen (10 đoạn) và Yoosung (8 đoạn) trong `docs/thoai-7-nguoi.md`, kèm dòng dẫn/phụ đề. Bản tiếng Anh được dịch lại theo bản Việt (cùng số đoạn, cue giữ nguyên chỗ: Zen `zenx-selfie` đoạn 1; Yoosung `stars` đoạn 1, `party` đoạn cuối). Đã ghép vào `index.html`. Từ nay `docs/thoai-7-nguoi.md` là nguồn chữ của thư 7 người: sửa ở đó rồi ghép vào trang.

> **30/11/2026 (đổi tên file):** trang chính đổi tên `prototype/section-00-01.html` → `prototype/index.html` (tên cũ có từ lúc file chỉ là bản thử section 00 + 01). Mở trang: `http://127.0.0.1:<cổng>/prototype/`. Các ghi chú cũ nhắc `section-00-01.pre-*.html` là tên bản sao lưu cũ, giữ nguyên.

> **30/11/2026 (bỏ giọng đọc thư):** chủ dự án không thu giọng đọc thư nữa: thư cuối chỉ để đọc. Đã gỡ khỏi trang dòng "Lời chúc đang phát", phần tô nổi đoạn đang đọc (`data-t`, `.is-reading`), toàn bộ code tải/phát `letter.mp3` và `audio.hold()`; thư mục `assets/voice/letter/` đã xoá. Hoạt cảnh mở thư, bụi giấy, chữ hiện dần giữ nguyên. Các mục D4, §7.4, §8 nói về giọng thư coi như bỏ.

> **30/11/2026 (ảnh nhân vật nét hơn):** 7 ảnh `assets/characters/<id>/default.png` làm nét bằng Real-ESRGAN anime (màu và kênh trong suốt phóng riêng), cao 2000px, PNG 430–700 KB; `--ratio` của 7 khung nhân vật cập nhật theo kích thước mới (rộng/2000). Bản cũ (~1500px) sao lưu ngoài dự án.

> **30/11/2026 (bí mật 707):** bỏ trò chạm radar 7 lần. Thay bằng **trái tim pixel màu đỏ** bay lững lờ (hai sóng sin chậm, một vòng ~40s) suốt lúc thư 707 đang trên màn hình: desktop bay ở khoảng trống bên phải cột chữ, điện thoại bay giữa màn hình (chừa lề phải cho dòng terminal dọc). Dòng terminal thêm câu `> hint: bấm 7 lần vào trái tim của 707` (hiện đầu tiên, nằm trong vòng xoay). Chạm tim hiện số đếm n/7; đủ 7 lần: cửa sổ "bị hack" bật ra giữa màn hình (nền đen, chữ xanh, chữ + số chạy ào lên ~1.8s, rồi gõ `> bí mật: 707 ♥ bạn`, giữ ~4s, tắt kiểu màn hình CRT; chạm để đóng sớm), đồng thời terminal gõ ngay câu bí mật và bỏ câu gợi ý. Chưa chạm lần nào thì tim nhấp nháy mã Morse SOS (··· − − − ···, 1 nhịp 0.22s, chu kỳ ~7.5s; reduced-motion thì không nháy); chạm lần đầu là thôi nháy. Đủ 7 lần: tim phồng lên rồi tan biến, không hiện lại.

> **30/11/2026 (sổ lịch Jaehee):** tờ "Lịch hôm nay" rộng theo dòng dài nhất (`width:max-content`, tối thiểu 112px desktop / 104px mobile) nên "Xem video của Zen" không tràn. Ba dòng trên chỉ tích; vòng khoanh chỉ còn ở dòng cuối, đổi chữ thành "Gặp MC ♥" (theo yêu cầu chủ dự án). Cue `jaeheex-ring` ở đoạn 3 không còn hiệu ứng; câu thư đoạn 3 ("khoanh tròn hai lần" mục video của Zen) chưa sửa, chờ chủ dự án quyết.

> **30/11/2026 (tên R.F.A):** R.F.A là **Rika’s Fundraising Association** (huy hiệu phần kết đã sửa; trước ghi nhầm "Rescue Fairy Association").

> **30/11/2026 (giọng sticker):** sticker trong phòng chat mở đầu có giọng khi `<li class="msg msg--sticker">` có `data-voice="TÊN"` và có file `assets/voice/sticker/TÊN.mp3`: phát lúc sticker hiện, nhạc nền hạ xuống suốt câu, tin kế tiếp chờ thêm ~0.85s. Đã có `zen-sticker.mp3` ("Zen Star Wink Emoji": My face is a work of art~, 1.77s, từ video chủ dự án quay) và `jaehee-sticker.mp3` ("Jaehee Remove Glasses Emoji": 젠 씨의 DVD를 주문했습니다 / I've ordered Zen's DVD., 2.35s, từ blog mysticmessengeraudio.tumblr.com); cả hai cắt lặng + cùng mức âm lượng với voice phần kết.

> **01/12/2026 (chân mèo cuối thư Jumin):** sau chữ ký bản dịch của Jumin có **chân mèo trắng, đệm hồng** (SVG tự vẽ, `.juminx-pawend`, khối hiện dần như đoạn văn) kèm dòng "Elizabeth để lại một dấu chân. Chạm thử xem." Chạm: chân nhún (ép xuống rồi bật lại), ngón xoè, đệm hồng đậm lên, bong bóng "Meo~" / "Meo meo!" / "Meo… ♥︎" luân phiên, 3 tim hồng bay lên, Elizabeth trên gờ nhà giật tai, và **phát tiếng mèo thật** lần lượt `assets/voice/cat/meow-1..3` (thử .wav rồi .mp3; nhạc nền hạ còn 35% suốt tiếng mèo). Chưa chạm thì chân thỉnh thoảng lắc nhẹ để gợi ý, chạm rồi thì thôi. Tắt âm thanh thì không kêu; thiếu file thì kêu bằng 2 nốt nhạc. Giảm chuyển động: chỉ hiện bong bóng, vẫn có tiếng. Ba file tiếng mèo lấy từ OpenGameArt, giấy phép **CC0** (không cần ghi công), đã cắt khoảng lặng và chuẩn hoá âm lượng (nguồn ở `assets/voice/cat/README.md`). Đã thử trên Chrome desktop và khung 390px: chạm chạy đúng, 3 file giải mã được, không tràn ngang. Chưa thử trên iPhone thật.

> **01/12/2026 (thư: tiếng Việt trước, chữ viết tay riêng):** (1) Cả 7 thư đổi thứ tự: **bản tiếng Việt ở trên** (phụ đề dưới tên là câu tiếng Việt), rồi nhãn **"Bản dịch tiếng Anh"**, phụ đề tiếng Anh (`.note__sub--vi` giữ tên lớp cũ, nay mang `lang="en"`), bản tiếng Anh `lang="en"` ở dưới. Cue vẫn chạy một lần cho cả hai bản. Hiệu ứng dựa vào chữ ký đã chỉnh: hai ly của Jumin chạy ở chữ ký **đầu tiên** (bản Việt); thanh EXP Yoosung lấy chữ ký đầu là bản Việt, chữ ký cuối là bản Anh. Chân mèo Jumin nằm sau chữ ký bản Việt (trước nhãn bản dịch). (2) **Mỗi người một font viết tay** (Google Fonts, có bộ chữ tiếng Việt, dùng chung cho thân thư Việt + Anh, chữ cái đầu và chữ ký): Zen **Sriracha** (nghiêng đậm, phóng khoáng), Yoosung **Fuzzy Bubbles** (tròn, trẻ), Jaehee **Patrick Hand** (chữ in gọn gàng), Jumin **Charm** (bút máy thanh lịch), 707 **Shantell Sans** (nhảy nhót kiểu truyện tranh), V **Bad Script** (nét mảnh, mềm), Saeran **Sedgwick Ave** (bút dạ thô, gai góc). Đặt bằng `--f-hand`, `--hand-fs`, `--hand-lh` trên `[data-char]` (điện thoại nhân cỡ chữ ×0.9); thay cho Times New Roman của ghi chú 30/11. (3) **Selfie Zen:** gửi xong thì mờ xuống (desktop 50%, điện thoại 30%) và **ở lại** trong cảnh như polaroid của V, không xoá nữa; rời Zen giữa chừng thì nhảy tới trạng thái mờ. Đã thử trên Chrome khung 390px: 7 font tải được, đủ dấu tiếng Việt.

> **01/12/2026 (chỉnh mèo Jumin, theo chủ dự án):** chân mèo chuyển lên **ngay dưới chữ thư, trước chữ ký "Jumin Han"** (bản Việt), vẽ **phẳng** cùng kiểu Elizabeth trên gờ nhà (lông #F6F3FA, đệm hồng một màu, bỏ chấm bóng và dòng gợi ý chữ), nhỏ hơn (58–70px) và **nằm nghiêng −20°**. Tiếng mèo: giữ `meow-1`; `meow-2`, `meow-3` thay bằng 2 tiếng meo cắt từ "Meow of a pleading cat" (Wikimedia Commons, phạm vi công cộng). Chữ khi chạm (cả chân mèo lẫn Elizabeth trên gờ nhà) đổi thành **"Meow..."** và **"Meow 🖤"** (tim đen) luân phiên. Hiệu ứng hắt xì (cue `sneeze`) đổi chữ thành **"Achoo!"** và có tiếng `assets/voice/sneeze/achoo.wav` (OpenGameArt, CC0) phát cùng lúc chữ hiện. Phát âm thanh dùng chung một hàm `playClip` trong addon Jumin (hạ nhạc nền 35% suốt tiếng). Đã thử trên Chrome: 4 file tải được, chạm hiện đúng chữ.

> **01/12/2026 (thư Jumin CHỐT):** chủ dự án tự viết bản Việt (trong `thoai-7-nguoi.md`, không dùng bản nháp của agent ở `loi-nhan-jumin-ban-moi.md`), 8 đoạn; Claude dịch sang tiếng Anh, giọng Jumin trang trọng, không viết tắt. Dòng dẫn trang mở đầu "Tôi đã chuẩn bị cho em một ly nước nhỏ.", dòng phụ "Hãy trân trọng những gì đang có." (EN: "Treasure what you already have."). Cue: `cat` đoạn 2, `sneeze` đoạn 3, hai ly cụng nhau ở chữ ký như cũ (đoạn cuối là lời nâng ly). Bản VI + EN chép ở `loi-nhan-final.md`.

> **03/12/2026 (thư V, Saeran viết lại, chờ duyệt):** nghiên cứu ở `nghien-cuu-giong-v-saeran.md`; bản nháp VI + EN ghi thẳng vào `thoai-7-nguoi.md` (dòng "NHÁP 03/12", bỏ dòng đó khi ghép). V 430 từ (cue develop, shutter giữ; shutter vẫn tả đúng 4 ảnh photo-1..4), Saeran 362 từ (cue icecream, sunrise giữ; sunrise ở đoạn cuối). Trên trang vẫn là bản cũ.

> **03/12/2026 (thư 707 CHỐT):** chủ dự án sửa bản Việt trong `thoai-7-nguoi.md` (13 đoạn, 444 từ); Claude dịch lại bản Anh theo bản Việt mới. Phụ đề đổi thành "R.F.A đã kết nối thành công tới em." / "R.F.A has successfully connected to you." (cả trang tên). Cue giữ hack/chips/ship. Đã ghép lên trang; bản VI + EN chép ở `loi-nhan-final.md`.

> **03/12/2026 (nhạc nền to hơn):** chủ dự án đeo tai nghe gần như không nghe thấy nhạc. Nâng `CHAR_LEVEL` 0.32 → 0.5 và nhạc mở đầu (`BGM_LEVEL`, `data-level` của #chat, #letter, phần kết) 0.12 → 0.2, khoảng +4 dB. Giọng vẫn rõ vì mọi chỗ có tiếng nói đều hạ nhạc theo tỉ lệ (giọng chạm tim còn 32%, tiếng mèo/hắt xì 35%, âm báo 45%, giọng đọc thư hạ nhạc về 0).

> **03/12/2026 (thiệp mời):**
> - Dòng cuối thiệp đổi thành: Món quà nhỏ tới từ “anh” dev bí ẩn + icon :3.
> - Icon là SVG nội tuyến `.invite__emo`: viền và mắt màu `--gold`, mặt phủ vàng 14%, má `--rose`.
> - Ngoặc kép quanh "anh" bị dính chữ: bọc `.invite__q` (nowrap), ngoặc mở cách .07em, ngoặc đóng .08em.
>
> **03/12/2026 (GitHub):** MM có repo riêng công khai https://github.com/gnhatanh2004/MM; link cố định GitHub Pages https://gnhatanh2004.github.io/MM/ (index.html gốc chuyển tới prototype/, có .nojekyll). Sửa xong phải commit + push thì trang mới cập nhật. Pages phân biệt hoa/thường tên file.
>
> **03/12/2026 (bí mật 707 có giọng):**
> - Câu bí mật đổi "707 ♥ bạn" thành "707 ♥ em" (cửa sổ hack + dòng terminal góc).
> - Thêm giọng 707 "Honey, I love you!" (`assets/voice/sticker/seven-love.mp3`, 1,57s, mono, cắt lặng, mức âm ngang zen/jaehee-sticker). Nguồn: blog mysticmessengeraudio.tumblr.com, bài 150351540909.
> - Phát đúng lúc câu bí mật bắt đầu gõ (cùng tiếng "ting" 3 nốt), nhạc nền hạ xuống suốt câu; chế độ giảm chuyển động thì phát khi cửa sổ hiện. Tải sẵn file từ lần chạm tim đầu tiên. Tắt âm thì im lặng.
>
> **03/12/2026 (phòng chat, Saeran):** tin nhắn "Bọn mình có điều muốn nói với cậu." đổi thành "Chúng tôi có điều muốn nói với em." (xưng hô tôi/em theo D5).
>
> **03/12/2026 (thư cuối: font + căn lề):**
> - Bỏ dấu phẩy: "...mà Satoh bảo nên nghĩ là ra ngoài mua đồ,".
> - Thân thư (cả tái bút) dùng font viết tay **Itim** (user chọn, thay Pangolin); tiêu đề và chữ ký giữ Dancing Script.
> - Thân thư cỡ 1.2em, màu đen đậm #1C1416 (máy tính ~21,6px); tái bút nhỏ hơn 1.04em (~18,7px), giữ nghiêng + màu nhạt `--l-muted` để tương phản.
> - Đã so Pangolin, Mali, Itim, Playpen Sans, Caveat, Coming Soon: Caveat lệch dấu, Coming Soon lỗi dấu tiếng Việt.
> - Đoạn thư căn đều hai bên (`text-align:justify`).
>
> **03/12/2026 (vẽ lại 2 icon, lần 2: chốt):**
> - 🥲 thành `#emo-cry`: mặt khóc bình thường như 😢, mày chau, mắt chấm, miệng mếu, một giọt nước mắt xanh.
> - 🙉 thành `#emo-shy`: hai bàn tay nhỏ che mắt kiểu ngại ngùng, lộ má hồng và miệng cười ngượng.
> - Bỏ `#emo-sad` / `#emo-panic` (bản ôm đầu hoảng loạn bị chê xấu).
>
> **03/12/2026 (lời kết thư cuối):**
> - Tái bút `.letter-ps` chuyển lên trước lời kết; bỏ khoảng chừa cho hoa.
> - Lời kết: "Thank you," / chữ ký "Na Trần" / 13.12.2026.
> - Thiệp mời đầu trang vẫn ghi "Món quà này tới từ Nân Trà :3" (chưa đổi).
>
> **03/12/2026 (icon vẽ tay trong thư cuối):**
> - :3, :v, 🥲, ^^, 🙉 thay bằng icon SVG vẽ tay. Symbol `#emo-cat`, `#emo-v`, `#emo-tear`, `#emo-caret`, `#emo-monkey` nằm trong defs của #letter.
> - Class `.letter-emo` cỡ 1.45em; trong tiêu đề 1.05em. Mỗi icon có `aria-label` là chữ gốc.
> - ":))" giữ chữ.
> - Tổng 8 icon: tiêu đề :3, đoạn 2 🥲, đoạn 3 :v, đoạn 4 :3 + 🥲, đoạn 7 :3, tái bút 🙉 + ^^.
>
> **03/12/2026 (thư cuối của chủ dự án chốt):**
> - Thư trong phong bì (#letter) thay bằng bản chủ dự án tự viết: tiêu đề "Gửi MC ẩn danh :3", 7 đoạn, xưng tui/bồ.
> - Giữ "Thân mến," + "Nân Trà" + 13.12.2026.
> - Đoạn "À mấy cái thư của từng người…" đặt sau chữ ký như tái bút: class `.letter-ps`, nghiêng, màu `--l-muted`, chừa đáy cho cành hoa.
> - Không làm nhạt bằng opacity, vì hiệu ứng hiện chữ đặt opacity về 1.
> - Đã xem trên desktop: không đè hoa.
>
> **03/12/2026 (lời dẫn Saeran chốt):**
> - Dòng dẫn: "Người cuối cùng đợi em!"
> - Dòng phụ và phụ đề: "Mong ngày mai của em sẽ dịu dàng hơn." (EN: "May your tomorrow be kinder.")
>
> **03/12/2026 (điện thoại vẫn tự tải lại, sửa lần 2):**
> - Log cho thấy trang nạp lại lúc 15:14 (vừa lướt nhanh tới 707) và 15:21 (đang đọc V). Vậy là bộ nhớ dồn dần theo quãng đọc, không riêng V.
> - Đã sửa:
>   - `.reveal.is-in` dùng `filter:none` thay cho `blur(0)`. `blur(0)` giữ mỗi đoạn, hơn 200 đoạn, thành một lớp đồ hoạ riêng.
>   - Trên điện thoại bỏ hẳn blur khi hiện chữ.
>   - Cảnh có opacity 0 thì `visibility:hidden`, mặt nạ mép (`is-edge`) chỉ bật khi cảnh đang hiện. Như vậy chỉ cảnh đang xem còn giữ lớp đồ hoạ.
> - Đã thử ở khổ 390px qua Zen, Jaehee, V, Saeran:
>   - Mỗi lúc chỉ 1 cảnh hiện.
>   - Không đoạn nào còn filter (69 đoạn đã hiện).
>   - Không lỗi JS.
> - Chưa thử trên điện thoại thật.
>
> **03/12/2026 (Saeran chốt + hiệu ứng tưới hoa linh lan):**
> - Chủ dự án sửa bản Việt từ nháp lần 3: 12 đoạn, 503 từ. Bản Anh dịch lại, 415 từ.
> - Đã ghép lên trang, vào `thoai-7-nguoi.md` và `loi-nhan-final.md`.
> - Cue mới `water` thay `sunrise`, gắn ở đoạn "ra vườn tưới hoa" (đoạn 11). Addon 3b: Saeran trong `index.html`.
>   - Bình tưới hiện ra, nghiêng 35°, có tiếng cạch nhẹ.
>   - Nước rơi 16 giọt, kèm tiếng nước (nhiễu lọc dải).
>   - Lá linh lan mọc, hai nhành thân vẽ dần, 9 chuông hoa nở từng bông với tiếng chuông nhỏ.
>   - Hoa ở lại; bình mờ đi.
> - Chỗ đặt hoa:
>   - Máy tính: khe giữa chữ và ảnh nhân vật, như que kem.
>   - Điện thoại: góc dưới trái.
>   - Giảm chuyển động: hiện sẵn hoa.
> - Scene Saeran: cue `water` cũng bật ánh sáng cuối, như `sunrise` cũ; vườn hồng nở xong đúng đoạn `water`.
> - Đã thử: không lỗi JS; hình linh lan và vòi tưới đúng chỗ.
>
> **03/12/2026 (Saeran nháp lần 3):**
> - Chủ dự án chê lần 2 "nói về bản thân quá". Viết lại: thư hướng hẳn vào em, sự chữa lành hiện qua cách Saeran quan tâm người nhận, không kể về mình.
> - Gồm:
>   - Đoán em hồi hộp sáng nay.
>   - Đùa khô vụ "thích ai nhất R.F.A" (hết ganh với anh trai).
>   - Mong em gặp người quý mình không điều kiện ("tôi biết, vì tôi đã gặp được").
>   - Kem.
>   - Nhắc ăn uống, ngủ sớm.
>   - Em được nhớ vì chính em.
>   - Bình minh.
> - Tiếng Việt 358 từ, tiếng Anh 323 từ, 8 đoạn. Tránh giả định em nhút nhát hay hay lo.
>
> **03/12/2026 (Saeran nháp lần 2, bị chê):**
> - Viết lại theo hồ sơ tâm lý chủ dự án gửi, chọn nhân cách Saeran nguyên bản: đã hợp nhất, được chữa lành. Saeran không phải người của R.F.A.
> - Cách thể hiện sự chữa lành:
>   - Không gọi tên Ray, Unknown hay Mint Eye. Chỉ có một câu nhắc khẽ: "không nhận ra mình là ai".
>   - Nỗi sợ bị bỏ rơi chuyển thành câu "Không ai đi đâu mất cả".
>   - Thói tự hủy chuyển thành ba lời hứa với anh trai, giờ đến lượt Saeran nhắc anh.
>   - Thêm một câu nói được "tôi thích".
>   - Bài học "yêu không điều kiện" là lời chúc gửi người nhận, không coi người nhận là người cứu rỗi.
> - 8 đoạn: tiếng Việt 453 từ, tiếng Anh 445 từ. Giữ cue `icecream` (đoạn 5) và `sunrise` (đoạn cuối, khớp phụ đề "Mong ngày mai dịu dàng hơn một chút").
> - Nháp nằm trong `thoai-7-nguoi.md`, trang vẫn là bản cũ.
>
> **03/12/2026 (ảnh Saeran mới):**
> - Chủ dự án gửi ảnh Saeran áo sơ mi trắng, quần tây (JPG 312×1200, nền trắng).
> - Cách xử lý:
>   - Tách nền trắng bằng loang từ mép ảnh. Khe giữa hai chân được tính là nền.
>   - Mép giữ màu gốc, alpha theo độ tối.
>   - Phóng lên cao 2000px bằng Lanczos rồi làm nét bằng unsharp. Không dùng AI upscale.
> - Kết quả `assets/characters/saeran/default.png` 420×2000. Ảnh cũ để lại ở `default-cu-03-12.png`.
> - Trong HTML:
>   - `--ratio:420/2000`.
>   - Thêm `?v=0312` vào src để máy đã lưu ảnh cũ tải ảnh mới.
> - Mép ổn trên nền hồng của Saeran; trên nền tối thì lộ viền sáng nhẹ.
>
> **03/12/2026 (V chốt):**
> - Chủ dự án sửa bản Việt từ bản nháp: 13 đoạn, 581 từ. Tôi dịch lại bản Anh (522 từ) rồi ghép lên trang, vào `thoai-7-nguoi.md` và `loi-nhan-final.md`.
> - Sửa 2 lỗi gõ rõ ràng: "cho tôi xem phép" thành "xin phép", "tôi là v" thành "V".
> - "Xin chào!" gộp chung đoạn đầu.
> - Cue `develop` chuyển sang đoạn "phòng tối" (đoạn 3); `shutter` giữ ở đoạn 4 tấm ảnh.
> - Dòng dẫn chốt: "Hãy tận hưởng ngày hôm nay nhé!".
> - Dòng phụ và phụ đề: "Mỗi khoảnh khắc được giữ lại đều mang trong mình một phần kí ức." (EN: "Every moment you keep carries a piece of memory.").
> - 4 ảnh polaroid giữ nguyên (chủ dự án quyết).
>
> **03/12/2026 (điện thoại tự tải lại khi tới V):** log máy chủ cho thấy trang nạp lại 2 lần đúng lúc vừa vào V (14:27 và 14:33), dấu hiệu tab bị trình duyệt đóng vì hết bộ nhớ. Nghi phạm: hiệu ứng "rửa ảnh" (scene V) blur cả `.v-photo` tràn màn hình, đổi theo từng nhịp cuộn. Đã sửa: blur chỉ chạy khi `desktop`; điện thoại chỉ còn lớp `.v-wash` nhạt dần (0.5 → 0). Đã thử ở khổ 390px: không còn filter, không lỗi JS. Chưa thử trên điện thoại thật. Nếu vẫn tải lại thì nghi tiếp các vệt sáng `.v-leak` (80vmax, chạy liên tục).
>
> **03/12/2026 (bỏ "mỗi câu một dòng", căn đều; 707 bỏ câu hô tên):** theo yêu cầu, đã gỡ script bọc câu và 3 dòng CSS của mục 02/12 bên dưới. Thư 7 người dùng `text-align:justify` trên mọi cỡ màn hình, các đoạn cách đều 1.1em; đã đo thư Yoosung, 707 và Zen ở khổ 390px và khổ máy tính, chỉ lệch ±1px do làm tròn. Thư 707 bỏ câu mở đầu đoạn 2 "Xin một hồi trống nào!! Tùng tùng tùng... SEVEN-ZERO-SEVEN đây!!!". Bản tiếng Anh bỏ câu "Drumroll plz!!…" tương ứng, còn "by the way" đổi thành "just so you know" để mở đoạn tự nhiên hơn. Đã sửa trên trang, trong `thoai-7-nguoi.md` và `loi-nhan-final.md`.
>
> **02/12/2026 (ĐÃ GỠ 03/12; thư trên điện thoại: mỗi câu một dòng):** script nhỏ trước GSAP bọc từng câu trong thân thư 7 người bằng `<span class="s">` (tách sau . ! ? … ~ ^^ T_T khi câu sau mở bằng chữ in hoa; không tách "Mr.", "Dr.", "3... 2..."; đoạn có thẻ con thì bỏ qua). Màn ≤1023px: mỗi câu xuống dòng, cách câu .85em, cách đoạn 1.9em. Máy tính giữ liền đoạn như cũ. Sửa chữ trong HTML vẫn viết liền đoạn như trước. Đã thử khung 390px: không tràn ngang, chữ cái lớn đầu thư vẫn đúng.

> **01/12/2026 (thư 707 bản mới, chờ duyệt):** nghiên cứu giọng ở `nghien-cuu-giong-707.md`, bản nháp VI + EN ở `loi-nhan-707-ban-moi.md` (395 từ, mở đầu bằng thông báo hack giả, giữ 3 cue hack/chips/ship, `ship` dời xuống đoạn cuối). Chưa ghép vào trang. Thư Jumin sửa "chẳng?" → "chăng?" (trang, `loi-nhan-final.md`, `thoai-7-nguoi.md`).

> **01/12/2026 (Elizabeth đi qua để lại dấu chân):** khi dòng chân mèo (dưới chữ thư Jumin, trước chữ ký) cuộn tới 82% màn hình, **Elizabeth nhìn từ trên cao xuống** (đầu, hai tai, thân có vệt sống lưng, 4 chân thò hai bên, đuôi vẫy; vẽ phẳng cùng màu mèo trên gờ nhà) đi từ phải sang trái qua cột chữ, chân bước luân phiên, thân nhấp nhô nhẹ. Đi tới đâu để lại **dấu chân nhỏ** tới đó (so le hai bên, mũi chân hướng theo chiều đi), mỗi dấu hiện rồi **mờ dần** sau khoảng 0,7s. **Dấu cuối cùng chính là chân mèo để bấm**: hiện nhỏ như các dấu khác, sau khi mèo đi qua thì nở to và xoay về nghiêng −20°, có tiếng chuông nhỏ; mèo đi tiếp ra mép trái rồi mờ hẳn. Trước đó chân mèo ẩn và không bấm được; chỉ lắc gợi ý sau khi mèo đi xong. Chạy một lần. Giảm chuyển động: không có mèo, chân mèo hiện sẵn. Lớp đường đi `.juminx-trail` cắt gọn trong cột chữ nên không tràn ngang trên điện thoại.

> File này là **luật thi công** đi kèm `plan.md` (tầm nhìn). Ai code (người hay AI) đọc `plan.md` một lần để hiểu ý đồ, rồi làm theo file này.
> Khi hai file mâu thuẫn: **file này thắng**, trừ khi chủ dự án nói khác.
> Trạng thái: bản 18 — 28/11/2026 (thay đổi ghi ở §15). Các mục đánh dấu **[CHỜ CHỐT]** cần chủ dự án quyết trước khi làm phần đó.

---

## 0. Vai trò & cách làm việc

Bạn là design director kiêm front-end developer cho một **món quà số**, không phải sản phẩm thương mại. Thước đo duy nhất: người nhận (một fan Mystic Messenger chưa quen, mở bằng điện thoại tại event, có thể đang ồn và dùng 4G) thấy **ấm, đẹp, quen, và được trân trọng** trong 3–5 phút.

Luật làm việc (gộp từ `.claude/tối ưu/docs/logic code.md`):

1. **Nghĩ trước khi code.** Nêu giả định. Có nhiều cách hiểu thì hỏi, không chọn lặng lẽ.
2. **Đơn giản trước.** Không thêm tính năng ngoài plan (không mini game, không route, không backend). Không trừu tượng hoá thứ chỉ dùng một lần.
3. **Sửa đúng chỗ.** Mỗi dòng đổi phải truy được về yêu cầu.
4. **Có tiêu chí xong.** Mỗi bước ghi rõ "xong khi nào" và kiểm bằng cách nhìn bản render thật ở cỡ mobile + desktop.
5. **Làm 1 section hoàn chỉnh rồi mới nhân rộng** (plan §21 Phase 02).
6. **Không tự viết lời nhắn chính thức của nhân vật hay nội dung thư.** Mọi câu trong file này là *nháp chờ duyệt*.
7. **Không vẽ nhân vật.** Nhân vật chỉ xuất hiện qua ảnh PNG (sprite) do chủ dự án cung cấp, mỗi người 1 ảnh. Chưa có sprite thì để ô trống có nhãn.
8. **Emblem phải tự thiết kế**, không chép logo R.F.A hay logo game.

---

## 1. Bảng quyết định

| # | Vấn đề | Trạng thái | Đề xuất |
|---|---|---|---|
| D1 | Ngôn ngữ | **Đã chốt 28/11** | Giao diện 100% tiếng Việt: nút, aria-label, nhãn, phòng chat, thẻ mời, thư, credit, disclaimer. **Riêng lời nhắn của từng nhân vật** (chủ dự án chốt 28/11): bản gốc tiếng Anh ở trên, bản dịch tiếng Việt ở dưới, cuộn xuống mới tới bản dịch. Cấu trúc ở §6.2, chữ ở §7.2. Không có chữ tiếng Hàn (voice nhân vật đã bỏ, xem D2). |
| D2 | Voice nhân vật | **Đã chốt 28/11** | **Bỏ hoàn toàn**, chỉ có nhạc nền. Không có trường `voiceUrl`, không có phụ đề tiếng Hàn. ~~Giọng người duy nhất của site là giọng đọc thư (D4).~~ |
| D3 | Nhạc nền | **Đã chốt 28/11** | Mỗi nhân vật phát theme song của mình. Chủ dự án đã đặt 7 file MP3 vào `assets/theme song/`, nên phát file local bằng `<audio>` + Web Audio (GainNode để fade/crossfade), như bản thử Jumin. Phương án nhúng SoundCloud đã bỏ. File phải nén trước khi deploy. Chi tiết ở §8.2–8.3. |
| D4 | Voice trong thư cuối | **Bỏ 30/11** | Không có giọng đọc thư; thư chỉ để đọc. |
| D5 | Xưng hô với người nhận | **Đã chốt 28/11 (chủ dự án)** | Trong lời nhắn của từng nhân vật (tự xưng / gọi người nhận): Jumin **tôi / em**, V **tôi / em**, 707 **anh / em**, Zen **anh / em**, Yoosung **tớ / cậu**, Jaehee **tôi / cậu**, Saeran **tôi / em**. 707 có thể tự gọi mình "God Seven" một lần cho đúng chất. Giao diện và lời dẫn (nút, màn chờ, thẻ mời, dòng hệ thống trong phòng chat, thư, phần kết) vẫn gọi người đọc là **"bạn"**. Không gọi người nhận bằng biệt danh gắn giới. Nháp lời nhắn ở `docs/loi-nhan-nhap.md`. |
| D6 | Từ giữ nguyên | **[CHỜ CHỐT]** | Giữ: R.F.A, MC, Mystic Messenger, tên 7 nhân vật (Zen, Yoosung, Jaehee, Jumin, 707, V, Saeran), LOLOL, Elizabeth đệ Tam (hoặc "Elizabeth 3rd"). |
| D7 | Tên dự án hiển thị | **[CHỜ CHỐT]** | "Món quà nhỏ từ R.F.A" (thay cho "The Little Gift Project"). |
| D8 | Kiến trúc | **Đã chốt 28/11** | Site tĩnh, **không build** (bỏ Vite), ES module thuần, GSAP + ScrollTrigger **lưu luôn trong repo**. Lý do ở §5.1. |
| D9 | Phiên bản Saeran | **Đã chốt 28/11** | **Saeran mặc suit** (bản hậu truyện): lịch thiệp, nhẹ nhàng nhất. Sprite dùng bộ `S_*` trên wiki (canvas 329×846), xem ASSETS.md. |
| D10 | Thứ tự nhân vật | Mặc định theo plan | Zen, Yoosung, Jaehee, Jumin, 707, V, Saeran. Saeran đứng cuối để nối sang bức thư (hy vọng, khởi đầu mới). |
| D11 | Khung nhân vật | **Đã chốt 28/11** | **Lời nhắn + 1 PNG.** Bỏ kiểu visual novel (từng câu thoại, bộ đếm, nút trước/sau, đổi biểu cảm). Ảnh đứng yên bên phải trong một cảnh sticky, bên trái là lời nhắn đầy đủ cuộn bình thường. Chuẩn là `prototype/section-jumin.html` (khung 1 nhân vật). Bản ghép đủ 7 nhân vật theo thứ tự D10 là `prototype/section-nhan-vat.html`. Chi tiết ở §6.2 và §7.2. |
| D12 | Âm thanh bắt buộc khi mở quà | **Đã chốt 28/11** | Trước thẻ mời có màn chờ "Chạm để mở": cú chạm này mở khoá AudioContext, nhạc mở đầu vào ngay và thẻ mời hiện ra cùng lúc. Trên thẻ chỉ còn một nút "Mở quà" (gọi lại mở khoá, idempotent). Bỏ nút "Mở không có âm thanh". Sau đó vẫn tắt được bằng nút loa trên header. Không lưu lựa chọn âm thanh vào `localStorage`. Chi tiết ở §7.0 và §8. |
| D13 | Màu từng nhân vật | **Đã chốt 28/11 (chủ dự án)** | Mỗi nhân vật một tông riêng theo **`docs/bang-mau-nhan-vat.md`** (chủ dự án gửi 28/11, thay bảng bản 8): Zen xám bạc, Yoosung xanh lá, Jaehee vàng kim, **Jumin tím** (trước đó là xanh biển), 707 đỏ, V xanh bạc hà, Saeran hồng tím. Zen, Jaehee, V, Saeran **nền sáng**; Yoosung, Jumin, 707 nền tối. Mã HEX là màu tham khảo theo màu trái tim, không phải mã chính thức của Cheritz. Nền trang đổi theo màu của nhân vật đang đọc và chuyển mượt khi cuộn sang người kế tiếp. Bảng mã màu ở §3.2, cơ chế chuyển ở §6.3. Bảng này thay cho bảng màu ở plan §9. |

---

## 2. Luận điểm thiết kế (design thesis)

**Thế giới thị giác:** *"Thư mời gửi lúc nửa đêm."* Nền tối ấm như phòng chat lúc khuya. Ở phần chung (lời mời, phòng chat, thư, phần kết), ánh vàng champagne là thứ duy nhất phát sáng. Mỗi nhân vật mở ra một "căn phòng" có tông màu riêng (D13, §3.2); Zen là căn phòng sáng duy nhất. Bức thư cuối là tờ giấy ngà dưới đèn bàn.

**Chế độ (theo impeccable):** *Experience*. Người xem đang ở bên trong tác phẩm, giao diện lùi lại. Không có CTA bán hàng, không có card lặp lại.

**Signature (điều người nhận sẽ nhớ):** cảm giác **từng người bước ra chào mình**. Mỗi nhân vật có đúng **một khoảnh khắc chuyển động riêng** (bảng ở §7.3), còn khung lời nhắn và nhịp cuộn thì giống nhau, để cả site vẫn nhất quán.

**Nhịp cảm xúc:** Tò mò (00) → Nhận ra (01) → Vui (02–06) → Lắng (07 V) → Hy vọng (08 Saeran) → Chạm (09 thư) → Trọn vẹn (10).
Hệ quả cho thiết kế: chuyển động **mạnh dần ở 02–06 rồi chậm dần** từ 07 trở đi. Bức thư là chỗ tĩnh nhất của cả site.

---

## 3. Design tokens

Mọi màu và mọi font đều đi qua biến trên `:root`. Không viết mã màu trực tiếp bên ngoài khối token.

### 3.1. Màu chung

```css
:root {
  --bg-deep:   #211C22;  /* nền chính */
  --bg-panel:  #302931;  /* nền phụ: menu, thanh phát thư */
  --wine:      #713039;  /* accent chính */
  --rose:      #A64D53;  /* tim, highlight */
  --gold:      #C5A36C;  /* viền, chi tiết trang trí */
  --paper:     #E9DDCC;  /* giấy thư */
  --ink:       #F5EEE9;  /* chữ chính trên nền tối */
  --ink-muted: #A99BA0;  /* chữ phụ (kiểm tương phản ≥ 4.5:1 trên --bg-deep) */
  --ink-paper: #3A2A2C;  /* chữ trên nền giấy */
}
```

### 3.2. Màu theo nhân vật (đã chốt 28/11, D13; bảng nguồn `docs/bang-mau-nhan-vat.md`)

Gán vào `[data-char="<id>"]` (707 dùng id `seven`), 4 biến chính: `--c-bg` nền (Background) · `--c-1` nền khung / chân trời (Dialogue BG) · `--c-2` màu nhấn (Accent: viền, icon, trang trí, tên lớn viền mảnh) · `--c-3` chữ (Text). Đổi khối này là đổi cả cảnh. Bảng này **thay cho bảng màu ở plan §9** và bảng bản 8.

| Nhân vật | Tông | Nền | --c-bg | --c-1 | --c-2 | --c-3 | --c-2t (chữ nhấn) |
|---|---|---|---|---|---|---|---|
| Zen | xám bạc | sáng | #ECEDEF | #DEE0E5 | #969BA7 | #30333B | #636771 |
| Yoosung | xanh lá | tối | #253329 | #304637 | #8EBB91 | #E2F0E4 | = --c-2 |
| Jaehee | vàng kim | sáng | #F3EAD5 | #E9D9B6 | #B39347 | #493B25 | #7E6736 |
| Jumin | tím | tối | #292438 | #3B314F | #A798CC | #EDE6F7 | = --c-2 |
| 707 | đỏ | tối | #351F26 | #4C2932 | #E06C70 | #F8E4E4 | = --c-2 |
| V | xanh bạc hà | sáng | #DFEEEB | #C8E2DD | #529E96 | #294D4A | #396D68 |
| Saeran | hồng tím | sáng | #F0E1EB | #E8C9DC | #B66A98 | #59334C | #884E72 |

- **Biến phụ mặc định** (trên `.char`): `--c-ink-soft` = trộn `--c-3` 76% với `--c-1` (chữ phụ); `--c-line` = `--c-2` 22%; `--c-glow` = `--c-3` (bokeh, vệt sáng); `--c-hi` = `--c-3` ("ánh sáng" trong cảnh: hơi nước, mưa, bụi, vệt rửa ảnh); `--c-2t` = `--c-2`; `--vig` = 1.
- **Bốn theme sáng (Zen, Jaehee, V, Saeran)** ghi đè chung: `--c-glow` và `--c-hi` = #FFFFFF (ánh sáng màu trắng, không thành vết tối), `--c-bokeh` = trộn `--c-1` 70% với `--c-2`, `--vig: .22`. Màn che và `text-shadow` lấy `--c-bg` nên tự sáng theo.
- **`--c-2t` (màu nhấn cho chữ):** trên nền sáng, màu nhấn gốc chỉ đạt 2.4–3:1, nên chữ ký, chữ cái đầu đoạn và màu nhấn của header (`--page-accent`, nút âm thanh đang bật, chấm tiến độ) dùng `--c-2t` = màu nhấn pha đậm về phía `--c-3` (khoảng 50/50), đạt ≥4.5:1. Viền, trang trí và tên lớn viền mảnh vẫn dùng đúng `--c-2` của bảng.
- **Cảnh vẽ cho nền tối đã chỉnh cho nền sáng:** Jaehee: khung cửa sổ, bậu, quầy và tách pha từ `--c-2`/`--c-3` thay vì pha đen; mưa, quầng đèn, hơi cà phê dùng `--c-hi`. V: mọi chỗ "ánh sáng" dùng `--c-hi`.
- **Màu trung tính** trước và sau các nhân vật: nền #211C22 (= `--bg-deep` §3.1, thống nhất 28/11 khi ghép trang), chữ #F5EEE9, màu nhấn #C5A36C.
- **Tương phản đã đo (bảng mới):** chữ thân `--c-3` trên `--c-bg`: Zen 10.8, Yoosung 11.2, Jaehee 9.1, Jumin 12.3, 707 12.5, V 7.8, Saeran 8.3 (:1). Chữ phụ `--c-ink-soft` ≥ 4.5:1 ở cả 7. `--c-2t` ≥ 4.5:1 ở cả 7.
- **Màu avatar trong phòng chat** (biến `--c-zen`, `--c-yoosung`…): màu trái tim ở `bang-mau-nhan-vat.md` §1, làm sáng tới ≥4.5:1 trên nền khung chat #302931 khi cần: Zen #C0C0C0, Yoosung #65B849, Jaehee #E5BA36, Jumin #9B88C8 (gốc #7960B5), 707 #EA6B6B (gốc #E33939), V #52C5B8, Saeran #E071AD (gốc #D64291).

### 3.3. Chữ

| Vai trò | Font | Ghi chú |
|---|---|---|
| Tiêu đề, tên nhân vật cỡ lớn | Cormorant Garamond 500/600 (+ italic) | Có subset `vietnamese` (đã kiểm). Display tối đa 6rem trên desktop (trừ tên lớn viền mảnh nằm sau ảnh nhân vật, tới 16rem). Dùng `clamp()`. Phụ đề và chữ ký trong lời nhắn nhân vật dùng italic. Thân bản gốc tiếng Anh của lời nhắn dùng Cormorant 500 (§7.2). |
| Thân bài, bản dịch tiếng Việt của lời nhắn, UI | Be Vietnam Pro 400/500/600 | Có subset `vietnamese` (đã kiểm). Body ≥ 16px, line-height 1.6, độ dài dòng 60–70ch. |
| Chữ ký và tiêu đề của thư cuối | Dancing Script 500 | Có subset `vietnamese` (đã kiểm). **Chỉ** dùng cho chữ ký và 1 dòng tiêu đề, không dùng cho thân thư. |

Fallback: `"Cormorant Garamond", "Times New Roman", serif` và `"Be Vietnam Pro", system-ui, sans-serif`.
Tải bằng Google Fonts với `display=swap`, kèm `preconnect`. Kiểm cả hai trạng thái: font đã tải và đang dùng fallback.

### 3.4. Chuyển động

```css
:root {
  --ease-out:    cubic-bezier(0.16, 1, 0.3, 1);   /* xuất hiện tự tin */
  --ease-inout:  cubic-bezier(0.65, 0, 0.35, 1);  /* chuyển cảnh */
  --t-fast: 150ms;   /* phản hồi nút */
  --t-base: 300ms;   /* đổi trạng thái */
  --t-scene: 700ms;  /* vào cảnh */
}
```

- Thoát nhanh hơn vào.
- Không dùng easing nảy (bounce, elastic).
- Mỗi section chỉ có **một** khoảnh khắc được "dàn dựng". Các chuyển động còn lại phải nhỏ và phục vụ trạng thái.

---

## 4. Sàn chất lượng (bắt buộc, không thương lượng)

Lấy từ `uiux/impeccable` (craft-floor), `uiux/hallmark` (The Floor) và `uiux/gsap-skills` (performance), lọc cho dự án này:

1. Mọi màu và font qua token `:root`.
2. Không `transition: all`. Không animate `width/height/top/left/margin`. Chỉ dùng `transform`, `opacity`, và có kiểm soát: `filter: blur()`, `clip-path`, `mask`.
3. `overflow-x: clip` trên cả `html` và `body`. Không dùng `100vw` (gây tràn ngang khi có thanh cuộn).
4. Mọi phần tử tương tác có `:focus-visible` hiện ngay (viền vàng 2px, offset 3px). Vùng chạm tối thiểu 44×44px.
5. Có `prefers-reduced-motion: reduce` cho từng hiệu ứng (§10.2).
6. **Tắt JavaScript vẫn đọc được hết**: lời mời, chat, lời nhắn, thư đều nằm sẵn trong HTML. JS chỉ thêm class `.js` lên `<html>` rồi mới ẩn nội dung để làm animation.
7. Theme luôn các phần trình duyệt: `::selection`, thanh cuộn, `caret-color`, `accent-color`, `text-underline-offset`.
8. Không gradient text. Không glass/blur trang trí tràn lan (không có khung kính mờ; blur chỉ dùng trong hiệu ứng hiện chữ và lớp nền riêng như cảnh V). Không emoji làm icon: icon là SVG tự vẽ, cùng nét 1.5px.
9. Không card lặp lại làm khung sườn trang. Không card lồng card.
10. Tương phản: chữ thường ≥ 4.5:1, chữ lớn ≥ 3:1. Chữ phụ trên nền màu nhân vật phải pha từ chính màu đó, không dùng xám chung.
11. Dùng `svh`/`dvh` thay cho `vh`. Hỗ trợ `env(safe-area-inset-*)`.
12. Không bịa số liệu, lời khen hay nguồn ảnh.

**Xung đột đã biết:** hallmark cấm "eyebrow" (nhãn chữ nhỏ trên tiêu đề) và nhãn viết hoa giãn chữ. Plan lại cần dòng "Thư mời riêng từ R.F.A" phía trên tiêu đề lời mời. Theo luật của impeccable ("brief thắng"), **giữ dòng đó**, nhưng chỉ dùng **một lần duy nhất** ở section 00. Không lặp kiểu nhãn này ở các section khác. Ngoại lệ (28/11): nhãn "Bản dịch tiếng Việt" trong lời nhắn nhân vật (§7.2) cũng viết hoa giãn chữ; đây là nhãn phân cách giữa bản gốc và bản dịch, không đứng trên tiêu đề, và đã có trong bản thử Jumin.

---

## 5. Kiến trúc kỹ thuật

### 5.1. Vì sao bỏ Vite

- GitHub Pages phục vụ file tĩnh trực tiếp. Không có bước build thì không có lỗi base path hay lỗi build khi deploy.
- Plan §19.4 yêu cầu site chạy lâu dài mà không cần bảo trì. GSAP nên **lưu file vào repo** (`vendor/`) thay vì gọi CDN.
- Hạn chế duy nhất: chạy thử ở máy phải dùng server local, vì ES module và `fetch()` không chạy qua `file://`. Lệnh: `python -m http.server 8080` trong thư mục `site/`.

Nếu sau này cần Vite, cấu trúc dưới đây vẫn chuyển sang được.

### 5.2. Cấu trúc thư mục

Luật: mỗi folder chỉ chứa toàn file hoặc toàn folder con, không trộn.

```
others/MM/
  docs/                 plan.md, prompt.md, ASSETS.md, TESTING.md
  prototype/            bản thử từng section (mỗi file tự chạy độc lập)
  site/                 bản thật, deploy thư mục này lên GitHub Pages
    pages/              index.html (+ 404.html nếu cần)
    css/                tokens.css, base.css, sections.css, characters.css
    js/                 main.js, audio.js, scroll.js, chat.js, character.js, letter.js, nav.js (không cần `prefs.js`: không lưu `localStorage`, §5.4)
    data/               characters.js, chatroom.js, letter.js, strings.js
    vendor/             gsap.min.js, ScrollTrigger.min.js (3.12.5)
    assets/
      characters/       zen/, yoosung/, jaehee/, jumin/, seven/, v/, saeran/
      backgrounds/      bg-zen.webp …
      audio/            bgm/, sfx/, letter/
      decor/            svg trang trí
```

Bản thử hiện có trong `prototype/`: **`index.html` là bản chính (từ 28/11, bản 10): lời mời + phòng chat + cả 7 nhân vật (mỗi người mở đầu bằng trang tên riêng) trên một trang**, một màn chạm, một nút âm thanh, một bộ phát nhạc. `section-jumin.html` (khung 1 nhân vật) và `section-nhan-vat.html` (7 nhân vật đứng riêng) là bản thử cũ, **không cập nhật nữa**; sửa gì thì sửa trong `index.html`.

Nguồn hiện có (ngoài `site/`): `assets/theme song/*.mp3` (7 file chủ dự án đặt) và `assets/characters/<id>/default.png`. **Đề xuất:** khi dựng `site/`, đặt bản nhạc đã nén vào `site/assets/audio/bgm/<id>.mp3` (tên thường, không dấu cách, theo `id` nhân vật, ví dụ `seven.mp3`, `saeran.mp3` thay cho `707.mp3`, `Searan.mp3`), ảnh vào `site/assets/characters/<id>/default.png`.

GitHub Pages cần `index.html` ở gốc thư mục được deploy. Vì vậy `site/` là **ngoại lệ có chủ đích** của luật folder: `site/index.html` nằm cạnh các folder. Nếu muốn giữ đúng luật tuyệt đối, phải deploy bằng GitHub Actions từ `site/pages/` (phức tạp hơn). **Đã chốt 28/11: giữ ngoại lệ này.**

### 5.3. Dữ liệu tách khỏi HTML

Dùng file JS module (`export default {...}`) thay cho JSON. Lý do: có thể ghi chú bên trong, và không cần `fetch()`.

```js
// data/characters.js (cấu trúc, nội dung là ví dụ)
// Chữ thật nằm trong HTML (đã chốt, xem cuối mục): mỗi đoạn là <p class="reveal" data-cue="…">,
// bản tiếng Anh trong .note__body--en, bản dịch trong .note__body thứ hai (§6.2).
// `subtitle` và `paragraphs` ở đây chỉ minh hoạ cấu trúc, JS không lấy chữ từ đây.
export default [{
  id: "jumin", name: "Jumin Han", order: 4,
  subtitle: { en: "Some things are worth treasuring.", vi: "Có những điều đáng để trân trọng." },  // nháp chờ duyệt
  bgm: "assets/audio/bgm/jumin.mp3",                // null nếu không có
  background: null,                                 // ảnh nền nếu có; Jumin vẽ thành phố bằng SVG
  sprite: { src: "assets/characters/jumin/default.png", ratio: "389/830" },  // 1 ảnh duy nhất
  paragraphs: [                                     // khoảng 7 đoạn, mỗi đoạn có cả hai bản
    { en: "…", vi: "…" },
    { en: "…", vi: "…", cue: "cat" },               // đoạn kích hoạt khoảnh khắc riêng, xem §7.3
  ],
  sign: "Jumin Han",                                // chữ ký cuối lời nhắn
}];
```

Quy tắc fallback:
- `sprite` thiếu hoặc tải lỗi thì thêm class `is-missing`, hiện ô chờ có nhãn tên nhân vật và tên file.
- `bgm` bằng `null` hoặc tải lỗi thì section đó im lặng (chỉ cảnh báo ở console), site vẫn chạy bình thường.

**HTML vẫn phải có nội dung tĩnh** (sàn #6). Cách làm: `data/` là nguồn chính, và một script nhỏ chạy tay sinh phần HTML tĩnh từ `data/`. Hoặc đơn giản hơn: viết HTML tĩnh làm nguồn chính, JS đọc từ DOM. **Đã chốt 28/11: cách thứ hai.** Điều kiện chủ dự án đặt ra: sửa chữ, thêm tính năng và đổi logic đều phải dễ, không vướng. Vì vậy chữ nằm trong HTML; còn cấu hình (màu, nhạc, sprite, hiệu ứng riêng) nằm trong `data-*` của từng section hoặc trong `data/characters.js`; JS chỉ đọc từ DOM và từ file cấu hình, không chứa nội dung.

### 5.4. State

Chỉ giữ trong bộ nhớ: `opened`, `chatDone` (chat đã chạy xong, quyết định khoá cuộn), `activeSection`, `activeChar`, `letterOpened`, bài nhạc đang cần phát, âm thanh đang bật hay tắt.
Không lưu gì vào `localStorage`. Khoá `mm-sound` đã bỏ (D12, 28/11): lần mở quà nào cũng bật âm, tắt bằng nút loa chỉ có hiệu lực trong lượt xem đó. Không lưu thông tin người nhận.

---

## 6. Hệ thống cuộn

### 6.1. Nguyên tắc

- Cuộn native. **Không** dùng Lenis hay smooth-scroll, **không** dùng scroll-snap, không khoá cuộn, trừ lúc chưa mở quà và lúc phòng chat đang chạy (§7.1).
- **Ghim nhân vật bằng CSS `position: sticky`**, không dùng `pin` của ScrollTrigger. Sticky chạy mượt hơn trên iOS và không bị giật khi thanh địa chỉ co giãn.
- ScrollTrigger chỉ dùng để **đọc tiến độ** và chạy các tween `scrub` nhẹ (tên lớn, ảnh vào cảnh, màn che, parallax). Màu nền trang **không** dùng tween, mà do một hàm cuộn riêng tính (§6.3). Việc hiện từng đoạn văn dùng IntersectionObserver.
- `ScrollTrigger.config({ ignoreMobileResize: true })`.
- Dùng `gsap.matchMedia()` để chia 3 nhánh: desktop (≥1024px) đủ hiệu ứng, mobile rút gọn, reduced-motion tối giản.

### 6.2. Cơ chế lời nhắn theo cuộn (dùng chung cho 7 nhân vật)

Chuẩn: `prototype/section-jumin.html`.

```
<section class="char" data-char="jumin" data-bgm="…/jumin.mp3">  // chiều cao theo nội dung lời nhắn
  <div class="scene" aria-hidden="true">                         // sticky; top:0; height:100svh
     nền · thành phố/không gian · tên lớn · bokeh · 1 ảnh PNG · màn che (veil)
  </div>
  <article class="note">                                         // margin-top:-100svh, cuộn bình thường đè lên cảnh
     header.note__head: h2 tên + p.note__sub[lang=en] (phụ đề tiếng Anh)
     div.note__body.note__body--en[lang=en]: khoảng 7 <p class="reveal"> (bản gốc tiếng Anh)
     p.note__sign (chữ ký)
     p.note__trans "Bản dịch tiếng Việt" (nhãn ngăn hai bản)
     p.note__sub.note__sub--vi (phụ đề tiếng Việt)
     div.note__body: khoảng 7 <p class="reveal"> (bản dịch, cùng số đoạn, cùng thứ tự)
     p.note__sign (chữ ký)
  </article>
</section>
```

- **Hai bản (D1):** bản gốc tiếng Anh đứng trước, bản dịch tiếng Việt ở dưới; người đọc cuộn tiếp mới tới bản dịch. Hai bản cùng số đoạn, cùng thứ tự. Phụ đề tiếng Anh và khối `.note__body--en` phải có `lang="en"` (§10.3).
- **Ảnh đứng yên:** mỗi nhân vật 1 PNG trong cảnh sticky, bên phải. Không đổi ảnh, không đổi biểu cảm, chỉ có nhịp thở (§7.2).
- **Chữ cuộn bình thường:** không chia mốc, không bộ đếm, không nút trước/sau. Người đọc tự cuộn theo tốc độ của mình.
- **Hiện từng đoạn:** tiêu đề, mỗi đoạn, chữ ký, nhãn "Bản dịch tiếng Việt" và phụ đề tiếng Việt đều có class `reveal`. Khi vào khung nhìn (IntersectionObserver, `rootMargin: "0px 0px -18% 0px"`) thì thêm `is-in`: từ mờ, thấp 22px, blur 6px về trạng thái thường trong khoảng 0.8–1s (`--ease-out`). **Đã hiện thì ở lại**, cuộn ngược không ẩn. Cuộn nhanh thì các đoạn cùng hiện, không xếp hàng.
- **Màn che (veil):** lớp trên ảnh, dưới chữ. Desktop là gradient `--c-bg` từ trái (92%) sang phải (trong suốt từ 70%). Độ đậm scrub 0→1 khi khối `.note__body` đầu tiên (bản tiếng Anh) đi từ `top 95%` tới `top 45%`.
- **Mobile (<1024px):** ảnh làm nền cảnh. Lời nhắn bắt đầu thấp (padding-top 64svh) rồi cuộn đè lên ảnh. Veil là gradient từ dưới lên, chữ thêm `text-shadow` màu `--c-bg`.
- **Khoảnh khắc riêng:** gắn `data-cue="<tên>"` lên một đoạn. Khi đoạn đó hiện ra lần đầu thì chạy khoảnh khắc **một lần** (Jumin: `data-cue="cat"`, mèo đi ngang khi tới đoạn về Elizabeth). Đoạn đó có ở cả hai bản và cả hai đều gắn `data-cue`; đoạn nào hiện ra trước (thường là bản tiếng Anh) thì kích hoạt, mỗi section chỉ chạy một lần (bản thử dùng cờ `catDone`). Khoảnh khắc chạy lúc vào cảnh thì không cần `data-cue`.
- Tắt JS: chữ hiện sẵn, cảnh và ảnh vẫn có (sàn #6).

### 6.3. Chuyển giữa hai nhân vật

Bản thử: `prototype/index.html` (sau phòng chat, 7 section theo thứ tự D10). Màu từng người ở §3.2.

**Màu nền trang (đã chốt 28/11, D13):**
- Một hàm `paintTheme()` duy nhất chạy theo sự kiện cuộn, gộp qua `requestAnimationFrame` (mỗi khung hình tối đa một lần; chạy lại cả khi `resize` và khi ScrollTrigger `refresh`). **Không** dùng tween GSAP trên `.backdrop`: nhiều tween scrub cùng ghi một thuộc tính sẽ giành nhau khi cuộn ngược.
- Hàm tìm ranh giới đang đi qua: nền đổi trong lúc đầu section kế tiếp đi từ đáy lên đỉnh màn hình (cùng khoảng `top bottom` → `top top` như trước). Tiến độ p (0→1) làm mềm bằng smoothstep `p·p·(3−2p)`.
- Các mốc màu: phòng chat `#chat` (trung tính) → 7 nhân vật (nền sang màu người kế tiếp trong lúc trang tên của người đó đi lên) → một mốc trung tính sau nhân vật cuối (`.tail`); trung tính là nền #211C22, chữ #F5EEE9, màu nhấn #C5A36C. Màu mỗi nhân vật đọc từ `--c-bg`, `--c-3`, `--c-2`, `--vig` của section đó, nên sửa màu chỉ cần sửa khối token.
- **Trộn màu trong OKLab**, không trộn RGB. Riêng màu nền: ở giữa đường chuyển, độ sáng hạ 0.05 và độ bão hoà giảm 35% (theo đường sin, bằng 0 ở hai đầu). Nhờ vậy hai màu gần đối nhau (Jaehee vàng → Jumin xanh biển, 707 đỏ → V mint) đi qua một tông tối như "qua đêm", không bị đục nâu xám.
- Hàm ghi các biến trên `:root`: `--page-bg`, `--page-ink`, `--page-muted` (trộn chữ với nền), `--page-accent`, `--vig`. Các biến này dùng cho lớp nền cố định `.backdrop`, gradient và chữ của header, nút nhạc, chấm tiến độ, độ đậm vignette. Hàm cũng ghi `<meta name="theme-color">` để thanh trình duyệt trên điện thoại đổi màu theo.
- Số đếm trên header ("01/07"…) và chấm tiến độ theo section đang nằm ở giữa màn hình (§6.4).
- **Tắt JS:** mỗi `.char` tự tô nền `--c-bg` của mình (`.no-js .char`).

**Vào cảnh của nhân vật B (giữ như bản thử Jumin):**
- Cùng đoạn `top bottom` → `top top` (scrub 0.5), tên lớn của B rõ dần (lấy từ trang tham khảo: heading rõ dần theo scroll): từng chữ cái từ tản ra hai bên về chỗ, `blur` 12px→0, `opacity` 0→1, **gắn trực tiếp với progress** chứ không chạy tự do.
- Desktop: ảnh B trượt vào từ phải 60px. Mobile: ảnh B trồi lên 24px và fade. Vệt sáng lướt từ −40% sang 40% trong cùng đoạn.
- Trong lúc cảnh đứng: thành phố/không gian trôi xuống 6%, tên lớn trôi sang trái 6% (scrub, parallax nhẹ).
- **Cảnh mờ dần ở ranh giới (đã làm 28/11):** cảnh sticky của A có chân trời đậm ở đáy, nếu để nguyên sẽ thành một đường cắt ngang khi A trôi đi. `paintTheme()` đặt `opacity` cho `.scene` của từng người: hiện dần khi đầu section đi từ 90% xuống 40% chiều cao màn hình, mờ dần khi đáy section đi từ 100% lên 60%. Vì vậy giữa hai người chỉ còn nền "đêm" của OKLab, rồi cảnh B hiện lên.
- **Mép cảnh mờ dần (28/11, bản 10):** chỉ mờ `opacity` vẫn để lại một đường cắt ngang trên điện thoại, vì lúc cảnh B mới trồi lên, mép trên của nó nằm giữa màn hình. Nay khi cảnh chưa phủ kín màn hình, `paintTheme()` gắn class `is-edge` và đặt `--ft` = khoảng cách từ mép trên tới đỉnh màn hình (tối đa 45% chiều cao), `--fb` tương tự cho mép dưới khi cảnh đang ra. CSS dùng `mask-image` (kèm `-webkit-mask-image` cho iOS): trong suốt ở mép rồi đặc dần trên đoạn dài `--ft`/`--fb`. Khi cảnh dính kín màn hình thì gỡ mask. Đoạn mờ co về 0 đúng lúc mép chạm đỉnh màn hình, nên không có bước nhảy.
- Zen (nền sáng) dùng bokeh ánh bạc `--c-bokeh:#D3CADB` thay cho màu nhấn, để đốm sáng không thành vết xám trên nền trắng.

### 6.4. Điều hướng

- Thanh tiến độ 7 chấm: cạnh trái trên desktop, dạng `03/07` ở góc trên mobile. Chấm đang sáng dùng `--page-accent`. Bản thử tính ngay trong `paintTheme()` (§6.3): section nào đang chứa điểm giữa màn hình thì là nhân vật hiện tại; số đếm có `aria-label` "Nhân vật thứ N trên 7". (Đề xuất cũ dùng IntersectionObserver với `rootMargin: "-35% 0px -55% 0px"` không cần nữa.)
- Menu nhân vật: nút trong header, mở danh sách 7 tên. Bấm vào thì cuộn tới đầu section, dùng `scrollIntoView({behavior:"smooth"})`, hoặc `"auto"` nếu reduced-motion.
- Không bắt xem theo thứ tự.

---

## 7. Đặc tả từng section

Mỗi mục gồm: **Mục đích → Bố cục → Khoảnh khắc dàn dựng → Chữ (nháp) → Mobile/Reduced-motion**.

### 7.0. Section 00 — Lời mời *(bản thử: `prototype/index.html`)*

- **Mục đích:** ấn tượng đầu tiên, có nhạc ngay khi thẻ mời hiện ra. Trình duyệt (nhất là điện thoại) chặn âm thanh trước cú chạm đầu tiên, nên trước thẻ mời có màn chờ "Chạm để mở" để lấy cú chạm đó (§8.4).
- **Bố cục:** toàn màn hình. Nền rượu vang tỏa từ tâm, có hạt nhiễu phim và vignette. Ở giữa: emblem tự vẽ (vòng tròn với 7 hạt kim cương, tượng trưng 7 người), khung chỉ vàng mảnh, nhãn, ngày, tiêu đề, một câu, một nút và một dòng gợi ý.
- **Lớp nền:** bụi vàng trên canvas (tối đa 40 hạt ở mobile, 70 ở desktop, dừng khi tab ẩn hoặc section khuất). Thêm một "đèn lồng" theo ngón tay hoặc con trỏ: vòng sáng làm lộ hoa văn chỉ vàng chìm (lấy từ kỹ thuật mask tròn theo con trỏ của trang tham khảo). Trên mobile, đèn lồng tự trôi chậm và theo ngón tay khi chạm. **Chỉ để trang trí**, không giấu thông tin dưới đèn.
- **Màn chờ "Chạm để mở"** (button `#gate` phủ toàn màn hình trong section 00, `aria-label="Chạm để mở lời mời"`): emblem nhịp nhẹ, dòng "Có một lời mời đang chờ bạn", dòng nhỏ "Chạm để mở" kèm chấm vàng nhấp nháy. Chạm → mở khoá âm thanh, nhạc fade vào ngay (không trễ), thẻ mời bắt đầu chạy intro cùng lúc; màn chờ mờ đi 0.6s rồi ẩn. Intro **không** tự chạy khi tải trang. Không có JS thì không hiện màn chờ. Nút "Về lại từ đầu" tải lại cả trang nên màn chờ hiện lại như mở link mới.
- **Vào trang (khoảng 2.2s, chạy sau cú chạm màn chờ, không chặn bấm):** nền có trước → khung chỉ vàng tự vẽ (stroke-dashoffset) → emblem hiện lên và xoay 12° → chữ lần lượt lộ ra qua mask từ dưới lên → nút hiện cuối.
- **Khoảnh khắc dàn dựng, "Phá dấu niêm" (khoảng 1.6s):** bấm "Mở quà" → nút tắt → emblem xoay thêm, phồng lên, loé sáng → nội dung tan (blur + phóng nhẹ) → **hai nửa tấm màn trượt sang hai bên** → lộ phòng chat bên dưới → chat bắt đầu chạy (trang vẫn khoá cuộn tới khi chat xong, §7.1).
- **Âm thanh (bắt buộc, D12):** vẫn thử phát ngay khi mở link (desktop cho phát sớm thì nhạc đã có từ màn chờ); bị chặn thì cú chạm vào màn chờ (hoặc cú chạm/phím đầu tiên bất kỳ đâu) mở khoá và nhạc vào ngay (§8.4). Trên thẻ chỉ có nút "Mở quà": bấm là bật âm (gọi lại mở khoá, idempotent) rồi phát âm báo mở quà, nhạc nhường xuống và trả lại sau 1.6s (§8.2). Không có nút "Mở không có âm thanh". Muốn tắt thì dùng nút loa trên header (hiện sau khi mở quà).
- **Chữ (nháp):** "Thư mời riêng từ R.F.A" · "13.12.2026" · **"Gửi một MC ẩn danh"** (2 dòng: "Gửi một MC" / "ẩn danh") · "Có một bất ngờ nhỏ đã đợi bạn từ lâu." · nút "Mở quà" · dòng dưới nút "Món quà này tới từ Nân Trà :3" (Nân Trà là bút danh chủ dự án, chủ dự án yêu cầu ghi)
- **Reduced-motion:** không vẽ chỉ, không xoay, màn chờ không nhịp emblem/chấm (mờ đi 0.2s). Mọi thứ fade 200ms. Mở quà bằng fade 300ms.
- **Lưu ý kỹ thuật, góc thẻ:** 4 cạnh khung dừng ở 36px để nối liền với góc (không chồng, không hở). Góc là SVG 36×36 (đường cong chính + đường cong mảnh phía trong + hạt kim cương), lật bằng thuộc tính `transform` trên `<use>` bên trong; không dùng CSS transform trên `<svg>` vì GSAP ghi đè khi animate `scale`.

### 7.1. Section 01 — Phòng chat R.F.A *(đã có trong bản thử)*

- **Bố cục:** một cột chat rộng tối đa 440px. Desktop đặt lệch trái, bên phải là tiêu đề serif lớn "Phòng chat R.F.A" và giờ trang trí. Mobile đặt giữa, lề 16px. Đây **không phải** khung điện thoại vẽ lại (cấm vẽ khung OS).
- **Avatar:** ảnh tròn trong `assets/avatars/` (`Zen.webp`, `Yoosung.webp`, `Jaehee.webp`, `Jumin.webp`, `707.webp`, `V.webp`; Saeran dùng `Unknown.svg`: nền đen, hình người xám, như ảnh mặc định của Facebook). Viền màu nhân vật: `--c-zen`, `--c-yoosung`… bằng màu nhấn `--c-2` ở §3.2, riêng Zen là #E4DFE8 (bạc sáng, vì phòng chat nền tối). Chữ cái đầu nằm dưới ảnh, chỉ hiện khi ảnh không tải được.
- **Chạy như video (đã chốt 28/11):** tin nhắn hiện lần lượt theo **thời gian**, không theo cuộn. Chat bắt đầu 0.6s sau khi mở quà. Mỗi tin của nhân vật: "{Tên} đang nhập…" trong `500ms + 28ms × số ký tự`, kẹp trong 0.9–2.2s → hiện tin + âm pop → nghỉ 0.65s. Dòng hệ thống: chờ 0.8s → hiện → nghỉ 0.5s. Tab ẩn thì đồng hồ dừng, quay lại chạy tiếp.
- **Khoá cuộn:** section cao 100svh. Trang khoá cuộn từ lúc mở quà tới khi chat chạy xong, nên không tua được. Xong thì mở khoá và hiện gợi ý "Cuộn xuống để tiếp tục".
- **Đọc lại:** trong khung chat vẫn cuộn lên được. Đang ở gần đáy thì tin mới tự kéo xuống. Đang đọc lại thì không giật xuống, hiện nút "Có tin nhắn mới", bấm để nhảy xuống đáy.
- **Không có nút bỏ qua.** Đã bỏ nút "Hiện tất cả tin nhắn". *Lệch plan:* plan §7.4 yêu cầu "Có nút Skip Animation hoặc Show All Messages", §2.3 ghi "người dùng luôn kiểm soát tốc độ", checklist §20.1 có "Skip Animation hoạt động". Chủ dự án đã quyết định ngược lại ở section này (28/11).
- **"Về lại từ đầu"** (nút trên header, và nút cùng tên ở phần kết; đổi 28/11 bản 17): **tải lại cả trang** như mở link mới, bỏ `#…` trên địa chỉ. Mọi hiệu ứng, nhạc, chat, thư, tim đều chạy lại từ đầu. Bấm tải lại của trình duyệt cũng vậy: trang tắt ghi nhớ chỗ cuộn (`history.scrollRestoration = 'manual'`) và luôn về đầu trang; Safari đưa trang từ bộ nhớ ra khi bấm Quay lại thì trang tự tải lại.
- **Sticker (bản 17):** Chỉ 2 sticker trong chat chào mừng (chủ dự án chốt 28/11, các tin khác giữ là chữ): Zen (`03-zen`, đã chọn Zen Sticker 08), 707 sau "Bảy lời nhắn…" (`04-707`, đã chọn Jaehee Sticker 01, vẫn do 707 gửi; link trong `assets/stickers/README.md`). File đặt ở `assets/stickers/<tên>.png` (nhận .gif/.webp/.jpg), chưa có thì hiện khung chờ ghi tên file. Sticker bật ra kiểu nảy (scale + xoay nhẹ, 640ms). Thêm/bớt bằng cách chép/xoá một dòng `msg--sticker`. Wiki fandom chặn tải tự động (lớp kiểm tra chống bot), nên chủ dự án tự lưu sticker. Sticker là hình trong game của Cheritz: dùng nội bộ như avatar.
- **Reduced-motion:** vẫn chạy theo thời gian, chỉ bỏ hiệu ứng trồi/blur (tin hiện bằng fade 150ms, chấm "đang nhập" đứng yên).
- **Kết:** dòng hệ thống "Có người đang đợi để gặp bạn." rồi cuộn thẳng vào trang tên của Zen (§7.2). Section `#next` riêng (chữ ZEN trên nền Zen trơn, nhạc mở đầu) **đã bỏ ở bản 11**: chủ dự án muốn trang mở đầu có luôn hiệu ứng và nhạc của nhân vật, và người nào cũng có trang như vậy.
- **Chữ (nháp, dịch từ plan §7.3):** xem bản thử. Chủ dự án chốt 28/11: khách **không** phải "thêm một MC" mà là người lạ vào phòng chat; tin của Yoosung đổi thành "Thật hả?! Có người lạ vào phòng chat sao?". Thư của 7 người chủ dự án tự sửa.

### 7.2. Section 02–08 — Khung nhân vật (dùng chung)

Bố cục theo plan §8.1 và lớp theo plan §8.2. **Cơ chế thoại ở plan §8.5–8.6 và hệ biểu cảm ở plan §8.7 không dùng nữa** (D11). Chuẩn là bản thử Jumin.

- **Desktop:** lời nhắn bên trái (rộng khoảng `46vw + 140px`, thân chữ tối đa 34em), ảnh bên phải (cao 92svh, cách mép phải 9%). Tên lớn nằm sau ảnh, chữ viền mảnh `--c-2` ở 40% opacity.
- **Mobile:** ảnh làm nền cảnh, lệch phải, cao 84svh. Lời nhắn chiếm cả bề ngang, cuộn đè lên ảnh (§6.2). Tên lớn căn giữa ở 24% chiều cao, cỡ chữ co theo số chữ cái để không tràn màn hình: mỗi `.bigname` có `style="--n:<số chữ cái>"`, `font-size: min(26vw, 84vw / n / .74)` (YOOSUNG 7 chữ ≈ 16vw; ZEN, V giữ 26vw). Đã đo vừa ở bề ngang 360 và 390px, kể cả khi tên trôi trái 6%.
- **Ảnh:** 1 PNG nền trong, `object-fit: contain`, chân ảnh chạm đáy, đổ bóng nhẹ. `aspect-ratio` lấy theo canvas của từng bộ ảnh, gán bằng `style="--ratio:…"` trên `figure.sprite`: Zen 619/2000, Yoosung 416/2000, Jaehee 425/2000, Jumin 514/2000, 707 565/2000, V 476/2000, Saeran 422/2000 (ảnh làm nét 30/11/2026). Đường dẫn `assets/characters/<id>/default.png` (707 là `seven`). Thiếu ảnh thì hiện ô chờ.
- **Lời nhắn (thứ tự như §6.2):** tiêu đề tên (Cormorant 600, màu `--c-3`) · phụ đề tiếng Anh italic (§11) · khoảng 7 đoạn bản gốc tiếng Anh (Cormorant 500, 1.42rem/1.6 desktop, 1.26rem mobile) · chữ ký italic có gạch ngắn phía trước · nhãn "Bản dịch tiếng Việt" (.78rem, chữ hoa, giãn chữ .16em, màu `--c-ink-soft`; trước nhãn là vạch ngắn 40px màu `--c-2`, sau nhãn là vạch mảnh mờ dần; cách phía trên `clamp(80px, 16svh, 160px)`) · phụ đề tiếng Việt italic · khoảng 7 đoạn bản dịch (Be Vietnam Pro 1.18rem desktop, 1.06rem mobile, line-height 1.75) · chữ ký. Chữ cái đầu của đoạn đầu **mỗi khối** to và màu `--c-2` (với Zen, `--c-2` chỉ đạt 3.9:1 nên chỉ dùng cho chữ lớn, §3.2). Chữ phụ pha từ màu nhân vật (`--c-ink-soft`).
- **Cảnh:** chân trời gradient `--c-1`, không gian riêng của nhân vật (Jumin: thành phố SVG tự vẽ), vạch kính mảnh, vệt sáng lướt (sheen), bokeh trôi chậm. Bokeh và vệt sáng dùng `--c-glow` (Zen: trắng). Mỗi nhân vật đổi phần không gian cho hợp mình, khung còn lại giữ nguyên.
- **Nhịp thở:** ảnh `translateY` −3px và phóng 0.4%, chu kỳ 5s. Nhịp thở và bokeh chỉ chạy khi section đang hiện (class `is-live`).
- **Màn chờ của bản thử (chỉ có trong `prototype/section-jumin.html`):** vì bản thử chạy riêng, không có màn chờ của lời mời để mở khoá âm thanh, nên có `button#gate` phủ toàn màn hình như §7.0: dòng "Jumin đang đợi bạn", dòng nhỏ "Chạm để bắt đầu" kèm chấm nhấp nháy, `aria-label="Chạm để bắt đầu, trang có nhạc"`. Trang khoá cuộn (class `is-locked`) tới khi chạm. Cú chạm gọi đồng bộ `music.unlock()` + `music.set(true)` + `music.play(Jumin.mp3)`, nên nhạc Jumin vào ngay; màn chờ mờ đi 0.6s. Nút nhạc trên header là "Bật nhạc / Tắt nhạc". Đã bỏ nút "Bật nhạc" ở phần mở đầu, khoá `mm-sound` trong `localStorage` và cơ chế bật lại ở cú chạm đầu tiên, nên bản thử giờ khớp §5.4 và D12 (không lưu gì, âm thanh mặc định bật). **Site thật không cần màn chờ ở các section nhân vật**: màn chờ của lời mời (§7.0) đã mở khoá âm thanh cho cả trang.
- **Trang tên mở đầu của từng người (bản 11, chủ dự án yêu cầu):** mỗi `.char` có `div.char-intro` ngay sau `.scene` (cao 100svh, `margin-top:-100svh` để nằm trên cảnh sticky; lời nhắn ngay sau nó bỏ `margin-top` âm, đệm trên 22svh desktop / 44svh mobile). Nội dung: tên lớn chữ viền `--c-2` (nền chữ 12%), cỡ `min(15rem, 34vw, 86vw / n / .74)` với `--n` = số chữ cái; một dòng dẫn italic `--c-3`; phụ đề tiếng Việt `--c-ink-soft` (lấy từ phụ đề bản dịch). Mobile: khối chữ bắt đầu ở 40svh (chừa nửa trên cho cảnh). Vì nằm trong section nhân vật nên **cảnh nền, hiệu ứng và theme song có ngay từ trang này** (nhạc đổi khi section chiếm 55% màn hình). Hiệu ứng: các chữ cái của tên bay từ hai bên về chỗ và rõ dần (scrub theo section `top 85%` → `top 5%`), dòng dẫn và phụ đề hiện sau. **Khoảnh khắc riêng chạy ngay ở trang này** (`data-intro-cue`, bắn khi tên hiện đủ 90%, trễ 0.45s, phần tử neo là tên lớn): Zen đèn + cánh hoa, Yoosung sao pixel quanh tên, Jaehee hơi cà phê, Jumin mèo, 707 chiếm sóng, V vệt sáng rửa ảnh. Mỗi khoảnh khắc vẫn chỉ chạy một lần, nên đoạn văn gắn cùng cue không chạy lại. **Saeran không bắn ở trang tên**: bình minh vẫn để ở đoạn cuối thư như §7.3. Tên lớn viền mảnh của cảnh (`.bigname`) và ảnh nhân vật chỉ hiện khi trang tên trôi đi (trigger theo `.char-intro`, `bottom 75%` → `bottom 15%`), để không có hai tên chồng nhau. Dòng dẫn đang là nháp (`docs/loi-nhan-nhap.md`, mục "Trang mở đầu").
- **Trang chính `prototype/index.html` (bản 10):** 7 nhân vật nằm ngay sau phòng chat, **không có màn chờ riêng** (màn "Chạm để mở" của lời mời đã mở khoá âm thanh). Header chung: emblem + "Món quà nhỏ", số `01/07` (chỉ hiện khi đang ở phần 7 người: class `in-chars` trên `<html>`), nút xem lại lời mời, nút âm thanh. Chấm tiến độ desktop đổi tên class thành `.pdots` để không trùng `.dots` của bong bóng "đang nhập" trong chat. Mỗi section crossfade sang theme song của mình (§8.3). (Bản thử cũ `section-nhan-vat.html` có màn chờ "Mọi người đang đợi bạn"; không dùng nữa.) Cả 7 nhân vật đã có lời nhắn nháp đủ hai thứ tiếng (khoảng 7 đoạn tiếng Anh, 7 đoạn dịch, chờ chủ dự án duyệt; nguồn ở `docs/loi-nhan-nhap.md`) và đủ không gian + khoảnh khắc riêng (§7.3). Mỗi nhân vật đăng ký cảnh của mình qua `registerScene(id, (section, ctx) => ({ cue(name, el){} }))`; `initCharacter` gọi hàm đó với `ctx = { reduce, desktop, rand, $, $$ }` và chuyển mỗi tên `data-cue` cho `cue()` **một lần** (đoạn tiếng Anh và đoạn dịch cùng gắn một cue). CSS của từng cảnh đều scope trong `[data-char="<id>"]` hoặc class tiền tố `<id>-`; cảnh tự dừng vòng lặp khi section không còn `is-live`.

### 7.3. Khoảnh khắc riêng của từng nhân vật

Đã làm đủ 7 người, nằm trong trang chính `prototype/index.html`. Mỗi người một khoảnh khắc. Chạy **một lần** khi vào cảnh, hoặc khi đoạn văn có `data-cue` hiện ra (§6.2). Không gắn với đổi câu hay đổi biểu cảm.

| Nhân vật | Khoảnh khắc | Kỹ thuật | Reduced-motion |
|---|---|---|---|
| Zen | **Đèn sân khấu** *(đã có)*: sân khấu bạc, diềm rèm, rèm buộc hai bên, sàn bóng, giàn 3 đèn, bụi bạc. Spotlight trắng (xung quanh tối dịu tím) theo con trỏ hoặc ngón tay, không ai chạm thì tự trôi. Cue `spotlight`: đèn sáng lên 1.2s rồi cánh hoa rơi một lần: 9 cánh (6 trên điện thoại), độ đậm 0.6. Khối chữ lời nhắn đi từ đáy lên 55% màn hình thì cánh hoa mờ dần về 0, để không che chữ (chủ dự án yêu cầu 28/11). | `radial-gradient` theo biến vị trí; cánh hoa GSAP | Spotlight đứng yên và chỉ sáng dần, không bụi, không cánh hoa |
| Yoosung | **Sao pixel** *(đã có)*: trời đêm pixel, trăng pixel, 3 mây trôi theo bước, 16 sao nhấp nháy (10 trên điện thoại), tay cầm game và tim nhỏ, đồi bậc thang với ngôi nhà có cửa sổ sáng xanh như màn hình game. Cue `stars`: sau 0.55s, 5–7 sao pixel (xanh lá và vàng ấm) bật quanh đoạn văn rồi tắt trong 1.6s; sao trên trời sáng lên cùng lúc. | SVG + CSS `steps()`; GSAP cho cú bật | Tĩnh, không bật sao |
| Jaehee | **Hơi cà phê** *(đã có)*: cửa sổ vòm lúc chạng vạng, mưa chậm, đèn xa; đèn thả trần trên tách cà phê có 3 dải hơi. Đèn ấm dần theo tiến độ cuộn, ngoài cửa tối dần. Cue `steam`: khoảng 5s hơi dày hơn (thêm 2 dải), đèn nhịp sáng một lần 4.6s. Điện thoại: tách đặt trên bậu cửa sổ góc trên trái. | SVG path + keyframe, opacity theo progress | Hơi đứng yên; đèn vẫn sáng dần (chỉ opacity) |
| Jumin | **Đèn thành phố** *(đã có)*: thành phố có cửa sổ sáng, bokeh trôi ngang rất chậm, vệt sáng lướt trên kính. **Mèo trắng** (Elizabeth the 3rd, mèo Ba Tư lông trắng; chủ dự án yêu cầu 28/11) đi ngang mép dưới **một lần** (khoảng 9s), màu #F6F3FA, đuôi bông, quầng sáng nhẹ + bóng đổ, mắt và bụng pha màu nhấn khi đoạn về Elizabeth (`data-cue="cat"`) hiện ra. | CSS keyframe cho bokeh, GSAP cho mèo; thành phố và bóng mèo là SVG tự vẽ | Bokeh đứng yên, không mèo, không vệt sáng |
| 707 | **Chiếm sóng** *(đã có)*: nền là sao pixel, radar quét chậm góc trên phải, 3 quỹ đạo vệ tinh, mạch điện ở mép, mã hex mờ, sàn lưới. Cue `hack` (đoạn đầu): 0.8s lớp phủ toàn màn hình (`.seven-hj` gắn vào body) với tách màu RGB, dải trượt ngang và scanline; độ sáng cả màn chỉ đổi **hai lần** (vào, ra), dải chỉ trượt không chớp. Dòng terminal "> ĐANG KẾT NỐI… / > GOD SEVEN ĐÃ VÀO PHÒNG" gõ ra, giữ 1.5s rồi mờ; tim pixel đập một lần cạnh đoạn văn. | GSAP timeline + gradient dải | Không glitch, chỉ hiện dòng terminal |
| V | **Rửa ảnh** *(đã có)*: đồng cỏ lúc chạng vạng, 3 lớp đồi, cỏ đung đưa, hoa nhỏ ở hai mép, vệt lộ sáng chéo, bụi lơ lửng; **không có đĩa mặt trời**. Khung ngắm 4 góc chữ L + lưới 1/3 rất mờ (thay vạch kính); góc khung 30% màu nhấn trên desktop, 20% trên điện thoại (bản đầu 62% quá rõ, đè lên chữ). Cảnh rõ dần từ blur 14px theo tiến độ, bớt bạc màu, 4 góc khép lại. Cue `develop`: vệt sáng lướt ngang, viền tối kiểu khay rửa ảnh, khung chớp nhẹ đúng một lần. | `filter: blur` trên một lớp con `.v-photo` (không blur khung ngắm, không blur sprite) | Hiện rõ ngay, không vệt lướt |
| Saeran | **Bình minh** *(đã có theo đề xuất bản 8, chờ chủ dự án xem bản thử)*: khung vòm nhà kính nét kính 1px (thay `.glass`), hồng leo tự vẽ ở mép phải, mái góc trên phải và góc dưới trái (9 bông). Ánh rạng đông chỉ ở chân trời và mái kính, **giữ trong dải hồng tím** (không sang trắng để khỏi trùng Zen), nền trang giữ nguyên. Hoa nở dần theo cuộn, xong đúng lúc đoạn `sunrise` (đoạn cuối bản tiếng Anh) hiện ra. Cue `sunrise`: ánh sáng nâng thêm một lần 5.5s rồi giữ, 5–8 hạt sáng bay chậm. | SVG + GSAP ScrollTrigger | Hoa nở sẵn, ánh sáng ở trạng thái cuối, không hạt |

### 7.3b. Hiệu ứng thêm của từng nhân vật (addon) — đã ghép 28/11, chờ chủ dự án xem trên điện thoại

Chủ dự án duyệt hết các ý hiệu ứng thêm và muốn **nhiều hiệu ứng, đủ thú vị để giữ chân người xem**; mỗi người thêm 2–4 hiệu ứng, có cả hiệu ứng chạm được và tiếng động nhỏ.

**Cơ chế (đã có trong trang):**
- `registerAddon(id, (section, ctx) => ({ cue(name, el){} }))`, mỗi người có thể nhiều addon. `initCharacter` gọi sau trang tên, với `ctx = { reduce, desktop, rand, $, $$, intro, introName, paras:{en,vi}, sfx, fire }`. Addon lỗi thì chỉ ghi `console.warn`, trang vẫn chạy.
- `sfx(notes)`: tiếng động tổng hợp bằng oscillator, `notes = [[Hz, trễ, dài, đỉnh ≤ .08, kiểu sóng]]`; tôn trọng nút tắt âm thanh và giảm nhạc một nhịp.
- Một đoạn văn có thể gắn nhiều cue (`data-cue="a b"`, cách nhau bằng dấu cách); mỗi cue chạy một lần.
- Hiệu ứng chạm: chỉ phần tử của addon có `pointer-events:auto`, nằm ngoài cột chữ (desktop) hoặc nhỏ ở vùng trên (mobile), không chặn cuộn.
- Lớp nằm trên chữ phải mờ đi khi cột chữ lên màn hình (như cánh hoa Zen).

**Đã làm (mỗi người một agent; CSS/JS nằm giữa `/*addon:<id>*/ … /*end-addon:<id>*/` trong trang). Cue mới đã gắn vào đoạn văn (EN và VI cùng chỉ số): Zen `zenx-selfie` (đoạn 0); Yoosung `party` (đoạn 3); Jaehee `jaeheex-t1` (0), `jaeheex-t2` (1), `jaeheex-ring` (2), `jaeheex-t3` (3), `jaeheex-latte` (5); Jumin `sneeze` (2); 707 `chips` (2), `ship` (3); V `shutter` (2); Saeran `icecream` (5). Một số addon tự theo dõi chữ ký EN (`.note__sign`) để chạy hiệu ứng cuối thư.**

**Ghi chú kỹ thuật khi ghép:** lớp chữ (`.char-intro`, `.note`) phủ lên cảnh nên nhiều hiệu ứng chạm nghe `pointerdown` trên cả section rồi đối chiếu toạ độ (Zen, Jaehee, Jumin), hoặc gắn nút `position:fixed` vào section (Yoosung, V, vùng radar 707). Saeran tắt `pointer-events` của `.note`/`.char-intro` (bật lại cho `p`, `h2`) để chạm vào nhà kính trồng hoa; vuốt dọc vẫn cuộn. Trên mobile: hộp mời tổ đội của Yoosung có thể che đầu đoạn chữ tới 6s; latte của Jaehee gần như bị màn che phủ; dải hex dọc của 707 được ẩn để nhường chỗ cho dòng terminal.

**Danh sách:**

| Nhân vật | Hiệu ứng thêm |
|---|---|
| Zen | Bong bóng chat "Zen đã gửi một ảnh" (khung ảnh dọc 4:5 lấy `assets/characters/zen/selfie.jpg|png|webp`, chủ dự án đặt ảnh sau; chưa có thì khung chờ "chờ ảnh") + "Đẹp trai quá đúng không em? ✨" ở đoạn nói ảnh không đẹp bằng người thật; chạm sân khấu tóe lấp lánh; cuối thư đèn quét và kim tuyến bạc rơi sau chữ |
| Yoosung | Thanh EXP pixel đầy theo lượng đọc, mốc 25/50/75% "+EXP", cuối thư "LEVEL UP!" + nhạc 8-bit; chạm đồng xu/tim/sao trên trời được +10 EXP; hộp thoại "Yoosung mời bạn vào tổ đội!" (Đồng ý / Để sau) |
| Jaehee | Sổ "Lịch hôm nay" tự tích từng việc theo cuộn, việc cuối "Gặp bạn ♥"; latte art (tim → lá) trong tách gần cuối thư; chạm tách thì hơi nước cuộn thành tim |
| Jumin | Dấu chân mèo trắng theo cuộn; lông mèo bay + "Hắt xì!" ở đoạn nhắc Zen; Elizabeth ngồi trên mái nhà, chạm thì vẫy đuôi + "Meo~"; cuối thư hai ly rượu cụng nhau; **01/12:** chân mèo trắng đệm hồng sau chữ ký bản dịch, chạm thì nhún + tim bay + tiếng mèo thật (`assets/voice/cat/meow-1..3`) |
| 707 | Snack và lon nước rơi ở đoạn nhắc kho snack; tàu vũ trụ vẽ tay bay ngang ở đoạn nhắc tàu; chạm radar 7 lần mở bí mật "707 ♥ bạn"; dòng terminal đùa tự gõ ở góc |
| V | Màn trập khép mở + tiếng tách ở đoạn "muốn đóng khung khoảnh khắc", rồi polaroid ghim góc và hiện màu dần; điểm lấy nét đi theo ngón tay. **Bản 17:** bỏ nút chụp thêm, 4 tấm tự chụp lần lượt (tấm đầu ở 0.65s, ba tấm sau cách nhau 1.5s, mỗi tấm có tiếng tách nhỏ và màn trập khép nhẹ); cả 4 là khung ảnh thật `assets/characters/v/photo-1` … `photo-4` ("Hôm nay, 13.12", "Khoảnh khắc nhỏ", "Gió nhẹ", "Một ngày đẹp"), chưa có file thì khung chờ. Đã bỏ tranh đồng cỏ vẽ trong ảnh |
| Saeran | Bướm bay quanh hoa; chạm/kéo nở hoa kèm nốt ngũ cung; que kem nhỏ ở đoạn rủ ăn kem; cánh hồng rơi sau chữ ở cuối thư |

### 7.4. Section 09 — Thư gửi bạn

- **Chuyển cảnh:** từ nền magenta tối của Saeran (§3.2) chuyển sang màu giấy `--paper` (đề xuất dùng cùng cơ chế §6.3, với `--paper` làm mốc sau Saeran). Cuộn **chậm lại**: section này có chiều cao theo nội dung, không ghim.
- **Phong bì:** nằm giữa, có dấu sáp màu `--wine`, kèm dòng "Một lá thư nhỏ từ người tặng quà bí mật." Chạm vào phong bì (hoặc bấm nút "Mở thư" ngay bên dưới, cho người không nhận ra là chạm được) → dấu sáp tách đôi → nắp mở (`rotateX`, có perspective) → thư trượt lên → phong bì lùi xuống.
- **Thư:** giấy ngà, có thớ giấy (texture SVG nhẹ). Thân thư dùng Be Vietnam Pro 17–18px, chữ màu `--ink-paper`. Tiêu đề và chữ ký dùng Dancing Script. Rộng tối đa 62ch.
- **Voice của chủ dự án (đổi 28/11 bản 17):** **tự phát ngay khi lá thư vừa mở ra** (lúc tờ thư nở thành lá thư), **không còn thanh phát**. Trên tiêu đề chỉ có dấu hiệu nhỏ "Lời chúc đang phát" với 4 vạch sóng, hiện khi đang đọc. Phát qua Web Audio (giải mã file thành buffer từ cú bấm mở thư) để iPhone không chặn. Rời thư và phần kết, tắt âm thanh, đổi tab thì dừng; quay lại thì đọc tiếp đúng chỗ; đọc xong không tự đọc lại. Khi phát thì nhạc nền giảm xuống 0 trong 600ms, xong thì trả lại. Chữ của thư chính là bản chép lời. Nếu muốn, có thể làm nổi đoạn đang đọc theo mốc thời gian (`cues` trong data). Đây là tuỳ chọn P2.
- **Nội dung thư:** chủ dự án tự viết. Ngày 28/11 chủ dự án cho phép dựng luôn section này ("làm đi rồi tôi sửa sau"), nên bản thử có **thư nháp** đánh dấu rõ `THƯ NHÁP — chủ dự án thay bằng thư thật`; không coi là nội dung chốt.
- **Bản thử (28/11, đã ghép):** màn dẫn "Còn một điều nữa…" → phong bì (dấu sáp có emblem R.F.A, nứt đôi có tiếng, nắp lật, thư trượt lên có tiếng sột soạt) → lá thư giấy ngà có thớ giấy, hoa ép góc, tiêu đề và chữ ký hiện như mực đang viết, từng đoạn hiện dần, bụi giấy bay → "Đọc tiếp". Giọng tự phát khi thư mở (bản 17, đã bỏ thanh phát), làm nổi đoạn đang đọc theo `data-t` (mốc 0/14/30/46 là số giả, sửa khi có bản ghi). Có event `letter:open` để mở thư ngay. `#letter` thay cho đoạn kết tạm `.tail`; màu trang chuyển sang giấy qua `data-stop-bg` (§6.3); nhạc mở đầu mức .12 qua `data-bgm`; giọng đọc gọi `audio.hold(true/false)` (nhạc về 0 trong 0.6s, trả lại 1.2s). File giọng: `assets/voice/letter/letter.mp3` (đổi chỗ ở bản 17 để thư mục `voice/` chỉ chứa thư mục con); chưa có thì thư mở bình thường, không có tiếng.

### 7.5. Section 10 — Kỷ niệm cuối

- Bảy trái tim nhỏ màu của 7 nhân vật (dùng màu avatar ở §3.2: Zen #E4DFE8, sáu người còn lại là `--c-2`) xếp thành vòng, sáng lần lượt (stagger 120ms, tổng dưới 1s). Ở giữa: "Bảy trái tim. Một món quà nhỏ." · "Cảm ơn bạn đã là một phần của câu chuyện nhỏ này." · "Từ một MC, gửi một MC." · "13.12.2026".
- Ba nút: "Gặp lại mọi người" · "Đọc lại lá thư" · "Về lại từ đầu".
- **Bản thử (28/11, đã ghép):** `#ending` sau `#letter`, nhạc cùng bài với chat và thư (không phát lại từ đầu). Ba nút là liên kết trông như nút (chạy được khi tắt JS); "Gặp lại mọi người" mờ đi rồi nhảy thẳng tới Zen thay vì cuộn mượt qua 7 bài nhạc. Cuối trang 7 chấm màu tắt dần rồi gõ dòng hệ thống. màu trang về nền đêm #211C22. Trái tim dùng màu avatar chat (§3.2). Thêm: mỗi trái tim là nút, chạm thì hiện tên + phụ đề của người đó và một nốt nhạc; chạm đủ 7 thì vòng xoay một vòng, hiện "Bạn đã gặp đủ cả bảy người ♥"; nền sao/tim trôi; cuối trang một dòng hệ thống kiểu phòng chat "Mọi người đã rời phòng chat. Hẹn gặp lại ♥".
- **Bỏ hoàn toàn phần ghi công (bản 17, chủ dự án chốt 28/11):** không còn credits, dòng "Món quà này tới từ…" và dòng disclaimer ở phần kết. Giữ dòng hệ thống cuối "Mọi người đã rời phòng chat. Hẹn gặp lại ♥".
- **Giọng nhân vật khi chạm tim (bản 17):** mỗi tim phát giọng của người đó, file `assets/voice/connect/<id>.mp3` (zen, yoosung, jaehee, jumin, seven, v, saeran). Tải trước khi tới thư, phát qua Web Audio; nhạc nền giữ ở 32% suốt câu rồi lên lại trong 0.8s; chạm tim khác thì câu đang nói mờ đi. Chưa có file thì phát nốt nhạc nhẹ như cũ.
- **Đủ 7 tim → huy hiệu R.F.A (bản 17):** 0.5s sau tim thứ 7: vòng xoay hơn một vòng, quầng sáng nở, hiện "Bạn đã gặp đủ cả bảy người ♥"; 1.7s chữ giữa mờ đi; 2.0s tim xoắn vào giữa và mờ; 3.0s loé sáng + tiếng chuông nhẹ, khung vàng viền đôi vẽ từ các góc, emblem R.F.A xoay vào từ −24°, 4 hoa góc bật ra, rồi 3 dòng "Rika’s Fundraising Association" · "Chào mừng bạn gia nhập R.F.A" · "13.12.2026"; tim ra lại vòng thành đốm sáng nhỏ và quay chậm (72s/vòng, dừng khi khuất). Xong sau khoảng 4.9s; chạm vào huy hiệu khi đang chạy thì tua tới cuối; tim vẫn chạm được để nghe lại giọng. Giảm chuyển động: chỉ fade. Huy hiệu `role="img"` có nhãn tiếng Việt. Chỉnh cỡ bằng `--cn`, `--em` và `width:48%` của `.end__crest`.

---

## 8. Âm thanh

### 8.1. Phương án voice nhân vật (đã chốt: không có)

| | Cách làm | Được | Mất |
|---|---|---|---|
| A | AI TTS tiếng Hàn, giọng mới (không clone) | Lời thoại riêng | Khó giống nhân vật, tiếng Hàn có thể sai sắc thái, tốn 2–3 ngày thử |
| B | Clone giọng diễn viên lồng tiếng gốc | Giống | **Không làm**: cần sự đồng ý của chủ giọng (plan §13.5) |
| C | Fan lồng tiếng | Thật | Phụ thuộc người khác, chỉ còn 2 tuần |
| D | **Không có voice nhân vật**, mỗi nhân vật một bản nhạc | Gọn, chắc chắn xong | Thiếu tiếng nói |

**Đã chốt: D.** *Cập nhật 28/11 bản 17:* chủ dự án sẽ tự thêm một câu giọng ngắn cho từng nhân vật, chỉ phát khi chạm tim ở phần kết (§7.5); trong 7 trang nhân vật vẫn không có voice. Giọng thật duy nhất của site là giọng chủ dự án ở bức thư cuối. Như vậy bức thư trở thành **khoảnh khắc duy nhất có tiếng người**, và điều này làm nó nổi hơn hẳn. Data không có trường `voiceUrl`. Bảng trên giữ lại để biết vì sao chọn D.

### 8.2. Nhạc nền

- **Đã chốt 28/11:** mỗi section nhân vật phát theme song của nhân vật đó. Chủ dự án đã đặt sẵn 7 file vào `assets/theme song/`: `Zen.mp3`, `Yoosung.mp3`, `Jaehee.mp3`, `Jumin.mp3`, `707.mp3`, `V.mp3`, `Searan.mp3` (tên file viết "Searan", là bài của Saeran).
- **Nhạc mở đầu (00 + 01), đã chốt 28/11:** `assets/theme song/Mysterious Messenger.mp3` (khoảng 8MB, chủ dự án tự đặt). Phát bằng `<audio>` + GainNode, lặp cả bài, ở mức rất nhỏ **0.12**. Thử phát ngay khi mở link: chờ 0.3s rồi fade lên trong 2.5s; bị chặn thì fade vào ở cú chạm đầu tiên (§8.4).
- **Nhường âm báo (duck):** mỗi âm báo, nhạc mở đầu hạ xuống 45% mức của nó trong 0.05s rồi trả lại (pop tin nhắn: 0.8s; chime mở quà: 1.6s), để âm báo không bị át.
- Phương án nhúng SoundCloud Widget **đã bỏ**, vì đã có file. Dữ kiện: bản quyền OST thuộc Cheritz, site trên GitHub Pages là công khai; điều này đã nêu, chủ dự án quyết.
- **Hiện trạng file:** mỗi bài khoảng 3,1–3,7 phút, MP3 VBR khoảng 240–270kbps, 5,7–6,9MB. 7 bài nhân vật khoảng 44MB; tính cả bài mở đầu là 8 file, tổng khoảng 52MB, **vượt** ngân sách 20–30MB của plan.
- **Phải nén trước khi deploy:** MP3 96–128kbps stereo, ước khoảng 2,5–3,5MB mỗi bài, 8 bài tổng khoảng 21–23MB. Máy hiện **chưa có ffmpeg**, cần cài trước. Lệnh mẫu: `ffmpeg -i "Jumin.mp3" -c:a libmp3lame -b:a 112k jumin.mp3`. File gốc giữ nguyên ở `assets/theme song/`, bản nén đặt vào `site/assets/audio/bgm/` (đề xuất, §5.2).
- **Phát:** lặp cả bài (`loop`), gắn bằng `data-bgm` trên section, phát và chuyển bài theo §8.3. Section 00–01 dùng chung bài mở đầu ở trên.
- Credit cuối trang ghi: "Nhạc: Mystic Messenger Theme Songs, Cheritz".

### 8.3. Đồ thị âm thanh (Web Audio)

Nhạc nền là file local nên đi qua đồ thị này. **Chỉ có HAI thẻ `<audio>` (A, B) dùng chung cho mọi bài**, mỗi thẻ một `GainNode`, tất cả nối vào `gain(master)`.

```
<audio> A / B (luân phiên) ─► MediaElementSource ─► gain(A/B) ─┐
SFX (AudioBuffer)   ─────────────────────────► gain(sfx) ───┼─► gain(master) ─► destination
Thư (giọng chủ dự án) ─► MediaElementSource ─► gain(voice) ─┘
```

- **iOS Safari không cho chỉnh `audio.volume`** (chỉ đọc được, luôn bằng 1). Vì vậy mọi fade, crossfade và giảm nhạc khi nói **phải** làm bằng `GainNode.gain.linearRampToValueAtTime`, không chỉnh `volume` của thẻ `<audio>`.
- Mức tham khảo (03/12 tăng ~4 dB): nhạc nhân vật **0.5** (cũ 0.32), nhạc mở đầu **0.2** (cũ 0.12; master 0.9), âm báo tổng hợp bằng oscillator: đỉnh chime mở quà 0.16, pop tin nhắn 0.07. Giọng thư 1.0, nhạc khi đang nghe thư 0.
- **Đổi bài:** section nào có `data-bgm` và đang chiếm màn hình (ScrollTrigger `top 55%` → `bottom 45%`) thì phát nhạc của section đó, mức lấy từ `data-level` (không có thì 0.32). `#chat` gắn nhạc mở đầu (mức .12); danh sách section đang hoạt động giữ thứ tự, section vào sau cùng thắng (hai section liền nhau cùng một bài thì không ngắt). Bài cũ fade về 0 trong 1.2s rồi `pause()`, bài mới fade lên trong 1.8s (nhạc mở đầu 2.5s). Rời mọi section có nhạc thì im lặng.
- **Hai thẻ luân phiên (sửa lỗi 28/11, bản 10):** bản cũ tạo một thẻ `<audio>` mới cho mỗi bài; trên iPhone tới bài thứ 4 (Jumin) thì mất nhạc, nhiều khả năng do iOS giới hạn số thẻ media đang mở. Nay bài mới được nạp vào thẻ đang rảnh (đổi `src`), thẻ kia tắt dần; quay lại một bài vẫn còn trong thẻ thì dùng lại thẻ đó. Vì đổi `src` nên bài phát lại từ đầu. Hai thẻ được tạo trong `unlock()`; thẻ còn rảnh được "mồi" trong cú chạm (`prime()`: phát một đoạn WAV im lặng nhúng sẵn rồi dừng) để iOS cho phát về sau.
- **Duck:** mỗi âm báo thì gain nhạc nền hạ về 45% trong 0.05s rồi trả lại (pop 0.8s, chime mở quà 1.6s) bằng `linearRampToValueAtTime`.
- Bật/tắt bằng nút loa trên header (ở 00–01 nút này bật/tắt **tất cả** âm thanh: nhạc + âm báo). Tắt thì mọi bài fade về 0 trong 0.4s rồi `pause()`, bật lại thì fade lên trong 1.2s. Không lưu lựa chọn (D12).
- SFX (thông báo, pop tin nhắn, mở thư) phải ngắn, nhẹ, dưới 0.4s. Có thể tổng hợp bằng oscillator (bản thử đang làm vậy) để không cần file.

### 8.4. Mở khoá và chính sách autoplay

- **Thử phát ngay khi mở link:** lúc tải trang gọi `unlock()` (tạo `AudioContext`, hai thẻ A/B, `resume()`) rồi `audio.resume()` (phát bài đang muốn: nhạc mở đầu, gain 0 → 0.12 trong 2.5s). Trước cú chạm, trình duyệt chặn và console ghi một cảnh báo; đó là bình thường.
- **Bị chặn thì chờ cú chạm đầu tiên:** trình duyệt (nhất là điện thoại) chặn âm thanh trước cú chạm đầu tiên. Lắng nghe `pointerdown`, `pointerup`, `touchend`, `keydown`, `click` ở capture phase trên cả trang; mỗi lần gọi lại `unlock()` + `prime()` + `resume()` đồng bộ trong hàm xử lý (không đặt sau `await` hay `setTimeout`); gỡ listener khi `AudioContext` đã `running` và nhạc đang phát.
- **Màn chờ "Chạm để mở" (§7.0) là chỗ mở khoá chính cho cả trang** (các section nhân vật không có màn chờ riêng): cú chạm gọi `unlock()` + `resume()` + `prime()` đồng bộ (nhạc fade vào ngay, không trễ) rồi chạy intro thẻ mời; listener `{ once: true }`.
- "Mở quà" vẫn gọi `unlock()` + `prime()` + `set(true)` (idempotent), rồi phát chime (duck nhạc, trả lại sau 1.6s).
- **Giới hạn:** không website nào phát được nhạc có tiếng trước cú chạm đầu tiên trên điện thoại. Desktop Chrome đôi khi cho nếu trang đã được tương tác trước đó. Không hứa "có nhạc ngay khi mở link"; màn chờ đảm bảo có nhạc ngay khi thẻ mời hiện ra.
- Không nhớ lựa chọn giữa các lần tải trang (D12): tải trang lúc nào cũng bắt đầu từ lời mời, âm thanh ở trạng thái bật.
- Khi người dùng chuyển tab: `visibilitychange` → `suspend()`, quay lại thì `resume()` (bản thử làm thẳng; có thể ramp master về 0 trước cho êm).
- **Phải test trên iPhone thật khi gạt nút im lặng:** Web Audio có thể bị tắt tiếng theo nút gạt. Thử `navigator.audioSession.type = "playback"` (Safari mới) và ghi kết quả vào TESTING.md. Không giả định trước kết quả.
- Lỗi phát (mạng chậm, file thiếu) không được làm vỡ trải nghiệm. Bắt lỗi, ẩn nút nhạc, chạy tiếp.

### 8.5. Tải

- Chỉ tải nhạc của section **kế tiếp** khi section hiện tại đang hiện (`preload="none"` rồi gán `src` khi cần). Bản thử mới chỉ tạo `<audio>` lúc bắt đầu phát; tải trước bài kế tiếp làm khi dựng site.
- Nhạc mở đầu tạo và tải **ngay khi mở trang** (`preload="auto"`, vì code thử phát luôn, §8.4). File khoảng 8MB chưa nén làm lần tải đầu nặng, nên càng phải nén (§8.2); cân nhắc `preload="metadata"` để khi bị chặn phát thì chưa kéo cả file.
- ~~File giọng thư chỉ tải khi người dùng đến section 08 (Saeran).~~ (bỏ 30/11: không còn giọng thư)

---

## 9. Asset — chủ dự án cung cấp

| Loại | Yêu cầu | Đặt tên |
|---|---|---|
| Ảnh nhân vật | **1 file PNG nền trong suốt mỗi nhân vật**, không cần bộ biểu cảm, không watermark. Càng cao càng tốt (bản wiki cao khoảng 790–1020px vẫn dùng được). Ghi tỉ lệ canvas để đặt `aspect-ratio` | `characters/<id>/default.png` (có thể xuất thêm `.webp` khi nén) |
| Nền | WebP khoảng 1920×1080 (mobile 1080×1920 nếu cần crop khác), dưới 250KB mỗi file | `backgrounds/bg-zen.webp` |
| Avatar chat | Vuông 200px | `avatars/Zen.webp` (Saeran: `avatars/Unknown.svg`) |
| Nhạc | Theo §8.2. Nguồn: 7 file ở `assets/theme song/`; bản deploy nén 96–128kbps | `audio/bgm/<id>.mp3` (đề xuất) |
| Giọng thư | Thu WAV, xuất MP3 128kbps mono, chuẩn hoá −16 LUFS | `audio/letter/loi-chuc.mp3` |

Mỗi asset ghi một dòng vào `docs/ASSETS.md`: tên file, loại, nhân vật, nguồn gốc, tác giả, giấy phép, chỉnh sửa gì, cần credit gì. Asset chưa rõ nguồn **không** lên bản public.

---

## 10. Hiệu năng, khả năng truy cập, phương án dự phòng

### 10.1. Ngân sách

- Lần tải đầu (lời mời + CSS + JS + font): **dưới 600KB**. Plan cho phép 2MB, nhưng event dùng 4G nên giữ chặt. Nhạc mở đầu không tính vào đây nhưng cũng tải ngay khi mở trang (§8.5): hiện khoảng 8MB chưa nén, phải nén trước khi deploy.
- Ảnh nhân vật: tải lười. Nhân vật kế tiếp tải trước khi nhân vật hiện tại vào cảnh.
- Canvas và vòng lặp `requestAnimationFrame` dừng khi section khuất (IntersectionObserver) hoặc tab ẩn.
- Blur nặng chỉ áp lên lớp nhỏ đã tách (`will-change` chỉ bật trong lúc đang animate).
- Mục tiêu 60fps trên Android tầm trung. Kiểm bằng DevTools với CPU throttle 4×.

### 10.2. Reduced-motion (`prefers-reduced-motion: reduce`)

Tắt: parallax, glitch, hạt, cánh hoa, chữ chạy theo cuộn, xoay emblem, nhịp thở, bokeh trôi, vệt sáng, bóng mèo, nhịp emblem và chấm vàng nhấp nháy của màn chờ "Chạm để mở" (màn chờ mờ đi 0.2s thay vì 0.6s), chấm nhấp nháy của màn chờ trong bản thử Jumin (màn chờ đó cũng mờ đi 0.2s thay vì 0.6s).
Giữ: đổi màu nền, màn che, hiện từng đoạn lời nhắn (chỉ fade 200ms, không trồi, không blur).
Chat vẫn chạy theo thời gian như thường (§7.1), chỉ bỏ hiệu ứng trồi/blur: tin hiện bằng fade 150ms. Thư mở bằng fade.

### 10.3. Khác

- Dùng được bằng bàn phím: Tab qua nút. Lời nhắn là chữ thường nên cuộn bằng phím mặc định của trình duyệt (Space, PageUp/PageDown, mũi tên), không có phím riêng.
- Trang là `lang="vi"`. Phần tiếng Anh của lời nhắn (phụ đề `.note__sub` đầu và khối `.note__body--en`) **phải** có `lang="en"` để trình đọc màn hình đọc đúng tiếng; mọi chữ khác để mặc định tiếng Việt.
- Khung chat có `role="log"`. Lời nhắn là `<article>` thường (không cần `aria-live`), section có `aria-labelledby` trỏ vào tiêu đề tên.
- Cảnh (nền, tên lớn, ảnh nhân vật) nằm trong lớp `aria-hidden`, ảnh dùng `alt=""`, vì tên và lời nhắn đã có bằng chữ.
- GSAP tải lỗi → bỏ class `.js` → hiện toàn bộ nội dung tĩnh.

---

## 11. Bảng chữ giao diện (tiếng Việt)

| Chỗ | Chữ |
|---|---|
| Header, tên dự án | Món quà nhỏ |
| Nút âm thanh header ở 00–01 (bật/tắt cả nhạc + âm báo; đang tắt / đang bật) | Bật âm thanh / Tắt âm thanh |
| Nút nhạc trên header của bản thử khung nhân vật (`section-jumin.html`, `section-nhan-vat.html`; chỉ điều khiển nhạc; đang tắt / đang bật) | Bật nhạc / Tắt nhạc |
| Màn chờ của bản thử `section-jumin.html` (dòng chính · dòng nhỏ · aria-label; site thật không có, §7.2) | Jumin đang đợi bạn · Chạm để bắt đầu · Chạm để bắt đầu, trang có nhạc |
| Màn chờ của bản thử `section-nhan-vat.html` (dòng chính · dòng nhỏ · aria-label; site thật không có, §7.2) | Mọi người đang đợi bạn · Chạm để bắt đầu · Chạm để bắt đầu, trang có nhạc |
| Số đếm nhân vật trên header (chữ · aria-label) | 01/07 … 07/07 · Nhân vật thứ N trên 7 |
| Nút menu nhân vật | Mọi người |
| Gợi ý cuộn | Cuộn xuống để tiếp tục · Còn một người nữa đang đợi bạn |
| Màn chờ trước lời mời (dòng chính · dòng nhỏ) | Có một lời mời đang chờ bạn · Chạm để mở |
| aria-label màn chờ | Chạm để mở lời mời |
| Nút lời mời | Mở quà |
| Dòng dưới nút ở lời mời | Món quà này tới từ Nân Trà :3 |
| Nút xem lại (header) | Về lại từ đầu |
| Nút trong khung chat (khi đang đọc lại) | Có tin nhắn mới |
| Đang gõ | {Tên} đang nhập… |
| Nhãn ngăn bản gốc và bản dịch trong lời nhắn nhân vật | Bản dịch tiếng Việt |
| Thư | Mở thư · Lời chúc đang phát |
| Kết | Gặp lại mọi người · Đọc lại lá thư · Về lại từ đầu |
| Tiêu đề trang (`<title>`) | Món quà nhỏ từ R.F.A |

Phụ đề nhân vật (nháp). Bản gốc tiếng Anh lấy nguyên từ plan §9, hiện dưới tên với `lang="en"`; bản tiếng Việt dưới đây hiện ở đầu phần dịch:

- Zen: "Một điều ước nhỏ, từ anh gửi em."
- Yoosung: "Cùng tạo thêm một kỷ niệm vui nhé."
- Jaehee: "Hãy dành một chút thời gian cho chính mình."
- Jumin: "Có những điều đáng để trân trọng." (bản gốc: "Some things are worth treasuring.", đã có trong bản thử)
- 707: "Kết nối thành công."
- V: "Khoảnh khắc nào cũng giữ một chút đẹp đẽ."
- Saeran: "Mong ngày mai dịu dàng hơn một chút."

---

## 12. Kiểm thử mỗi lần xong một section

1. Mở bằng server local. Xem ở 3 cỡ: 375×812, 768×1024, 1440×900. Xem cả dọc lẫn ngang trên mobile.
2. Cuộn chậm, cuộn nhanh, cuộn ngược. Không được có nháy, nhảy vị trí, hay âm thanh lặp. Đoạn lời nhắn đã hiện không được ẩn lại; khoảnh khắc `data-cue` chỉ chạy một lần.
3. Bật reduced-motion (DevTools > Rendering). Tắt JS. Cả hai trường hợp vẫn đọc được hết nội dung.
4. Bật, tắt âm thanh. Chuyển tab đi rồi quay lại.
5. Kiểm dấu tiếng Việt: các chữ như "ữ ỗ ặ ẫ ỹ" phải có dấu đúng trong cả 3 font.
6. Console sạch lỗi. Không tràn ngang (`document.documentElement.scrollWidth === innerWidth`).
7. Ghi kết quả vào `docs/TESTING.md`.

Trước event: làm đủ checklist plan §20, thêm 2 điều: test trên iPhone thật ở chế độ im lặng, và test bằng 4G thật.

---

## 13. Lộ trình (đối chiếu plan §21, hôm nay 28/11)

| Ngày | Việc | Xong khi |
|---|---|---|
| 28–29/11 | Chốt các mục [CHỜ CHỐT]. Duyệt bản thử 00–01 và khung Jumin. Gom asset (đã có 7 theme song). | Bảng §1 không còn mục mở. Có PNG Jumin. |
| 30/11–02/12 | Chốt template khung nhân vật từ bản thử Jumin (`prototype/section-jumin.html`, lời nhắn + 1 PNG); kiểm chuyển màu 7 nhân vật trên `prototype/section-nhan-vat.html` | Jumin đạt §12 trên cả 3 cỡ; cuộn xuôi và ngược qua 7 nhân vật không nháy màu |
| 03–05/12 | Dựng `site/`: 00, 01, 7 nhân vật, 09, 10, điều hướng | Đi hết site được, chữ còn là nháp |
| 06–07/12 | Âm thanh: nén 8 bài (7 theme song + nhạc mở đầu, cài ffmpeg), SFX, giọng thư | Chạy đúng §8 trên iPhone và Android |
| 08–09/12 | Chốt lời nhắn 7 nhân vật, chỉnh motion, nén asset | Bản phát hành thử |
| 10–11/12 | Test, deploy GitHub Pages, QR | Checklist plan §20 xanh |
| 12/12 | Đóng băng nội dung, in QR, backup | — |

---

## 14. Câu hỏi đang chờ chủ dự án

1. D2: Voice nhân vật, bỏ hẳn ở bản 1 (đề xuất) hay thử TTS tiếng Hàn cho 707 trước?
Voice nhân vật bỏ hoàn toàn, chỉ để nhạc nền thôi.
2. D3 và §8.2: Nguồn nhạc nền cho từng nhân vật?
Nguồn nhạc nền hiện chỉ có link: https://soundcloud.com/cheritz-mystic-messenger/sets/mystic-messenger-themes.
M thử xem có thể download và đặt vào trong folder MM của mình hay không? 
→ 28/11: chủ dự án đã tự đặt 7 file vào `assets/theme song/`, xem §8.2.
3. D5: Cách xưng hô theo đề xuất có ổn không?
OK ổn, chốt. 
→ 28/11: chủ dự án chốt lại bảng xưng hô mới, thay cho đề xuất cũ, xem D5.
4. D8 và §5.2: Bỏ Vite, và để `site/index.html` làm ngoại lệ của luật folder?
OK.
5. §5.3: Sửa chữ trực tiếp trong HTML (đề xuất), hay dùng file data?
Theo như m đề xuất, miễn là thấy phù hợp để sửa chữa, mở rộng tính năng và logic dễ thay đổi không bị vướng víu gì là được.
6. D9: Phiên bản Saeran?
Searan bản suit đi, bản lịch thiệp và nhẹ nhàng nhất ấy.

---

## 15. Nhật ký thay đổi

- **28/11/2026 (bản 18):** Tiền đề mới do chủ dự án chốt: người đọc là **người lạ vừa vào phòng chat R.F.A**, không phải "thêm một MC". Viết lại cả 7 lời nhắn (EN + VI) sau khi phân tích tính cách từng người (bản nháp và phân tích ở `docs/loi-nhan-nhap.md`), giữ nguyên chỗ gắn hiệu ứng; dòng terminal 707 đổi "phát hiện vị khách dễ thương". Sổ lịch Jaehee: vòng khoanh chuyển sang mục "Xem video của Zen" (đoạn 3) cho khớp thư, dòng cuối đổi "Gặp cậu ♥". Ảnh polaroid V đã có 4 ảnh thật. Sửa lỗi bản 17: dấu `}` thừa sau CSS phần kết làm thư mất màu, và 4 dòng CSS lạc của nút máy ảnh V. Thẻ mời "Gửi một MC ẩn danh", tiêu đề thư cuối và dòng "Từ một MC, gửi một MC." ở phần kết **chưa đổi**, chờ chủ dự án quyết.
- **28/11/2026 (bản 17):** Sticker trong chat (chỉ 2: Zen sau tin chào đón, 707 sau "Bảy lời nhắn…"; chờ file); polaroid của V: cả 4 tấm thành khung ảnh thật và tự hiện lần lượt, bỏ nút chụp; thư tự phát giọng khi vừa mở, bỏ thanh phát, file chuyển sang `assets/voice/letter/letter.mp3`; bỏ hoàn toàn ghi công; tim phần kết phát giọng nhân vật, đủ 7 tim hiện huy hiệu R.F.A trong khung trang trí; "Về lại từ đầu" và tải lại trình duyệt đều chạy lại như mở link mới. Kiểm trên Chrome desktop và khung 390px: không lỗi, không tràn ngang; giọng thư tự phát (thử bằng file giả, đã xoá), dừng khi cuộn đi và đọc tiếp khi quay lại.
- **28/11/2026 (bản 16):** Ảnh trong bong bóng selfie của Zen đổi từ hình vẽ sang khung ảnh thật, chủ dự án sẽ đặt `assets/characters/zen/selfie.jpg` (§7.3b).
- **28/11/2026 (bản 15):** Đã ghép hiệu ứng thêm của cả 7 người (§7.3b), section Thư (§7.4, thư nháp, chờ file giọng `assets/voice/letter.mp3`) và Kỷ niệm cuối (§7.5). Kiểm trên Chrome desktop và khung 390px: cuộn hết trang không lỗi, không tràn ngang; mở thư, phần kết hiển thị đúng. Chưa kiểm trên iPhone thật.
- **28/11/2026 (bản 14):** Kế hoạch hiệu ứng thêm cho 7 người (§7.3b) và dựng section Thư (§7.4, thư nháp) + Kỷ niệm cuối (§7.5); 9 agent làm song song. Trang có thêm: `registerAddon`, `sfx`, nhiều cue trên một đoạn, `audio.hold()` cho giọng đọc, màu trang cho section sau 7 người qua `data-stop-*` (§6.3), font Dancing Script.
- **28/11/2026 (bản 13):** Mèo của Jumin thành mèo trắng. Cánh hoa của Zen ít và nhạt hơn, mờ dần khi phần chữ lên (§7.3).
- **28/11/2026 (bản 12):** Đổi hệ màu 7 nhân vật theo `docs/bang-mau-nhan-vat.md` do chủ dự án gửi: Jumin chuyển sang tím, Jaehee/V/Saeran chuyển sang nền sáng (cùng Zen). Thêm `--c-2t` (màu nhấn cho chữ, đạt 4.5:1) và `--c-hi` (ánh sáng trong cảnh); chỉnh cảnh Jaehee, V cho nền sáng; avatar chat theo màu trái tim (D13, §3.2). Trên mobile, khối chữ của trang tên bắt đầu ở 40svh để chừa nửa trên cho cảnh. Sửa lỗi ghép bản 10: một dòng `.char{--vig:1}` đặt sau token làm vignette của Zen đậm như nền tối, nay đã bỏ.
- **28/11/2026 (bản 11):** Mỗi nhân vật có trang tên mở đầu nằm trên cảnh của mình: hiệu ứng nền, theme song và khoảnh khắc riêng có ngay từ trang này (Saeran giữ bình minh ở cuối). Bỏ section `#next` (chữ ZEN trên nền trơn) giữa chat và Zen (§7.1, §7.2, §6.3, §8.3). Tên lớn trên mobile co theo số chữ cái.
- **28/11/2026 (bản 10):** Ghép 7 nhân vật vào trang gốc `prototype/index.html` theo yêu cầu chủ dự án: lời mời → phòng chat → lời dẫn Zen → 7 người → đoạn kết tạm; một màn chạm, một header, một bộ âm thanh (§5.2, §7.2, §8.3–8.4). Sửa đường phân cách giữa hai cảnh trên điện thoại bằng mask mép cảnh (§6.3). Sửa mất nhạc Jumin trên iPhone: hai thẻ `<audio>` luân phiên thay vì mỗi bài một thẻ (§8.3). Khung ngắm của V mờ hơn (§7.3). Màu trung tính thống nhất #211C22 (§3.2).
- **28/11/2026 (bản 9):** Bản thử 7 nhân vật có đủ nền và khoảnh khắc riêng cho cả 7 người (§7.3; Saeran làm theo đề xuất bản 8: rạng đông giữ hồng tím, chỉ ở chân trời và mái kính, chờ chủ dự án xem). Sáu nhân vật ngoài Jumin có lời nhắn nháp hai thứ tiếng theo khung của Jumin (khoảng 7 đoạn tiếng Anh + 7 đoạn dịch, xưng hô theo D5). Thêm cơ chế `registerScene` và cue chạy một lần cho cả hai bản ngôn ngữ (§7.2).
- **28/11/2026 (bản 8):** Chủ dự án chốt mỗi nhân vật một tông màu riêng: Zen trắng, Yoosung xanh lá, Jaehee vàng, Jumin xanh biển (thay vàng champagne #C5A36C / nền #23232D), 707 đỏ, V xanh mint, Saeran magenta (nguồn: hướng dẫn do fan tổng hợp, không phải bảng chính thức). Zen thành theme sáng duy nhất, Saeran chuyển sang nền tối; bảng mới thay plan §9. Nền trang đổi theo nhân vật đang đọc bằng một hàm cuộn `paintTheme()` (trộn OKLab, tối nhẹ ở giữa), đổi cả `theme-color`, header, chấm tiến độ, vignette. Avatar chat dùng màu nhấn mới (Zen #E4DFE8); phần kết của phòng chat chuyển sang nền sáng của Zen. Thêm bản thử `prototype/section-nhan-vat.html` (7 nhân vật, màn chờ "Mọi người đang đợi bạn"). Khoảnh khắc "Bình minh" của Saeran đánh dấu chờ chốt vì nền mới tối (D11, D13; §2, §3.2, §5.2, §6.1, §6.3, §6.4, §7.1–7.5, §11, §13).
- **28/11/2026 (bản 7):** Chủ dự án chốt lại xưng hô trong lời nhắn nhân vật, thay cho đề xuất cũ: Jumin, V, Saeran xưng "tôi" gọi "em"; Zen, 707 xưng "anh" gọi "em"; Yoosung xưng "tớ" gọi "cậu"; Jaehee xưng "tôi" gọi "cậu". Giao diện và lời dẫn vẫn gọi người đọc là "bạn". Phụ đề tiếng Việt của Zen đổi thành "Một điều ước nhỏ, từ anh gửi em." Bản dịch tiếng Việt trong bản thử Jumin đã đổi sang tôi/em (D5; §11, §14).
- **28/11/2026 (bản 6):** Lời nhắn nhân vật có hai bản theo quyết định của chủ dự án: bản gốc tiếng Anh ở trên, bản dịch tiếng Việt ở dưới (cuộn xuống mới tới), ngăn bằng nhãn "Bản dịch tiếng Việt"; phần tiếng Anh có `lang="en"`. Giao diện vẫn 100% tiếng Việt. Lời nhắn Jumin dài thành 7 đoạn mỗi bản; `data-cue="cat"` gắn ở cả hai bản, mèo chỉ đi một lần. Bản thử Jumin có màn chờ "Jumin đang đợi bạn" (khoá cuộn tới khi chạm, chạm là nhạc Jumin vào ngay); bỏ nút "Bật nhạc" ở phần mở đầu và khoá `mm-sound`; màn chờ này chỉ vì bản thử chạy riêng, site thật dùng màn chờ của lời mời (D1, D12; §3.3, §4, §5.3, §6.2, §7.2, §7.3, §10.2, §10.3, §11).
- **28/11/2026 (bản 5):** Avatar chat dùng ảnh thật trong `assets/avatars/`; Saeran dùng ảnh mặc định `Unknown.svg` (nền đen, hình người xám). Tin nhắn Saeran bỏ dấu ba chấm: "Bọn mình có điều muốn nói với cậu." Bổ sung màn chờ vào danh sách reduced-motion (§7.1, §9, §10.2).
- **28/11/2026 (bản 4):** Thêm màn chờ "Chạm để mở" trước thẻ mời: cú chạm mở khoá âm thanh, nhạc vào ngay và intro thẻ mời chạy cùng lúc; intro không tự chạy khi tải trang. Sửa góc thẻ: cạnh dừng ở 36px, góc SVG 36×36 lật bằng `transform` trên `<use>` (D12; §7.0, §8.4, §11).
- **28/11/2026 (bản 3):** Thẻ mời đổi chữ: "Gửi một MC ẩn danh", dòng dưới nút "Món quà này tới từ Nân Trà :3". Nhạc mở đầu thử phát ngay khi mở link, bị chặn thì vào ở cú chạm đầu tiên bất kỳ đâu; chime mở quà cũng duck (1.6s); nhạc mở đầu tải ngay khi mở trang. Nút header 00–01 là "Bật/Tắt âm thanh", khung nhân vật là "Bật/Tắt nhạc". Bỏ `prefs.js` (§5.2, §7.0, §8.2–8.5, §10.1, §11).
- **28/11/2026:** Âm thanh bắt buộc khi mở quà: bỏ nút "Mở không có âm thanh" và khoá `mm-sound`; thêm nhạc mở đầu `Mysterious Messenger.mp3` ở mức 0.12, duck 45% mỗi âm báo (D12; §5.4, §7.0, §8.2–8.5, §11, §13).
- **28/11/2026:** Phòng chat chạy như video: tin nhắn hiện theo thời gian, khoá cuộn trang tới khi chat xong, bỏ nút "Hiện tất cả tin nhắn", thêm nút "Có tin nhắn mới". Lệch plan §2.3, §7.4, §20.1 theo quyết định của chủ dự án (§6.1, §7.1, §10.2, §11).
- **28/11/2026 (bản 2):** Khung nhân vật đổi sang lời nhắn đầy đủ + 1 ảnh PNG đứng yên, bỏ kiểu visual novel (D11; §5.3–5.4, §6.2–6.3, §7.2–7.3, §9–§13). Chuẩn mới là `prototype/section-jumin.html`.
- **28/11/2026:** Nhạc nền chuyển từ nhúng SoundCloud sang 7 file local trong `assets/theme song/`, phát bằng `<audio>` + Web Audio; phải nén về 96–128kbps trước khi deploy (D3; §8.2–8.5).
- **28/11/2026:** Gỡ các chỗ còn mô tả voice nhân vật và phụ đề tiếng Hàn (D1, D2, §3.3, §8.1). Giọng đọc thư cuối (D4) giữ nguyên.
