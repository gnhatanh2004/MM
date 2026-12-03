# RFA: THE LITTLE GIFT PROJECT
## Project Plan & Technical Design Specification V2.0

**Project type:** Mystic Messenger Fan Project

**Concept:** Cinematic Interactive Greeting Website

**Experience:** Scrollytelling × Visual Novel × Digital Gift

**Event date:** 13/12/2026

**Platform:** GitHub Pages

**Target devices:** Mobile, Tablet, Desktop

**Estimated experience duration:** 3–5 phút

**Language:** Tiếng Việt, voice tiếng Hàn nếu khả thi

---

# 1. PROJECT OVERVIEW

## 1.1. Giới thiệu dự án

RFA: The Little Gift Project là một website tương tác được xây dựng như một món quà kỹ thuật số dành cho một người tham gia buổi offline fan event Mystic Messenger ngày 13/12/2026.

Người tạo website cũng là một người tham gia event, không phải ban tổ chức hoặc đại diện cho event.

Người nhận quà được quyết định thông qua hình thức trao đổi quà ngẫu nhiên tại sự kiện. Vì vậy, người tạo website không biết trước danh tính, sở thích, độ tuổi hay nhân vật yêu thích của người nhận.

Website được thiết kế như một cuộc gặp gỡ nhỏ với cả bảy nhân vật Mystic Messenger. Khi người nhận cuộn xuống, từng nhân vật sẽ xuất hiện, trò chuyện và gửi những lời chúc riêng.

Website kết thúc bằng một bức thư từ chính người tạo món quà, thể hiện sự trân trọng dành cho một người xa lạ có chung tình yêu với Mystic Messenger.

## 1.2. Mục tiêu

- Tạo ra một món quà có giá trị tinh thần và mang tính cá nhân.
- Tái hiện một phần cảm giác khi chơi Mystic Messenger.
- Tạo trải nghiệm gặp gỡ và trò chuyện với bảy nhân vật.
- Đầu tư vào UI/UX, hình ảnh, chuyển động và storytelling.
- Mang đến trải nghiệm nổi bật ngay từ những giây đầu tiên.
- Không yêu cầu người nhận đăng nhập hoặc cung cấp thông tin cá nhân.
- Có thể truy cập trực tiếp thông qua QR code.
- Có thể hoạt động lâu dài mà không cần duy trì server hoặc API trả phí.
- Có chất lượng đủ tốt để trở thành một personal portfolio project.

## 1.3. Những điều website không hướng đến

- Không phải website tổ chức sự kiện.
- Không phải hệ thống trao đổi quà hoặc bốc thăm.
- Không phải website giới thiệu thông tin nhân vật.
- Không phải dating simulator hoàn chỉnh.
- Không có mini game.
- Không có nhiệm vụ, điểm số hoặc hệ thống phần thưởng.
- Không có hệ thống chọn route.
- Không bắt buộc chọn nhân vật yêu thích.
- Không yêu cầu người dùng nhập tên.
- Không sử dụng AI chatbot realtime.
- Không yêu cầu backend hoặc database.

## 1.4. Thông điệp cốt lõi

From one MC to another.

Một món quà được chuẩn bị bởi một fan dành cho một fan khác, dù cả hai có thể chưa từng gặp nhau.

Suggested tagline:

“I didn't know who would receive this gift. But somehow, it found its way to you.”

---

# 2. EXPERIENCE DESIGN

## 2.1. Concept chính

Website sử dụng mô hình Cinematic Scrollytelling.

Thay vì chia thành nhiều trang hoặc yêu cầu người dùng liên tục nhấn Next, toàn bộ trải nghiệm được xây dựng trên một trang dài.

Người dùng điều khiển tiến trình câu chuyện thông qua thao tác cuộn màn hình.

Khi cuộn:

- Background thay đổi.
- Nhân vật xuất hiện.
- Hội thoại được hiển thị lần lượt.
- Các yếu tố trang trí chuyển động.
- Màu sắc và ánh sáng thay đổi.
- Biểu cảm nhân vật có thể thay đổi.
- Voice có thể phát nếu người dùng đã bật tính năng âm thanh.
- Nhân vật hiện tại rời đi và nhân vật tiếp theo xuất hiện.

Trải nghiệm cần tạo cảm giác người dùng đang bước qua từng không gian khác nhau để gặp gỡ từng nhân vật.

## 2.2. Emotional Journey

Curiosity → Surprise → Familiarity → Happiness → Warmth → Nostalgia → Appreciation

Diễn biến cảm xúc:

1. Tò mò khi nhận được một lời mời bí mật.
2. Bất ngờ khi nhận ra giao diện quen thuộc của RFA.
3. Vui vẻ khi các nhân vật xuất hiện.
4. Cảm thấy gần gũi thông qua những lời thoại.
5. Cảm nhận được sự khác biệt trong tính cách từng nhân vật.
6. Hoài niệm về những kỷ niệm với Mystic Messenger.
7. Nhận được lời nhắn chân thành từ người tặng quà.

## 2.3. Design Principles

- Emotion over functionality.
- Storytelling over information.
- Quality over quantity.
- Animation should support the experience.
- Mobile experience is a priority.
- Người dùng luôn kiểm soát tốc độ trải nghiệm.
- Không sử dụng animation gây cản trở thao tác.
- Không yêu cầu hoàn thành điều kiện để xem nội dung tiếp theo.

---

# 3. WEBSITE STRUCTURE

Website gồm 11 section chính.

| Section | Tên | Nội dung |
|---|---|---|
| 00 | Incoming Invitation | Màn hình mở quà |
| 01 | RFA Chatroom | Hội thoại mở đầu |
| 02 | Zen | Lời chúc từ Zen |
| 03 | Yoosung | Lời chúc từ Yoosung |
| 04 | Jaehee | Lời chúc từ Jaehee |
| 05 | Jumin | Lời chúc từ Jumin |
| 06 | 707 | Lời chúc từ 707 |
| 07 | V | Lời chúc từ V |
| 08 | Saeran | Lời chúc từ Saeran |
| 09 | A Letter to You | Thư từ người tặng |
| 10 | The Final Memory | Ending |

Thứ tự nhân vật có thể điều chỉnh trong quá trình viết kịch bản để đảm bảo mạch cảm xúc tự nhiên.

Tất cả section nằm trên cùng một trang.

---

# 4. VISUAL IDENTITY

## 4.1. Art Direction

Phong cách chính:

- Dark Romantic.
- Cinematic Anime.
- Visual Novel.
- Elegant Editorial.
- Vintage Messenger.
- Soft Nostalgia.

Website cần có cảm giác giống một promotional website được đầu tư cho một tựa game otome, kết hợp với một tấm thiệp cá nhân.

Không thiết kế theo phong cách dashboard, website doanh nghiệp hoặc landing page SaaS.

Hạn chế sử dụng các card hình chữ nhật giống nhau cho mọi section.

Ưu tiên bố cục toàn màn hình, typography lớn, hình ảnh nhân vật nổi bật và các khoảng trống có chủ đích.

## 4.2. Global Color Palette

| Color | HEX | Usage |
|---|---|---|
| Deep Background | #211C22 | Background chính |
| Dark Panel | #302931 | Dialogue panel |
| Wine Red | #713039 | Accent chính |
| Dusty Rose | #A64D53 | Heart, highlight |
| Champagne Gold | #C5A36C | Border, decorative detail |
| Vintage Paper | #E9DDCC | Letter |
| Warm White | #F5EEE9 | Text chính |
| Muted Grey | #A99BA0 | Text phụ |

Đây là bảng màu nhận diện chung, không bắt buộc sử dụng cho toàn bộ character section.

