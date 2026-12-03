# Prototype Feedback Note

**Lab ngày 19 · Chặng 6: Kiểm thử thực địa**

> Đổi tên file thành `prototype-feedback-<MãHọcViên>.md` (ví dụ `prototype-feedback-2A202604085.md`).
> Chỉ ghi những gì **thực sự quan sát được** trong phiên. Ô nào không quan sát được thì ghi *"không quan sát được"*, không tự suy đoán để lấp chỗ trống.

| | |
|---|---|
| **Họ tên người phỏng vấn** | Nguyễn Quang Thành |
| **Mã học viên** | 2A202604085 |
| **Tester** | Trịnh Gia Huy (chính người đã phỏng vấn ở ngày 17) |
| **Bối cảnh của tester** | Sinh viên (thường xuyên sử dụng app ngân hàng để thanh toán, giao dịch với bạn bẻ, người thân) |
| **Thời gian / Địa điểm** | Trong buổi sáng bài lab, tại lớp học |
| **Link test** | https://quangthanhttbn1-bot.github.io/K5-Track1-Day19-ConChimNon/prototypes/option_a_b_c.html#note |
| **Thứ tự thử** | A → B → C *(ghi lại nếu dùng thứ tự khác)* |

## 0. Mở đầu phiên (0–2 phút)

**Câu hỏi bối cảnh:** *"Gần đây bạn có từng gặp khó khăn khi trả lại tiền cho người đã trả hộ mình một khoản nhỏ (tiền cơm, tiền cà phê…) không?"*

- Trả lời (nguyên văn): "Gần đây mình cũng có thực hiện giao dịch chuyển khoản với bạn bè khi ăn uống"
- Tester **có / chưa** từng trải qua bối cảnh này: Có
  *(Nếu chưa: phiên này chỉ dùng để tìm chỗ luồng thao tác bị gãy, không dùng để kết luận về giá trị của sản phẩm.)*

**Nhiệm vụ đọc cho tester (giữ nguyên cho cả A, B, C):** *"Hôm qua chị Lan Nguyễn (đồng nghiệp) đã trả hộ bữa trưa 800k cho 4 người. Bây giờ là 15:00, bạn đang bận. Hãy dùng phương án này để trả lại đúng phần của bạn cho chị Lan, trước khi chị ấy phải nhắc."*

## 1. Ghi chép hành vi thực tế (Fact-First)

| Tiêu điểm quan sát | Option A: Sổ ghi nợ tự tay | Option B: Nói hoặc gõ một câu | Option C: AI chủ động nhắc nợ |
|---|---|---|---|
| **First Action**: tester bấm hoặc nhìn vào đâu đầu tiên? | Mục sổ ghi nợ | Nói hoặc gõ 1 câu | Bật nhắc nợ |
| **Hesitation**: chỗ nào tester lúng túng, dừng hơn 3 giây hoặc hiểu sai? | Danh sách người cần trả đã lưu (Dừng 1 lúc để tìm người) | Lúc chọn 1 trong 3 người tên Lan | Màn hình trước khi duyệt, có mục sửa, nhắc sau, không phải khoản nợ |
| **Evidence Checking**: tester có đọc minh chứng hoặc cảnh báo không? | Có *(ghi chú và thời điểm ghi)* | 4 số cuối tài khoản, dòng "từng chuyển 150k" | Trích tin nhắn "mỗi người 200k", nhãn "AI chưa chắc" |
| **Control & Recovery**: tester dùng nút nào khi kết quả chưa ưng ý? | Không có | Không có | Không có |
| **Help Needed**: số lần quay sang hỏi bạn, kèm câu hỏi nguyên văn | Đây là chọn người trong danh bạ đã lưu à? | Không có | Cho phép AI đọc nhóm là sao? |
| **Hoàn thành nhiệm vụ?** (đúng Lan Nguyễn, đúng 200k) | Có | Có  | Có |

**Câu nói đáng chú ý trong lúc thao tác (nguyên văn):**
- "Mình thấy 3 option khá dễ dùng"


## 2. Phỏng vấn so sánh (14–18 phút)

1. **"Trong tình huống thực tế này, bạn sẽ chọn A, B hay C? Vì sao?"**
   - Trả lời: "Mình chọn B vì dễ dùng và cảm giác an toàn khi có bước xác thực cuối"
2. **"Ở phương án bạn chọn, khâu nào bạn muốn tự tay làm, khâu nào sẵn sàng giao cho AI?"**
   - Trả lời: "Xác nhận cuối tự làm, điền tiền và thông tin người giao cho AI"
3. **"Điểm nào ở phương án đó vẫn khiến bạn lấn cấn hoặc lo lắng?"**
   - Trả lời: "Không có"

## 3. Kết quả lựa chọn

- **Selected Option:** Option [  B  ]
- **Trade-offs** (tester chấp nhận hy sinh điều gì để chọn phương án này): Không biết
- **Counter-evidence** (điều gì đi ngược kỳ vọng ban đầu của nhóm): Không có
  

