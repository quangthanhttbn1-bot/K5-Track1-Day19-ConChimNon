# Báo cáo nhóm — Day 19

## 1. Case của nhóm

> Case bài toán nghiên cứu, giữ từ ngày 17. Danh sách thành viên xem tại [TEAM.md](TEAM.md).

<!-- Mô tả case ở đây -->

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

### Họ tên — Mã học viên

- **Option phụ trách:**
- **Đóng góp vào Human–AI Decision Table:**
- **Hỗ trợ đồng đội:**

### Họ tên — Mã học viên

- **Option phụ trách:**
- **Đóng góp vào Human–AI Decision Table:**
- **Hỗ trợ đồng đội:**

## 5. Dữ liệu kiểm thử & Bài học

> Chi tiết từng phiên xem các file `prototype-feedback-<MãHọcViên>.md`; tổng hợp xem [group-feedback-synthesis.md](group-feedback-synthesis.md).

### 5.1. Dữ kiện quan sát từ từng phiên test

- **Phiên 1** (điều phối: …):
- **Phiên 2** (điều phối: …):
- **Phiên 3** (điều phối: …):

### 5.2. Bảng tổng hợp 3 phiên

| Tiêu chí | Phiên 1 | Phiên 2 | Phiên 3 |
|---|---|---|---|
| Người điều phối | | | |
| Option được test | | | |
| Quan sát chính | | | |
| Điểm gây khó | | | |

### 5.3. Quyết định Next Change

<!-- Next Change ở đây -->

### 5.4. Still Unproven

<!-- Những ẩn số chưa được chứng minh -->

## 6. AI Support Log

> Tóm tắt; nhật ký đầy đủ xem [ai-support-log.md](ai-support-log.md).

| Công cụ AI | Người dùng | Dùng cho việc gì |
|---|---|---|
| | | |

- **AI hỗ trợ hiệu quả ở khâu:**
- **Sai sót của AI mà nhóm đã tự tay chỉnh sửa:**
