# Lời nhắn của 7 nhân vật (nháp)

Nháp chờ duyệt — chủ dự án sửa trực tiếp; khi chốt sẽ chép vào HTML.

> **28/11 (bản 18):** cả 7 lời nhắn đã viết lại theo tiền đề chủ dự án chốt: người đọc là **người lạ vừa bước vào phòng chat RFA**, không phải "thêm một MC"; không còn chữ "MC" trong thư. Mỗi mục có phần phân tích tính cách. Bản trong trang đã thay bằng bản này.

Quy ước trong file:
- Từ 28/11 (chủ dự án chốt), lời nhắn viết bản gốc tiếng Anh trước, bản dịch tiếng Việt ở dưới (prompt D1, §6.2). Cả 7 nhân vật đã có đủ hai bản (Jumin là mẫu đã duyệt; 6 nhân vật còn lại viết lại theo mẫu Jumin ngày 28/11, chờ duyệt).
- Mỗi gạch đầu dòng là một `<p class="reveal">`: bản EN nằm trong `.note__body--en`, bản VI trong `.note__body` thứ hai.
- `[cue: tên]` = đoạn đó gắn `data-cue` để chạy khoảnh khắc riêng (prompt §7.3). Tên cue chỉ là gợi ý, đổi theo code. Bản thử hiện chỉ hỗ trợ một cue mỗi nhân vật; chỗ ghi `cue phụ` là ý tuỳ chọn, phải thêm code mới chạy.
- Độ dài: cả 7 nhân vật đều 7 đoạn mỗi bản theo mẫu Jumin, mỗi đoạn EN khoảng 25–45 từ.
- Thứ tự theo D10: Zen, Yoosung, Jaehee, Jumin, 707, V, Saeran.
- Xưng hô của từng nhân vật theo D5 (chủ dự án chốt 28/11), ghi ở dòng "Xưng hô" mỗi mục. Giao diện và lời dẫn vẫn gọi người đọc là "bạn".

---

## Trang mở đầu (nháp, thêm 28/11)

Mỗi người mở đầu bằng một trang tên: tên lớn, một dòng dẫn (gọi người đọc là "bạn"), rồi phụ đề tiếng Việt lấy từ phụ đề bản dịch bên dưới. Sửa dòng dẫn ở đây rồi sửa trong `prototype/index.html` (`.char-intro__wait`).

| Nhân vật | Dòng dẫn | Phụ đề |
|---|---|---|
| Zen | Có người đang đợi để gặp bạn. | Một điều ước nhỏ, từ anh gửi em. |
| Yoosung | Người tiếp theo đã chờ sẵn rồi. | Cùng tạo thêm một kỷ niệm vui nhé. |
| Jaehee | Một tách cà phê đang đợi bạn. | Hãy dành một chút thời gian cho chính mình. |
| Jumin | Có người đã chuẩn bị sẵn mọi thứ cho bạn. | Có những điều đáng để trân trọng. |
| 707 | Phát hiện tín hiệu lạ đang tới gần. | Kết nối thành công. |
| V | Có một khoảnh khắc đang chờ bạn. | Khoảnh khắc nào cũng giữ một chút đẹp đẽ. |
| Saeran | Người cuối cùng đang đợi bạn. | Mong ngày mai dịu dàng hơn một chút. |

## Zen

**Xưng hô:** anh / em (bản EN: I / you)

**Phụ đề EN:** A little wish from me to you. *(lấy từ plan)*

**Phụ đề VI:** Một điều ước nhỏ, từ anh gửi em. *(giữ bản cũ, đổi xưng hô theo D5)*

**Bản gốc tiếng Anh (EN):**

- `[cue: zenx-selfie]` Well, well, a stranger just walked into our chat room? Then let me welcome you properly~ I'm Zen. Here, a selfie, so you can put a face to the name. Fair warning, though: I look even better in person.
- `[cue: spotlight]` Musical actor, by the way. Every night the house lights go down, the stage lights come up, and for a few hours I get to become someone else entirely. Nothing beats that feeling. Tonight, though, I'd gladly step aside and let the spotlight find you.
- Off stage, my life is less glamorous than you'd think. A script with coffee stains, a cold beer after rehearsal, a late ride on my motorcycle to clear my head. Oh, and sneezing every time Jumin posts yet another picture of that cat.
- When 707 announced a mystery guest, everyone started guessing who you were. I fixed my hair first, obviously. Then I remembered my duty: the internet is full of wolves, so stay sharp out there. Except with me. I'm a perfect gentleman!
- Can I be honest for a moment? People usually notice my face first. What I treasure is when someone stays for the song, the story, the person underneath. You stepped into a room full of strangers without knowing what to expect. That takes a courage I truly admire.
- So here's my wish for you today: laugh loudly, take tons of pictures, and don't let anyone dim your shine. If your confidence ever runs low, borrow some of mine. Trust me, I have plenty to spare~
- Every good show ends with a curtain call, but this one isn't goodbye. The chat room is always open, and the front-row seat stays yours. Come back anytime. I'll be right here under the lights, waiting to see you sparkle ✨

**Bản dịch tiếng Việt (VI):**

