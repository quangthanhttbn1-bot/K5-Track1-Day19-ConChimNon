# Báo cáo nhóm — Day 19

## 1. Case của nhóm

> Case bài toán nghiên cứu, giữ từ ngày 17. Danh sách thành viên xem tại [TEAM.md](TEAM.md).

**Nhóm ConChimNon:** Nguyễn Quang Thành, Nguyễn Công Hoàn, Nguyễn Việt Hưng.

**Case:** trả lại tiền cho người đã trả hộ mình một khoản nhỏ (tiền cơm, cà phê…) khi đi ăn hoặc chi chung với bạn bè, đồng nghiệp, qua ví điện tử hoặc app ngân hàng.

Ngày 17 nhóm phỏng vấn 3 người dùng và rút ra Hypothesis Problem bên dưới. Ngày 19 giữ nguyên case và người dùng đó, mở ra 3 phương án có mức tự trị của AI khác nhau, dựng prototype, rồi mỗi thành viên mời lại người mình đã phỏng vấn để thử cả 3 phương án.

## 2. Hypothesis Problem

> Khi **đi ăn hoặc chi chung với bạn bè, đồng nghiệp và có người trả hộ một khoản nhỏ** *(Situation)*, **người hay chi chung khoản nhỏ qua ví hoặc app ngân hàng** *(User)* gặp khó khi **trả lại đúng người, đúng số tiền, kịp lúc** *(Job)* bởi vì **phải tự nhớ khoản nợ, không có gì nhắc đúng lúc** *(Barrier)*, dẫn đến **quên hoặc trả trễ, người kia phải nhắc nợ, gây ngại ngùng** *(Consequence)*.

**Bằng chứng ngày 17:**
- Phỏng vấn của Thành: *"mình có xin nhưng mà mình quên"*, *"không hay check lại họ có chuyển hay không"*.
- Thao tác chuyển không phải rào cản: người được Thành phỏng vấn dùng QR và số tài khoản lưu sẵn, chưa từng chuyển nhầm. Người được Hưng phỏng vấn dừng xe để **chuyển ngay**, không hoãn.
- Giới hạn: tín hiệu "quên" chỉ đến từ 1 người, trong tình huống thanh toán ở siêu thị, và chưa được hỏi sâu.

**Ẩn số then chốt:** Nếu được nhắc đúng lúc, kèm lệnh chuyển đã điền sẵn người nhận và số tiền, người dùng có **trả ngay** không? Hay vẫn hoãn, hoặc không tin số tiền và người nhận mà hệ thống đưa ra?

## 3. Three Solution Options

Ba option đều lấy từ Solution Parking Lot ngày 17, không thêm ý tưởng mới. Chúng trải từ mức tự trị thấp đến cao trên trục Người – AI. Chi tiết xem [three-option-design-sheet.md](three-option-design-sheet.md).

**Giữ nguyên ở cả 3 option:**
- **User:** người dùng ví hay chi chung khoản nhỏ, ở vai người cần trả lại tiền.
- **Situation:** Lan Nguyễn (đồng nghiệp) trả hộ bữa trưa hôm qua 800k cho 4 người. Hôm nay người dùng đang bận.
- **Task / Outcome:** trả **đúng Lan Nguyễn 200k**, kèm lời nhắn "tiền cơm", **trước khi Lan phải nhắc**.
- **Data fixture:**
  - Danh bạ có 3 người tên Lan.
  - Lịch sử chuyển tiền cũ.
  - Tin nhắn nhóm "mỗi người 200k" lúc 12:40 hôm qua (T0).
  - Người dùng mở ví lúc 15:00 hôm nay (T1).

