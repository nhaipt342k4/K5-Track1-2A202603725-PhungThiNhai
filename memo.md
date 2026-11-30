# Memo Teardown — **Notion (Notion AI)**

**Họ tên:** Phùng Thị Nhài

**Mã học viên:** 2A202603725

**Vì sao chọn sản phẩm này:** Mình dùng Notion khoảng 2–3 năm, từ năm nhất, năm hai đại học. Ban đầu mình chỉ ghi chú bài giảng, sau đó dùng để quản lý đồ án môn học, làm wiki tài liệu kỹ thuật cho nhóm (từ các môn cơ sở đến đồ án tốt nghiệp) và theo dõi tiến độ apply thực tập, việc làm. Mình dùng gói Education (Plus miễn phí cho sinh viên) và đã thử Notion AI ở mức cơ bản: tóm tắt tài liệu yêu cầu dự án dài, dịch thuật ngữ chuyên ngành sang tiếng Việt. Việc phức tạp hơn thì mình lại chuyển sang các công cụ AI khác.

Chính điều đó làm mình muốn mổ xẻ Notion. Notion không sinh ra từ AI, mà là một workspace có khoảng 100 triệu người dùng **[Nguồn](https://www.notion.com/blog/100-million-of-you)**, rồi mới thêm AI từ cuối 2022. Với mình, thứ giữ mình ở lại là database và cách nhóm làm việc, chưa phải AI. Vậy khi ChatGPT, Claude cũng viết, tóm tắt, ghi họp và đọc được Google Drive, phần nào của Notion còn đứng được?

---

## §1. Timeline các nước đi lớn

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 11/2022 | Ra mắt **Notion AI** bản alpha, chỉ mở qua danh sách chờ: viết nháp, viết lại, tóm tắt ngay trong trang. | Các công cụ viết bằng AI (Jasper, Copy.ai) đang nổi; ChatGPT ra mắt sau đó hai tuần. Danh sách chờ dự kiến 200.000 người nhưng đạt 1 triệu sau 5 tuần. | Notion là một trong những công cụ tài liệu lớn đầu tiên đưa AI vào đúng chỗ người dùng đã viết sẵn, không bắt họ mở một tab khác. | [Introducing Notion AI](https://www.notion.com/blog/introducing-notion-ai) · [Lessons learned](https://www.notion.com/blog/lessons-we-learned-from-launching-notion-ai) |
| 02/2023 | Notion AI mở cho mọi người, bán dạng **add-on 10 USD/thành viên/tháng**. | ChatGPT bùng nổ, cả ngành phần mềm văn phòng chạy đua gắn AI. | Notion biến AI thành một dòng doanh thu riêng, tách khỏi gói workspace. | [Notion AI is here for everyone](https://www.notion.com/blog/notion-ai-is-here-for-everyone) · [Engadget](https://www.engadget.com/notions-ai-editor-is-now-available-to-anyone-who-wants-writing-help-150023114.html) |
| 11/2023 | Ra mắt **Q&A** (beta): hỏi bằng lời, AI trả lời dựa trên các trang trong workspace của nhóm. | Viết nội dung chung chung thì ô chat nào cũng làm được. Notion cho biết dùng LLM của OpenAI và Anthropic, và không dùng dữ liệu khách để huấn luyện model. | AI chuyển từ "viết hộ" sang "tìm và trả lời từ dữ liệu riêng của nhóm", thứ ChatGPT lúc đó không có. | [Introducing Q&A](https://www.notion.com/blog/introducing-q-and-a) · [Business Insider JP](https://www.businessinsider.jp/post-278231) |
| 05/2025 | **Notion AI for Work**: AI Meeting Notes, Enterprise Search (tìm qua Slack, Google Drive…), Research Mode, chọn model. AI được **gộp vào gói Business (từ 20 USD/người/tháng)**, khách cũ áp giá mới từ kỳ gia hạn sau 13/08/2025. | Cùng thời điểm, ChatGPT ra Record mode (ghi họp) và connector đọc Google Drive, Dropbox, SharePoint (06/2025). | Đổi cách thu tiền (AI hết là add-on, thành lý do nâng gói) và lấn sang việc ghi họp, tìm kiếm ngoài Notion. | [Notion AI for Work](https://www.notion.com/blog/notion-ai-for-work) · [TechCrunch về ChatGPT](https://techcrunch.com/2025/06/04/chatgpt-introduces-meeting-recording-and-connectors-for-google-drive-box-and-more) |
| 09/2025 | **Notion 3.0 – Agents**: agent cá nhân làm được mọi việc người dùng làm trong Notion, trên nhiều trang cùng lúc, có bộ nhớ; thêm quyền xem tới từng dòng database và mở rộng MCP. | Thị trường chuyển từ chatbot sang agent làm việc nhiều bước. | AI không chỉ trả lời mà tự sửa database, tạo trang, giao việc, tức là bước vào quy trình của nhóm. | [Release 3.0](https://www.notion.com/releases/2025-09-18) · [TechCrunch](https://techcrunch.com/2025/09/18/notion-launches-agents-for-data-analysis-and-task-automation/) |
| 05/2026 | **Custom Agents** ra khỏi beta, tính tiền theo lượng dùng (credit). **Developer Platform**: Workers (chạy code), **External Agents API** cho agent bên ngoài (Claude Code, Codex, Cursor…) vào làm việc trong workspace. | Agent của các hãng model và công cụ lập trình đã mạnh. Notion chọn mời họ vào thay vì chặn. | Notion định vị lại thành "nơi agent làm việc", không cạnh tranh trực diện bằng model. | [TechCrunch](https://techcrunch.com/2026/05/13/notion-just-turned-its-workspace-into-a-hub-for-ai-agents/) · [AI Magazine](https://aimagazine.com/news/notion-ai-agents-for-a-workspace-used-by-100-million-people) |

**Vì sao chọn những mốc này:** sáu mốc cho thấy Notion đi từ "AI viết hộ trong trang" (giá trị dễ bị model thay) sang "AI làm việc trên dữ liệu và quy trình của nhóm". Hai lần đổi cách thu tiền (add-on, gộp gói, rồi credit) cũng cho thấy công ty đang dò xem giá trị thật nằm ở đâu.

---

## §2. JTBD và bốn lực

**Nhóm người dùng:** trưởng nhóm và thành viên của các nhóm làm dự án nhiều tính năng, nhiều người làm song song: nhóm đồ án sinh viên 4–5 người như nhóm mình, startup nhỏ, team sản phẩm. Tài liệu yêu cầu (PRD), wiki kỹ thuật và danh sách việc của họ nằm trong Notion; trao đổi hằng ngày vẫn qua Messenger, Zalo hoặc Slack.

**JTBD chính:**

> "Khi nhóm đang làm một dự án có nhiều tính năng và nhiều người làm cùng lúc, mình muốn mỗi người thấy đúng việc của mình kèm tài liệu mô tả việc đó, và hỏi nhanh được điều đã ghi trong tài liệu, để không ai làm sai hay trễ deadline vì thông tin bị trôi."

**Trước đây người dùng làm thế nào:** chia việc và gửi tài liệu qua Messenger hoặc Zalo, nên tin nhắn trôi mất. Theo dõi tiến độ bằng Excel hoặc Google Sheets riêng, tách khỏi tài liệu. Muốn tóm tắt tài liệu dài thì copy dán vào ChatGPT, mất ngữ cảnh của cả dự án.

*Trải nghiệm của mình:* trong một dự án web 4–5 người, nhóm mình làm một database chung cho mọi tính năng, từ giao diện HTML/CSS đến nối API backend. Trưởng nhóm xem dạng Timeline để kiểm soát deadline. Từng thành viên lọc theo tên mình, xem dạng Board để kéo thả To do – In progress – Done. Tài liệu mô tả luồng màn hình gắn link thẳng vào từng thẻ task, dev bấm vào là thấy.

**Bốn lực:**

| Lực | Với Notion AI |
|---|---|
| **Đẩy** (cách cũ phiền gì) | Chia việc qua Messenger, Zalo thì tin nhắn trôi, tài liệu và tiến độ nằm ở hai nơi *(trải nghiệm của mình)*. Copy dán sang ChatGPT thì phải tự chọn đoạn nào để dán, không có quyền xem theo người, và *(giả định)* nhiều công ty không cho dán tài liệu nội bộ ra ngoài. |
| **Kéo** (Notion hút ở đâu) | AI nằm ngay trong chỗ dữ liệu đã có: Q&A trả lời dựa trên trang của nhóm ([nguồn](https://www.notion.com/blog/introducing-q-and-a)); ghi họp và tìm cả Slack, Drive ([nguồn](https://www.notion.com/blog/notion-ai-for-work)); agent tự sửa database, giao việc ([nguồn](https://www.notion.com/releases/2025-09-18)). Danh sách chờ 1 triệu người trong 5 tuần ([nguồn](https://www.notion.com/blog/lessons-we-learned-from-launching-notion-ai)) cho thấy lực kéo này có thật. |
| **Thói quen** (giữ ở cách cũ) | Người dùng đã quen mở ChatGPT hoặc Claude cho mọi việc AI. Bản thân mình chỉ dùng Notion AI để tóm tắt và dịch thuật ngữ; việc phức tạp hơn mình vẫn chuyển sang công cụ AI khác *(trải nghiệm của mình)*. ChatGPT giờ cũng ghi họp và đọc Drive ([nguồn](https://techcrunch.com/2025/06/04/chatgpt-introduces-meeting-recording-and-connectors-for-google-drive-box-and-more)), nên "dùng tiếp ô chat quen thuộc" là lựa chọn dễ. |
| **Nỗi lo** (ngại gì khi dùng Notion AI) | Giá: AI chỉ đầy đủ ở gói Business 20 USD, nhiều review phàn nàn phải nâng gói và giá khó hiểu ([G2](https://www.g2.com/products/notion/reviews), [Trustpilot](https://www.trustpilot.com/review/notion.so)). Mình dùng gói Education miễn phí và cũng chưa nâng cấp trả phí vì lý do này. Hiệu năng: app chậm với trang và database lớn, hạn chế khi offline ([Capterra](https://www.capterra.com/p/186596/Notion/reviews/)). Nhóm mình cũng gặp: trang có nhiều bảng lồng nhau và ảnh giao diện tải chậm, đôi lúc lag khi nhiều người cùng gõ. Khởi đầu khó: giao diện quá tự do, nhóm mình mất khá nhiều thời gian thống nhất cấu trúc thư mục, không quy ước trước thì mỗi người tạo một trang, rất rối. |

**Lực mạnh nhất:** cần tách hai câu hỏi.
- **Vì sao nhóm chuyển sang Notion:** lực mạnh nhất là **lực kéo**, nhưng đến từ database và cách làm việc chung (một bảng task, nhiều kiểu xem, tài liệu gắn vào từng việc), chưa phải từ AI. Danh sách chờ 1 triệu người cho thấy AI cũng có sức kéo, nhưng với nhóm mình, AI chỉ là phần thêm.
- **Vì sao chưa dùng Notion AI cho việc lớn:** lực mạnh nhất là **thói quen**: mình và nhiều người đã quen ChatGPT, Claude cho việc AI, và ChatGPT đang nối được cả Drive lẫn ghi họp.

Vì vậy Notion phải biến AI thành thứ chỉ làm được *bên trong* dữ liệu và quy trình của nhóm. Đây cũng là hướng các nước đi 2025–2026 ở §1 (agent sửa database, Custom Agents).

---

## §3. Wrapper hay moat

### Bậc 1–3 · Bóc lớp, thử "model ngày mai", thử "chép trong 6 tháng"

| Lớp | Có? | Bằng chứng | Model ngày mai (Bậc 2) | Chép trong 6 tháng (Bậc 3) |
|---|---|---|---|---|
| **Model nền** | Thuê ngoài | Dùng LLM của OpenAI và Anthropic ([BI JP](https://www.businessinsider.jp/post-278231), [Anthropic](https://www.anthropic.com/customers/notion)); gói Business cho chọn model ([nguồn](https://www.notion.com/blog/notion-ai-for-work)). | Không phải lớp giá trị của Notion. Model mạnh lên thì Notion cũng được hưởng. | — |
| **Giao diện và prompt** (viết, viết lại, tóm tắt trong trang) | Có | Tính năng đầu tiên của Notion AI 2022 ([nguồn](https://www.notion.com/blog/introducing-notion-ai)). Mình đã dùng để tóm tắt tài liệu yêu cầu dài và dịch thuật ngữ; việc khó hơn mình chuyển sang công cụ AI khác. | **Bù model yếu.** Model nào cũng viết và tóm tắt tốt, nên lớp này co lại thành "tiện vì nằm sẵn trong trang". | Chép ngay. |
| **Quy trình** (database, dự án, giao việc, agent chạy theo lịch hoặc trigger) | Có | Agent sửa nhiều trang, database; Custom Agents chạy tự động ([3.0](https://www.notion.com/releases/2025-09-18), [TechCrunch 2026](https://techcrunch.com/2026/05/13/notion-just-turned-its-workspace-into-a-hub-for-ai-agents/)). Nhóm mình dùng một database task với nhiều kiểu xem: Timeline cho trưởng nhóm, Board theo từng người, tài liệu gắn vào từng thẻ. | **Bền.** Model giỏi hơn không tự biết đội này có database nào, trạng thái việc ra sao, ai phụ trách gì. | Đối thủ cần dựng lại cả hệ database, quyền xem và template mà khách đã cấu hình qua nhiều năm. Khó chép rời vì quy trình nằm trên dữ liệu riêng. |
| **Tích hợp vào việc hằng ngày** (họp, Slack, Drive, lịch, mail) | Có | AI Meeting Notes, Enterprise Search, AI Connectors ([nguồn](https://www.notion.com/blog/notion-ai-for-work)). | **Bền một phần.** Ghi họp và tóm tắt là việc model làm được; phần còn lại là ghi chú họp tự vào đúng trang dự án. | **Đã bị chép:** ChatGPT ra Record mode và connector Drive, SharePoint chỉ khoảng một tháng sau ([TechCrunch](https://techcrunch.com/2025/06/04/chatgpt-introduces-meeting-recording-and-connectors-for-google-drive-box-and-more)). Đây là lớp mỏng nhất trong các lớp "bền". |
| **Dữ liệu riêng của khách** (tài liệu, wiki, database, lịch sử chỉnh sửa) | Có | 100 triệu người dùng ([nguồn](https://www.notion.com/blog/100-million-of-you)); quyền xem tới từng dòng database ([3.0](https://www.notion.com/releases/2025-09-18)). | **Bền.** Model không tự có dữ liệu này. | Hãng model không chép được dữ liệu, nhưng **đọc được qua MCP và External Agents API mà chính Notion mở** ([3.0](https://www.notion.com/releases/2025-09-18), [TechCrunch 2026](https://techcrunch.com/2026/05/13/notion-just-turned-its-workspace-into-a-hub-for-ai-agents/)). Dữ liệu vẫn ở Notion, còn giao diện AI có thể nằm ở chỗ khác. |
| **Cách đánh giá chất lượng** | Yếu | Notion điều chỉnh AI theo cách người dùng thật dùng (thấy người dùng chủ yếu sửa bài của mình chứ không viết từ đầu) ([nguồn](https://www.notion.com/blog/lessons-we-learned-from-launching-notion-ai)). Không thấy chuyên gia ngành chấm như Harvey. | **Bù model yếu** *(giả định)*. Không có chuẩn "tốt" riêng theo ngành, "tốt" chủ yếu là đúng dữ liệu của nhóm, việc mà model mạnh hơn cũng làm tốt hơn. | Dễ chép. |
| **Kênh và lòng tin** | Có | 100 triệu người dùng, 62% Fortune 100 dùng ([AI Magazine](https://aimagazine.com/news/notion-ai-agents-for-a-workspace-used-by-100-million-people)); cam kết không huấn luyện model trên dữ liệu khách ([nguồn](https://www.notion.com/blog/notion-ai-for-work)). | **Bền.** Doanh nghiệp đã duyệt bảo mật cho Notion, không phải duyệt lại khi bật AI. | Hãng model có thương hiệu lớn, nhưng để thành "nơi chứa tài liệu chính thức" của một công ty thì cần nhiều năm và quan hệ với khách. |
| **Phụ thuộc model** | Thấp | Dùng nhiều hãng, cho chọn model ([nguồn](https://www.notion.com/blog/notion-ai-for-work)). | Đổi model dễ. Đây là điểm cộng: Notion không bị khoá vào một hãng. | — |

**Nối với §2:** lớp **quy trình** và **dữ liệu riêng** là thứ tạo ra lực kéo mạnh nhất. Với nhóm mình, đó là database task và tài liệu gắn vào từng việc. Công sức thống nhất cấu trúc workspace lúc đầu (nỗi lo ở §2) về sau lại thành lực giữ: đã dựng xong thì rất ngại dựng lại ở chỗ khác. Lớp **lòng tin** giữ khách doanh nghiệp. Lớp **giao diện và prompt** và **ghi họp** là chỗ lực thói quen kéo người dùng về ChatGPT, đúng như cách mình đang dùng.

### Bậc 4 · Kết luận

**Độ dày: vừa (nghiêng dày với khách doanh nghiệp).** Notion có nhiều lớp bền ghép với nhau: dữ liệu riêng, quy trình trên database, quyền xem và lòng tin. Nhưng lớp tích hợp đã bị ChatGPT chép trong vài tháng. Notion còn tự mở cửa (MCP, External Agents API) cho agent bên ngoài đọc dữ liệu, nên chỗ đứng "AI nằm trong Notion" không được khoá chặt.

> **Lớp bọc của Notion vừa, vì phần viết, tóm tắt và ghi họp là giá trị bù model yếu đã bị ChatGPT làm được, còn dữ liệu của nhóm, database có quyền xem tới từng dòng và agent chạy trên quy trình thì ghép khớp với nhau và khó chép. Kết luận này sai nếu trong 6–12 tháng tới phần lớn việc AI trên dữ liệu Notion được làm từ ChatGPT hoặc Claude qua MCP, còn Notion chỉ còn là kho chứa dữ liệu.**

---

## §4. Dự đoán (6–12 tháng tới)

**Dự đoán 1** *(loại: đổi cách thu tiền + mở rộng tính năng)*

- **Dự đoán:** Notion sẽ ra thư viện hoặc chợ Custom Agents và kỹ năng dựng sẵn cho từng loại quy trình (tuyển dụng, quản lý dự án, hỗ trợ khách hàng). Doanh thu theo credit sẽ thành phần chính trong cách bán AI, không chỉ tính theo người dùng.
- **Dựa trên lớp:** **quy trình** (lớp bền). Notion đầu tư vào chỗ model không tự làm được: agent chạy trên database và quyền của từng đội.
- **Lập luận:** nước đi 05/2026 ở §1 đã chuyển Custom Agents sang tính theo credit. Phần viết và tóm tắt (lớp bù model yếu) khó thu thêm tiền khi ô chat nào cũng làm được, nên tiền phải đến từ việc agent làm xong.

**Dự đoán 2** *(loại: phản ứng với hãng model)*

- **Dự đoán:** Notion sẽ thêm công cụ quản trị cho agent bên ngoài vào workspace: giới hạn quyền theo agent, nhật ký agent nào đã đọc và sửa gì, và tính phí khi agent ngoài dùng dữ liệu Notion. Notion sẽ không chặn MCP.
- **Dựa trên lớp:** **dữ liệu riêng** và **kênh, lòng tin**. Nếu không giữ được giao diện AI, Notion giữ vai "nơi lưu trữ chính thức, có kiểm soát" của dữ liệu.
- **Lập luận:** nước đi 09/2025 (mở MCP) và 05/2026 (External Agents API) ở §1 cho thấy Notion đã chọn mời agent ngoài vào. Nỗi lo về quyền và bảo mật ở §2 là lý do doanh nghiệp sẽ cần lớp kiểm soát này.

---

## §5. AI log

| Việc | AI hay mình? | Kiểm lại thế nào |
|---|---|---|
| Cung cấp trải nghiệm dùng thật (database nhóm, Notion AI cơ bản, điểm chậm, lag, khó thống nhất cấu trúc) | Mình | Đây là trải nghiệm 2–3 năm dùng Notion của chính mình; AI chỉ sắp xếp lại vào §2 và §3, có ghi rõ "trải nghiệm của mình" để tách khỏi phần có nguồn. |
| Chọn sản phẩm Notion | Mình | Đối chiếu với 3 điều kiện của đề: AI quan trọng, có trên 3 nguồn có mốc thời gian, đọc được review người dùng thật. Notion không phải hãng làm model nền. |
| Tìm nguồn cho các mốc timeline (blog Notion, release notes, TechCrunch) | AI (Claude Code, tìm web) | Mình đã mở lại toàn bộ link trong memo, tất cả đều mở được, và đối chiếu ngày tháng. Ngày ra mắt Notion AI for Work và ngày ra mắt Notion 3.0 (18/09 so với 22/09 trên Product Hunt) có nguồn ghi lệch, nên mình lấy ngày trên trang chính thức của Notion. |
| Chọn 6 mốc nào là nước đi lớn | AI đề xuất, mình duyệt | Loại các cập nhật nhỏ, giữ các mốc làm đổi tính năng chính, cách thu tiền hoặc vị trí của Notion. |
| Viết câu JTBD và nhóm người dùng | AI viết nháp, mình sửa | Kiểm tra câu viết theo việc cần làm chứ không theo tính năng, và nhóm người dùng đủ cụ thể. |
| Bốn lực, chọn lực mạnh nhất | AI viết nháp, mình phán đoán | Đọc review 1–2 sao trên G2, Trustpilot, Capterra để kiểm phần nỗi lo (giá, chậm, offline). Phần nào không có nguồn thì ghi rõ "giả định". |
| Gắn nhãn bền hay bù model yếu cho từng lớp | Mình | Tự hỏi câu "model ngày mai" cho từng lớp. Kiểm tra để không lớp nào cũng là "bền": lớp tích hợp bị hạ xuống vì ChatGPT đã chép. |
| Câu kết luận và vế "sai nếu" | Mình | Chọn điều kiện kiểm được (AI trên dữ liệu Notion được làm từ đâu), không viết chung chung. |
| Hai dự đoán | AI đề xuất, mình chọn | Kiểm tra mỗi dự đoán trỏ về một lớp ở §3 và một nước đi ở §1. |
| Định dạng file theo template | AI | So với yêu cầu nộp bài: đủ 5 phần, đúng thứ tự, file nằm ở thư mục gốc. |