- `[cue: zenx-selfie]` Ồ, có người lạ vừa bước vào phòng chat à? Vậy thì phải chào đón cho thật đàng hoàng~ Anh là Zen. Đây, gửi em một tấm selfie để làm quen trước. Nói trước nhé: ngoài đời anh còn đẹp trai hơn ảnh nhiều.
- `[cue: spotlight]` Tiện giới thiệu luôn, anh là diễn viên nhạc kịch. Mỗi tối, đèn khán phòng tắt, đèn sân khấu bừng lên, và trong vài tiếng đồng hồ anh được sống trọn một cuộc đời khác. Không gì sánh bằng cảm giác ấy. Nhưng tối nay, anh sẵn lòng lùi lại một bước để ánh đèn tìm đến em.
- Rời sân khấu thì đời anh không lung linh như em nghĩ đâu. Kịch bản dính vệt cà phê, lon bia lạnh sau buổi tập, một vòng mô tô lúc khuya cho đầu óc thoáng. À, còn hắt xì liên tục mỗi lần Jumin lại đăng ảnh con mèo đó.
- Lúc 707 báo có vị khách bí ẩn, cả nhóm nhao nhao đoán xem em là ai. Còn anh thì chỉnh lại tóc trước đã, tất nhiên. Rồi anh nhớ ra nhiệm vụ của mình: trên mạng đầy sói lắm, em phải cảnh giác nhé. Trừ anh ra. Anh là quý ông chính hiệu!
- Cho anh nói thật một chút nhé? Người ta thường để ý gương mặt anh trước tiên. Điều anh trân trọng nhất là khi có ai đó ở lại vì bài hát, vì câu chuyện, vì con người phía sau. Em đã bước vào một căn phòng toàn người lạ mà chẳng biết điều gì đang chờ. Can đảm như thế, anh thật lòng ngưỡng mộ.
- Nên đây là điều anh chúc em hôm nay: cười thật to, chụp thật nhiều ảnh, và đừng để ai làm em bớt tỏa sáng. Lúc nào thấy thiếu tự tin thì cứ mượn của anh. Tin anh đi, anh còn dư nhiều lắm~
- Buổi diễn nào hay cũng khép lại bằng màn cúi chào, nhưng đây chưa phải lời tạm biệt. Phòng chat vẫn luôn mở, và chiếc ghế hàng đầu vẫn để dành cho em. Ghé lại bất cứ lúc nào nhé. Anh sẽ ở ngay đây, dưới ánh đèn, chờ được thấy em lấp lánh ✨

**Ký:** Zen (cuối cả hai bản)

**Viết lại 28/11 (tiền đề mới: người đọc là người lạ vừa vào phòng chat, không phải "thêm một MC"). Phân tích tính cách:**

- Cốt lõi: diễn viên nhạc kịch tự tin, thích khoe nhan sắc, nhưng điều Zen thật sự khao khát là được nhìn nhận vì tài năng và con người bên trong, không chỉ gương mặt. Trung thành, chu đáo, hay che chở.
- Cách nói/viết: câu ngắn, tự tin, hơi "diễn"; tự khen mình không ngượng; dùng "~" và "!" vừa phải; xen một câu thật lòng giữa những câu đùa.
- Với một người lạ bước vào phòng chat, nhân vật này sẽ phản ứng thế nào: lo chỉnh tóc trước, gửi ngay một tấm selfie để "làm quen", rồi lập tức bật chế độ che chở (dặn cảnh giác "sói" trên mạng, trừ anh ra).
- Chi tiết cụ thể dùng trong thư (và vì sao): selfie (móc hiệu ứng đoạn 1); ánh đèn sân khấu, màn cúi chào (đúng nghề, khớp hiệu ứng đèn); kịch bản dính cà phê, bia lạnh, mô tô đêm (đời thường rất Zen); hắt xì vì ảnh mèo của Jumin (dị ứng mèo, cãi nhau với Jumin); "sói" (mô-típ quen của Zen).
- Tránh: scandal Echo Girl, chuyện gia đình, Rika/V; không gọi người đọc bằng từ gắn giới; không dùng chữ "MC".

---

## Yoosung

**Xưng hô:** tớ / cậu (bản EN: I / you)

**Phụ đề EN:** Let's make another happy memory. *(lấy từ plan)*

**Phụ đề VI:** Cùng tạo thêm một kỷ niệm vui nhé. *(giữ bản cũ)*

**Bản gốc tiếng Anh (EN):**

- Wait, really?! Someone I don't know just walked into the chat room? Sorry, I typed that so fast I made three typos and had to fix them all. Okay, deep breath. Hi! Welcome, welcome! You actually found us!
- I'm Yoosung! I'm a college student, I'm studying hard to become a vet someday, and I'm a guild master in LOLOL. That last part is the one I'm proudest of. Don't tell my professors.
- `[cue: stars]` Honestly, a mystery guest showing up out of nowhere? This is the most exciting thing all week! It feels like the night my guild finally beat the hardest raid boss. Everything went sparkly and I jumped out of my chair. I'm kind of doing that again right now ✨
- `[cue: party]` So, um, do you play LOLOL? Even if you don't, I'll teach you! Join my guild and we can raid together. I'll heal you, share my best loot, and protect you from monsters. Well, the small ones. The big ones, we run from together.
- Fair warning: Seven will probably try to trick you. He once told me the chat room shuts down if nobody says goodnight, so I stayed up until 4 a.m. typing goodnight. I believed him. For a whole week. Don't laugh!
- We've all known each other for so long that a new face makes the whole chat room feel fresh, like a map I haven't explored yet. I want to hear what you like and what makes you laugh. And I want to be someone you can count on.
- I hope today is full of good surprises, just like you were for us. And please come back to the chat room, okay? I'll save you a spot in the guild. Wait... did I just level up? I think meeting you gave me bonus EXP!

**Bản dịch tiếng Việt (VI):**