Mỗi nhân vật có một color palette riêng.

## 4.3. Typography

Heading:

- Cormorant Garamond.
- Playfair Display.
- Hoặc serif font mang phong cách editorial.

Body text:

- Be Vietnam Pro.
- DM Sans nếu đáp ứng đầy đủ ký tự tiếng Việt.

Letter:

- Font handwriting có hỗ trợ tiếng Việt.
- Có thể sử dụng handwriting cho heading và chữ ký, nhưng body thư phải dễ đọc.

Korean text:

- Noto Sans KR.

Yêu cầu:

- Kiểm tra đầy đủ dấu tiếng Việt.
- Heading lớn, có tính nhận diện.
- Không sử dụng font viết tay cho đoạn hội thoại dài.
- Có fallback font nếu Google Fonts không tải được.

## 4.4. Decorative Elements

Các yếu tố trang trí chung:

- RFA-inspired emblem.
- Thin golden lines.
- Ornamental frames.
- Floating particles.
- Soft light.
- Hearts.
- Stars.
- Film grain.
- Vignette.
- Decorative typography.

Các yếu tố trang trí không được làm giảm khả năng đọc lời thoại.

---

# 5. GLOBAL UI COMPONENTS

## 5.1. Header

Header tối giản, có thể cố định ở phía trên màn hình.

Bên trái:

- RFA emblem.
- Project name hoặc monogram.

Bên phải:

- Audio control.
- Character navigation.
- Optional fullscreen control trên thiết bị hỗ trợ.

Header có nền trong suốt hoặc gradient nhẹ.

Header không được che khuất hình ảnh nhân vật.

## 5.2. Character Progress Indicator

Desktop:

Hiển thị bảy chấm nhỏ theo chiều dọc ở cạnh trái màn hình.

Mỗi chấm tương ứng với một nhân vật.

Nhân vật hiện tại được highlight.

Hover vào chấm sẽ hiển thị tên nhân vật.

Click vào chấm sẽ cuộn đến section tương ứng.

Mobile:

Hiển thị progress dạng bảy chấm ngang hoặc một chỉ số nhỏ như 03/07.

Không chiếm quá nhiều diện tích màn hình.

## 5.3. Audio Control

Audio control luôn có thể truy cập.

Bao gồm:

- Master mute/unmute.
- Background music on/off.
- Character voice on/off.
- Điều chỉnh âm lượng nếu cần.

Mặc định không phát âm thanh trước khi người dùng tương tác.

Trạng thái âm thanh được lưu trong localStorage nếu trình duyệt hỗ trợ.

## 5.4. Scroll Indicator

Hiển thị ở những section cần hướng dẫn người dùng.

Ví dụ:

- Scroll to continue.
- Keep scrolling.
- Someone else is waiting for you.

Sử dụng mũi tên hoặc animation chuyển động nhẹ.

## 5.5. Character Navigation

Có thể mở một menu nhỏ chứa tên hoặc avatar của bảy nhân vật.

Cho phép người dùng:

- Chuyển trực tiếp đến nhân vật yêu thích.
- Quay lại nhân vật đã xem.
- Xem lại lời thoại.
- Phát lại voice.

Không bắt buộc xem theo thứ tự.

---

# 6. SECTION 00 — INCOMING INVITATION

## 6.1. Mục đích

Tạo ấn tượng đầu tiên và khiến người nhận cảm thấy họ đang mở một món quà bí mật.

Đây là một trong những section cần được đầu tư visual nhiều nhất.

## 6.2. Layout

Full viewport.

Background tối với burgundy gradient.

Ở trung tâm:

- RFA-inspired emblem.
- Decorative golden frame.
- Project title.
- Event date.
- Một đoạn lời mời ngắn.
- Button mở quà.

Background có thể có ánh sáng chuyển động nhẹ, các hạt bụi vàng và một số đường nét trang trí.

## 6.3. Suggested Content

RFA — PRIVATE INVITATION

13 DECEMBER 2026

To an Unknown MC

“A little surprise has been waiting for you.”

Button:

Open Your Gift

## 6.4. Interaction

Khi website được tải:

- Background xuất hiện trước.
- Emblem fade in.
- Decorative lines được vẽ dần.
- Title xuất hiện.
- Subtitle xuất hiện.
- Button xuất hiện cuối cùng.

Khi nhấn Open Your Gift:

- Phát notification sound nếu được phép.
- Hiển thị lựa chọn bật hoặc tắt âm thanh.
- Emblem và title chuyển động nhẹ.
- Background chuyển sang giao diện chatroom.
- Website mở khóa trải nghiệm cuộn trang.

Animation mở quà nên kéo dài khoảng 1–2 giây, không quá lâu.

## 6.5. Audio Preference

Suggested options:

- Open with sound.
- Continue silently.

Người dùng có thể thay đổi lựa chọn bất kỳ lúc nào.

Không sử dụng popup xin quyền không cần thiết.

---

# 7. SECTION 01 — RFA CHATROOM

## 7.1. Mục đích

Tạo cảm giác quen thuộc với Mystic Messenger trước khi chuyển sang các character section mang phong cách cinematic.

Chatroom đóng vai trò mở đầu câu chuyện, không phải tính năng chat thực tế.

## 7.2. Visual Design

- Messenger-inspired interface.
- Character avatars.
- Online indicators.
- Message bubbles.
- Typing indicator.
- Chat notification.
- Timestamp mang tính trang trí.
- Chatroom title.

Không cần sao chép toàn bộ giao diện game gốc.

## 7.3. Dialogue Structure

Độ dài khoảng 8–12 tin nhắn.

Suggested dialogue draft:

707: Attention, everyone! A mysterious guest has arrived!

Yoosung: Really?! Another MC?

Zen: Then we should give them a proper welcome.

Jaehee: Please don't overwhelm our guest.

Jumin: I believe we have something prepared for them.

707: Seven very special messages!

V: I hope today becomes a beautiful memory.

Saeran: We have something we want to tell you.

707: Well then... shall we begin?

Đây chỉ là nội dung mẫu. Lời thoại chính thức cần được viết lại để phù hợp với tính cách nhân vật và ngôn ngữ cuối cùng của website.

## 7.4. Animation

- Tin nhắn xuất hiện lần lượt.
- Avatar có hiệu ứng fade in.
- Typing indicator xuất hiện trước một số tin nhắn.
- Có notification sound nhẹ.
- Có nút Skip Animation hoặc Show All Messages.

Không bắt buộc người dùng đợi toàn bộ hội thoại chạy xong.

## 7.5. Transition

Khi kết thúc chatroom:

- Một tin nhắn cuối cùng xuất hiện.
- Giao diện chatroom mờ dần.
- Background chuyển sang màu chủ đạo của Zen.
- Character sprite đầu tiên xuất hiện.

Suggested transition text:

“Someone is waiting to meet you.”

---

# 8. CHARACTER SECTION SYSTEM

## 8.1. General Layout

Mỗi nhân vật sử dụng cùng một hệ thống component, nhưng có art direction riêng.

Desktop:

- Character sprite ở phía bên phải.
- Dialogue và typography ở phía bên trái.
- Background full viewport.
- Character name có thể xuất hiện dưới dạng typography lớn phía sau nhân vật.
- Decorative elements nằm ở nhiều layer khác nhau.

Tỷ lệ tham khảo:

- Text area: 40–45%.
- Character area: 45–55%.
- Remaining space: margin và decoration.

Mobile:

- Nhân vật nằm ở phía trên hoặc lệch phải màn hình.
- Dialogue box nằm ở phía dưới.
- Có thể giữ nhân vật sticky trong một phần quá trình cuộn.
- Dialogue không được che mặt nhân vật.
- Không yêu cầu người dùng cuộn ngang.

## 8.2. Layer System

Mỗi character section gồm các layer:

Layer 01: Base background.

Layer 02: Background illustration.

Layer 03: Environmental decoration.

Layer 04: Large character typography.

Layer 05: Character sprite.

Layer 06: Foreground decoration.

Layer 07: Dialogue and interactive controls.

Các layer có thể chuyển động với tốc độ khác nhau để tạo hiệu ứng parallax.

## 8.3. Character Entrance

Khi người dùng cuộn đến section:

1. Background chuyển màu.
2. Decorative elements xuất hiện.
3. Character name fade in.
4. Character sprite xuất hiện từ phía bên phải.
5. Dialogue đầu tiên được hiển thị.
6. Voice có thể phát nếu người dùng đã bật.

Animation phải mượt và không quá phô trương.

## 8.4. Sticky Character

Character sprite được giữ tương đối cố định trong vùng section.

Trong khi người dùng tiếp tục cuộn:

- Dialogue thay đổi.
- Character vẫn đứng ở bên phải.
- Background có chuyển động nhẹ.
- Biểu cảm nhân vật có thể thay đổi.
- Decorative elements tiếp tục chuyển động.

Khi đến cuối section:

- Character fade out hoặc di chuyển nhẹ ra ngoài.
- Background chuyển sang nhân vật tiếp theo.

Không giữ người dùng mắc kẹt trong một section.

## 8.5. Dialogue System

Mỗi nhân vật có khoảng 3–5 đoạn thoại.

Mỗi đoạn thoại khoảng 1–3 câu ngắn.

Cấu trúc đề xuất:

Dialogue 01: Chào hỏi.

Dialogue 02: Hội thoại thể hiện tính cách.

Dialogue 03: Nhắc đến việc gặp gỡ một fan Mystic Messenger.

Dialogue 04: Lời chúc riêng.

Dialogue 05: Tạm biệt hoặc chuyển tiếp.

Tổng thời lượng mỗi nhân vật khoảng 20–30 giây nếu người dùng đọc hoặc nghe đầy đủ.

Không cần toàn bộ lời thoại đều có voice nếu chất lượng audio không đảm bảo.

## 8.6. Dialogue Presentation

- Tên nhân vật hiển thị rõ.
- Dialogue panel có nền bán trong suốt.
- Có thể sử dụng blur nhẹ phía sau.
- Border hoặc accent thay đổi theo màu nhân vật.
- Text xuất hiện bằng fade hoặc typing animation ngắn.
- Có nút phát lại voice.
- Có chỉ số đoạn thoại hiện tại, ví dụ 02/04.

Khi người dùng cuộn xuống, đoạn thoại tiếp theo xuất hiện.

Nếu người dùng cuộn ngược lên, có thể xem lại đoạn thoại trước đó.

## 8.7. Character Expression System

Mỗi nhân vật nên có từ 2–4 expression assets nếu tìm được hình ảnh phù hợp.

Ví dụ:

- Default.
- Happy.
- Surprised.
- Gentle.
- Serious.
- Embarrassed.

Mỗi đoạn thoại có thể liên kết với một biểu cảm.

Khi thay đổi biểu cảm:

- Sử dụng crossfade.
- Giữ nguyên kích thước và vị trí nhân vật.
- Không để nhân vật bị nhảy vị trí do ảnh có kích thước khác nhau.

Nếu chỉ có một sprite, website vẫn phải hoạt động bình thường.

## 8.8. Character Idle Animation

Các chuyển động nhẹ có thể sử dụng:

- Breathing animation.
- Gentle vertical movement.
- Subtle scale.
- Soft lighting movement.
- Shadow movement.

Không yêu cầu:

- Live2D.
- Lip-sync.
- 3D character.
- Facial tracking.

Nhân vật cần giữ được cảm giác tự nhiên, không chuyển động quá nhiều.

---

# 9. INDIVIDUAL CHARACTER ART DIRECTION

## 9.1. ZEN — ROMANTIC NIGHT

Theme: Romance, confidence, beauty.

Color palette:

- Burgundy: #713039
- Rose: #C77B85
- Dark wine: #301A25
- Silver white: #F1E8E8

Background:

- Sân khấu hoặc thành phố về đêm.
- Ánh trăng.
- Soft spotlight.
- Romantic atmosphere.

Decorations:

- Rose petals.
- Silver particles.
- Gentle light flare.
- Thin elegant borders.

Character animation:

- Fade in từ phía bên phải.
- Ánh sáng chiếu nhẹ phía sau.
- Cánh hoa chuyển động chậm.

Typography:

ZEN

Subtitle:

A little wish from me to you.

Dialogue direction:

- Tự tin.
- Lãng mạn.
- Hơi flirt.
- Khen ngợi người nhận.
- Chúc người nhận luôn tự tin và yêu thương bản thân.

Voice direction:

- Nam trẻ.
- Giọng sáng.
- Tự tin.
- Biểu cảm tự nhiên.
- Có sự dịu dàng trong lời chúc cuối.

## 9.2. YOOSUNG — LITTLE HAPPINESS

Theme: Friendship, happiness, optimism.

Color palette:

- Soft violet: #A59BC8
- Golden yellow: #E9C875
- Cream: #FFF1CF
- Dark purple: #393040

Background:

- Cozy gaming room.
- Không gian sáng và ấm áp.
- Những chi tiết liên quan đến gaming.

Decorations:

- Pixel stars.
- Small hearts.
- Game-inspired icons.
- Golden sparkles.

Character animation:

- Entrance nhẹ nhàng nhưng vui vẻ.
- Decorative stars xuất hiện theo lời thoại.
- Có thể thêm hiệu ứng pixel heart.

Typography:

YOOSUNG

Subtitle:

Let's make another happy memory.

Dialogue direction:

- Hào hứng khi gặp một MC khác.
- Vui vẻ.
- Đáng yêu.
- Chúc người nhận có nhiều bạn bè và kỷ niệm đẹp.
- Có thể nhắc nhẹ đến LOLOL.

Voice direction:

- Nam trẻ.
- Giọng sáng và mềm.
- Nhiều năng lượng.
- Tốc độ nói tự nhiên, hơi nhanh.

## 9.3. JAEHEE — A MOMENT OF PEACE

Theme: Comfort, friendship, thoughtfulness.

Color palette:

- Coffee brown: #765747
- Warm cream: #E9DDCC
- Caramel: #BC9573
- Dark espresso: #332722

Background:

- Cozy coffee shop.
- Cửa sổ có ánh sáng dịu.
- Sách và tách cà phê.

Decorations:

- Coffee steam.
- Paper textures.
- Book-inspired elements.
- Warm light particles.

Character animation:

- Fade in chậm.
- Background ánh sáng chuyển động nhẹ.
- Hơi nước từ tách cà phê.

Typography:

JAEHEE

Subtitle:

Take a little time for yourself.

Dialogue direction:

- Điềm tĩnh.
- Quan tâm.
- Chân thành.
- Nhắc người nhận nghỉ ngơi và chăm sóc bản thân.
- Chúc người nhận tìm được niềm vui trong những điều nhỏ bé.

Voice direction:

- Nữ trưởng thành.
- Ấm áp.
- Điềm tĩnh.
- Phát âm rõ ràng.

## 9.4. JUMIN — QUIET ELEGANCE

Theme: Elegance, sincerity, stability.

Color palette:

- Deep charcoal: #23232D
- Muted purple: #55475F
- Champagne gold: #C5A36C
- Ivory: #EDE5DA

