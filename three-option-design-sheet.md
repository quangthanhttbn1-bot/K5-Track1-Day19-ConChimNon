# Three-Option Design Sheet

**Lab ngày 19 · Chặng 3: Human–AI Design Pass**

Bối cảnh 3 option xem [README.md](README.md) mục 3.

**Điểm tương tác then chốt được đưa vào thử nghiệm:** lúc 15:00 hôm nay (T1), người dùng đứng trước một **lệnh chuyển 200k cho Lan Nguyễn** đã được điền sẵn. Họ phải quyết định duyệt, sửa hay bỏ qua.

## Human–AI Decision Table

| Trụ cột | **A: Sổ ghi nợ tự tay** (Không AI) | **B: Nói hoặc gõ một câu** | **C: AI chủ động nhắc nợ** |
|---|---|---|---|
| **1. Expectation** | Nhãn dưới form: *"Ví chỉ nhắc đúng những gì bạn ghi, không tự đoán."* Người dùng hiểu đây là sổ tay kèm báo thức. | Ô nhập có câu mẫu *"chuyển 200k cho Lan tiền cơm"*. Ghi chú: *"AI điền người nhận và số tiền từ câu của bạn, sẽ hỏi lại nếu có nhiều người trùng tên. Bạn luôn duyệt trước khi chuyển."* | Lần đầu bật tính năng, ví giải thích: *"AI đọc tin nhắn nhóm bạn cho phép để phát hiện khoản ai đó trả hộ. AI có thể nhầm và không bao giờ tự chuyển tiền."* |
| **2. Role & Agency** | **Don't Act.** Người dùng tự ghi, tự đặt giờ, tự bấm trả. Ví chỉ báo đúng giờ. | **Act** khi điền nháp: sai thì người dùng thấy ngay, chưa mất gì. **Ask** khi không chắc người nhận (3 người tên Lan). **Don't Act** với việc chuyển tiền: bắt buộc nhập PIN. | **Ask:** AI đề xuất khoản nợ và lệnh chuyển, không tự tạo giao dịch. **Don't Act** với việc chuyển tiền: bắt buộc nhập PIN. Lý do: chuyển nhầm là **mất tiền**, khó đòi lại. |
| **3. Evidence** | Hiện chính ghi chú người dùng đã nhập và thời điểm ghi. Không có độ bất định vì không có suy luận. | Lệnh nháp hiện ảnh, biệt danh, 4 số cuối tài khoản của Lan được chọn, kèm lý do *"bạn từng chuyển cho Lan Nguyễn 150k"*. Khi không chắc: *"Có 3 người tên Lan, bạn muốn chuyển cho ai?"* | Lời nhắc trích nguyên tin nhắn gốc *"mỗi người 200k"*, kèm người gửi, nhóm, giờ gửi. Nếu tin nhắn mơ hồ (không ghi số tiền mỗi người): gắn nhãn *"AI chưa chắc, vui lòng kiểm tra số tiền"* và để trống ô số tiền. |
| **4. Control & Recovery** | Sửa hoặc xoá khoản nợ, dời giờ nhắc, huỷ trước khi nhập PIN. Fallback: chuyển thủ công như bình thường. | Xem trước, sửa từng trường, chọn lại người nhận, huỷ trước khi nhập PIN. Nếu AI không hiểu câu: mở form chuyển thủ công, **giữ lại phần đã nhận diện được**. | Có các nút **Duyệt / Sửa / Nhắc sau / Không phải khoản nợ**. Huỷ được trước khi nhập PIN. Fallback: khoản nợ vẫn nằm trong danh sách để người dùng tự trả. Tắt quyền đọc tin nhắn bất cứ lúc nào. |

## Feedback & Data Check

| | A | B | C |
|---|---|---|---|
| **Tác động của phản hồi** | Không có. | Lần chọn lại Lan được lưu, để lần sau ưu tiên đúng người. | Bấm "Không phải khoản nợ" thì ngừng gợi ý từ chuỗi tin nhắn đó **ngay trong phiên**, và lưu lại để giảm gợi ý tương tự lần sau. |
| **Dữ liệu cá nhân dùng** | Chỉ ghi chú người dùng tự nhập. | Câu lệnh, danh bạ, lịch sử chuyển. | Tin nhắn nhóm, danh bạ, lịch sử chuyển. Có nút **rút quyền đọc tin nhắn** và **xoá lịch sử học**. |

## 🚪 GATE 3 · Human Control

- [x] Cả 3 option đều chỉ rõ người làm gì, AI làm gì.
- [x] Mức tự trị cân xứng với rủi ro: AI chỉ Act ở bước soạn nháp, **không bao giờ tự chuyển tiền**.
- [x] Mỗi option có ít nhất một đường để sửa, huỷ hoặc quay về chuyển thủ công.