- Thật hả?! Có người lạ vào phòng chat thật kìa! Xin lỗi nhé, nãy tớ gõ nhanh quá nên sai chính tả mất ba chỗ, phải sửa lại hết. Rồi, hít một hơi thật sâu nào. Chào cậu! Chào mừng, chào mừng nhé! Cậu tìm được bọn tớ thật luôn!
- Tớ là Yoosung! Tớ đang là sinh viên, học hành chăm chỉ để sau này làm bác sĩ thú y, và tớ còn là guild master trong LOLOL nữa. Cái cuối là cái tớ tự hào nhất đấy. Đừng mách giáo sư của tớ nhé.
- `[cue: stars]` Nói thật, tự dưng có một vị khách bí ẩn xuất hiện thế này, đúng là chuyện phấn khích nhất cả tuần luôn! Y như cái đêm guild tớ cuối cùng cũng hạ được con boss raid khó nhất. Mọi thứ lấp lánh hết cả lên, tớ nhảy bật khỏi ghế. Giờ tớ lại đang muốn nhảy nữa nè ✨
- `[cue: party]` Ờm, thế… cậu có chơi LOLOL không? Chưa chơi cũng không sao, tớ chỉ cho! Vào tổ đội của tớ đi, rồi mình cùng đi raid. Tớ sẽ hồi máu cho cậu, chia đồ xịn cho cậu, bảo vệ cậu khỏi lũ quái vật. À, mấy con nhỏ thôi. Gặp con to thì hai đứa mình cùng chạy.
- Báo trước nhé: thế nào Seven cũng tìm cách lừa cậu đấy. Có lần anh ấy bảo tớ là phòng chat sẽ sập nếu không ai chúc ngủ ngon, thế là tớ thức tới bốn giờ sáng gõ "ngủ ngon". Tớ tin sái cổ. Suốt một tuần liền. Cấm cười đấy!
- Bọn tớ quen nhau lâu lắm rồi, nên có thêm một gương mặt mới là cả phòng chat như tươi hẳn lên, giống mở ra một tấm bản đồ tớ chưa khám phá bao giờ. Tớ muốn biết cậu thích gì, điều gì làm cậu bật cười. Và tớ muốn là một người bạn cậu tin tưởng được.
- Mong hôm nay của cậu toàn những bất ngờ vui, giống như cậu là bất ngờ của bọn tớ vậy. Nhớ quay lại phòng chat nhé! Tớ giữ sẵn một chỗ trong tổ đội cho cậu rồi. Khoan… hình như tớ vừa lên cấp? Gặp cậu chắc tớ được cộng EXP thưởng rồi!

**Ký:** Yoosung (cuối cả hai bản)

**Viết lại 28/11 (tiền đề mới: người đọc là người lạ vừa vào phòng chat, không phải "thêm một MC"). Phân tích tính cách:**

- Cốt lõi: sinh viên năm hai ấm áp, dễ gần như cún con, cảm xúc hiện hết ra mặt; cả tin nên hay bị 707 chơi khăm; mê LOLOL, là guild master; mơ làm bác sĩ thú y; rất muốn được người khác thấy mình đáng tin, trưởng thành.
- Cách nói/viết: câu ngắn, dồn dập, nhiều "!" và "?!", hay tự sửa lời ("À…", "Khoan…"), ví von bằng chuyện game.
- Với một người lạ bước vào phòng chat, nhân vật này sẽ phản ứng thế nào: ngạc nhiên trước tiên (nối tiếp câu "Thật hả?! Có người lạ vào phòng chat sao?"), rồi phấn khích, rủ chơi game ngay vì với Yoosung đó là cách kết bạn tự nhiên nhất.
- Chi tiết cụ thể dùng trong thư (và vì sao): gõ vội sai chính tả (lộ sự hồ hởi); guild master và học thú y (giới thiệu đúng chất); hạ boss raid, "lấp lánh" (khớp cue sao); mời vào tổ đội, hồi máu, chia đồ (khớp cue party); bị Seven lừa thức tới 4 giờ sáng chúc ngủ ngon (cả tin, đáng yêu); câu đùa lên cấp, EXP thưởng (khớp thanh EXP và "LEVEL UP!").
- Tránh: chữ "MC", Rika, giai đoạn trầm cảm, từ gắn giới; không chép thoại trong game.

---

## Jaehee

**Xưng hô:** tôi / cậu (bản EN: I / you)

**Phụ đề EN:** Take a little time for yourself. *(lấy từ plan)*

**Phụ đề VI:** Hãy dành một chút thời gian cho chính mình. *(giữ bản cũ)*

**Bản gốc tiếng Anh (EN):**

- `[cue: jaeheex-t1]` Hello. When Seven announced a mysterious guest, I assumed it was another of his pranks. I am glad to be wrong. I am Jaehee Kang, Chief Assistant at C&R. The morning meeting has just ended, only twelve minutes over, so you have my full attention.
- `[cue: steam jaeheex-t2]` I have poured a fresh cup of coffee, my third today, though I am not counting. Beside it sat a stack of contracts, which I have now reviewed and signed off. Forty pages, one typo. It was not mine.
- `[cue: jaeheex-ring]` There is one item on today's list that I circled twice: Zen's new performance video, released this morning. I have been looking forward to it all week. I was reminded that it is not a work priority. I circled it anyway.
- `[cue: jaeheex-t3]` I have now watched it. Three times, for professional reasons: the lighting, the sound and the acting all required careful assessment. My conclusion is that it was flawless. If Zen asks, please tell him I remained entirely composed.
- I will be honest with you. Most days in this chat room are fairly predictable: Yoosung's LOLOL updates, Zen's selfies, Mr. Han's thoughts on cats. Then you arrived, and for once everyone forgot to argue. That alone made my day noticeably better.
- `[cue: jaeheex-latte]` If you ever have the time, I would like to make you a latte. I have been practicing latte art after work. My hearts still tend to turn into leaves, but I have decided leaves are lovely too. One day, I hope to serve it at my own café.
- Rereading the list, I noticed something missing, so I added one more line by hand: meeting you. It sits at the bottom only because I wrote it last. In truth, it is the most important item today. I hope today treats you gently, and that you will visit us again.

