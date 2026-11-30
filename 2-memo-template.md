# Teardown · Notion

Họ tên: Đinh Trần Nguyên · Mã học viên: 2A202603517

Vì sao chọn sản phẩm: 
Lý do lựa chọn
Em chọn Notion xuất phát từ sở thích ghi chép và trải nghiệm sử dụng thực tế của bản thân. Trước đây, em từng sử dụng Notepad, Notes trên điện thoại, Excel, Word và Trello để ghi chép, lưu trữ tri thức, lập kế hoạch và theo dõi công việc, nhưng các nền tảng này còn tách biệt và thiếu tính đồng nhất. Notion giúp em hợp nhất các hoạt động trên vào một không gian làm việc duy nhất, đồng thời cung cấp AI như một công cụ bổ trợ để nâng cao hiệu suất.

Giả thuyết ban đầu
Khi model ngày càng mạnh, Notion không nhất thiết mất đi giá trị vì người dùng vẫn có nhu cầu chủ động tổ chức, quản lý và kiểm soát công việc. Nếu AI đóng vai trò bổ trợ thay vì thay thế hoàn toàn con người, Notion có thể tiếp tục tạo giá trị với vai trò môi trường làm việc kết hợp giữa người và AI. Tuy nhiên, khả năng biến giá trị đó thành lợi thế cạnh tranh bền vững vẫn cần kiểm chứng.

## §1. Timeline