Background:

- Penthouse.
- City skyline.
- Night atmosphere.
- Elegant interior.

Decorations:

- Golden lines.
- Glass reflections.
- Minimal geometric details.
- Elizabeth 3rd-inspired cat silhouette.

Character animation:

- Entrance chậm và tinh tế.
- Typography xuất hiện với chuyển động tối giản.
- Ánh sáng thành phố chuyển động nhẹ.

Typography:

JUMIN

Subtitle:

Some things are worth treasuring.

Dialogue direction:

- Lịch thiệp.
- Chân thành.
- Hơi trang trọng.
- Có thể có một câu hài hước vô tình liên quan đến Elizabeth 3rd.
- Chúc người nhận có một cuộc sống bình yên và đủ đầy.

Voice direction:

- Nam trưởng thành.
- Giọng trầm.
- Tốc độ chậm.
- Điềm tĩnh.
- Lịch thiệp.

## 9.5. 707 — SECRET TRANSMISSION

Theme: Humour, surprise, connection.

Color palette:

- Dark red: #A52E36
- Orange: #F09A45
- Terminal black: #16181D
- Warm yellow: #F6D365

Background:

- Hacker room.
- Retro computer interface.
- Terminal-inspired graphics.
- Dark technology atmosphere.

Decorations:

- Pixel hearts.
- Terminal text.
- Code-inspired patterns.
- Glitch particles.
- Stars.

Character animation:

- Glitch entrance ngắn.
- Một số UI element thay đổi tạm thời.
- Pixel heart xuất hiện theo lời thoại.

Special interaction:

707 có thể giả vờ hack website trong khoảng 0.5–1 giây.

Ví dụ:

INCOMING TRANSMISSION...

SYSTEM OVERRIDE

GOD SEVEN HAS ENTERED THE CHAT

Sau đó giao diện trở lại bình thường.

Đây chỉ là hiệu ứng visual, không phải mini game hoặc nhiệm vụ.

Typography:

707 / LUCIE L

Subtitle:

Connection successfully established.

Dialogue direction:

- Tinh nghịch.
- Phá vỡ bức tường thứ tư.
- Trêu người nhận.
- Có thể nhắc đến Honey Buddha Chips hoặc space station.
- Kết thúc bằng một lời chúc chân thành hơn, tạo sự tương phản với phần mở đầu.

Voice direction:

- Nam trẻ.
- Nhiều năng lượng.
- Linh hoạt.
- Có thể thay đổi tốc độ và cảm xúc.
- Dịu xuống ở đoạn thoại cuối.

## 9.6. V — A BEAUTIFUL MEMORY

Theme: Art, memories, appreciation.

Color palette:

- Muted teal: #729B9D
- Misty blue: #A9C4CB
- Warm cream: #E9DDCC
- Deep blue: #304653

Background:

- Photography gallery.
- Soft natural lighting.
- Khung cửa sổ hoặc không gian nghệ thuật.

Decorations:

- Film frames.
- Camera focus marks.
- Light leaks.
- Soft dust particles.

Character animation:

- Fade in như một bức ảnh đang hiện rõ.
- Background chuyển từ blur nhẹ sang rõ nét.
- Light leak chuyển động chậm.

Typography:

V

Subtitle:

Every moment holds a little beauty.

Dialogue direction:

- Nhẹ nhàng.
- Sâu lắng.
- Trân trọng những khoảnh khắc đẹp.
- Khuyến khích người nhận lưu giữ những kỷ niệm đáng quý.
- Không khai thác nội dung quá buồn hoặc nặng nề.

Voice direction:

- Nam trưởng thành.
- Nhẹ nhàng.
- Chậm rãi.
- Có chiều sâu nhưng không quá bi thương.

## 9.7. SAERAN — A NEW BEGINNING

Theme: Healing, peace, hope.

Color palette:

- Dusty pink: #D6A8B5
- Soft lavender: #B8A9CF
- Flower white: #F5EEE9
- Muted green: #8FA99A

Background:

- Flower garden.
- Soft sunrise.
- Open sky.
- Peaceful atmosphere.

Decorations:

- Flower petals.
- Butterflies.
- Soft clouds.
- Gentle sunlight.

Character animation:

- Fade in nhẹ nhàng.
- Hoa xuất hiện dần.
- Ánh sáng tăng nhẹ ở đoạn thoại cuối.

Typography:

SAERAN

Subtitle:

May tomorrow be a little kinder.

Dialogue direction:

- Dịu dàng.
- Hơi ngượng ngùng.
- Chân thành.
- Chúc người nhận có những ngày bình yên.
- Mang đến cảm giác hy vọng và một khởi đầu mới.

Voice direction:

- Nam trẻ.
- Mềm mại.
- Nhẹ nhàng.
- Có chút ngập ngừng tự nhiên.

Phiên bản tính cách và ngoại hình của Saeran cần được thống nhất trước khi viết lời thoại chính thức.

---

# 10. SECTION 09 — A LETTER TO YOU

## 10.1. Mục đích

Đây là phần cảm xúc quan trọng nhất của website.

Sau khi gặp cả bảy nhân vật, người nhận sẽ nhận được một bức thư từ chính người tạo website.

Bức thư không được viết dưới danh nghĩa ban tổ chức, RFA chính thức hoặc nhà phát hành Mystic Messenger.

## 10.2. Visual Design

Background chuyển dần từ không gian của Saeran sang màu giấy vintage.

Các yếu tố chính:

- Vintage envelope.
- Wax seal.
- Cream paper.
- Handwritten heading.
- Decorative flowers.
- Personal signature.
- Event date.

## 10.3. Interaction

Khi người dùng cuộn đến section:

- Một phong bì xuất hiện.
- Phong bì nằm ở trung tâm màn hình.
- Có dòng chữ “A little letter from your secret gifter.”
- Người dùng chạm vào phong bì.
- Wax seal mở.
- Lá thư xuất hiện.

Có thể mở thư trực tiếp bằng một nút thay thế nếu animation không hoạt động.

Không bắt buộc sử dụng typing animation cho toàn bộ lá thư.

## 10.4. Letter Content Direction

Nội dung nên bao gồm:

- Lời chào dành cho người nhận chưa từng quen biết.
- Giới thiệu rằng đây là món quà được chuẩn bị cho hoạt động trao đổi quà.
- Chia sẻ lý do lựa chọn làm website.
- Sự trân trọng đối với Mystic Messenger và cộng đồng fan.
- Niềm vui khi có thể gặp một người có chung sở thích.
- Lời chúc dành cho người nhận.
- Một lời cảm ơn vì đã dành thời gian mở món quà.

Tone:

- Chân thành.
- Tự nhiên.
- Ấm áp.
- Không quá sến.
- Không giả định mối quan hệ thân thiết với người nhận.

---

# 11. SECTION 10 — THE FINAL MEMORY

## 11.1. Mục đích

Tạo một ending có cảm giác trọn vẹn, giống màn hình kết thúc của một visual novel.

## 11.2. Visual Design

- Background cinematic.
- Hình ảnh tập thể của bảy nhân vật nếu có asset phù hợp.
- Hoặc composition ghép từ các character sprite.
- Seven hearts.
- Soft golden glow.
- Project title.
- Event date.
- Closing message.

## 11.3. Suggested Content

Seven Hearts. One Little Gift.

“Thank you for being part of this little story.”

From one MC to another.

13.12.2026

## 11.4. Interaction

Các nút tùy chọn:

- Meet Them Again: quay lại character navigation.
- Read the Letter Again: quay lại bức thư.
- Back to the Beginning: quay lại màn hình đầu.