**Bản dịch tiếng Việt (VI):**

- `[cue: jaeheex-t1]` Xin chào. Lúc Seven báo có một vị khách bí ẩn, tôi đã đinh ninh đây lại là một trò đùa quen thuộc. Thật mừng là tôi đoán sai. Tôi là Jaehee Kang, trợ lý trưởng ở C&R. Buổi họp sáng vừa kết thúc, chỉ trễ mười hai phút, nên giờ tôi có thể dành trọn sự chú ý cho cậu.
- `[cue: steam jaeheex-t2]` Tôi vừa rót một tách cà phê mới, tách thứ ba trong ngày, dù tôi không đếm. Bên cạnh là một chồng hợp đồng, và tôi vừa duyệt xong cả chồng. Bốn mươi trang, một lỗi chính tả. Không phải lỗi của tôi.
- `[cue: jaeheex-ring]` Trong lịch hôm nay có một mục tôi đã khoanh tròn hai lần: video biểu diễn mới của Zen, ra mắt sáng nay. Tôi đã mong nó suốt cả tuần. Tôi được nhắc rằng đó không phải việc ưu tiên trong công việc. Tôi vẫn cứ khoanh.
- `[cue: jaeheex-t3]` Giờ thì tôi đã xem xong. Ba lần, vì lý do chuyên môn: ánh sáng, âm thanh và diễn xuất đều cần được đánh giá kỹ. Kết luận của tôi là: hoàn hảo. Nếu Zen có hỏi, xin cậu nói rằng tôi đã giữ bình tĩnh tuyệt đối.
- Tôi xin nói thật. Phần lớn các ngày trong phòng chat này khá dễ đoán: Yoosung tường thuật trận LOLOL, Zen gửi ảnh selfie, Giám đốc Han chia sẻ suy nghĩ về mèo. Rồi cậu xuất hiện, và lần hiếm hoi mọi người quên cả cãi nhau. Chỉ chừng ấy thôi đã khiến ngày của tôi dễ chịu hơn hẳn.
- `[cue: jaeheex-latte]` Nếu có dịp, tôi muốn pha cho cậu một tách latte. Dạo này tan làm tôi hay tập vẽ latte art. Hình trái tim của tôi vẫn hay thành chiếc lá, nhưng tôi đã quyết định rằng lá cũng đẹp. Mong một ngày nào đó được mời cậu tách ấy ở quán cà phê của riêng mình.
- Đọc lại danh sách, tôi thấy còn thiếu một việc, nên đã viết tay thêm một dòng: gặp cậu. Dòng ấy nằm cuối chỉ vì tôi viết sau cùng. Thật ra, đó là việc quan trọng nhất hôm nay. Chúc cậu một ngày nhẹ nhàng, và mong cậu sẽ ghé phòng chat thêm lần nữa.

**Ký:** Jaehee Kang (cuối cả hai bản)

**Viết lại 28/11 (tiền đề mới: người đọc là người lạ vừa vào phòng chat, không phải "thêm một MC"). Phân tích tính cách:**

- Cốt lõi: trợ lý trưởng của Jumin ở C&R, nghiêm túc, độc lập, làm việc đâu ra đấy; bên dưới lớp chuyên nghiệp là một fan cuồng Zen và một người mơ mở quán cà phê.
- Cách nói/viết: câu đủ chủ vị, lịch sự, ít cảm thán, không emoji. Cái hài nằm ở chỗ nói chuyện vui bằng giọng báo cáo (đếm trang, đếm phút, "vì lý do chuyên môn").
- Với một người lạ bước vào phòng chat: ban đầu hơi dè dặt (nghi là trò đùa của Seven), rồi đón tiếp chu đáo kiểu người quen sắp lịch: dọn trống thời gian cho vị khách.
- Chi tiết cụ thể dùng trong thư (và vì sao): họp sáng trễ mười hai phút, chồng hợp đồng bốn mươi trang, tách cà phê thứ ba "không đếm", video Zen xem ba lần, latte art tim thành lá. Các chi tiết này khớp với cuốn sổ lịch và tách latte trên trang, đồng thời cho thấy cô là người sống bằng danh sách việc.
- Tránh: Rika/V, gia đình; không đùa cay chuyện bị bóc lột (chỉ nhắc nhẹ "mèo của Giám đốc Han"); không gọi người đọc bằng từ chỉ giới.

---

## Jumin

**Xưng hô:** tôi / em (bản EN: I / you)

**Phụ đề EN:** Some things are worth treasuring. *(lấy từ plan)*

**Phụ đề VI:** Có những điều đáng để trân trọng. *(giữ bản cũ)*

**Bản gốc tiếng Anh (EN):**

- So you are our guest. I am Jumin Han. As I mentioned, we prepared something for you, and I do not prepare things halfway. I cleared my afternoon for this. Jaehee says that is unlike me. She is correct.
- `[cue: cat]` Allow me to introduce Elizabeth the 3rd, the most elegant member of my household. She is a white Persian with refined taste in cushions and no interest whatsoever in my meetings. She walked past just now. That was her greeting. Please consider it a great honour.
- `[cue: sneeze]` If Zen sneezes while reading this, it is not my fault. He is allergic to cat fur and insists that Elizabeth sheds on purpose. She does not. She is simply generous. We have discussed this many times. His arguments remain unconvincing.
- Outside the office, my evenings are simple: a glass of wine, a good cheese, and Elizabeth asleep beside my documents. Yoosung has been teaching me modern slang. He says this lifestyle is very "chill." I intend to verify that.
- I am not skilled at words that carry feeling, so I will be direct. Most of my days are spent with numbers. A stranger choosing to visit us, with no contract and no obligation, is something I cannot calculate. That is precisely why I value it.
- You may return to the chatroom whenever you wish. No appointment is necessary, which, I should point out, is a privilege very few people receive from me. And if anyone gives you trouble today, tell me. I will take care of it.
- Now, a toast. I would pour you my finest red, but whatever you are holding is acceptable. Juice is also acceptable. To a calm day, good company, and the kind of surprise that no schedule can contain. Cheers.

