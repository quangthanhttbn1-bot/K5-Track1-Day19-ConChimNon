# Phiếu Ghi Nhận Phản Hồi Cá Nhân (Prototype Feedback Note) — Option A

**Họ tên người phỏng vấn:** Nguyễn Việt Hưng — 2A202603411 · **Tester / Bối cảnh:** Nguyễn Huy Hoàng — Chạy thử trong vai trò sinh viên thường xuyên sử dụng ví điện tử và test trên bối cảnh cụ thể (Lan Nguyễn trả hộ 800k / 4 người lúc 12:40 hôm qua T0; mở ví lúc 15:00 hôm nay T1 khi đang bận).

**Phương án theo màn hình:** A = Sổ ghi nợ tự tay; B = Nói hoặc gõ một câu; C = AI chủ động nhắc nợ.

**Phát hiện quan trọng nhất:** ở Option A, tester bấm **Chuyển tiền** và trả ngay lúc 12:41, không mở **Sổ ghi nợ**. Phần ghi nợ và nhắc giờ của A vì vậy **chưa được thử**.

## Diễn biến test

| Phương án | Thao tác quan sát được | Kết quả |
|---|---|---|
| **A** (0–22s) | Trang chủ 12:41 → bấm Chuyển tiền → màn hình đang chọn Lan Nguyễn → gõ số tiền 200000 và lời nhắn → Tiếp tục → PIN | Thành công (~20s), nhưng qua đường chuyển thủ công |
| **B** (23–47s) | Trang chủ 15:00 → Nói hoặc gõ một câu → bấm Gửi vài lần chưa chuyển màn (~28–31s) → dùng nút Nói, hai lần hiện "Đang nghe" → Gửi → AI hỏi chọn 1 trong 3 người tên Lan → chọn Lan Nguyễn → kiểm tra lệnh → PIN | Thành công (~47s) |
| **C** (48–79s) | Màn xin quyền (~12s, nhóm Team Marketing được chọn) → Bật nhắc nợ → thông báo lúc 15:00 → lệnh điền sẵn → mở "Vì sao AI đề xuất" rồi đóng → Duyệt & nhập PIN | Thành công (~74s), số dư còn 3.252.000đ |

## Quan sát hành vi

| Tiêu điểm quan sát hành vi | Ghi chép chi tiết hành vi thực tế (Fact-First) |
|---|---|
| **First Action (Hành động đầu tiên)** | A: bấm biểu tượng Chuyển tiền (~5s), bỏ qua thẻ Sổ ghi nợ nằm ngay bên dưới. B: bấm thẻ Nói hoặc gõ một câu. C: đứng ở màn xin quyền rồi bấm Bật nhắc nợ (~60s). |
| **Hesitation (Do dự, hiểu sai)** | A: đi đường chuyển tiền quen thuộc thay vì ghi nợ. B: bấm Gửi nhiều lần khi màn hình chưa đổi (có vẻ câu mờ chỉ là gợi ý), rồi chuyển sang nói; tester nhận xét "phần nói AI chưa kịp nghe". C: không thấy thao tác lặp hay quay lại. |
| **Evidence Checking (Đọc minh chứng, cảnh báo)** | C: màn hình hiện tin nhắn gốc của Lan trong nhóm; tester mở phần "Vì sao AI đề xuất khoản này" (~68s) và đóng lại sau khoảng 1 giây. Không đủ để kết luận đã đọc kỹ. B: chỉ dừng khoảng 1–2 giây ở màn chọn người và màn kiểm tra lệnh. |
| **Control & Recovery (Sửa sai, lấy lại quyền)** | B: đổi từ bấm Gửi sang nút Nói; tự chọn đúng người khi AI hỏi lại. C: có các lựa chọn khác dưới nút duyệt (Sửa, Nhắc sau…) nhưng tester không dùng. Chưa thử huỷ, sửa lệnh sai hay tắt quyền. |
| **Selected Option** | **Option C** |
| **Trade-offs (Lý do chọn, đánh đổi)** | Lý do theo lời tester: ví tự nhắc khoản cần trả, chỉ cần ấn vào, kiểm tra, duyệt, nhập PIN. Đánh đổi: phải cho AI đọc tin nhắn nhóm. Tester đã bấm Bật nhắc nợ trong bản thử nhưng **không nêu** điều này khi giải thích lựa chọn. |
| **Counter-evidence (Dữ kiện trái kỳ vọng)** | 1) Sổ ghi nợ của A bị bỏ qua hoàn toàn. 2) B vẫn hoàn tất được và có bước hỏi lại đúng người, dù tester chê phần nghe. 3) Không có lo ngại riêng tư nào được nêu với C. |

## Bóc tách 4 tầng tư duy

| Tầng tư duy | Ghi chép |
|---|---|
| **1. OBSERVED** | Cả ba lượt đều kết thúc bằng chuyển thành công 200.000đ cho Lan Nguyễn. A đi đường Chuyển tiền. B thử nói hai lần và được hỏi chọn người. C bật quyền, nhận thông báo, mở lý do đề xuất, duyệt và nhập PIN. Lời nói: "option 3 này là hợp lý nhất"; khi hỏi cần cải thiện gì: "tạm thời chưa nghĩ ra". |
| **2. INTERPRETED** | (Suy đoán) Khi vừa ăn xong, trả luôn có thể tự nhiên hơn ghi nợ để trả sau; cũng có thể do nhiệm vụ ghi "trả lại" hoặc thẻ Sổ ghi nợ chưa đủ nổi bật. C được thích vì không phải tự nhớ và tự gõ. Việc tester gọi A là thủ công khớp với đường họ đã đi. |
| **3. DECIDED — NEXT CHANGE** (đề xuất, nhóm cần chốt) | Lấy C làm hướng thử tiếp, giữ bước kiểm tra và PIN. **Test lại A** với nhiệm vụ buộc trả sau, không gợi ý nút bấm. B: phân biệt rõ câu gợi ý với câu đã nhập, báo lý do khi bấm Gửi không được, sửa phần nghe. Thêm tình huống AI của C đoán sai. |
| **4. STILL UNPROVEN** | 1) Người dùng có chịu tự ghi nợ ở A không? 2) Có chịu cho AI đọc tin nhắn nhóm khi dùng thật không? 3) Khi AI đoán sai, có phát hiện và sửa được không? 4) Đang bận thì trả ngay hay bấm Nhắc sau? 5) Kết quả có lặp lại ở người khác không (mới có một người, thử theo thứ tự A → B → C). |

