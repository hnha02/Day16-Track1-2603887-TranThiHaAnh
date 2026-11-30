# Memo Teardown — **Duolingo**

**Họ tên:** Trần Thị Hà Anh
**Mã học viên:** 2A202603887

**Vì sao chọn sản phẩm này:** Em dùng Duolingo mỗi ngày, hiện có hơn 500 ngày streak, chỉ dùng gói miễn phí. Có nhiều hôm em không thật sự muốn học, nhưng vẫn mở app làm một bài vì tiếc chuỗi ngày và vì đang đua điểm với bạn bè trên bảng xếp hạng. Trong lúc đó, ChatGPT đã luyện nói được, Google Translate cũng ra phần luyện tập miễn phí, nên em tò mò: nếu phần "AI dạy ngoại ngữ" ô chat nào cũng làm được, thì thứ giữ em ở lại Duolingo là gì? Em đoán câu trả lời không nằm ở AI, và muốn dùng bài này để kiểm lại đoán đó.

---

## §1. Timeline: 5 nước đi lớn

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 10/2020 | Ra mắt **Birdbrain**, model máy học do Duolingo tự xây, đoán xem người học sẽ làm đúng hay sai từng bài để chọn bài vừa sức | Trước làn sóng LLM. Duolingo đã có hàng chục triệu người học và một kho dữ liệu làm bài rất lớn | Đây là lớp AI **tự làm, chạy trên dữ liệu riêng**, khác hẳn các tính năng AI đi thuê về sau | [Blog Duolingo 07/10/2020](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain), [IEEE Spectrum 02/2023](https://spectrum.ieee.org/duolingo) ("In 2020, we launched the first version of Birdbrain") |
| 14/03/2023 | Ra gói **Duolingo Max** dùng GPT-4, có Explain My Answer (giải thích vì sao sai) và Roleplay (nhập vai hội thoại). Giá 29,99 USD/tháng | Ra **cùng ngày OpenAI công bố GPT-4**. Hai bên hợp tác từ 09/2022. ChatGPT vừa bùng nổ, nhiều người hỏi app học ngôn ngữ còn cần không | Lần đầu Duolingo **thuê model của hãng khác** và bán AI thành một gói đắt hơn | [Duolingo IR](https://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education), [TechCrunch 14/03/2023](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4) |
| 24/09/2024 | **Video Call with Lily**: gọi video luyện nói với nhân vật Lily, dành cho gói Max (công bố tại Duocon 2024) | OpenAI vừa ra GPT-4o có giọng nói thời gian thực (05/2024), tức là hãng model tự làm được việc "nói chuyện với AI" | Đưa AI vào **nhân vật và thế giới riêng của Duolingo**, thay cho một ô chat trơn | [Blog Duolingo 24/09/2024](https://blog.duolingo.com/video-call), [The Star 28/09/2024](https://thestar.com.my/tech/tech-news/2024/09/28/duolingo-announces-real-time-ai-video-calls-pop-music-at-annual-event) |
| 28–30/04/2025 | CEO gửi thư **"AI-first"**: ngừng dần thuê cộng tác viên cho việc AI làm được, chấp nhận "small hits on quality". Hai ngày sau ra **148 khoá học mới làm bằng AI** | Chi phí làm nội dung bằng AI giảm mạnh. Người dùng phản ứng gay gắt trên mạng xã hội | AI đổi **cách công ty làm nội dung**: 12 năm làm khoảng 100 khoá, rồi 1 năm làm gần 150 khoá | [The Register 29/04/2025](https://www.theregister.com/2025/04/29/duolingo_ceo_ai_first_shift), [Duolingo IR – 148 khoá](https://investors.duolingo.com/news-releases/news-release-details/duolingo-launches-148-new-language-courses), [TechCrunch 30/04/2025](https://techcrunch.com/2025/04/30/duolingo-launches-148-courses-created-with-ai-after-sharing-plans-to-replace-contractors-with-ai) |
| 01–08/2026 | **Hạ AI từ gói đắt xuống gói rẻ và miễn phí.** Explain My Answer miễn phí cho người học từ 01/01/2026. Tháng 02/2026 công ty nói năm 2026 ưu tiên tăng người dùng hơn lợi nhuận và sẽ thử đưa Video Call vào gói Super. Đến khoảng 08/2026, phần lớn người đăng ký Super mới đã có Video Call | Google Translate ra phần Practice luyện ngôn ngữ miễn phí (08/2025). Ban lãnh đạo nói AI "fundamentally reshaping how people learn" | AI chuyển từ **thứ để bán thêm** (gói Max, 2023) sang **thứ để giữ người dùng**, và công ty chấp nhận lợi nhuận trước mắt thấp hơn | [Blog Duolingo 01/01/2026](https://blog.duolingo.com/explain-my-answer-now-free), [PYMNTS 27/02/2026](https://www.pymnts.com/earnings/2026/duolingo-bets-on-user-growth-to-outpace-ai-disruption/), [Yahoo Finance 27/02/2026](https://finance.yahoo.com/news/duolingo-q4-earnings-call-highlights-041400802.html), [FamilyPro 29/10/2026](https://familypro.io/en/blog/duolingo-max-vs-super) (nguồn phụ: trang bán lại gói gia đình, dùng cho ý Video Call đã vào gói Super) |

**Mạch của timeline:** AI tự làm trên dữ liệu riêng (2020), rồi thuê GPT-4 để bán thêm (2023, 2024), dùng AI làm nội dung hàng loạt (2025), cuối cùng hạ AI xuống gói rẻ khi Google và các hãng model cũng làm được việc tương tự (2026).

---

## §2. JTBD và bốn lực

**Nhóm người dùng:** người lớn tự học một ngoại ngữ ở mức mới bắt đầu (A1–A2), như sinh viên hay người đi làm. Họ không có lịch cố định để đi lớp và học chủ yếu trên điện thoại lúc rảnh.

**JTBD chính:**

> "Khi có vài phút rảnh trong ngày (chờ xe, nghỉ trưa, trước khi ngủ), tôi muốn học một chút ngoại ngữ mà không phải tự soạn bài hay nghĩ hôm nay học gì, để giữ được việc học đều mỗi ngày và dần nói, hiểu được những câu cơ bản."

**Trước đây người dùng làm việc này bằng cách nào:** mua giáo trình tự học, đi trung tâm theo lịch cố định, tự làm flashcard (Anki, sổ tay), xem bài trên YouTube. Điểm chung là người học phải tự lo hai việc: **chọn học gì hôm nay** và **tự giữ mình học đều**.

### Bảng A: từ cách cũ sang Duolingo

| Lực | Nội dung | Bằng chứng |
|---|---|---|
| **Đẩy** | Giáo trình và trung tâm tốn thời gian và tiền, phải theo lịch. Tự học thì dễ bỏ giữa chừng vì không ai nhắc | Giả định, từ trải nghiệm học ngoại ngữ trước khi dùng Duolingo |
| **Kéo** | Miễn phí, mỗi bài khoảng 5 phút, có điểm và bảng xếp hạng như chơi game. App tự chọn bài vừa sức (Birdbrain) | [Blog Birdbrain](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain). Trải nghiệm cá nhân: em dùng gói free hơn 500 ngày mà không cần trả tiền |
| **Thói quen** | Quen học với giáo viên thật và giáo trình có lộ trình rõ. Nghĩ rằng "học bằng app thì không học thật được" | Giả định |
| **Nỗi lo** | Học bằng app có nói được thật không? Nội dung do AI viết có sai không? | Người dùng gọi nội dung sau đợt AI-first là "AI slop" và phàn nàn dịch sai ([The 74](https://www.the74million.org/article/as-duolingo-turns-to-ai-some-users-say-language-app-has-joined-the-dark-side/), [BGR](https://www.bgr.com/2201827/reasons-why-people-ditch-duolingo/)) |

### Bảng B: từ Duolingo sang ô chat AI (ChatGPT, Google Translate Practice)

Bảng này theo kiểu ví dụ Chegg trong đề: xét xem hãng model có kéo được người dùng **rời** Duolingo không.

| Lực | Nội dung | Bằng chứng |
|---|---|---|
| **Đẩy** | Bài học lặp lại. Chất lượng bị chê sau đợt AI-first. Khoá học cập nhật làm lẫn lộn tiến độ | [The 74](https://www.the74million.org/article/as-duolingo-turns-to-ai-some-users-say-language-app-has-joined-the-dark-side/), [Android Authority](https://www.androidauthority.com/duolingo-broken-updated-courses-why-i-quit-3686405/) |
| **Kéo** | ChatGPT luyện nói tự do, không giới hạn. Google Translate Practice miễn phí, có bài theo trình độ | [TechCrunch 26/08/2025](https://www.techcrunch.com/2025/08/26/google-translate-takes-on-duolingo-with-new-language-learning-tools/) |
| **Thói quen** | **Streak** và bảng xếp hạng với bạn bè. Theo Duolingo, khi tách mục tiêu ngày khỏi streak, giữ chân ngày 14 tăng 3,3% và số người có streak từ 7 ngày trở lên tăng hơn 40% | [Blog Duolingo 11/2020](https://blog.duolingo.com/improving-the-streak). Trải nghiệm cá nhân: hơn 500 ngày streak, nhiều hôm vẫn học chỉ vì tiếc chuỗi và đang đua với bạn |
| **Nỗi lo** | Ô chat không có lộ trình, không biết hôm nay học gì, không ai nhắc. Bỏ Duolingo là mất chuỗi ngày đã giữ | Bài so sánh nhận xét phần luyện tập của Google không có cấu trúc bằng Duolingo ([Android Authority](https://www.androidauthority.com/google-translate-vs-duolingo-3603240)) |

**Lực mạnh nhất:** Với bảng A, **lực kéo** mạnh nhất, vì miễn phí, 5 phút và có yếu tố game làm việc bắt đầu học gần như không tốn gì. Với bảng B, **thói quen** mạnh nhất: streak và bạn bè giữ người dùng ở lại dù nội dung bị chê sau đợt AI-first. Số người dùng hằng ngày của Duolingo vẫn vượt 50 triệu trong năm 2025 ([PYMNTS](https://www.pymnts.com/earnings/2026/duolingo-bets-on-user-growth-to-outpace-ai-disruption/)). Đây là chỗ Duolingo khác Chegg: Chegg không có thói quen giữ chân, nên ChatGPT kéo người dùng đi được.

---

## §3. Wrapper hay moat

### Bậc 1 và 2: bóc lớp và thử "model ngày mai"

| # | Lớp | Có? | Bằng chứng | Nhãn | Vì sao |
|---|---|---|---|---|---|
| 1 | **Model nền** | Có, cả thuê lẫn tự làm | **Thuê:** GPT-4 của OpenAI cho gói Max ([Duolingo IR](https://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education)). Lily dùng GPT-4o, dùng thẳng không tinh chỉnh, theo phỏng vấn quản lý sản phẩm Zan Gilani ([heise](https://heise.de/-9951940)). **Tự làm:** Birdbrain ([blog](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain)) | Phần thuê: **bù model yếu**. Birdbrain: **bền** | Model tạo sinh thì hãng nào cũng thuê được. Birdbrain thì chạy trên dữ liệu làm bài riêng của Duolingo (lớp 5) |
| 2 | **Giao diện và prompt** | Có | Explain My Answer, Roleplay, nhân vật Lily có tính cách riêng | **Bù model yếu** | ChatGPT đã nhập vai và giải thích lỗi được. Chính Duolingo đã cho Explain My Answer miễn phí từ 01/01/2026 ([blog](https://blog.duolingo.com/explain-my-answer-now-free)), dấu hiệu tính năng này không còn bán được giá |
| 3 | **Quy trình (lộ trình học)** | Có | Lộ trình theo chuẩn CEFR, bài ngắn, ôn lại đúng lúc sắp quên ([efficacy framework](https://blog.duolingo.com/duolingo-efficacy-research-framework)) | **Bền, mức vừa** | Model biết dạy, nhưng không tự có lộ trình kéo dài nhiều tháng và không tự kéo người học quay lại mỗi ngày |
| 4 | **Chỗ đứng trong thói quen hằng ngày** | Có, theo kiểu riêng | Duolingo không nằm trong lịch hay email, mà **tự tạo thói quen**: streak, thông báo nhắc học, bảng xếp hạng với bạn bè ([blog streak](https://blog.duolingo.com/improving-the-streak)). Trải nghiệm cá nhân: hơn 500 ngày streak | **Bền** | Model mạnh hơn cũng không xoá được 500 ngày em đã giữ, và không thay được nhóm bạn em đang đua |
| 5 | **Dữ liệu riêng** | Có | Hơn 50 triệu người dùng hằng ngày ([PYMNTS](https://www.pymnts.com/earnings/2026/duolingo-bets-on-user-growth-to-outpace-ai-disruption/)) làm bài mỗi ngày. Dữ liệu này nuôi Birdbrain | **Bền** | Model biết ngôn ngữ, nhưng không biết người học thường sai ở đâu và quên lúc nào |
| 6 | **Cách đánh giá chất lượng** | Có, nhưng đang yếu đi | Có phòng nghiên cứu hiệu quả học với các chuyên gia ngôn ngữ học và đo lường. Có nghiên cứu bình duyệt ([CALICO 2024](https://journal.equinoxpub.com/Calico/article/view/26704), có đồng tác giả là nhân viên Duolingo). Nhưng thư AI-first chấp nhận giảm chất lượng ([The Register](https://www.theregister.com/2025/04/29/duolingo_ceo_ai_first_shift)) | **Bền, nhưng đang bị tự bào mòn** | Model không tự định nghĩa thế nào là "học có hiệu quả". Tuy vậy Duolingo đang đánh đổi lớp này lấy tốc độ |
| 7 | **Kênh và lòng tin** | Có, rất mạnh | Thương hiệu con cú, marketing lan truyền. **Duolingo English Test** được hơn 6.500 chương trình chấp nhận, 97/100 trường top của Mỹ nhận ([THE](https://www.timeshighereducation.com/student/blogs/duolingo-english-test-2025-accepted-countries-schools-visas)) | **Bền nhất** | Lòng tin của trường đại học đến từ nhiều năm xây dựng, không đến từ model |
| 8 | **Phụ thuộc model** | Thấp | Lily dùng GPT-4o không tinh chỉnh, nên đổi sang model hãng khác khá dễ | (không gắn nhãn) | Dễ đổi model là điểm tốt. Nhưng nó cũng cho thấy phần AI tạo sinh không phải lợi thế riêng của Duolingo |

**Nối với §2:**
- Lớp 3 (lộ trình) và lớp 5 (dữ liệu, Birdbrain) giúp làm JTBD "không phải tự nghĩ học gì" tốt hơn.
- Lớp 4 (streak, bạn bè) tạo lực giữ mạnh nhất, đúng với lực thói quen ở bảng B và trường hợp của chính em.

### Bậc 3: thử "chép trong 6 tháng"

| Lớp bền | Muốn chép thì cần gì | Hãng model đã bước vào chưa | Chép được trong 6 tháng? |
|---|---|---|---|
| Lộ trình học (3) | Chuyên gia giáo dục, nội dung theo CEFR | **Có.** Google Translate Practice có mục tiêu và bài hằng ngày ([TechCrunch 26/08/2025](https://www.techcrunch.com/2025/08/26/google-translate-takes-on-duolingo-with-new-language-learning-tools/)). Google Little Language Lessons chạy bằng Gemini ([blog Google, 04/2025](https://blog.google/outreach-initiatives/education/little-language-lessons/)) | **Chép được phần lớn.** Google đã làm một bản, dù chưa có cấu trúc bằng |
| Streak và bạn bè (4) | Tính năng thì chép được trong vài tuần. Nhưng chuỗi ngày người dùng đã tích luỹ và nhóm bạn đang đua thì không chép được | Chưa thấy hãng model nào có mạng bạn bè học ngôn ngữ | **Không.** Đây là chi phí chuyển đổi nằm ở phía người dùng |
| Dữ liệu học (5) | Nhiều năm dữ liệu làm bài ở quy mô hàng chục triệu người | Google có quy mô người dùng nhưng chưa có dữ liệu "học và quên" như vậy | **Khó**, cần nhiều năm |
| Đánh giá chất lượng (6) | Đội ngũ nghiên cứu, nghiên cứu bình duyệt | Google nói bài Practice được làm cùng chuyên gia học tập | **Chép được một phần.** Lớp này lại đang yếu đi từ phía Duolingo |
| Lòng tin và DET (7) | Hàng nghìn trường chấp nhận, mất nhiều năm | Chưa | **Không** |

**Các lớp ghép khớp với nhau:**
- Streak khiến người học làm bài mỗi ngày.
- Bài làm sinh ra dữ liệu, dữ liệu nuôi Birdbrain.
- Birdbrain giữ bài vừa sức nên người học không bỏ, và streak được giữ tiếp.
- Thương hiệu và DET đứng trên chính lòng tin đó.

Chép rời một lớp, ví dụ thêm streak vào Google Translate, thì dễ. Chép cả vòng lặp, gồm 500 ngày của người dùng, nhóm bạn và dữ liệu nhiều năm, thì khó.

### Bậc 4: kết luận

**Độ dày: Dày.**

> **Lớp bọc của Duolingo dày, vì phần giữ người dùng nằm ở vòng lặp streak, bạn bè, dữ liệu học và Birdbrain cùng lòng tin từ Duolingo English Test, chứ không nằm ở AI tạo sinh. Phần AI tạo sinh (Explain My Answer, Roleplay, Lily) thì mỏng: Duolingo dùng thẳng model của OpenAI, và năm 2026 đã phải hạ các tính năng này xuống gói rẻ hoặc miễn phí. Kết luận này sai nếu trong 12 tháng tới số người dùng hằng ngày của Duolingo giảm, trong khi Google Translate Practice hoặc ChatGPT kéo được người học ngôn ngữ, tức là cả những người có streak dài như em cũng bỏ đi.**

---

## §4. Dự đoán (6–12 tháng tới, đến khoảng 11/2027)

### Dự đoán 1: Duolingo ngừng bán AI tạo sinh như một gói riêng

- **Dự đoán:** Video Call với Lily sẽ có cho **mọi** người đăng ký Super, kể cả người đăng ký cũ. Gói Max sẽ bị gộp, đổi tên, hoặc chỉ còn là gói "dùng AI không giới hạn".
- **Dựa trên lớp nào ở §3:**
  - Lớp 2 (giao diện và prompt) là **bù model yếu**, nên Duolingo sẽ bỏ việc thu tiền riêng cho lớp này.
  - Lớp 8 (phụ thuộc model thấp): Lily dùng thẳng model đi thuê, chi phí sẽ rẻ dần.
- **Lập luận:**
  - Trỏ về mốc 2 và mốc 5 ở §1. Năm 2023, AI là gói bán thêm 29,99 USD/tháng. Năm 2026, Explain My Answer đã miễn phí và Video Call đang vào gói Super.
  - Trỏ về lực kéo ở bảng B: Google Translate Practice miễn phí, nên giữ AI sau tường phí càng khó.
- **Cách kiểm:** xem trang [Help Center – Duolingo Max](https://www.duolingo.com/help/what-is-duolingo-max) và báo cáo quý trong năm 2027.

### Dự đoán 2: Duolingo mở thêm môn mới, dùng chung một streak

- **Dự đoán:** Duolingo sẽ ra thêm ít nhất một môn ngoài ngôn ngữ, toán, nhạc và cờ vua. Môn mới dùng chung streak, bảng xếp hạng và bạn bè với các môn cũ.
- **Dựa trên lớp nào ở §3:** đầu tư thêm vào lớp 4 (streak và bạn bè), là lớp bền nhất, và dùng lại lớp 5 (dữ liệu và Birdbrain) cho môn mới.
- **Lập luận:**
  - Trỏ về lực **thói quen** ở bảng B. Streak là thứ giữ người dùng, nên mỗi môn mới là thêm một lý do để mở app mỗi ngày.
  - Trỏ về mốc 4: AI giúp làm nội dung nhanh (gần 150 khoá trong 1 năm), nên mở môn mới rẻ.
  - Cờ vua đạt khoảng 7 triệu người dùng hằng ngày sau chưa tới một năm, và phần lớn là người đang học ngôn ngữ trên Duolingo ([Yahoo Finance](https://finance.yahoo.com/news/duolingo-q4-earnings-call-highlights-041400802.html)). Công ty cũng gọi cờ vua, toán và nhạc là "next user growth engines" ([PYMNTS](https://www.pymnts.com/earnings/2026/duolingo-bets-on-user-growth-to-outpace-ai-disruption/)).

---

## §5. AI log

Công cụ: Claude (Claude Code trong VS Code).

| Việc | AI hay em? | Kiểm lại thế nào |
|---|---|---
| Tìm nguồn cho các nước đi ở §1 | AI tìm, AI mở lại trang gốc | **Mốc 5 bị sửa:** bản đầu ghi "chuyển Video Call xuống gói Super" và "cổ phiếu giảm mạnh". Khi mở bài gốc thì công ty chỉ nói **thử nghiệm** Video Call trong gói Super, còn ý cổ phiếu không có trong bài nên bị bỏ |
| Trải nghiệm hơn 500 ngày streak, gói free, tiếc streak và đua với bạn | **Em** | Dữ kiện thật từ tài khoản của em, dùng làm bằng chứng cho lực thói quen và lớp 4 |
| Số liệu streak | AI | **Sửa một số liệu sai:** bản đầu ghi "giữ chân ngày 7 tăng 14%" nhưng bài blog được dẫn không có số đó. Đã thay bằng số có trong bài: giữ chân ngày 14 tăng 3,3%, số người có streak 7+ ngày tăng hơn 40% |
| Lily dùng GPT-4o | AI | Trang Tech Brew chặn truy cập, chỉ còn nguồn phỏng vấn trên heise, AI chưa mở trực tiếp được. Trong memo ghi rõ là theo phỏng vấn, không khẳng định chắc |
| Hai dự đoán ở §4 | AI đề xuất, **em** chọn giữ cả hai | Số liệu cờ vua 7 triệu DAU AI tìm thấy trong tóm tắt cuộc gọi quý 4/2025, bản tin gốc trên trang nhà đầu tư bị chặn truy cập |

