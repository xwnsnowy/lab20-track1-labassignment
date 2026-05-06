# Workshop 4 — Dependency Map & Critical Path

## 1. 3 External Dependencies (Bản đồ rủi ro)

Mô hình AI startup "ký sinh" qua Browser Extension có độ rủi ro rất cao về sự phụ thuộc vào bên thứ ba. Dưới đây là 3 "thanh gươm Damocles" đang treo trên đầu dự án và Plan B tương ứng:

### 🔴 Dependency 1: OpenAI / Anthropic API (Tier 1 - Critical)
- **Worst-case scenario:** API provider bị sập (downtime), siết rate-limit đột ngột (từ 500 req/min xuống 50 req/min), hoặc tăng giá x5 ngay giữa cao điểm mùa thi của sinh viên. Dự án sẽ "chết" ngay trong ngày.
- **Plan B:** Xây dựng sẵn Abstraction Layer bằng thư viện LiteLLM. Nếu Anthropic/OpenAI có biến, hệ thống tự động switch sang dùng Gemini 1.5 Flash chỉ bằng 1 dòng config (đã nạp sẵn tiền vào Google Cloud). Đồng thời, triển khai Redis Caching Layer để cache lại 60% các câu hỏi lý thuyết trùng lặp của sinh viên.
- **Cost:** 1 tuần dev để viết Abstraction Layer + Caching. Tốn ~$50/tháng duy trì tài khoản API dự phòng.

### 🟡 Dependency 2: Google Chrome Web Store (Tier 2 - Important)
- **Worst-case scenario:** Google thay đổi chính sách quyền riêng tư của Extension (Manifest V3) hoặc gỡ Extension khỏi Store vì lý do "quét dữ liệu (scraping) trái phép" mà không báo trước.
- **Plan B:** Code base được thiết kế cross-browser. Có sẵn bản build cho Firefox Add-on và Microsoft Edge. Đồng thời, chuẩn bị sẵn file cài đặt thủ công `.crx` tải trực tiếp từ Landing Page của sản phẩm, đi kèm video 1 phút hướng dẫn sinh viên bật "Developer Mode" để cài đặt ép buộc.
- **Cost:** 1.5 tuần dev để test tương thích trên Firefox/Edge và viết script tự động đóng gói file `.crx`.

### 🟡 Dependency 3: Hệ thống LMS của Trường Đại học (Tier 2 - Important)
- **Worst-case scenario:** Đội ngũ IT của trường đại học phát hiện Extension chèn (inject) code lạ vào trình phát video Canvas/Blackboard của họ, nên họ cập nhật Content Security Policy (CSP) chặn đứng Extension.
- **Plan B:** Triển khai phương án "Graceful Degradation". Nếu LMS bị chặn, Extension tự động chuyển trọng tâm báo cho user biết hãy xem các bài giảng trên YouTube Academic. Song song đó, có sẵn mã nguồn dạng **Userscript (Tampermonkey)** — vì Userscript hoạt động ở tầng thấp hơn, rất khó bị các hệ thống LMS chặn so với Extension thông thường.
- **Cost:** 1 tuần dev để viết và maintain file Userscript dự phòng.

---

## 2. Critical Path (Đường găng dự án)

Trong AI Startup, không phải cứ code giao diện đẹp là xong. Nếu **Luật pháp (Legal)** và **Dữ liệu (Data)** không thông, mọi thứ đều vô nghĩa.

### Danh sách các Tasks cho cột NOW:
- **T1:** Legal Compliance (Rà soát luật bản quyền: Khẳng định Extension không lưu trữ video, chỉ xử lý in-memory để lách luật bản quyền của trường).
- **T2:** Data Pipeline (Xây dựng luồng trích xuất Audio stream và Subtitles trực tiếp từ trình duyệt).
- **T3:** AI Integration (Tích hợp Whisper API để dịch Audio -> Text và LLM để tra cứu).
- **T4:** Extension Core (Viết logic điều khiển thanh cuộn video - Seekbar và Inject UI).
- **T5:** Heatmap Fallback (Vẽ dải màu vàng cảnh báo khi AI trả lời tự tin thấp).
- **T6:** UI/UX Design & Polish (Chỉnh chu giao diện Side-panel).
- **T7:** Marketing Landing Page (Trang web giới thiệu để sinh viên tải app).

### Sơ đồ Critical Path (Những tasks không thể song song, trễ 1 ngày = trễ Launch 1 ngày):

```text
[T1] Legal Compliance 
        ↓ (Blocking)
[T2] Data Pipeline 
        ↓ (Blocking)
[T3] AI Integration 
        ↓ (Blocking)
[T4] Extension Core 
        ↓ (Blocking)
[T5] Heatmap Fallback 
        ↓
    🚀 LAUNCH
```

### Buffer Tasks (Các tasks chạy song song, không nằm trên Critical Path):
- **T6 (UI/UX Design)** và **T7 (Marketing)** là các task có "slack time". 
- *Chiến lược thực thi:* Designer có thể làm UI/UX song song với lúc Dev đang loay hoay giải quyết bài toán Data Pipeline. Không để Dev bị phân tâm bởi việc "chỉnh nút bấm cho đẹp" (T6) khi luồng dữ liệu AI (T2, T3) chưa chạy mượt.

---

## Tự kiểm tra (Sanity Check theo Rule Day 20)
- ✅ **Có Plan B rõ ràng không?** Có, nêu đích danh vendor thay thế (LiteLLM, Gemini, Firefox, Userscript) và chi phí thực thi. Không ghi chung chung "tìm cách khác".
- ✅ **Plan B có deploy được trong 7 ngày không?** Có, các cost estimate chỉ từ 1 đến 1.5 tuần dev.
- ✅ **Critical Path có Legal + Data không?** Đã đặt **Legal Compliance** ở vị trí số 1 (chặn mọi task khác), và Data Pipeline ở vị trí số 2.
- ✅ **UI/UX có nằm ngoài đường găng không?** Chính xác, UI/UX và Marketing được đưa vào Buffer Tasks để chạy song song.