**Bản dịch tiếng Việt (VI):**

- Vậy ra em là vị khách đó. Tôi là Jumin Han. Như tôi đã nói, chúng tôi có chuẩn bị một thứ cho em, và tôi không bao giờ chuẩn bị nửa vời. Tôi đã dời toàn bộ lịch chiều nay. Jaehee bảo việc này không giống tôi chút nào. Cô ấy nói đúng.
- `[cue: cat]` Cho phép tôi giới thiệu Elizabeth đệ Tam, thành viên thanh lịch nhất trong nhà tôi. Cô ấy là một chú mèo Ba Tư lông trắng, rất kén gối nệm và hoàn toàn không quan tâm đến các cuộc họp của tôi. Vừa rồi cô ấy đi ngang qua. Đó là lời chào của cô ấy. Em nên xem đó là một vinh dự lớn.
- `[cue: sneeze]` Nếu Zen hắt xì khi đọc đến đây, đó không phải lỗi của tôi. Cậu ta dị ứng lông mèo và khăng khăng rằng Elizabeth cố tình rụng lông. Không hề. Cô ấy chỉ hào phóng thôi. Chúng tôi đã tranh luận chuyện này nhiều lần. Lập luận của cậu ta vẫn chưa thuyết phục được tôi.
- Ngoài giờ làm, buổi tối của tôi khá đơn giản: một ly vang, một miếng phô mai ngon, và Elizabeth ngủ cạnh xấp tài liệu. Yoosung đang dạy tôi tiếng lóng của giới trẻ. Cậu ấy bảo lối sống này rất "chill". Tôi sẽ kiểm chứng lại.
- Tôi không giỏi nói những lời có cảm xúc, nên tôi sẽ nói thẳng. Phần lớn thời gian của tôi xoay quanh các con số. Một người lạ tự chọn ghé thăm chúng tôi, không hợp đồng, không nghĩa vụ gì, là điều tôi không tính toán được. Chính vì vậy tôi trân trọng nó.
- Em có thể quay lại phòng chat bất cứ lúc nào. Không cần hẹn trước, và tôi phải nói rõ, đó là đặc quyền rất ít người nhận được từ tôi. Còn nếu hôm nay có ai làm phiền em, cứ nói với tôi. Tôi sẽ xử lý.
- Giờ thì nâng ly. Tôi muốn rót cho em ly vang đỏ ngon nhất tôi có, nhưng em đang cầm gì cũng được. Nước ép cũng chấp nhận được. Vì một ngày bình yên, những người bạn tốt, và kiểu bất ngờ mà không lịch trình nào chứa nổi. Cạn ly.

**Ký:** Jumin Han (cuối cả hai bản)

**Viết lại 28/11 (tiền đề mới: người đọc là người lạ vừa vào phòng chat, không phải "thêm một MC"). Phân tích tính cách:**

- Cốt lõi: giám đốc điềm tĩnh, lý trí, làm gì cũng chu đáo đến mức quá tay; bị gọi là robot nhưng thật ra cảm xúc sâu, chỉ không quen nói ra.
- Cách nói/viết: câu ngắn, trang trọng, khẳng định; không emoji, không chấm than; hài mà không biết mình hài vì nói chuyện vặt bằng giọng họp hội đồng quản trị; đang tập học tiếng lóng.
- Với một người lạ bước vào phòng chat, nhân vật này sẽ phản ứng thế nào: không hồ hởi, mà đón tiếp như một vị khách quan trọng: sắp xếp lịch, chuẩn bị sẵn, rồi mở cho người đó một "đặc quyền" kiểu rất Jumin.
- Chi tiết cụ thể dùng trong thư (và vì sao): Elizabeth đệ Tam (khớp cue mèo), cuộc cãi về lông mèo với Zen (khớp cue hắt xì), rượu vang và phô mai, tiếng lóng Yoosung dạy, Jaehee nhận xét lịch làm việc; đây là những mô-típ fan nhận ra ngay.
- Tránh: cha, hôn nhân sắp đặt, bad ending, người đã tặng Elizabeth; không bảo bọc kiểu kiểm soát; không gọi người đọc bằng từ gắn giới.

---

## 707

**Xưng hô:** anh / em (bản EN: I / you); đoạn 1 tự gọi "God Seven" một lần

**Phụ đề EN:** Connection successfully established. *(lấy từ plan)*

**Phụ đề VI:** Kết nối thành công. *(giữ bản cũ)*

**Bản gốc tiếng Anh (EN):**