| Thời điểm | Nước đi là gì? | Bối cảnh lúc đó | Vì sao là nước đi lớn? | Link ref |
|---|---|---|---|---|
| 08/2016 | Xây dựng và tái thiết kế Notion, ra mắt Notion 1.0 với building blocks. | Phần mềm truyền thống thiếu linh hoạt; sản phẩm ban đầu chưa tìm được chỗ đứng. | Đặt nền móng cho giá trị cốt lõi: trao quyền cho người dùng tự xây dựng công cụ theo nhu cầu, không cần lập trình. | [Sequoia – Augmenting Human Intellect](https://sequoiacap.com/article/notion-spotlight) |
| 20/03/2018 | Ra mắt Notion 2.0 với database, phát triển hệ sinh thái template và mở API. | Ghi chép đơn thuần chưa đáp ứng nhu cầu quản lý công việc; người dùng cần tùy biến và kết nối công cụ. | Chuyển từ công cụ ghi chép sang all-in-one workspace, đồng thời mở rộng khả năng tích hợp và giá trị do cộng đồng tạo ra. | [Sequoia – Notion](https://sequoiacap.com/article/notion-spotlight), [Notion API](https://www.notion.com/releases/2022-03-03) |
| 22/02/2023 | Tích hợp Notion AI, Q&A và mở rộng workspace với Calendar, Marketplace. | Generative AI phổ biến; người dùng vẫn mất thời gian xử lý nội dung, tìm kiếm thông tin và thiết lập hệ thống. | AI giúp giảm công sức tiếp cận giá trị cốt lõi; workspace trở nên hữu ích hơn nhờ khả năng khai thác ngữ cảnh và hệ sinh thái tích hợp. | [Notion AI](https://www.notion.com/blog/notion-ai-is-here-for-everyone), [Q&A](https://www.notion.com/blog/introducing-q-and-a), [Calendar](https://www.notion.com/blog/introducing-notion-calendar) |
| 18/09/2025 | Mở rộng AI Meeting Notes, Enterprise Search và ra mắt Notion 3.0 với Agents. | Model ngày càng có khả năng sử dụng công cụ và thực thi nhiều bước, thay vì chỉ sinh nội dung. | Chuyển từ AI hỗ trợ sang AI có khả năng thực thi trong workspace; mở ra môi trường làm việc chung giữa người và AI. | [Notion AI for Work](https://www.notion.com/blog/notion-ai-for-work), [Notion 3.0](https://www.notion.com/releases/2025-09-18) |
| 13/05/2026 | Phát triển Custom Agents, cơ chế quản trị và Developer Platform. | Agent tự thực thi làm tăng nhu cầu cung cấp ngữ cảnh, tích hợp công cụ và giám sát hành động. | Mở rộng vai trò từ workspace tích hợp AI sang nền tảng cung cấp công cụ, ngữ cảnh và cơ chế kiểm soát cho Agent; có tiềm năng hưởng lợi khi model mạnh hơn. | [Custom Agents](https://www.notion.com/blog/introducing-custom-agents), [Agent controls](https://www.notion.com/releases/2026-05-05), [Developer Platform](https://www.notion.com/blog/introducing-developer-platform) |

### Giá trị và trade-off

| Nội dung | Nhận định |
|---|---|
| Vấn đề nguyên bản | Phần mềm thiếu linh hoạt với nhu cầu cá nhân. |
| Tầm nhìn | Mở rộng năng lực tư duy và làm việc của con người. |
| Core Value | Tổ chức tri thức, quản lý công việc, cá nhân hóa và hợp nhất công cụ. |
| Trade-off | Learning Cost, Setup Cost, Iteration Cost và khó bắt đầu từ trang trống. |
| Template | Giảm thời gian thiết lập, rút ngắn Time to Value. |
| AI | Giảm chi phí học, thiết lập và thao tác; không nhất thiết giảm chi phí thích nghi với hệ thống mới. |

### Kết luận

AI chủ yếu thay đổi cách em tiếp cận giá trị vốn có của Notion, thay vì thay đổi mục đích sử dụng. Model mạnh hơn vừa làm giảm tính khác biệt của các tính năng AI, vừa giúp khai thác workspace hiệu quả hơn. Trong thời đại Agent, em ưu tiên xây dựng môi trường cung cấp công cụ, ngữ cảnh và giới hạn được giám sát cho cả người và AI. Agent có thể thực thi nhưng con người hoặc tổ chức vẫn phải chịu trách nhiệm và cần cơ chế kiểm tra kết quả.

## §2. JTBD và bốn lực

### JTBD

Khi đi học về, tôi muốn tổng hợp và lưu trữ những kiến thức, giả thuyết đã ghi chép trong buổi học vào một nơi, để có thể dễ dàng tìm lại và sử dụng khi cần mà không phải lật lại từng cuốn sổ.

### Cách làm cũ

Ghi chép bằng sổ tay, kết hợp sử dụng Notepad, Notes điện thoại, Word, Excel và Trello để lưu trữ tri thức và quản lý công việc.

### Four Forces

| Lực | Nội dung |
|---|---|
| Push — Lực đẩy | Tốn thời gian truy xuất kiến thức, thông tin phân tán và nguy cơ thất lạc sổ ghi chép. |
| Pull — Lực kéo | Lưu trữ tập trung, kết hợp ghi chú với database, tổ chức và truy xuất tri thức theo danh mục cá nhân. |
| Habit — Thói quen | Ghi chép nhanh trên giấy, tự do vẽ mindmap và tự diễn giải lại kiến thức để ghi nhớ. |
| Anxiety — Nỗi lo | Mất thời gian học cách sử dụng, thiết lập và tối ưu hệ thống phù hợp với bản thân. |

### Lực mạnh nhất

**Push — Lực đẩy:** Nhu cầu chuyển đổi xuất phát chủ yếu từ những khó khăn trong việc lưu trữ và truy xuất tri thức. Nếu cách làm cũ không tồn tại những vấn đề này, em sẽ chưa có động lực chủ động tìm kiếm giải pháp mới.

### Tác động khi model mạnh lên

Em cho rằng nhu cầu quản lý và lưu trữ tri thức vẫn tồn tại khi model ngày càng thông minh. AI có thể giúp tổng hợp tài liệu nhanh hơn, nhưng việc tự diễn giải những kiến thức đã ghi chép là một phần của quá trình học tập và củng cố kiến thức. Vì vậy, giá trị người dùng mong muốn không chỉ nằm ở kết quả đầu ra mà còn nằm trong quá trình tự tư duy.

## §3. Wrapper hay moat

### 3.1. Bóc từng lớp và bằng chứng

| ID | Lớp | Có hay không? Bằng chứng | Vai trò |
|---|---|---|---|
| L1 | Model / AI sinh nội dung | Có, sử dụng model từ các nhà cung cấp như OpenAI và Anthropic; hỗ trợ viết, tìm kiếm. [AI safety](https://www.notion.com/help/ai-safety), [Notion AI](https://www.notion.com/help/notion-ai-faqs) | Năng lực AI phổ thông; chưa có bằng chứng Notion sở hữu foundation model riêng tạo moat. |
| L2 | Context retrieval & orchestration | Có: tìm kiếm trong workspace và ứng dụng kết nối, Agent có instructions, triggers và MCP tools. [AI Connectors](https://www.notion.com/help/category/notion-ai-connectors), [Custom Agents](https://www.notion.com/help/custom-agents), [MCP](https://www.notion.com/help/mcp-connections-for-custom-agents) | Kết nối trí thông minh với công việc thực tế. |
| L3 | Workspace, UX và trạng thái công việc | Có: pages, blocks, database và nhiều cách tổ chức dữ liệu. [Blocks](https://www.notion.com/help/what-is-a-block), [Databases](https://www.notion.com/help/category/databases) | Lưu trữ, chỉnh sửa và theo dõi công việc độc lập với model. |
| L4 | Dữ liệu và workflow tích lũy | Có ở từng workspace; trải nghiệm cá nhân cho thấy người dùng tự tổ chức tri thức. Export CSV chưa khôi phục được các quan hệ database khi import lại. [Relations & rollups](https://www.notion.com/help/relations-and-rollups), [Export](https://www.notion.com/help/export-your-content) | Chi phí chuyển đổi tiềm năng; không đồng nghĩa dữ liệu huấn luyện độc quyền. |
| L5 | Community, distribution & ecosystem | Có: Marketplace cho phép cộng đồng tạo và bán template. [Creators](https://www.notion.com/become-a-creator), [Marketplace](https://www.notion.com/help/selling-on-marketplace) | Giảm công sức thiết lập và tạo kênh tiếp cận người dùng. Chưa đo hiệu ứng mạng. |
| L6 | Collaboration & governance | Có: phân quyền workspace, quyền truy cập Agent, activity log và audit log cho một số thay đổi cấu hình. [Permissions](https://www.notion.com/help/sharing-and-permissions), [Custom Agents](https://www.notion.com/help/custom-agents) | Hỗ trợ giám sát, kiểm soát và phối hợp giữa người với Agent; chưa chứng minh ưu thế so với đối thủ. |

**Lớp dữ liệu huấn luyện độc quyền:** Chưa có bằng chứng về moat này. Theo [chính sách AI](https://www.notion.com/help/ai-safety), mặc định dữ liệu workspace không dùng để huấn luyện model; có chương trình chia sẻ tự nguyện. Không thể suy từ tuổi đời sản phẩm sang quyền khai thác dữ liệu của khách hàng.

### 3.2. Hai phép thử: model ngày mai và chép trong 6 tháng

Giả định 1: ngày mai model mạnh hơn đáng kể về suy luận, ghi nhớ, tạo cấu trúc và sử dụng công cụ; không giả định tự có quyền truy cập dữ liệu hoặc một hệ sinh thái mới. Giả định 2: một đội ngũ đối thủ có năng lực kỹ thuật tốt và cùng quyền tiếp cận model, có sáu tháng để sao chép. Đây là thí nghiệm tư duy, không phải benchmark thực tế.

| ID | Model ngày mai: bền hay bù model yếu? | Chép trong 6 tháng? | Hàm ý moat |
|---|---|---|---|
| L1 | Chủ yếu bù năng lực model; khác biệt của viết/tóm tắt suy giảm. | Dễ tái tạo tính năng cơ bản qua API. | Yếu. |
| L2 | Hỗn hợp: prompt và điều phối đơn giản có thể mất giá trị; kết nối dữ liệu, quyền truy cập và thực thi vẫn cần. | Có thể chép workflow đơn giản; tích hợp ổn định nhiều nguồn khó hơn. | Tiềm năng, chưa chứng minh. |
| L3 | Bền: model tạo cấu trúc nhanh hơn nhưng vẫn cần nơi lưu trạng thái, chỉnh sửa và cộng tác. | Có thể làm bản cơ bản; tái tạo đầy đủ trải nghiệm, quan hệ dữ liệu và độ ổn định khó hơn. | Giá trị độc lập; không tự động là moat. |
| L4 | Bền có điều kiện: dữ liệu và workflow vẫn có giá trị; AI có thể giúp di chuyển và tái cấu trúc chúng. | Có thể chép schema, khó tái tạo ngay dữ liệu và thói quen từng khách hàng; migration có thể làm giảm rào cản. | Switching cost tiềm năng. |
| L5 | Hỗn hợp: AI sinh template làm giảm giá trị template đơn giản, nhưng cộng đồng và kênh phân phối vẫn có thể hữu ích. | Có thể chép marketplace; khó tái tạo cộng đồng và mức độ tham gia chỉ bằng code. | Moat cộng đồng tiềm năng. |
| L6 | Bền: model giỏi không tự giải quyết quyền hạn, trách nhiệm và nhu cầu kiểm tra hành động. | Có thể chép giao diện log, phân quyền cơ bản; khó hơn khi cần độ tin cậy và kiểm soát xuyên suốt. | Moat quản trị tiềm năng, cần kiểm chứng. |

### 3.3. Kết luận độ dày

**Lớp bọc của Notion dày, vì** ngoài năng lực model, sản phẩm còn cung cấp workspace có trạng thái, dữ liệu và workflow tích lũy, hệ sinh thái tích hợp, cộng đồng và cơ chế cộng tác, phân quyền. Những lớp này không chỉ bù đắp model yếu. Riêng AI sinh nội dung là lớp mỏng. Moat đáng chú ý nhất theo giả thuyết là L4 kết hợp L3; L5 và L6 có tiềm năng nhưng chưa có số liệu chứng minh độ mạnh.

**Kết luận này sai nếu** model mạnh hơn cùng các công cụ lưu trữ/thực thi phổ thông có thể đáp ứng tương đương JTBD mà không cần các lớp sản phẩm chuyên biệt của Notion, hoặc một đối thủ trong sáu tháng tái tạo được trải nghiệm cốt lõi và chuyển đổi gần như nguyên vẹn dữ liệu, quan hệ, quyền hạn và workflow với chi phí thấp. Khi đó, cần đánh giá lại độ dày hữu ích và moat; sao chép dễ riêng lẻ chỉ bác bỏ moat, không tự động chứng minh wrapper mỏng.

## §4. Dự đoán

### 4.1. Dự đoán trong 6–12 tháng tới

Mốc dự đoán: 30/11/2026. Cửa sổ kiểm chứng: 30/05/2027–30/11/2027. Các ID lớp dưới đây tham chiếu §3 (bảng bóc lớp tại Milestone 4).

| Dự đoán cụ thể | Dựa trên lớp nào ở §3? | Lập luận | Cách kiểm chứng / điều kiện sai |
|---|---|---|---|
| P1 — Đến 30/11/2027, Notion sẽ công bố ít nhất một nâng cấp đáng kể về giám sát hoặc kiểm soát Agent, chẳng hạn phê duyệt trước hành động, quyền chi tiết theo công cụ, hoặc khả năng truy vết/khôi phục hành động tốt hơn hiện tại. | L6 (Governance), L2 (Orchestration), L3 (Workspace) | Model càng có khả năng thực thi, chi phí và hậu quả của hành động sai càng đáng quan tâm. Notion có sẵn Agent, quyền truy cập và activity log để phát triển tiếp. Điều này phù hợp nhận định cá nhân: Agent thực thi nhưng con người cần kiểm tra và chịu trách nhiệm. | So sánh [release notes](https://www.notion.com/releases) và [Custom Agents](https://www.notion.com/help/custom-agents) với baseline 30/11/2026; sai nếu không có nâng cấp mới thuộc các nhóm trên đến hạn. |
| P2 — Đến 30/11/2027, Notion sẽ công bố ít nhất một khả năng mới cho Agent xây dựng hoặc chỉnh sửa database/workflow bằng ngôn ngữ tự nhiên, vượt khả năng hiện tại (ví dụ thiết lập quan hệ nhiều database hoặc chỉnh sửa hàng loạt cấu trúc với bước xem trước). | L3 (Workspace), L2 (Orchestration) | Model mạnh hơn giúp giảm Setup Cost và Iteration Cost kỹ thuật của building blocks, trực tiếp giải quyết trade-off đã phát hiện ở Milestone 2–3. | Đối chiếu release notes và thử tính năng mới; sai nếu không có khả năng mới như mô tả đến hạn. |

P1 là dự đoán chính; P2 là dự đoán bổ sung. Đây là dự đoán định tính của AI dựa trên phân tích trước đó, không phải roadmap được Notion xác nhận.

### 4.2. Trả lời câu hỏi ban đầu

Khi model ngày càng thông minh, các tính năng AI sinh nội dung của Notion có thể trở nên phổ thông, nhưng nhu cầu lưu trữ, tổ chức tri thức, quản lý trạng thái công việc và kiểm soát kết quả vẫn không nhất thiết biến mất. Từ JTBD cá nhân, việc tự diễn giải kiến thức còn mang lại giá trị học tập mà tự động hóa hoàn toàn không đáp ứng được.

Notion có thể duy trì chỗ đứng với vai trò Human–AI Shared Workspace: cung cấp ngữ cảnh, công cụ và cơ chế giám sát để cả con người và Agent làm việc cùng nhau. Lớp bọc hiện tại được đánh giá là dày, nhưng lợi thế cạnh tranh chỉ bền nếu các lớp ngoài model tiếp tục tạo giá trị khó thay thế. Không mặc định nhu cầu workspace đồng nghĩa người dùng phải chọn Notion.

## §5. AI log

## **AI Log**

| Việc gì                          | Tôi hay bạn làm                 | Tôi đã kiểm lại và phán đoán lại thế nào                                                                                   |
| -------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Milestone 1 — Product Selection  | Cá nhân                         | Chọn Notion từ sở thích và trải nghiệm thực tế; chủ động điều chỉnh hướng phân tích khi AI đi lệch đề bài.                 |
| Milestone 2 — Product Evolution  | Cá nhân + AI                    | AI lọc thông tin, đặt câu hỏi và tổng hợp; em tự phân tích giá trị cốt lõi, trade-off và định hướng phát triển của Notion. |
| Milestone 3 — JTBD & Four Forces | Cá nhân                         | Tự trả lời dựa trên trải nghiệm thực tế, xác định Push là lực mạnh nhất. AI hỗ trợ diễn đạt và hệ thống hóa.               |
| Milestone 4 — Wrapper & Moat     | AI + nhận định cá nhân trước đó | AI phân tích dựa trên những quan điểm em đã đưa ra ở ba milestone đầu. Chưa kiểm chứng lại toàn bộ kết luận.               |
| Milestone 5 — Prediction         | AI + nhận định cá nhân trước đó | AI phát triển dự đoán dựa trên định hướng em đề xuất về Context, Tools và Governance. Chưa phản biện lại dự đoán.          |

**Cách sử dụng AI:** Chủ yếu để thu thập, lọc thông tin, đặt câu hỏi phản biện và diễn đạt lại nhận định cá nhân. Riêng Milestone 4–5, AI hỗ trợ hoàn thiện nội dung do giới hạn thời gian.