Không cần hệ thống phần thưởng hoặc downloadable gift trong phiên bản đầu tiên.

## 11.5. Credits

Hiển thị credits nhỏ ở cuối website:

- Website design and development.
- Writing.
- Artwork sources.
- Music sources.
- Voice information.
- Asset licenses nếu có.

Fan project disclaimer:

“This is an unofficial, non-commercial fan project inspired by Mystic Messenger. It is not affiliated with or endorsed by Cheritz.”

Nếu sử dụng AI-generated voice, ghi rõ đây là giọng tổng hợp không chính thức.

---

# 12. SCROLL ANIMATION SYSTEM

## 12.1. Recommended Technology

- GSAP.
- GSAP ScrollTrigger.
- CSS Transitions.
- CSS Keyframes.
- Intersection Observer.

Không cần sử dụng nhiều animation library cùng lúc.

GSAP và ScrollTrigger được sử dụng cho các animation phức tạp liên quan đến tiến trình cuộn.

CSS được sử dụng cho idle animation, hover và transition đơn giản.

## 12.2. Animation Types

| Animation | Purpose |
|---|---|
| Fade In | Xuất hiện nội dung |
| Slide In | Nhân vật xuất hiện |
| Crossfade | Thay đổi biểu cảm |
| Parallax | Tạo chiều sâu |
| Sticky/Pin | Giữ nhân vật trong section |
| Text Reveal | Hiển thị lời thoại |
| Background Transition | Chuyển không gian |
| Floating Animation | Trang trí |
| Glitch | Hiệu ứng riêng của 707 |
| Envelope Opening | Mở thư |
| Final Reveal | Ending |

## 12.3. Scroll Behavior

- Sử dụng native scrolling.
- Không thay thế thao tác cuộn mặc định của trình duyệt.
- Không bắt buộc scroll snapping.
- Không ép người dùng cuộn theo tốc độ cố định.
- Không khóa người dùng trong animation.
- Có thể cuộn nhanh qua các section.
- Có thể cuộn ngược lại.
- Character navigation phải hoạt động ổn định.

## 12.4. Section Height

Chiều cao section phụ thuộc vào số lượng lời thoại.

Giá trị thử nghiệm:

- Invitation: 100svh.
- Chatroom: 100–150svh.
- Character section: 150–250svh.
- Personal letter: chiều cao tự nhiên theo nội dung.
- Ending: khoảng 100svh.

Các giá trị này không phải yêu cầu cố định. Cần điều chỉnh sau khi test thực tế trên mobile.

Tránh tạo một website quá dài chỉ để hiển thị animation.

## 12.5. Animation Performance

Ưu tiên animation bằng:

- transform.
- opacity.

Hạn chế animation liên tục các thuộc tính gây layout recalculation.

Hạn chế:

- Blur quá lớn.
- Nhiều particle cùng lúc.
- Video background dung lượng lớn.
- Canvas effect không cần thiết.
- Animation chạy khi section nằm ngoài viewport.

## 12.6. Reduced Motion

Nếu thiết bị bật prefers-reduced-motion:

- Tắt parallax.
- Tắt glitch mạnh.
- Giảm hoặc tắt particle animation.
- Giảm thời lượng transition.
- Hiển thị đầy đủ lời thoại.
- Giữ nguyên khả năng điều hướng.

---

# 13. AUDIO AND VOICE SYSTEM

## 13.1. Audio Categories

Website có ba loại âm thanh:

1. Background music.
2. Sound effects.
3. Character voice lines.

## 13.2. Background Music

Phong cách:

- Soft piano.
- Romantic instrumental.
- Nostalgic.
- Warm ambient.

Phiên bản đầu tiên chỉ cần một bản nhạc nền xuyên suốt.

Không cần tạo bảy bản nhạc riêng cho bảy nhân vật.

Có thể bổ sung các environmental sound nhẹ nếu cần.

Nhạc phải là nhạc được phép sử dụng hoặc nhạc tự tạo.

## 13.3. Sound Effects

Suggested assets:

- notification.mp3
- message-pop.mp3
- transition.mp3
- envelope-open.mp3
- glitch.mp3
- final-reveal.mp3

Sound effects cần ngắn, nhẹ và không gây giật mình.

## 13.4. Character Voice Concept

Mục tiêu mong muốn:

Mỗi nhân vật có thể đọc những câu thoại được viết riêng cho website bằng tiếng Hàn.

Người nhận đọc subtitle tiếng Việt trong khi nghe voice.

Voice không được tạo realtime.

Toàn bộ voice được tạo trước, xuất thành file audio và lưu trong project.

Website không gọi AI API khi người dùng truy cập.

## 13.5. Voice Production Options

Option A — AI Voice Design

Sử dụng công cụ TTS có khả năng tạo giọng mới hoặc lựa chọn giọng có sẵn phù hợp với từng nhân vật.

Ví dụ:

- ElevenLabs.
- Qwen3-TTS.
- Edge TTS.

Ưu điểm:

- Có thể tạo lời thoại tùy chỉnh.
- Không cần tích hợp API vào website.
- Có thể tạo nhiều phong cách giọng khác nhau.

Hạn chế:

- Có thể không giống giọng nhân vật gốc.
- Cần kiểm tra khả năng phát âm tiếng Hàn.
- Chất lượng và chi phí phụ thuộc vào công cụ.

Option B — Local Voice Generation

Thử nghiệm các model mã nguồn mở chạy local.

Ví dụ:

- Qwen3-TTS.
- GPT-SoVITS.

Ưu điểm:

- Không mất phí theo từng lượt tạo audio nếu chạy local.
- Có khả năng tùy chỉnh.

Hạn chế:

- Cần cài đặt môi trường.
- Phụ thuộc cấu hình máy tính.
- Có thể mất nhiều thời gian thử nghiệm.

Chỉ sử dụng voice cloning với dữ liệu giọng nói được phép sử dụng và có sự đồng ý phù hợp.

Option C — Fan Voice Acting

Sử dụng bản thu lời thoại từ người tình nguyện hoặc người có khả năng lồng tiếng.

Option D — Text-only Experience

Nếu không tìm được voice đủ chất lượng:

- Giữ dialogue text.
- Sử dụng background music.
- Sử dụng notification và text reveal sound.
- Giữ toàn bộ animation và expression.

Website vẫn phải hoàn chỉnh khi không có voice.

## 13.6. Voice Testing Process

Trước khi sản xuất toàn bộ audio:

1. Chọn một nhân vật để thử nghiệm.
2. Viết ba đoạn thoại có cảm xúc khác nhau.
3. Dịch sang tiếng Hàn.
4. Kiểm tra bản dịch.
5. Tạo thử bằng các công cụ TTS.
6. So sánh phát âm, cảm xúc và độ tự nhiên.
7. Đánh giá thời gian và chi phí.
8. Quyết định có triển khai cho cả bảy nhân vật hay không.

Recommended test character: 707.

Lý do: Có nhiều sắc thái cảm xúc, từ vui vẻ, tinh nghịch đến chân thành.

## 13.7. Voice File Structure

assets/audio/voice/zen/01.mp3

assets/audio/voice/zen/02.mp3

assets/audio/voice/yoosung/01.mp3

assets/audio/voice/jaehee/01.mp3

assets/audio/voice/jumin/01.mp3

assets/audio/voice/seven/01.mp3

assets/audio/voice/v/01.mp3

assets/audio/voice/saeran/01.mp3

Mỗi đoạn thoại tương ứng với một file audio riêng.

## 13.8. Voice Playback Logic

Nếu người dùng đã bật voice:

- Voice phát khi đoạn thoại mới trở thành active.
- Chỉ một voice được phát tại một thời điểm.
- Voice cũ dừng khi chuyển sang đoạn thoại hoặc nhân vật khác.
- Background music tự giảm âm lượng khi voice phát.
- Background music trở lại âm lượng bình thường khi voice kết thúc.
- Có nút replay cho từng đoạn thoại.
- Không tự động phát lặp lại liên tục khi người dùng cuộn lên xuống gần một trigger.

Nếu người dùng cuộn nhanh qua nhiều đoạn thoại, không xếp hàng phát tất cả voice đã bỏ qua.

Nếu browser chặn autoplay, hiển thị nút Play Voice.

## 13.9. Audio Volume

Giá trị tham khảo:

- Background music: 20–30%.
- Voice: 80–100%.
- Sound effects: 15–30%.
- Background music khi voice đang phát: 5–10%.

Cần điều chỉnh sau khi cân bằng âm lượng thực tế của các file.

---

# 14. CHARACTER ASSET MANAGEMENT

## 14.1. Character Sprite Requirements

- Transparent background.
- PNG hoặc WebP.
- Chất lượng hình ảnh đủ tốt.
- Không có watermark.
- Không bị cắt mất các phần quan trọng.
- Tỷ lệ hình ảnh tương đối đồng nhất.
- Có quyền sử dụng phù hợp.

Ưu tiên sprite có thể hiển thị từ đầu đến thắt lưng hoặc đầu gối.

Không bắt buộc phải có full-body sprite.

## 14.2. Expression Naming

Ví dụ:

zen-default.webp

zen-happy.webp

zen-gentle.webp

zen-surprised.webp

Áp dụng quy tắc tương tự cho các nhân vật khác.

## 14.3. Image Preparation

- Tách nền nếu asset chưa có nền trong suốt.
- Loại bỏ viền thừa.
- Căn chỉnh vị trí đầu và thân nhân vật.
- Đồng nhất canvas size giữa các expression của cùng nhân vật.
- Nén ảnh trước khi đưa vào website.
- Kiểm tra ảnh trên cả nền sáng và nền tối.

## 14.4. Background Assets

Mỗi nhân vật có một background riêng.

Suggested filenames:

- bg-intro.webp
- bg-chatroom.webp
- bg-zen.webp
- bg-yoosung.webp
- bg-jaehee.webp
- bg-jumin.webp
- bg-seven.webp
- bg-v.webp
- bg-saeran.webp
- bg-letter.webp
- bg-final.webp

Background có thể kết hợp ảnh, CSS gradient và decorative elements.

Không cần mọi background đều là một hình ảnh phức tạp.

## 14.5. Asset Tracking

Tạo một file ASSETS.md để ghi nhận:

- Filename.
- Asset type.
- Character.
- Original source.
- Creator.
- License hoặc permission.
- Modification.
- Credit requirement.

Không đưa asset chưa xác định được quyền sử dụng vào bản public release.

---

# 15. TECHNICAL ARCHITECTURE

## 15.1. Recommended Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Build tool | Vite |
| Animation | GSAP + ScrollTrigger |
| Layout | CSS Grid, Flexbox |
| Audio | HTML Audio API |
| Scroll detection | ScrollTrigger, Intersection Observer |
| Preferences | localStorage |
| Content | JSON |
| Hosting | GitHub Pages |
| Version control | GitHub |
| QR Code | Static QR code |

Không cần backend.

Không cần database.

Không cần authentication.

Không cần AI API runtime.

React có thể được sử dụng nếu prototype hiện tại đã dùng React, nhưng không bắt buộc phải chuyển framework.

Ưu tiên tái sử dụng code và asset đang có nếu phù hợp với concept mới.

## 15.2. Project Structure

    rfa-little-gift/
        index.html
        package.json
        vite.config.js
        README.md
        PLAN.md
        ASSETS.md
        TESTING.md

        src/
            main.js

            styles/
                global.css
                typography.css
                layout.css
                components.css
                characters.css
                animations.css
                responsive.css

            scripts/
                app.js
                intro.js
                chatroom.js
                scroll-manager.js
                character-manager.js
                dialogue-manager.js
                audio-manager.js
                navigation.js
                letter.js
                preferences.js

            data/
                characters.json
                chatroom.json
                letter.json
                settings.json

        public/
            assets/
                characters/
                    zen/
                    yoosung/
                    jaehee/
                    jumin/
                    seven/
                    v/
                    saeran/

                backgrounds/

                decorations/

                audio/
                    bgm/
                    sfx/
                    voice/

                fonts/

        references/
            ui/
            characters/
            backgrounds/
            typography/

Cấu trúc có thể thay đổi tùy theo codebase hiện tại.

## 15.3. Data-driven Character System

Không hardcode toàn bộ lời thoại và asset trực tiếp trong HTML.

Mỗi nhân vật được định nghĩa trong characters.json.

Suggested fields:

- id
- name
- subtitle
- order
- theme
- primaryColor
- secondaryColor
- textColor
- background
- defaultSprite
- expressions
- decorations
- entranceAnimation
- exitAnimation
- dialogues

Mỗi dialogue gồm:

- id
- textVi
- textKo
- expression
- voiceUrl
- animation
- durationHint

Ví dụ:

    {
      "id": "zen",
      "name": "Zen",
      "subtitle": "A little wish from me to you",
      "order": 1,
      "theme": {
        "primaryColor": "#713039",
        "secondaryColor": "#C77B85",
        "textColor": "#F5EEE9"
      },
      "background": "assets/backgrounds/bg-zen.webp",
      "defaultSprite": "assets/characters/zen/default.webp",
      "dialogues": [
        {
          "id": "zen-01",
          "textVi": "Hôm nay cậu có vui không?",
          "textKo": null,
          "expression": "default",
          "voiceUrl": null,
          "animation": "fade"
        },
        {
          "id": "zen-02",
          "textVi": "Hy vọng hôm nay sẽ trở thành một kỷ niệm thật đẹp của cậu.",
          "textKo": null,
          "expression": "gentle",
          "voiceUrl": null,
          "animation": "fade"
        }
      ]
    }

Nội dung trên chỉ là dữ liệu mẫu.

Nếu voiceUrl là null, nút Play Voice được ẩn hoặc vô hiệu hóa.

Nếu expression asset không tồn tại, sử dụng defaultSprite.

## 15.4. State Management

Suggested application state:

- hasOpenedGift
- currentSection
- currentCharacter
- currentDialogue
- visitedCharacters
- soundEnabled
- musicEnabled
- voiceEnabled
- musicVolume
- voiceVolume
- reducedMotion
- letterOpened

Không cần lưu thông tin cá nhân.

Không cần lưu tiến trình xem bắt buộc.

Khi người dùng mở lại website, có thể bắt đầu từ invitation và giữ nguyên audio preferences.

## 15.5. Component Reusability

Tạo reusable components:

- CharacterSection.
- CharacterSprite.
- DialoguePanel.
- AudioControl.
- CharacterNavigation.
- ProgressIndicator.
- ChatMessage.
- DecorativeLayer.
- LetterEnvelope.

Tất cả bảy nhân vật sử dụng chung CharacterSection component.

Sự khác biệt nằm ở data, theme và animation configuration.

---

# 16. RESPONSIVE DESIGN

## 16.1. Breakpoints

| Device | Width |
|---|---|
| Small Mobile | 320–374px |
| Standard Mobile | 375–430px |
| Large Mobile | 431–767px |
| Tablet | 768–1023px |
| Desktop | 1024–1439px |
| Large Desktop | 1440px+ |

## 16.2. Desktop Experience