- `[cue: hack]` Sorry for the glitchy entrance! Your screen isn't broken, I just hacked my way in to say hi. My alarms went off the second you stepped into the chatroom: unknown signal, zero data, total mystery. A guest nobody expected? I had to see for myself.
- Allow me to introduce myself: God Seven, genius hacker and the RFA's official mood-maker. I ran a quick scan to find out who you are and got exactly nothing. That never happens. Either you're a top-tier mystery, or my computer needs a nap.
- `[cue: chips]` To welcome a guest properly, I've opened my secret snack vault: Honey Buddha Chips and a whole tower of Dr. Pepper. Sorry, PhD Pepper. It went to grad school. You get half. That's the highest honour I can give, and Yoosung's been begging for it for years.
- `[cue: ship]` Next item: my spaceship. It's still in development. Okay, very early development. Okay, fine, it's a drawing. But I've already saved you a window seat. When it launches, we'll loop around the moon, wave at the stars, and be back before Zen finishes his next selfie.
- Also, if Jumin asks, I was never planning to take Elizabeth the 3rd along on that trip. And Yoosung's LOLOL account did not rename itself "Seven's #1 Fan" today. Totally unrelated system glitches. Nothing to do with me. You saw nothing.
- Okay, jokes off for one second. Most days I'm the one making noise so the room never goes quiet. Then you walked in, and everyone got curious and excited all at once. Seeing that made me really happy. So, honestly... I'm glad it was you.
- For today, I hope your snacks stay crunchy, your Wi-Fi stays strong, and every laugh comes easy. I've left a little backdoor in this chatroom, just for you. Drop by again anytime, mystery guest. The Defender of Justice is on standby! 🚀

**Bản dịch tiếng Việt (VI):**

- `[cue: hack]` Xin lỗi vì màn xuất hiện hơi giật lag nhé! Màn hình của em không hỏng đâu, anh chỉ hack vào để chào em một tiếng thôi. Em vừa bước vào phòng chat là chuông báo động của anh réo inh ỏi: tín hiệu lạ, không dữ liệu, bí ẩn toàn tập. Một vị khách không ai ngờ tới? Phải tận mắt xem mới được.
- Cho phép anh tự giới thiệu: God Seven, hacker thiên tài kiêm chuyên gia khuấy động không khí chính thức của RFA. Anh đã thử quét một vòng xem em là ai, và kết quả là… trắng trơn. Chuyện này chưa từng xảy ra. Hoặc em là một bí ẩn hạng xịn, hoặc máy tính của anh cần đi ngủ.
- `[cue: chips]` Để đón khách cho đàng hoàng, anh đã mở kho snack bí mật: Honey Buddha Chips và nguyên một tháp Dr. Pepper. À nhầm, PhD Pepper chứ, nó học lên tiến sĩ rồi. Em được chia một nửa. Đây là vinh dự cao nhất anh có thể trao, Yoosung xin mấy năm nay còn chưa được đấy.
- `[cue: ship]` Mục tiếp theo: tàu vũ trụ của anh. Nó vẫn đang trong giai đoạn phát triển. Ừ thì, giai đoạn rất sớm. Thôi được rồi, nó là một bản vẽ. Nhưng anh đã giữ sẵn cho em một ghế cạnh cửa sổ. Ngày nó cất cánh, mình sẽ bay một vòng quanh mặt trăng, vẫy tay chào mấy ngôi sao, rồi về kịp trước khi Zen chụp xong tấm selfie tiếp theo.
- À, nếu Jumin có hỏi thì anh chưa từng có ý định mang Elizabeth đệ Tam theo chuyến bay đó đâu nhé. Còn chuyện tài khoản LOLOL của Yoosung hôm nay tự đổi tên thành "Fan cứng số 1 của Seven" thì chỉ là lỗi hệ thống thôi. Chẳng liên quan gì đến anh. Em không thấy gì hết.
- Thôi, tạm tắt chế độ đùa một giây. Bình thường anh hay là người làm ồn để phòng chat không bao giờ im ắng. Vậy mà em vừa bước vào, cả nhóm đã cùng tò mò, cùng háo hức. Nhìn mọi người như thế, anh vui thật sự. Nên nói thật nhé… anh mừng vì người ghé qua là em.
- Hôm nay, chúc em snack lúc nào cũng giòn, Wi-Fi lúc nào cũng mạnh, và tiếng cười cứ thế đến thật dễ dàng. Anh đã để sẵn một cửa sau trong phòng chat này, dành riêng cho em. Cứ ghé lại bất cứ lúc nào nhé, vị khách bí ẩn. Người bảo vệ công lý luôn trực sẵn! 🚀

**Ký:** 707 (cuối cả hai bản)

**Viết lại 28/11 (tiền đề mới: người đọc là người lạ vừa vào phòng chat, không phải "thêm một MC"). Phân tích tính cách:**

- Cốt lõi: cây hài của RFA, hacker thiên tài, luôn là người làm ồn để phòng chat không bao giờ nguội; đằng sau trò đùa là sự quan tâm thật, nhưng chỉ lộ ra rất ngắn rồi lại quay về đùa.
- Cách nói/viết: câu ngắn, nhịp nhanh, tự phong danh hiệu (God Seven, Người bảo vệ công lý), tự sửa lời mình kiểu "okay, fine…", chơi chữ (PhD Pepper), chối tội trước khi ai kịp hỏi.
- Với một người lạ bước vào phòng chat, nhân vật này sẽ phản ứng thế nào: là người đầu tiên bắt được "tín hiệu lạ", tò mò đến mức hack thẳng vào để xem tận mắt, rồi coi vị khách như đồng phạm trong các trò nghịch.
- Chi tiết cụ thể dùng trong thư (và vì sao): quét thông tin mà "trắng trơn" (giữ vẻ bí ẩn của vị khách); chia nửa kho Honey Buddha Chips, PhD Pepper (cách 707 quý ai); tàu vũ trụ mới là bản vẽ nhưng đã giữ ghế; chọc Jumin, Yoosung cho đúng nhịp phòng chat.
- Tránh: em sinh đôi, gia đình, tổ chức tình báo, Vanderwood, tên thật, mặt u uất; không gọi người đọc theo giới hay là thành viên mới; chỉ tự xưng "God Seven" một lần.

