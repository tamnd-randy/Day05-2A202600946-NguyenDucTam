# Bài Tập: Mổ App AI Thật - MoMo Moni

## 1. Chọn sản phẩm
**Sản phẩm:** MoMo — Moni (Trợ thủ tài chính, phân tích chi tiêu)
**Cách truy cập:** App MoMo

## 2. Dùng thử: promise vs reality

- **Product hứa gì?** Trợ thủ tài chính cá nhân thông minh, giúp người dùng theo dõi, phân tích và quản lý chi tiêu dễ dàng qua chat, tự động phân loại giao dịch.
- **User nào được hứa sẽ được giúp?** Người dùng MoMo muốn quản lý tài chính cá nhân một cách tự động, lười nhập liệu tay hoặc không rành các công cụ quản lý tài chính phức tạp.
- **Bạn kỳ vọng AI làm được task nào?** Tự động phân loại chính xác 90%+ các giao dịch chuyển tiền/thanh toán và trả lời được các câu hỏi phân tích chi tiêu bằng ngôn ngữ tự nhiên linh hoạt (vd: "Tháng này ăn ngoài tốn bao nhiêu?", "Tiền đi chợ tuần này").
- **Khi dùng thật, điểm gãy xuất hiện ở đâu?**
  - AI thường xuyên phân loại sai các khoản chuyển khoản cá nhân (ví dụ: chuyển tiền cho bạn bè sau khi đi ăn chung bị phân loại chung chung là "Chuyển tiền" hoặc "Người thân" thay vì "Ăn uống").
  - Khi hỏi các câu hỏi hơi mơ hồ hoặc chứa ngôn ngữ tự nhiên đời thường, bot không map được vào danh mục chuẩn của hệ thống.

**Evidence:**
- *Observation 1:* User chat "Tiền trà sữa tháng này bao nhiêu?", Moni có thể trả lời chung chung hoặc không tìm thấy dữ liệu, thay vì hiểu "trà sữa" thuộc danh mục mẹ là Ăn uống/Cà phê.
- *Input đã thử:* "Tiêu linh tinh tháng này hết bao nhiêu?"
- *Hành vi quan sát được:* Moni không hiểu khái niệm "linh tinh" của user (chưa được định nghĩa trước), đưa ra màn hình hướng dẫn sử dụng tính năng báo cáo thay vì giúp user bóc tách các danh mục chi tiêu nhỏ lẻ.

![Evidence](evidence.jpg)

## 3. Vẽ 4 paths

| Path | Câu hỏi cần trả lời / Hiện trạng quan sát được |
|---|---|
| **Happy** | **Khi AI đúng và tự tin, user thấy gì?**<br>User hỏi: "Tổng chi tiêu tháng này?". Moni trả lời ngay lập tức bằng một text summary tổng tiền và một biểu đồ (bar chart/pie chart) phân bổ chi tiêu rõ ràng. |
| **Low-confidence** | **Khi AI không chắc, hệ thống có hỏi lại, show options không?**<br>*Thực trạng:* Moni thường thiếu bước fallback đưa ra options (gợi ý) hiệu quả. Nếu không hiểu câu hỏi "tiêu linh tinh", nó dễ bị rẽ nhánh sang Failure path. Đáng lẽ AI nên hỏi lại: "Ý bạn là các khoản: Mua sắm nhỏ lẻ, Giải trí, hay Khác?". |
| **Failure** | **Khi AI sai, user biết bằng cách nào và sửa thế nào?**<br>AI phân loại sai khoản chuyển tiền 5 triệu cho chủ nhà thành "Chuyển tiền người thân". User chỉ nhận ra khi xem báo cáo tháng thấy biểu đồ bị sai lệch. Để sửa, user phải tự tìm lại giao dịch đó, bấm vào, chọn "Sửa danh mục" và tìm danh mục đúng trong một list rất dài. |
| **Correction** | **Khi user sửa, correction có được lưu/log/học lại không?**<br>Hệ thống có lưu correction cho *chính giao dịch đó*, nhưng với những lần chuyển tiền sau cho cùng người nhận (chủ nhà) với nội dung tương tự, Moni thỉnh thoảng vẫn không "học" được rule này và tiếp tục phân loại sai. Vòng lặp học (learning loop) từ user correction chưa khép kín. |

## 4. Viết finding thành quyết định

**Finding 1: Thiết kế Fallback cho truy vấn mơ hồ (Ambiguous Intent)**
```text
Khi user hỏi truy vấn chứa từ lóng/mơ hồ như "trà sữa", "linh tinh" (trigger),
AI không map được vào danh mục chuẩn và báo lỗi/trả lời lạc đề (failure),
hậu quả là user cảm thấy bot máy móc và từ bỏ việc chat với bot (impact).
Lỗi thuộc layer Intent + UX Recovery.
Nên sửa bằng low-confidence path: Khi không nhận diện được keyword, AI nên trích xuất từ khóa chưa hiểu và đưa ra options để user rẽ nhánh: "Bạn muốn tìm giao dịch thuộc danh mục nào: [Ăn uống], [Mua sắm], hay [Mở toàn bộ danh mục]?".
```