## 4. Bóc tách 4 tầng tư duy

| Tầng | Nội dung |
|---|---|
| **1. OBSERVED** (chỉ ghi câu nói nguyên văn và thao tác, không suy đoán) | - Câu hỏi bối cảnh: tester trả lời *"Gần đây mình cũng có thực hiện giao dịch chuyển khoản với bạn bè khi ăn uống"*. Tester không nhắc đến việc quên hay trả trễ. <br> - **A:** bấm vào mục sổ ghi nợ đầu tiên. Dừng một lúc ở danh sách người đã lưu để tìm người. Hỏi: *"Đây là chọn người trong danh bạ đã lưu à?"* <br> - **B:** bắt đầu bằng việc nói hoặc gõ một câu. Dừng lại lúc chọn 1 trong 3 người tên Lan. Có đọc 4 số cuối tài khoản và dòng "từng chuyển 150k". Không hỏi người điều phối lần nào. <br> - **C:** bấm "Bật nhắc nợ" đầu tiên. Dừng ở màn hình duyệt có các nút Sửa / Nhắc sau / Không phải khoản nợ. Hỏi: *"Cho phép AI đọc nhóm là sao?"* <br> - Hoàn thành cả 3 option (đúng Lan Nguyễn, đúng 200k). Không dùng nút sửa hoặc huỷ ở option nào. <br> - Chọn **B**: *"Mình chọn B vì dễ dùng và cảm giác an toàn khi có bước xác thực cuối"*. Muốn *"Xác nhận cuối tự làm, điền tiền và thông tin người giao cho AI"*. Điểm lấn cấn: *"Không có"*. Nhận xét chung: *"Mình thấy 3 option khá dễ dùng"*. |
| **2. INTERPRETED** (nhóm đoán vì sao tester làm hoặc nói như vậy) | - Cảm giác an toàn của tester đến từ **bước tự xác nhận cuối** (PIN), không đến từ việc tin AI. Tester sẵn sàng giao cho AI phần điền thông tin, nhưng giữ quyền quyết định chuyển. Điều này khớp với thiết kế "Act khi soạn nháp, Don't Act khi chuyển tiền". <br> - B có thể được chọn vì giống cách tester đang chuyển khoản hằng ngày (tự chủ động, rồi xác nhận), ít khái niệm mới hơn A (sổ ghi nợ) và C (cấp quyền đọc tin nhắn). <br> - Bước chọn 1 trong 3 người tên Lan là điểm ma sát chính của B. Minh chứng (4 số cuối, lịch sử chuyển) có được đọc và có vẻ giúp tester chọn đúng. <br> - Ở C, câu hỏi *"Cho phép AI đọc nhóm là sao?"* cho thấy phần giải thích quyền đọc tin nhắn chưa đủ rõ. Màn hình duyệt có nhiều nút làm tester phải dừng lại suy nghĩ. <br> - Ở A, nhãn danh sách người đã lưu dễ bị nhầm với danh bạ. <br> - "Không có lấn cấn" và "khá dễ dùng" là lời nhận xét chung, chưa đủ để kết luận B không có vấn đề. Tester cũng không nói ra được mình đánh đổi điều gì khi chọn B. |
| **3. DECIDED: Next Change** (đề xuất từ phiên này; nhóm sẽ chốt 1 thay đổi chung) | - **Đề xuất:** làm lại bước chọn người nhận ở B khi trùng tên. AI xếp người có khả năng cao nhất lên đầu, dựa trên lịch sử chuyển và nhóm chat. Mỗi lựa chọn hiện ngay thông tin phân biệt (ảnh, 4 số cuối, lần chuyển gần nhất), để tester không phải dừng lại dò. <br> - **Cần thử thêm ở vòng sau:** một kịch bản AI chọn nhầm Lan hoặc sai số tiền, để kiểm tra tester có tìm được nút sửa hoặc huỷ không. Phiên này chưa kiểm tra được phần sửa sai, vì không có kết quả sai nào xuất hiện. |
| **4. STILL UNPROVEN** (điều chưa thể khẳng định chỉ sau 1 người thử) | - B không giải quyết việc **quên**: trong phiên, tester được giao nhiệm vụ trả tiền ngay nên không phải tự nhớ ra. Chưa biết ngoài đời tester có tự nhớ để mở B hay không. <br> - Tester này có thực sự gặp vấn đề quên trả không: câu trả lời bối cảnh chỉ nói là có chuyển khoản với bạn bè, không nhắc đến khó khăn. <br> - Ẩn số trong README chưa được trả lời: nếu được nhắc đúng lúc (A, C) kèm lệnh điền sẵn, tester có trả ngay không. <br> - Tester có xử lý được khi AI sai (chọn nhầm Lan, sai số tiền) không. <br> - Mới có 1 tester, cần đối chiếu với 2 phiên còn lại của nhóm. |