---

## V

**Xưng hô:** tôi / em (bản EN: I / you)

**Phụ đề EN:** Every moment holds a little beauty. *(lấy từ plan)*

**Phụ đề VI:** Khoảnh khắc nào cũng giữ một chút đẹp đẽ. *(giữ bản cũ)*

**Bản gốc tiếng Anh (EN):**

- I don't come into the chatroom often. Today the room was suddenly full of voices, and someone said a guest had arrived. So I came to look. I am glad I did not miss you.
- `[cue: develop]` I am V. I take photographs. In a darkroom, a picture never arrives all at once. First a pale shape, then the light, then the small details. I think a stranger is the same. I would like to let my picture of you develop slowly.
- `[cue: shutter]` If I could, I would frame today. Nothing grand. A white daisy by the road. A streetlight coming on under a thin new moon. Palm fronds moving in a light wind. The last of the sun. Small moments like these are the ones I keep longest.
- Most mornings I walk out before the city wakes, only to see how the light falls. I forget to reply for days. Yoosung says my messages read like telegrams. He is probably right. I am trying to do better.
- Light changes a room. When you came in, the chat grew brighter. Everyone talked a little faster, a little warmer. You did not have to step inside, but you did. I noticed. I wanted you to know.
- For today, I hope the light is kind to you. If you can, look up once at dusk. The sky is rarely the same twice, and it never waits for anyone to photograph it.
- The door here stays open. Come back whenever you like. I may be quiet, but quiet is not the same as absent. I will keep one empty frame for you, for next time.

**Bản dịch tiếng Việt (VI):**

- Tôi không hay vào phòng chat. Hôm nay phòng bỗng rộn tiếng, có người báo vừa có một vị khách ghé qua. Nên tôi vào xem. May là tôi không lỡ mất em.
- `[cue: develop]` Tôi là V. Tôi chụp ảnh. Trong buồng tối, một tấm ảnh không bao giờ hiện ra ngay. Trước tiên là một hình dáng mờ, rồi đến ánh sáng, rồi mới tới những chi tiết nhỏ. Tôi nghĩ một người lạ cũng vậy. Tôi muốn để hình ảnh về em rõ dần, thật chậm.
- `[cue: shutter]` Nếu được, tôi muốn đóng khung ngày hôm nay. Không cần gì lớn lao. Một bông cúc trắng bên đường. Ngọn đèn đường vừa bật dưới vầng trăng non. Tàu dừa đung đưa trong gió nhẹ. Chút nắng cuối ngày. Những khoảnh khắc nhỏ như thế là những thứ tôi giữ lâu nhất.
- Hầu như sáng nào tôi cũng ra ngoài trước khi thành phố thức dậy, chỉ để xem ánh sáng rơi xuống thế nào. Tôi hay quên trả lời tin nhắn cả mấy ngày. Yoosung bảo tôi nhắn tin ngắn như đánh điện tín. Chắc cậu ấy nói đúng. Tôi đang cố sửa.
- Ánh sáng làm một căn phòng khác đi. Khi em bước vào, phòng chat sáng hẳn lên. Ai cũng nói nhanh hơn một chút, ấm hơn một chút. Em đâu cần phải bước vào, nhưng em đã vào. Tôi đã nhận ra. Tôi muốn em biết điều đó.
- Hôm nay, mong ánh sáng dịu dàng với em. Nếu được, lúc chạng vạng hãy ngẩng lên nhìn trời một lần. Bầu trời hiếm khi giống nhau hai lần, và nó chẳng bao giờ đợi ai chụp lại.
- Cánh cửa ở đây vẫn để ngỏ. Lúc nào muốn, em cứ quay lại. Tôi có thể ít lời, nhưng ít lời không có nghĩa là vắng mặt. Tôi sẽ để dành một khung ảnh trống cho em, cho lần sau.

**Ký:** V (cuối cả hai bản)

**Viết lại 28/11 (tiền đề mới: người đọc là người lạ vừa vào phòng chat, không phải "thêm một MC"). Phân tích tính cách:**

- Cốt lõi: kín đáo, trầm, quan sát nhiều hơn nói; dịu dàng và lịch thiệp với mọi người. Là nhiếp ảnh gia, nhìn đời qua ánh sáng và khoảnh khắc.
- Cách nói/viết: câu ngắn, nhịp chậm, ít tính từ, không cảm thán, không emoji. Hay ví von bằng ánh sáng, buồng tối, khung hình. Đùa thì rất nhẹ, kiểu tự nhận khuyết điểm.
- Với một người lạ bước vào phòng chat, nhân vật này sẽ phản ứng thế nào: V hiếm khi lên chat, nghe có khách thì ghé vào xem, lặng lẽ, không dồn dập hỏi han. V không vội kết luận về người lạ mà để ấn tượng hiện dần như rửa ảnh.
- Chi tiết cụ thể dùng trong thư (và vì sao): đi dạo sáng sớm xem ánh sáng (đúng thói quen của người chụp ảnh); hay quên trả lời tin nhắn, bị Yoosung trêu "nhắn như điện tín" (tự trêu nhẹ, gắn với chuyện V ít vào chat); những khoảnh khắc nhỏ khớp bốn tấm polaroid; để dành một khung ảnh trống (lời mời quay lại theo kiểu của V).
- Tránh: lý do đeo kính, mọi chuyện về mắt, Rika, đính hôn, Mint Eye, Deep Story; không dùng chữ "MC"; không từ gắn giới.

---

## Saeran