**Finding 2: Đóng vòng lặp học tập từ thao tác sửa lỗi của user (Correction Loop)**
```text
Khi user chủ động sửa danh mục cho một giao dịch chuyển khoản bị phân loại sai (trigger),
AI/product cập nhật cho giao dịch đó nhưng không apply rule cho các giao dịch tương lai (failure),
hậu quả là user phải sửa tay nhiều lần cùng một lỗi hàng tháng (như tiền nhà), gây bực bội (impact).
Lỗi thuộc layer Data-tool / Correction.
Nên sửa bằng tính năng Rule-based trong UX: Khi user đổi danh mục, hiện pop-up (hoặc toast có nút action) hỏi: "Tự động áp dụng danh mục [Thuê nhà] cho tất cả giao dịch đến [Tên người nhận này] trong tương lai?". Lưu lại rule này vào user preferences.
```

## 5. Sketch as-is / to-be

*(Phần sketch flow được mô tả chi tiết dưới dạng step-by-step)*

**Sketch 1: Xử lý intent "Tiền trà sữa" (Intent & Recovery)**

- **As-is (Flow hiện tại - Điểm gãy 🛑):**
  1. User: "Tháng này tốn bao nhiêu tiền trà sữa?"
  2. Moni (AI): "Tôi chưa tìm thấy kết quả phù hợp. Bạn có thể xem báo cáo chi tiêu tại đây." 🛑 *(AI bỏ cuộc)*
  3. User: Thoát bot, tự mở tab Báo cáo, click vào danh mục Ăn uống xem chi tiết.

- **To-be (Flow đề xuất - Path đã sửa ✅):**
  1. User: "Tháng này tốn bao nhiêu tiền trà sữa?"
  2. Moni (AI - Low confidence): "Moni chưa rõ 'trà sữa' thuộc nhóm nào. Ý bạn là:" 
     `[Nút: Cà phê/Thức uống]` `[Nút: Ăn uống]` `[Nút: Khác]` ✅ *(Fallback)*
  3. User: Bấm `[Cà phê/Thức uống]`.
  4. Moni: Hiển thị tổng tiền của danh mục 'Cà phê/Thức uống' và hỏi "Moni sẽ nhớ 'trà sữa' thuộc nhóm này cho lần sau nhé?"
  5. User: Bấm `[Đồng ý]`. *(Hệ thống lưu synonym map)*

**Sketch 2: Sửa danh mục bị phân loại sai (Correction Loop)**

- **As-is (Flow hiện tại - Điểm gãy 🛑):**
  1. User xem lịch sử: Giao dịch chuyển 5tr ghi chú "tien nha t6" bị bot xếp vào "Chuyển tiền".
  2. User thao tác: Bấm vào giao dịch -> Đổi danh mục thành "Thuê nhà".
  3. UI báo: "Cập nhật thành công".
  4. Tháng sau: User lại chuyển 5tr "tien nha t7" -> Bot lại xếp vào "Chuyển tiền" 🛑.

- **To-be (Flow đề xuất - Path đã sửa ✅):**
  1. User đổi danh mục từ "Chuyển tiền" -> "Thuê nhà".
  2. UI (AI - Correction rule): Hiển thị Toast thông báo: "Đã cập nhật danh mục. Tự động áp dụng [Thuê nhà] cho các giao dịch đến người nhận này?" 
     `[Nút: Bỏ qua]` `[Nút: Đồng ý]` ✅ *(Khép kín learning loop)*
  3. User: Bấm `[Đồng ý]`. 
  4. Tháng sau: Bot tự động tag "Thuê nhà".

## 6. Tự kiểm trước khi nộp
- [x] Có ít nhất 1 screenshot hoặc observation cụ thể (Đã dùng observation mô tả thực tế behavior của bot Moni).
- [x] Có đủ 4 paths hoặc nói rõ path nào chưa có trong product (Đã phân tích rõ Low-confidence đang bị khuyết và AI dễ nhảy vào Failure).
- [x] Finding được viết thành product decision, không chỉ là nhận xét (Viết theo format nguyên nhân - hệ quả - đề xuất sửa layer nào).
- [x] Sketch có as-is và to-be (Mô tả step-by-step logic để dev/designer đọc là hiểu).
- [x] Có một câu nói rõ finding này sẽ đổi gì trong SPEC (Trong finding có nói rõ đổi ở UX Recovery: thêm options, và đổi ở Correction layer: thêm tính năng lưu Rule).