- Full-screen cinematic sections.
- Character sprite ở phía bên phải.
- Dialogue ở phía bên trái.
- Large character typography.
- Multiple parallax layers.
- Vertical character progress.
- Persistent audio control.

Character sprite có thể chiếm khoảng 45–55% chiều rộng màn hình.

Không giới hạn toàn bộ website trong một card nhỏ ở trung tâm.

## 16.3. Mobile Experience

Mobile là thiết bị ưu tiên vì người nhận có thể mở website trực tiếp tại event.

Yêu cầu:

- Character sprite nằm phía trên hoặc lệch phải.
- Dialogue panel nằm phía dưới.
- Text không che mặt nhân vật.
- Touch target tối thiểu khoảng 44px.
- Font body khoảng 16px trở lên.
- Không horizontal overflow.
- Hỗ trợ safe-area inset.
- Không phụ thuộc hover.
- Không sử dụng particle quá nhiều.
- Hạn chế animation pin phức tạp.

Sử dụng svh hoặc dvh phù hợp thay vì chỉ dựa vào 100vh.

## 16.4. Tablet Experience

- Có thể sử dụng layout hai cột.
- Character sprite lớn hơn mobile.
- Dialogue có nhiều khoảng trống hơn.
- Kiểm tra cả portrait và landscape.

## 16.5. Responsive Animation

Desktop:

Full animation experience.

Mobile:

Simplified animation experience.

Reduced motion:

Minimal animation experience.

Nội dung và chức năng phải giống nhau trên mọi thiết bị.

---

# 17. PERFORMANCE OPTIMIZATION

## 17.1. Initial Loading

Không tải toàn bộ character sprite, background và voice cùng lúc.

Ưu tiên tải:

- Invitation assets.
- Global CSS.
- Main JavaScript.
- Essential fonts.
- Chatroom avatars.

Preload character assets đầu tiên sau khi người dùng mở invitation.

Lazy-load các character section phía sau.

## 17.2. Image Optimization

- Sử dụng WebP khi phù hợp.
- Giữ PNG nếu cần bảo toàn chất lượng hoặc transparency.
- Resize ảnh theo kích thước hiển thị thực tế.
- Không sử dụng ảnh 4K nếu không cần.
- Có fallback nếu ảnh không tải được.

## 17.3. Audio Optimization

- Sử dụng MP3 hoặc format được hỗ trợ rộng rãi.
- Nén voice phù hợp với lời nói.
- Không preload toàn bộ audio.
- Chỉ tải voice khi section sắp xuất hiện.
- Background music có thể được tải sau tương tác đầu tiên.

## 17.4. Performance Targets

Mục tiêu tham khảo:

- Invitation có thể tương tác trong khoảng 3 giây trên kết nối mobile tốt.
- Initial payload cố gắng dưới 2 MB.
- Tổng asset website cố gắng dưới 20–30 MB.
- Animation mượt trên điện thoại phổ thông.
- Không có layout shift đáng kể.
- Không có lỗi JavaScript làm gián đoạn trải nghiệm.

Các mục tiêu dung lượng cần được kiểm tra sau khi có đầy đủ asset thực tế.

---

# 18. ACCESSIBILITY AND FALLBACK

- Website có thể sử dụng bằng bàn phím.
- Có visible focus state.
- Có alt text phù hợp.
- Dialogue có độ tương phản tốt.
- Không truyền tải thông tin chỉ bằng màu sắc.
- Không sử dụng flashing animation mạnh.
- Có thể tắt toàn bộ âm thanh.
- Có thể bỏ qua chat animation.
- Có thể mở thư mà không cần animation.
- Có thể truy cập trực tiếp từng nhân vật.
- Không yêu cầu nghe voice để hiểu nội dung.
- Hỗ trợ prefers-reduced-motion.
- Nếu JavaScript hoặc animation library gặp lỗi, ưu tiên hiển thị nội dung tĩnh.

---

# 19. DEPLOYMENT

## 19.1. Hosting

Sử dụng GitHub Pages.

Website được build thành static files.

Nếu sử dụng Vite, cấu hình base path phù hợp với tên repository.

Tất cả asset path phải hoạt động sau khi deploy.

Không sử dụng absolute path trỏ sai về domain root.

## 19.2. QR Code

Sau khi deploy:

- Tạo QR code từ URL chính thức.
- Sử dụng static QR code.
- Không phụ thuộc dịch vụ dynamic QR trả phí.
- Kiểm tra bằng nhiều điện thoại.
- Kiểm tra bằng mobile data.
- In URL ngắn bên dưới QR code để dự phòng.

## 19.3. Privacy

GitHub Pages là website public.

Không lưu thông tin cá nhân của người nhận.

Không yêu cầu đăng nhập.

Không tích hợp tracking hoặc analytics nếu không cần.

Không coi QR code hoặc URL khó đoán là cơ chế bảo mật.

## 19.4. Long-term Maintenance

Website cần có khả năng hoạt động sau event mà không cần duy trì subscription.

Các file audio, hình ảnh và nội dung được lưu trực tiếp trong repository hoặc static hosting phù hợp.

Không phụ thuộc vào API key hoặc dịch vụ tạo voice tại runtime.

---

# 20. TESTING CHECKLIST

## 20.1. Functional Testing

- [ ] Invitation hiển thị đúng.
- [ ] Open Your Gift hoạt động.
- [ ] Audio preference hoạt động.
- [ ] Chatroom hiển thị đầy đủ.
- [ ] Skip Animation hoạt động.
- [ ] Cả bảy character section xuất hiện.
- [ ] Dialogue hiển thị đúng thứ tự.
- [ ] Character expression thay đổi đúng.
- [ ] Character navigation hoạt động.
- [ ] Scroll progress hoạt động.
- [ ] Voice playback hoạt động nếu có.
- [ ] Voice cũ dừng khi chuyển nhân vật.
- [ ] Background music giảm khi voice phát.
- [ ] Mute/unmute hoạt động.
- [ ] Envelope opening hoạt động.
- [ ] Letter hiển thị đầy đủ.
- [ ] Ending hiển thị đúng.
- [ ] Replay hoạt động.

## 20.2. Visual Testing

- [ ] Typography hỗ trợ tiếng Việt.
- [ ] Không có lỗi dấu tiếng Việt.
- [ ] Character sprite không bị méo.
- [ ] Character sprite không có viền nền thừa.
- [ ] Expression không bị nhảy vị trí.
- [ ] Dialogue không che mặt nhân vật.
- [ ] Background transition mượt.
- [ ] Không có khoảng trắng bất thường giữa section.
- [ ] Animation không quá nhanh hoặc quá chậm.
- [ ] Mỗi nhân vật có visual identity riêng.
- [ ] Toàn bộ website vẫn có sự nhất quán.

## 20.3. Device Testing

- [ ] iPhone Safari.
- [ ] Android Chrome.
- [ ] iPad Safari.
- [ ] Desktop Chrome.
- [ ] Desktop Edge.
- [ ] Mobile portrait.
- [ ] Mobile landscape.
- [ ] Small mobile screen.
- [ ] Reduced-motion mode.
- [ ] Slow internet connection.

## 20.4. Event Testing

- [ ] QR code scan thành công.
- [ ] Website truy cập không cần đăng nhập.
- [ ] Website hoạt động bằng mobile data.
- [ ] Audio không tự phát ngoài ý muốn.
- [ ] Không có broken asset.
- [ ] Người nhận có thể hiểu cách sử dụng mà không cần hướng dẫn.
- [ ] Có thể xem toàn bộ website khi tắt âm thanh.
- [ ] Website đã có bản backup.
- [ ] Credits và disclaimer đầy đủ.