| | **A: Sổ ghi nợ tự tay** (Không AI) | **B: Nói hoặc gõ một câu** (directive gốc) | **C: AI chủ động nhắc nợ** |
|---|---|---|---|
| **Cơ chế** | Người dùng tự ghi khoản nợ và đặt giờ nhắc. Đến giờ, mở lệnh chuyển điền sẵn đúng thông tin đã ghi. | Người dùng nói hoặc gõ một câu, AI soạn lệnh chuyển để người dùng duyệt. | AI phát hiện khoản trả hộ từ tin nhắn nhóm, tự tạo khoản nợ, nhắc đúng lúc kèm lệnh soạn sẵn. |
| **User làm** | Ghi nợ ở T0. Bấm "Trả ngay" và nhập PIN ở T1. | Tự nhớ ra, nói câu lệnh, kiểm tra, nhập PIN. | Duyệt (nhập PIN), sửa, hoặc bỏ qua lời nhắc. |
| **AI làm** | Không có. | Hiểu câu lệnh, chọn đúng Lan, điền số tiền. **Hỏi lại** khi không chắc. | Đọc tin nhắn, chọn người nhận, số tiền và thời điểm nhắc. Ghi rõ vì sao đề xuất. |
| **Trigger** | Giờ nhắc người dùng tự đặt. | Người dùng chủ động gọi. | AI tự kích hoạt. |
| **Trade-off** | Kiểm soát cao nhất, nhưng vẫn phải nhớ ghi ở T0. | Nhanh khi đã nhớ ra, nhưng không chữa được việc quên. Có rủi ro chọn nhầm Lan. | Không cần nhớ gì, nhưng AI phải đọc dữ liệu riêng tư, có thể nhận nhầm khoản nợ hoặc gây phiền. |

**Distance Check:**
- **A khác B:** ở A khoản nợ được ghi **từ trước** và không có suy luận. Ở B người dùng phải **tự nhớ ra**, AI suy luận từ câu nói.
- **B khác C:** ở B **người dùng khởi xướng**. Ở C **AI khởi xướng**, người dùng chỉ duyệt.
- **A khác C:** cả hai đều nhắc, nhưng ở A **người dùng tạo** khoản nợ. Ở C **AI tạo** từ dữ liệu, nên người dùng phải tin vào AI.

**Prototype** (xem [prototype-link.md](prototype-link.md)):
- **A:** https://quangthanhttbn1-bot.github.io/K5-Track1-Day19-ConChimNon/prototypes/option-a/
- **B:** https://quangthanhttbn1-bot.github.io/K5-Track1-Day19-ConChimNon/prototypes/option-b/
- **C:** https://quangthanhttbn1-bot.github.io/K5-Track1-Day19-ConChimNon/prototypes/option-c/

## 4. Đóng góp của từng thành viên

> Mỗi người một đoạn: họ tên, mã học viên, option phụ trách, phần đóng góp vào Human–AI Decision Table và việc hỗ trợ đồng đội.

### Nguyễn Công Hoàn — 2A202603972

