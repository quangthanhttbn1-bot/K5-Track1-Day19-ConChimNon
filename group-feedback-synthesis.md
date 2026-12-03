## 4. Bảng Tổng Hợp Phản Hồi Toàn Đội (Group Feedback Synthesis) · 20 phút

Sau khi cả 3 thành viên đã hoàn thành 3 bản Feedback Note riêng, cả nhóm ngồi lại cùng nhau điền vào bảng tổng hợp chung.

| Nội dung đối chiếu | Feedback 1 (Tester của TV 1) | Feedback 2 (Tester của TV 2) | Feedback 3 (Tester của TV 3) | Quy luật lặp lại (Pattern) hoặc Điểm đối lập |
|---|---|---|---|---|
| **First Action:** Điểm chạm đầu tiên | *Phỏng vấn: Nguyễn Công Hoàn · Tester: Đinh Hoàng Phong (Option A)*<br>Ở T1 (`15:00`): mở thẳng màn **Lệnh chuyển điền sẵn** từ banner nhắc nợ (`200.000 đ` cho `Lan Nguyễn`, lời nhắn `"tiền cơm"`), nhìn thẻ minh chứng *"Ghi chú bạn đã tự nhập"* rồi xuống nút **`Trả ngay · 200.000 đ (Nhập PIN)`**. Ở T0 (`12:40`): bấm **`📝 Ghi khoản nợ`** trên thẻ ví trang chủ. | *Phỏng vấn: Nguyễn Quang Thành · Tester: Trịnh Gia Huy (thử A → B → C)*<br>A: bấm vào mục sổ ghi nợ.<br>B: nói hoặc gõ 1 câu.<br>C: bấm "Bật nhắc nợ". | | |
| **Major Breakdown:** Điểm tắc nghẽn lớn nhất | Tự ghi khoản nợ ở T0: phải mở danh bạ, chọn đúng `Lan Nguyễn` trong 3 người tên Lan, rồi tự nhập số tiền, lời nhắn, ghi chú và giờ nhắc, tức là nhiều thao tác ngay lúc vừa ăn xong. Ở T1, hai nút **`Nhắc sau`** và **`← Huỷ, giữ trong sổ`** nằm gần nhau, phải đọc kỹ mới phân biệt được. | B: dừng lại lúc chọn 1 trong 3 người tên Lan.<br>A: dừng ở danh sách người đã lưu để tìm người, hỏi *"Đây là chọn người trong danh bạ đã lưu à?"*.<br>C: dừng ở màn duyệt có các nút Sửa / Nhắc sau / Không phải khoản nợ, hỏi *"Cho phép AI đọc nhóm là sao?"*. | | |
| **Control Taken:** Cách người dùng lấy lại quyền kiểm soát | Đổi người nhận qua **`Đổi người`**; sửa số tiền hoặc lời nhắn qua **`Sửa`** / **`Sửa chi tiết`**; dời lịch qua **`Nhắc sau`** (`+30 phút`, `17:00`, `20:00`, `09:00 ngày mai`); **`Xoá`** khoản nợ (có hộp xác nhận); **`Huỷ`** ở bàn phím PIN (không trừ tiền); hoặc đi đường **`Chuyển thủ công →`**. | Không dùng nút sửa hoặc huỷ ở option nào, vì không có kết quả sai nào xuất hiện. Kiểm soát nằm ở **bước tự xác nhận cuối (PIN)**. Tester đọc minh chứng để chọn đúng người: 4 số cuối tài khoản, dòng "từng chuyển 150k" (B); trích tin nhắn "mỗi người 200k", nhãn "AI chưa chắc" (C). | | |
| **Selected Option:** Phương án được chọn | Option C | Option B | Option ___ | |
| **Key Trade-off:** Sự đánh đổi then chốt | Khi thử Option A: được kiểm soát 100% (AI không đoán, không đọc tin nhắn riêng tư), đổi lại phải tự nhớ và tự nhập tay khoản nợ ở T0. Nếu lúc ăn xong bận mà quên ghi thì đến T1 ví sẽ không nhắc. | Tester không nêu được mình đánh đổi gì (trả lời *"Không biết"*). Lý do chọn B: *"dễ dùng và cảm giác an toàn khi có bước xác thực cuối"*. Muốn *"Xác nhận cuối tự làm, điền tiền và thông tin người giao cho AI"*. Theo nhóm, B không giải quyết việc **quên**: người dùng phải tự nhớ ra rồi mới mở app. | | |

### Quyết định hành động tiếp theo của cả nhóm

| Mục | Câu hỏi gợi ý | Nhóm điền |
|---|---|---|
| **Next Change** | Đúng MỘT Next Change duy nhất nhóm thống nhất chốt cho vòng tiếp theo | |
| **Dữ kiện thực tế** | Dữ kiện thực tế cụ thể nào từ 3 cuộc thử nghiệm dẫn dắt nhóm đến quyết định này | |
| **Still Unproven** | Điều quan trọng vẫn CHƯA THỂ CHỨNG MINH ĐƯỢC (Still Unproven) sau 3 phiên test | |