---

# 21. DEVELOPMENT ROADMAP

Deadline: 13/12/2026.

Internal release deadline: 11/12/2026.

## Phase 01 — Concept and Asset Preparation

28–29/11/2026

Tasks:

- Chốt concept.
- Chốt website structure.
- Chốt visual direction.
- Tạo moodboard.
- Tìm character sprite.
- Tìm background references.
- Xác định expression assets.
- Viết bản nháp lời thoại.

Deliverable:

Project plan và asset inventory.

## Phase 02 — Visual Prototype

30/11–02/12/2026

Tasks:

- Xây dựng invitation.
- Xây dựng một character section hoàn chỉnh.
- Thử sticky character.
- Thử scroll reveal.
- Thử background transition.
- Thử typography.
- Hoàn thiện mobile layout.
- Thử character expression.

Recommended prototype character: 707 hoặc Zen.

Deliverable:

Một character section hoàn chỉnh có thể sử dụng làm template cho các nhân vật còn lại.

Không triển khai đồng loạt bảy nhân vật trước khi chốt được visual prototype.

## Phase 03 — Full Website Implementation

03–05/12/2026

Tasks:

- Xây dựng RFA chatroom.
- Hoàn thiện reusable character component.
- Thêm đủ bảy nhân vật.
- Thêm background riêng.
- Thêm dialogue data.
- Xây dựng navigation.
- Xây dựng progress indicator.
- Xây dựng letter section.
- Xây dựng ending.

Deliverable:

Website hoàn chỉnh về nội dung và chức năng cơ bản.

## Phase 04 — Voice and Audio Experiment

06–07/12/2026

Tasks:

- Hoàn thiện lời thoại.
- Dịch lời thoại sang tiếng Hàn nếu sử dụng voice tiếng Hàn.
- Thử nghiệm công cụ TTS.
- Đánh giá chất lượng voice.
- Quyết định có triển khai voice cho cả bảy nhân vật không.
- Tạo background music và sound effects hoặc chuẩn bị asset được phép sử dụng.
- Tích hợp audio manager.

Deliverable:

Audio experience hoàn chỉnh hoặc phiên bản text-only có nhạc nền và sound effects.

Voice không được trở thành blocker của project.

## Phase 05 — Visual Polish

08–09/12/2026

Tasks:

- Tinh chỉnh animation.
- Tinh chỉnh typography.
- Tinh chỉnh spacing.
- Tinh chỉnh character entrance.
- Tinh chỉnh character transition.
- Hoàn thiện decorative elements.
- Cân bằng âm lượng.
- Kiểm tra trải nghiệm cảm xúc tổng thể.

Deliverable:

Release candidate.

## Phase 06 — Testing and Deployment

10–11/12/2026

Tasks:

- Test mobile.
- Test desktop.
- Test Safari.
- Fix responsive issues.
- Optimize images.
- Optimize audio.
- Deploy GitHub Pages.
- Kiểm tra toàn bộ asset path.
- Kiểm tra website bằng mobile data.
- Hoàn thiện credits.

Deliverable:

Production website.

## Phase 07 — Gift Preparation

12/12/2026

Tasks:

- Tạo QR code.
- Thiết kế hoặc in invitation card.
- Chuẩn bị phong bì vật lý nếu cần.
- Scan QR code lần cuối.
- Backup project.
- Freeze website content.

Deliverable:

Món quà hoàn chỉnh, sẵn sàng mang đến event.

---

# 22. FEATURE PRIORITY

## P0 — Must Have

- Invitation.
- RFA chatroom.
- Seven character sections.
- Seven character sprites.
- Original character dialogues.
- Scroll-based navigation.
- Sticky character layout.
- Character-specific backgrounds.
- Smooth transitions.
- Personal letter.
- Ending.
- Responsive design.
- GitHub Pages deployment.
- QR code.

## P1 — Should Have

- Background music.
- Sound effects.
- Character navigation.
- Character progress indicator.
- Parallax effects.
- Character expression changes.
- Envelope opening animation.
- Audio preferences.
- Reduced-motion support.

## P2 — Nice to Have

- Korean character voice.
- Advanced character idle animation.
- Dynamic lighting.
- Character-specific environmental effects.
- 707 glitch sequence.
- Additional easter eggs.
- More elaborate ending composition.

## Out of Scope

- Mini game.
- Quests.
- Rewards.
- Route system.
- AI chatbot.
- User accounts.
- Database.
- Backend.
- Realtime voice generation.
- Live2D.
- Lip-sync.
- Character selection requirement.
- Gift exchange management.
- Event registration.

---

# 23. DEVELOPMENT RULES FOR AI CODING ASSISTANT

1. Đọc toàn bộ PLAN.md trước khi triển khai.

2. Kiểm tra codebase hiện tại trước khi thay đổi kiến trúc.

3. Không tự động xóa prototype hoặc asset đang có.

4. Tái sử dụng những component phù hợp.

5. Không tự ý bổ sung mini game, nhiệm vụ hoặc các tính năng ngoài scope.

6. Ưu tiên chất lượng UI/UX hơn số lượng tính năng.

7. Không thiết kế website giống dashboard hoặc SaaS landing page.

8. Không sử dụng cùng một card layout cho toàn bộ section.

9. Không hardcode toàn bộ nội dung hội thoại vào HTML.

10. Sử dụng reusable character component và data-driven configuration.

11. Không yêu cầu API key tại runtime.

12. Không tích hợp backend nếu chưa có yêu cầu.

13. Luôn có fallback khi asset hoặc voice bị thiếu.

14. Không tự ý tạo lời thoại chính thức hoặc giả định nội dung thư cá nhân khi chưa được duyệt.

15. Không sử dụng asset chưa được cung cấp hoặc chưa xác định nguồn như thể đó là asset chính thức.

16. Hoàn thiện một character section trước khi nhân rộng.

17. Sau mỗi phase, kiểm tra responsive và các chức năng đã triển khai.

18. Không sử dụng animation làm cản trở việc đọc nội dung.

19. Giữ code có cấu trúc rõ ràng, dễ chỉnh sửa.

20. Cập nhật README.md và TESTING.md khi có thay đổi quan trọng.

21. Báo cáo rõ các quyết định kỹ thuật, blocker và những phần đang sử dụng placeholder.

22. Không coi voice cloning là điều kiện bắt buộc để hoàn thành website.

---

# 24. DEFINITION OF DONE

Project được xem là hoàn thành khi:

- Người nhận có thể scan QR code và truy cập website.
- Người nhận có thể mở món quà mà không cần hướng dẫn.
- Cả bảy nhân vật đều có không gian riêng.
- Mỗi nhân vật có lời thoại và lời chúc riêng.
- Nhân vật xuất hiện tự nhiên khi cuộn.
- UI/UX nổi bật và nhất quán.
- Website hoạt động tốt trên điện thoại.
- Người dùng có thể kiểm soát âm thanh.
- Website vẫn hoàn chỉnh khi không có voice.
- Người nhận có thể đọc bức thư cuối.
- Ending tạo cảm giác trọn vẹn.
- Website không cần server riêng hoặc API trả phí để duy trì.
- Không còn lỗi nghiêm trọng ảnh hưởng đến trải nghiệm.

---

# 25. FINAL DESIGN PRINCIPLE

This website is not a game.

It is not an event platform.

It is not a character encyclopedia.

It is a little encounter with seven familiar characters, followed by a sincere message from someone who shares the same love for Mystic Messenger.

The recipient may be a stranger.

The gift should not feel like one.

Seven hearts.

One little gift.

A memory worth keeping.

13.12.2026.