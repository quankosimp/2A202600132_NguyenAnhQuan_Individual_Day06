# Individual Reflection — [Họ và Tên] ([Mã Học Viên])

## 1. Role (Vai trò)
UI Designer + Tester
## 2. Phần phụ trách cụ thể
- Chuyển từ UI design bằng Kivy sang HTML/CSS và FastAPI
- Kiểm tra cách OCR đơn thuốc từ ảnh: Thử bằng PaddleOCR framework và dùng API Gemini -> Dùng Gemini

## 3. SPEC mạnh/yếu
[Phân tích bản SPEC của nhóm: Phần nào làm tốt nhất? Phần nào yếu nhất? Giải thích cụ thể lý do vì sao.]
- **Mạnh nhất (nhìn từ code):** SPEC phần nhắc thuốc và xử lý trạng thái đã bám khá sát implementation. Trong code đã có flow end-to-end: scan -> cross-check -> sinh schedule -> tạo reminder, có trạng thái `PENDING/RINGING/SNOOZED/TAKEN/MISSED`, có snooze 5 phút và giới hạn số lần nhắc (`web_api/app.py`). Ngoài ra agent được tách tool rõ ràng (`triage_symptom`, `get_schedule`, `check_adherence` trong `ai_core/tools.py`) và system prompt ép gọi tool theo ngữ cảnh (`ai_core/system_prompt.txt`). Điều này cho thấy SPEC mạnh ở chỗ định hình được luồng sản phẩm đủ cụ thể để code demo chạy được.
- **Yếu nhất (nhìn từ code):** Chưa có luồng bắt buộc bác sĩ/dược sĩ duyệt correction, và chưa có luồng tích hợp vào app Vinmec.

## 4. Đóng góp cụ thể khác (ngoài mục 2)
- Làm slide và quay video demo.

## 5. Điều học được
- Cách demo app trên mobile, xây luồng demo UI bằng html/css + FastAPI.
- AI không giỏi trong việc code UI.
## 6. Nếu làm lại, đổi gì?
- Xác định rõ app này hướng tới tích hợp vào app chính Vinmec, và xác định rõ cách design UI từ ban đầu.

## 7. AI giúp gì / AI sai (mislead) gì?
- **Giúp ích:** Hỗ trợ viết code để chuyển đổi kĩ thuật và fix bug.
- **Sai / Mislead:** Có một lỗi trong  UI mà AI không thể fix được(lỗi nút ấn không thể ấn được dù nó nằm trong flow) dù có prompt fix bug nhiều lần. 