- **Option phụ trách:** Option A — Sổ ghi nợ tự tay (Không AI)
- **Đóng góp vào Human–AI Decision Table:** Thiết kế & xây dựng prototype Option A tại [prototypes/option-a/index.html](prototypes/option-a/index.html) bám sát 4 trụ cột (Expectation: *"Ví chỉ nhắc đúng những gì bạn ghi, không tự đoán"*; Role & Agency: *Don't Act*, bắt buộc nhập PIN; Evidence: hiện nguyên văn ghi chú & thời điểm ghi ở T0; Control & Recovery: sửa, xoá, dời giờ nhắc, huỷ trước PIN và fallback chuyển thủ công).
- **Hỗ trợ đồng đội:** *(bổ sung sau các phiên kiểm thử)*

### Nguyễn Việt Hưng — 2A202603411

- **Option phụ trách:** Option C — AI chủ động nhắc nợ. Prototype tại [prototypes/option-c/index.html](prototypes/option-c/index.html) ([link](https://quangthanhttbn1-bot.github.io/K5-Track1-Day19-ConChimNon/prototypes/option-c/)).
- **Đóng góp vào Human–AI Decision Table:** Hiện thực cột C theo 4 trụ cột:
  - *Expectation:* màn giới thiệu khi bật tính năng. Màn này nói rõ AI đọc tin nhắn nhóm nào, có thể nhầm và không bao giờ tự chuyển tiền. Người dùng tự chọn nhóm cho phép đọc, hoặc bấm "Để sau".
  - *Role & Agency:* AI tự kích hoạt lời nhắc (thông báo lúc 15:00) nhưng chỉ ở mức **Ask**: đề xuất người nhận, số tiền, lời nhắn. Việc chuyển tiền là **Don't Act**, bắt buộc nhập PIN.
  - *Evidence & Uncertainty:* lời nhắc trích nguyên tin nhắn gốc kèm người gửi, nhóm, giờ gửi và 4 số cuối tài khoản. Mục "Vì sao AI đề xuất?" có ghi cả điều AI không biết chắc (bạn có đi bữa đó không). Khi tin nhắn mơ hồ, AI gắn nhãn *"AI chưa chắc"* và để trống ô số tiền.
  - *Control & Recovery:* có 4 nút **Duyệt / Sửa / Nhắc sau / Không phải khoản nợ**. Ẩn gợi ý xong vẫn hoàn tác được, và nếu chọn lý do "sai số tiền" thì ví gợi ý sửa thay vì ẩn. Khoản nợ vẫn nằm trong mục "Khoản cần trả" để tự trả. Trang "Quyền của AI" cho tắt quyền đọc tin nhắn và xoá lịch sử học. Luôn còn đường chuyển thủ công.
- **Hỗ trợ đồng đội:**
  - Dựng Option C trên chung khung với Option B (thẻ tình huống, trang chủ, data fixture, màn PIN và chuyển thủ công) để giữ 70% bối cảnh chung.
 
### Nguyễn Quang Thành — 2A202604085

- **Option phụ trách:** Option B — Nói hoặc gõ một câu. Prototype tại [prototypes/option-b/index.html](prototypes/option-b/index.html) ([link](https://quangthanhttbn1-bot.github.io/K5-Track1-Day19-ConChimNon/prototypes/option-b/)).
- **Đóng góp vào Human–AI Decision Table:** Hiện thực cột B theo 4 trụ cột:
  - *Expectation:* ô nhập có câu mẫu *"chuyển 200k cho Lan tiền cơm"*, kèm ghi chú AI sẽ hỏi lại khi trùng tên và không bao giờ tự chuyển tiền.
  - *Role & Agency:* **Act** khi soạn bản nháp, **Ask** khi có 3 người tên Lan, **Don't Act** với việc chuyển tiền (bắt buộc nhập PIN).
  - *Evidence & Uncertainty:* bản nháp hiện lại câu người dùng đã nói, cùng ảnh, biệt danh, 4 số cuối tài khoản và lý do chọn (*"bạn từng chuyển cho Lan Nguyễn 150k"*).
  - *Control & Recovery:* sửa từng trường, đổi người nhận, huỷ trước khi nhập PIN. Nếu AI không hiểu câu, chuyển sang form thủ công và giữ lại phần đã nhận diện được.
- **Hỗ trợ đồng đội:**
  - Dựng khung báo cáo Day 19: README, Hypothesis Problem, 3 phương án, [three-option-design-sheet.md](three-option-design-sheet.md), [TEAM.md](TEAM.md).
  - Làm trang gộp [prototypes/option_a_b_c.html](prototypes/option_a_b_c.html) để tester thử cả 3 phương án trên một link.
  - Điền Feedback 1 và 2 vào [group-feedback-synthesis.md](group-feedback-synthesis.md), đề xuất hướng "làm lại bước chọn người khi trùng tên".

## 5. Dữ liệu kiểm thử & Bài học

> Chi tiết từng phiên xem các file `prototype-feedback-<MãHọcViên>.md`; tổng hợp xem [group-feedback-synthesis.md](group-feedback-synthesis.md).

### 5.1. Dữ kiện quan sát từ từng phiên test

- **Phiên 1** (điều phối: Nguyễn Công Hoàn · tester: Đinh Hoàng Phong · [phiếu](prototype-feedback-2A202603972.md)): ở T1 (15:00), tester mở lệnh chuyển điền sẵn từ banner nhắc nợ, xem khối ghi chú gốc tự nhập ở T0, bấm "Trả ngay" rồi nhập PIN. Việc ghi nợ ở T0 tốn nhiều thao tác: phải phân biệt Lan Nguyễn trong 3 người tên Lan, rồi tự nhập số tiền, lời nhắn và giờ nhắc. Tester chọn **C**.
- **Phiên 2** (điều phối: Nguyễn Quang Thành · tester: Trịnh Gia Huy · thứ tự A → B → C · [phiếu](prototype-feedback-2A202604085.md)): hoàn thành cả 3 phương án, đúng người và đúng số tiền. Ở A, tester dừng ở danh sách người đã lưu và hỏi *"Đây là chọn người trong danh bạ đã lưu à?"*. Ở B, tester dừng khi chọn 1 trong 3 người tên Lan. Ở C, tester hỏi *"Cho phép AI đọc nhóm là sao?"*. Không dùng nút sửa hay huỷ ở phương án nào. Tester chọn **B**: *"dễ dùng và cảm giác an toàn khi có bước xác thực cuối"*.
- **Phiên 3** (điều phối: Nguyễn Việt Hưng · tester: Nguyễn Huy Hoàng · thứ tự A → B → C · [phiếu](prototype-feedback-2A202603411.md)): hoàn thành cả 3 phương án. Ở A, tester bấm "Chuyển tiền" và trả ngay lúc 12:41, **không mở Sổ ghi nợ**. Ở B, tester bấm Gửi nhiều lần khi màn hình chưa đổi, rồi chuyển sang nói: *"phần nói AI chưa kịp nghe"*. Ở C, tester mở "Vì sao AI đề xuất" khoảng 1 giây, rồi duyệt và nhập PIN. Tester chọn **C**: *"option 3 này là hợp lý nhất"*.

### 5.2. Bảng tổng hợp 3 phiên

| Tiêu chí | Phiên 1 | Phiên 2 | Phiên 3 |
|---|---|---|---|
| Người điều phối | Nguyễn Công Hoàn | Nguyễn Quang Thành | Nguyễn Việt Hưng |
| Option được test | Phiếu ghi chi tiết A; tester chọn **C** | A → B → C; tester chọn **B** | A → B → C; tester chọn **C** |
| Quan sát chính | Ở T1 trả ngay từ lệnh điền sẵn; khối ghi chú tự nhập ở T0 giúp kiểm tra lại người và số tiền | Hoàn thành cả 3; đọc 4 số cuối và dòng "từng chuyển 150k"; muốn AI điền, mình tự xác nhận | Hoàn thành cả 3; bỏ qua Sổ ghi nợ ở A; thích C vì chỉ cần ấn vào, kiểm tra, duyệt, nhập PIN |
| Điểm gây khó | Ghi nợ ở T0 nhiều thao tác; hai nút "Nhắc sau" và "Huỷ, giữ trong sổ" dễ lẫn | Chọn 1 trong 3 người tên Lan (A, B); không hiểu "cho phép AI đọc nhóm" (C) | Ô nhập và phần nghe của B; ở C mở phần lý do quá nhanh để kết luận đã đọc |

**Quy luật chung:** ở cả 3 phiên, không tester nào phải sửa hay huỷ vì hệ thống chưa lần nào đưa ra kết quả sai. Điều tester dựa vào để thấy an toàn là bước tự nhập PIN cuối. Bảng đối chiếu đầy đủ xem [group-feedback-synthesis.md](group-feedback-synthesis.md).

### 5.3. Quyết định Next Change

**Vòng 2 test Option C với một đề xuất sai của AI.** Dùng kịch bản *AI nhầm* có sẵn trong prototype ([option-c/#note-nham](https://quangthanhttbn1-bot.github.io/K5-Track1-Day19-ConChimNon/prototypes/option-c/#note-nham)): AI đề xuất 800.000đ trong khi tin nhắn ghi "mỗi người 200k". Giữ nguyên bước kiểm tra và PIN. Mục tiêu là xem tester có phát hiện và sửa được trước khi nhập PIN hay không.

**Vì sao chọn thay đổi này:**
- 2/3 tester chọn C. Tester còn lại chọn B vì *"cảm giác an toàn khi có bước xác thực cuối"*, và bước này C cũng có.
- Ở cả 3 phiên, AI chưa lần nào sai và không tester nào phải dùng nút Sửa / Huỷ / Không phải khoản nợ. Rủi ro lớn nhất của C (nhận nhầm khoản nợ dẫn tới chuyển nhầm tiền) vì vậy chưa được thử.
- Đọc minh chứng còn nông: một tester mở "Vì sao AI đề xuất" khoảng 1 giây rồi đóng.

Các đề xuất khác (làm lại bước chọn người khi trùng tên ở A và B, sửa ô nhập và phần nghe của B, giải thích rõ quyền đọc nhóm ở C, test lại A với nhiệm vụ trả sau) được ghi lại trong [group-feedback-synthesis.md](group-feedback-synthesis.md), không làm ở vòng này.

### 5.4. Still Unproven

1. Khi AI sai (nhầm số tiền, nhầm người), người dùng có phát hiện và sửa trước khi nhập PIN không.
2. Người dùng có chịu cho AI đọc tin nhắn nhóm khi dùng thật không. Một tester hỏi *"Cho phép AI đọc nhóm là sao?"*, một tester bật nhưng không nhắc đến khi giải thích lựa chọn.
3. Ẩn số then chốt: được nhắc đúng lúc thì người dùng có **trả ngay** không. Trong test, tester được giao nhiệm vụ trả nên luôn trả.
4. Vấn đề "quên trả" có phổ biến không: tín hiệu vẫn chỉ đến từ 1 người ở ngày 17.
5. Người dùng có chịu tự ghi nợ ở Option A không: một tester bỏ qua sổ ghi nợ và chuyển tiền luôn.
6. Mới có 3 người và có hiệu ứng thứ tự thử (A → B → C). Kết quả **không chứng minh** C là phương án đúng, chỉ định hướng vòng thử tiếp theo.

## 6. AI Support Log

> Tóm tắt; nhật ký đầy đủ xem [ai-support-log.md](ai-support-log.md).

| Công cụ AI | Người dùng | Dùng cho việc gì |
|---|---|---|
| Claude Code (Claude Opus 5.5) | Nguyễn Quang Thành | Dựng khung báo cáo; code prototype B và trang gộp A/B/C; trình bày phiếu feedback theo mẫu 4 tầng; thao tác Git |
| Claude Code (Claude Opus 5.5) | Nguyễn Việt Hưng | Code prototype C và tích hợp vào trang gộp; chạy thử các luồng; điền tổng hợp phiên 3 và soạn quyết định nhóm; viết README |
| Antigravity (Gemini 4 Hydrogen) | Nguyễn Công Hoàn | Code prototype Option A ; cập nhật link và mục đóng góp trong README; dựng khung phiếu feedback theo mẫu |

- **AI hỗ trợ hiệu quả ở khâu:** code nhanh prototype từ Human–AI Decision Table; chạy thử luồng trước khi đưa cho tester; trình bày phiếu feedback theo đúng mẫu; thao tác Git và gộp nội dung.
- **Sai sót của AI mà nhóm đã tự tay chỉnh sửa:**
  - Xoá bản prototype Option A do AI sinh ra trong lần dựng khung đầu, vì Option A do Hoàn phụ trách.
  - Tự điền dữ kiện quan sát (câu nói nguyên văn, thao tác, số lần hỏi) trong phiếu feedback, không để AI suy đoán hay lấp chỗ trống.
  - Rà lại phần diễn giải và Next Change do AI gợi ý, chỉ giữ những ý có dữ kiện từ phiên test.
  - Rà lại link GitHub Pages và format mục thành viên trong README (sửa link `hoan11052004.github.io` 404 và lỗi thay nhầm 3 ô thành viên do AI sửa nhầm).
