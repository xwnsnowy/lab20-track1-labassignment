# Workshop 2 — Now/Next/Later Roadmap

## Mạch logic ưu tiên
Dựa trên kết quả chấm RICE và Ma trận Value-Effort, Roadmap tập trung vào việc giải quyết nỗi đau lớn nhất (tìm kiếm kiến thức) trước, sau đó mới mở rộng sang các tiện ích bổ trợ.

---

## 🟢 NOW
*Tập trung vào Core Value và bảo vệ trải nghiệm người dùng.*

### 1. Vấn đề: Sinh viên mất quá nhiều thời gian rà soát (scrubbing) video thủ công.
- **Giải pháp:** Xây dựng hệ thống **Semantic Video Search & Jump**. Cho phép đặt câu hỏi bằng ngôn ngữ tự nhiên và AI điều khiển trình phát video nhảy đúng đến giây giảng viên giải thích.
- **Mục tiêu:** Đạt được "Aha Moment" đầu tiên khi user tiết kiệm được 15-30 phút tìm kiếm.

### 2. Vấn đề: AI đôi khi phản hồi sai hoặc ảo giác (hallucination), làm mất lòng tin của user.
- **Giải pháp:** Triển khai **Heatmap Fallback (Graceful Handover)**. Khi độ tự tin của AI thấp (<0.65), thay vì trả lời sai, hệ thống sẽ khoanh vùng các dải màu trên thanh timeline để user tự rà soát trong phạm vi hẹp.
- **Mục tiêu:** Giữ chân người dùng kể cả khi công nghệ AI chưa hoàn hảo.

---

## 🟡 NEXT
*Mở rộng tiện ích để tăng tính Lock-in (giữ chân) người dùng.*

### 1. Vấn đề: Đứt gãy luồng tư duy khi phải chuyển đổi tab giữa video và ứng dụng ghi chú.
- **Sẽ làm:** Phát triển **Auto-Context Side-panel**. Tích hợp một bảng ghi chú ngay cạnh video, cho phép "Capture" ảnh slide và transcript đính kèm timestamp chỉ bằng một nút bấm.
- **Ghi chú:** Sẽ bắt đầu thực hiện ngay sau khi hệ thống Jump tới Timestamp ở giai đoạn NOW đã ổn định.

---

## ⚪ LATER
*Tầm nhìn dài hạn, có thể thay đổi tùy theo phản hồi của thị trường.*

### 1. Vấn đề: Nhu cầu học từ video cá nhân (offline) hoặc các kho lưu trữ riêng của trường.
- **Có thể làm:** Xây dựng hạ tầng **Video Hosting & Transcoding** để xử lý các file video tự tải lên.
- **Rủi ro:** Chi phí vận hành rất cao. **Có thể bỏ** nếu mô hình Extension "ký sinh" trên YouTube/Canvas hiện tại đã đủ đáp ứng 80% nhu cầu.

### 2. Vấn đề: Việc học cá nhân với AI thiếu sự tương tác và hỗ trợ từ cộng đồng.
- **Có thể làm:** Tính năng **Collaborative Learning Workspace**. Cho phép chia sẻ bộ ghi chú có gắn timestamp cho nhóm bạn cùng lớp.
- **Ghi chú:** Chỉ thực hiện khi đã có lượng người dùng cá nhân đủ lớn để tạo hiệu ứng mạng lưới. **Có thể bỏ** nếu user ưu tiên sự riêng tư trong học tập.

---

## Giải thích lựa chọn (Rationale)
- **Tại sao đưa Heatmap vào NOW?** Đây là "Quick Win" trong ma trận Value-Effort. Nó giải quyết rủi ro lớn nhất của sản phẩm AI là sự thiếu chính xác với chi phí phát triển thấp.
- **Tại sao đưa Upload Video vào LATER?** Theo phân tích RICE, đây là "Non-starter" ở giai đoạn đầu do tốn quá nhiều Effort (6 tháng) và chi phí vận hành lớn, dễ làm startup phá sản trước khi tìm thấy PMF.
