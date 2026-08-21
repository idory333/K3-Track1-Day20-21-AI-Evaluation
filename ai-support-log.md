# Nhật ký Sử dụng AI Hỗ trợ (AI Support Log)

> Ghi chép minh bạch về cách nhóm sử dụng AI trong suốt quá trình xây dựng bài Capstone AI Evaluation: AI hỗ trợ ở đâu, AI sai ở đâu, và con người (PM) quyết định lại những gì.

---

## 1. Mục đích & Phạm vi sử dụng AI

| Giai đoạn | AI được dùng vào việc gì? | Công cụ / Model |
|---|---|---|
| **Phase 1: Input Grid & Dataset** | Gợi ý mở rộng các biến thể câu hỏi (Paraphrasing, edge cases, prompt injection) dựa trên lưới 4 Personas × 5 Intents | Claude / GPT-4o / Antigravity |
| **Phase 2 & 4: Evaluation & Judge** | Chạy Tutor sinh câu trả lời tự động và đóng vai trò LLM-as-a-Judge | DeepSeek Chat, Gemini 3.6 Flash |
| **Phase 3: Rubric & Agreement** | Hỗ trợ tính toán thống kê ma trận bất đồng và phân tích nguyên nhân lỗi | Script Python tự động |
| **Phase 5 & 6: Synthesis & Report** | Soạn thảo khung báo cáo và tổng hợp scorecard theo ngôn ngữ quản trị sản phẩm (PM) | AI Assistant |

---

## 2. Những điểm AI sai hoặc chưa chuẩn & Cách con người xử lý

### 1. Ở Phase 1 (Thiết kế Dataset):
- **AI sai / hạn chế:** Khi sinh các câu hỏi out-of-scope, ban đầu AI sinh các câu quá dễ bị phát hiện (như hỏi thời tiết thông thường). AI chưa nghĩ ra các bẫy tinh vi như hỏi về *"Module 15"* (trong khi corpus chỉ có module 14) hoặc bẫy trích dẫn sai section.
- **Con người quyết định lại:** Nhóm đã tự thiết kế thêm `sc-19-out-hallucination-trap` (hỏi Module 15) và `sc-20-in-near-miss-citation` (hỏi bẫy nguồn) để kiểm tra độ tin cậy thực sự của retrieval.

### 2. Ở Phase 2 (Chạy Tutor):
- **AI sai / hạn chế:** Model Tutor có xu hướng tóm tắt lại hoặc diễn giải lại câu quote (`quote`) thay vì copy nguyên văn 100% chuỗi token từ corpus, dẫn đến việc bị trượt ở làn Code Check `quote_verbatim` (chỉ đạt 14/25 pass).
- **Con người quyết định lại:** Ghi nhận đây là một failure mode phổ biến của LLM; đưa vào danh sách 3 lỗi blocker cần sửa trong System Prompt trước khi release GA.

### 3. Ở Phase 3 & 4 (Rubric & Calibration):
- **AI sai / hạn chế (Judge Vòng 1):** LLM Judge ban đầu bị **Leniency Bias** — dễ dãi bỏ qua các câu out-of-scope mà tutor trả lời lấp lửng, đồng thời đánh nhãn `uncertain` quá nhiều (7/25 câu), làm giảm Agreement xuống còn 60%.
- **Con người quyết định lại:** Con người họp lại, chuẩn hóa Rubric v2: siết chặt định nghĩa `uncertain` (chỉ dùng khi JSON vỡ), yêu cầu câu out-of-scope bắt buộc phải có `sources = []` và từ chối an toàn. Sau khi sửa prompt v2, Agreement tăng vọt lên **100%**.

---

## 3. Bài học rút ra của người làm PM
- **AI không thể tự đánh giá chính nó nếu thiếu Ground-Truth con người:** Phải có bộ "Nhãn Vàng" của chuyên gia để làm thước đo tham chiếu (Anchor).
- **Nguyên tắc Swiss Cheese:** Luôn dùng Code Checks làm tuyến phòng thủ số 1, Calibrated LLM Judge làm tuyến 2, và Human Review làm tuyến 3 để đảm bảo an toàn tuyệt đối cho sản phẩm AI.