**Xưng hô:** tôi / em (bản EN: I / you)

**Phụ đề EN:** May tomorrow be a little kinder. *(lấy từ plan)*

**Phụ đề VI:** Mong ngày mai dịu dàng hơn một chút. *(giữ bản cũ)*

**Bản gốc tiếng Anh (EN):**

- So you're the guest everyone has been shouting about. I was in the greenhouse, soil still on my gloves, when my phone started buzzing nonstop. I almost ignored it. ...Sorry. I'm glad I didn't.
- I'm Saeran. I look after the roses here. Every morning I check each bud, turn the pots toward the light, and water them before anyone else is awake. The flowers don't talk much. Neither do I, usually.
- Today I'm wearing a suit, because my brother said a guest deserves one. The collar is too stiff, and there's already a leaf stuck to my sleeve. He'll laugh at that. That's all right. I think it looks fine.
- There's one bud by the door that refused to open all week. I was starting to get annoyed with it. Then just now, right as you arrived, it opened. I'm not saying that was because of you. ...Maybe a little.
- I'm not good with strangers. But you came in the way a butterfly slips through an open door, quietly, without asking anyone, and the whole place felt lighter. You're welcome here, for as long as you like. I'd like that, too. That's what we wanted to tell you.
- `[cue: icecream]` Also, I keep ice cream in the little freezer behind the tool shelf. Strawberry, and one tub of cookies and cream nobody else is allowed to touch. You can have some. ...That was supposed to sound nicer. Please, have some with me.
- `[cue: sunrise]` The sun is coming up over the glass now, and the roses always open a little more in the first light. Today can start like that, slowly, with no rush. Come back to the chat room sometime. I'll tell you which ones bloomed.

**Bản dịch tiếng Việt (VI):**

- Hóa ra em là vị khách mà mọi người cứ nhao nhao nãy giờ. Lúc đó tôi đang ở nhà kính, găng tay còn dính đất, thì điện thoại rung liên hồi. Suýt nữa tôi mặc kệ. …Xin lỗi. May mà tôi không làm thế.
- Tôi là Saeran. Tôi chăm mấy khóm hồng ở đây. Sáng nào tôi cũng xem từng nụ, xoay chậu về phía có nắng, rồi tưới nước trước khi mọi người thức dậy. Hoa không nói nhiều. Tôi thường cũng vậy.
- Hôm nay tôi mặc suit, vì anh trai tôi bảo đón khách thì phải chỉn chu. Cổ áo cứng quá, mà tay áo đã dính một chiếc lá rồi. Thế nào anh ấy cũng cười cho xem. Không sao. Tôi thấy trông cũng ổn.
- Có một nụ hồng cạnh cửa cứ nhất quyết không chịu nở suốt cả tuần. Tôi bắt đầu thấy bực với nó. Vậy mà vừa nãy, đúng lúc em tới, nó nở. Tôi không bảo là nhờ em đâu. …Có lẽ một chút.
- Tôi không quen với người lạ. Nhưng em bước vào như một con bướm lách qua cánh cửa để ngỏ, khẽ khàng, chẳng xin phép ai, vậy mà cả chỗ này bỗng nhẹ hẳn đi. Ở đây lúc nào cũng có chỗ cho em. Tôi… cũng mong vậy. Đó là điều cả nhóm muốn nói với em.
- `[cue: icecream]` À, tôi có cất kem trong cái tủ đông nhỏ sau kệ dụng cụ. Một hộp vị dâu, với một hộp cookies and cream không ai được đụng vào. Em ăn đi. …Câu đó lẽ ra phải nghe dễ chịu hơn. Em ăn kem cùng tôi nhé?
- `[cue: sunrise]` Mặt trời đang lên sau lớp kính rồi, và hoa hồng lúc nào cũng hé thêm một chút trong tia nắng đầu tiên. Hôm nay em cũng có thể bắt đầu như thế, chậm rãi, không vội. Thỉnh thoảng quay lại phòng chat nhé. Tôi sẽ kể em nghe bông nào đã nở.

**Ký:** Saeran (cuối cả hai bản)

**Viết lại 28/11 (tiền đề mới: người đọc là người lạ vừa vào phòng chat, không phải "thêm một MC"). Phân tích tính cách:**

- Cốt lõi: Saeran bản hậu truyện đã ổn định, sống cùng RFA, dồn sự dịu dàng vào việc chăm nhà kính hồng. Quan tâm thật lòng nhưng không quen nói ra, nên thể hiện qua việc làm: tưới hoa, cất kem, nhường phần ngon.
- Cách nói/viết: câu ngắn, lịch thiệp, ít tính từ. Thật thà tới mức đôi khi buột ra một câu cộc, rồi ngừng lại ("…") và tự sửa cho mềm hơn. Không emoji, không biệt danh.
- Với một người lạ bước vào phòng chat, nhân vật này sẽ phản ứng thế nào: ban đầu hơi dè, thú nhận suýt mặc kệ điện thoại, rồi thừa nhận mình vui. Không reo hò như Yoosung hay 707, mà kể chuyện hoa để nói điều mình cảm thấy.
- Chi tiết cụ thể dùng trong thư (và vì sao): nụ hồng bướng nở đúng lúc khách tới (khớp hiệu ứng hoa nở), con bướm (khớp cảnh), bộ suit cổ cứng do anh trai giục mặc (ấm áp, đời thường), tủ kem riêng sau kệ dụng cụ (đồ ngọt, vụng mà đáng yêu).
- Tránh: Mint Eye, elixir, tẩy não, Rika, bạo hành, chuyện quá khứ với anh trai; chữ "MC"; từ gắn giới; câu "cảm ơn vì đã đến".
