# Workshop 1 — Prioritization (RICE & 2x2 Matrix)

## 1. RICE Framework

**5 tính năng cốt lõi (Trích xuất từ MVP Boundary & PRD Day 17):**
1. **Chat & Timestamp Jump (Core):** AI Q&A đi kèm mốc thời gian nhảy chính xác đến đoạn video giải thích.
2. **Auto-Context Note-taking:** Nút Capture gom hình ảnh slide, transcript và câu trả lời của AI vào side-panel.
3. **Heatmap Fallback (Graceful Handover):** Hiển thị dải màu vàng trên timeline chỉ ra vùng video chứa từ khóa liên quan khi AI có độ tự tin thấp.
4. **Tính năng Upload/Hosting Video:** Cho phép sinh viên tải lên các video ngoại tuyến lên server riêng. (Out-of-Scope ban đầu)
5. **Collaborative Sharing:** Chia sẻ URL ghi chú + timestamp để học chung với bạn bè. (Out-of-Scope ban đầu)

| Tính năng | Reach (R) | Impact (I) | Confidence (C) | Effort (E) | RICE Score |
|---|---|---|---|---|---|
| **1. Chat & Timestamp Jump** | 500 | 3.0 | 80% | 3.0 | **400.0** |
| **2. Auto-Context Note-taking** | 250 | 2.0 | 50% | 2.0 | **125.0** |
| **3. Heatmap Fallback** | 400 | 1.0 | 80% | 1.0 | **320.0** |
| **4. Upload/Hosting Video** | 100 | 2.0 | 50% | 6.0 | **16.7** |
| **5. Collaborative Sharing** | 50 | 0.5 | 50% | 4.0 | **3.1** |

*Giải thích thông số (tuân thủ quy tắc Day 20):*
- **Reach:** Giả định tập user pilot ban đầu là 1000 người/quý. Theo quy tắc Reach Optimism, discount 50% thành 500 cho tính năng phổ biến nhất. Các tính năng phụ bị discount tiếp.
- **Impact:** Chat & Timestamp Jump được 3.0 (Massive) vì giải quyết dứt điểm pain-point mất 30 phút tua video. Heatmap được 1.0 (Medium) vì là fallback.
- **Confidence:** Tính năng Chat và Heatmap đã được validate qua survey/user interview (80%). "Note-taking", "Upload/Hosting", và "Sharing" chưa test thực tế (max 50% theo quy tắc).
- **Effort:** Đã nhân 1.5x buffer (bao gồm QA, fix bug tương thích các nền tảng LMS). Upload/Hosting Effort cao nhất (6.0 person-months) vì phải xây dựng hệ thống quản lý server, lưu trữ video.

## 2. 2x2 Value-Effort Matrix

Dựa vào bảng RICE score, lập phân bổ trên ma trận Value-Effort:

```text
              Effort
            Low         High
          ┌────────┬────────┐
     High │ Quick  │Strategic│
          │  Wins  │  Bets   │
          │  (#3)  │  (#1)   │
   Value  ├────────┼────────┤
     Low  │Fill-ins│  Non-   │
          │  (#2)  │starters │
          │        │(#4, #5) │
          └────────┴────────┘
```

**Chiến lược hành động:**
- **Quick Wins (Làm ngay):** **(#3) Heatmap Fallback**. Mặc dù Value không cao bằng tính năng Core, nhưng Effort cực thấp. Ra mắt sớm mang lại safety-net bảo vệ UX hiệu quả khi AI ảo giác.
- **Strategic Bets (Moat dài hạn):** **(#1) Chat & Timestamp Jump**. Effort cao nhưng cung cấp AHA moment. Đây là trụ cột của toàn bộ MVP, buộc phải tập trung nguồn lực lớn nhất để làm đúng.
- **Fill-ins (Làm khi rảnh):** **(#2) Auto-Context Note-taking**. Value mức khá nhưng chưa test nên rủi ro cao. Làm khi có thời gian sau khi Core Feature đã ổn định.
- **Non-starters (VỨT sọt rác):** **(#4) Upload/Hosting Video** và **(#5) Collaborative Sharing**. Value/Reach quá bé mà Effort lại khổng lồ (4-6 tháng). Điều này tái xác nhận việc đưa 2 tính năng này vào mục "Out-of-Scope" trong PRD là quyết định sống còn.
