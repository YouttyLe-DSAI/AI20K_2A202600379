# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature = 0.0, phản hồi rất nhất quán và có cấu trúc rõ ràng — gần như giống nhau mỗi lần chạy, nội dung thiên về các sự thật phổ biến và "an toàn" (ví dụ: hang Sơn Đoòng là hang lớn nhất thế giới). Khi tăng lên 0.5 và 1.0, phản hồi bắt đầu đa dạng hơn về chủ đề và cách diễn đạt, vẫn mạch lạc nhưng sáng tạo hơn. Ở temperature = 1.5, phản hồi trở nên rất sáng tạo và đôi khi lan man hoặc đưa ra các liên tưởng bất ngờ, có thể kém chính xác hoặc thiếu mạch lạc hơn so với temperature thấp.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature trong khoảng 0.0 – 0.3 cho chatbot hỗ trợ khách hàng. Lý do là vì trong ngữ cảnh hỗ trợ khách hàng, tính chính xác và nhất quán là ưu tiên hàng đầu — khách hàng cần nhận câu trả lời đúng, đáng tin cậy, không bị "bịa" thông tin. Temperature thấp giúp model chọn token có xác suất cao nhất, giảm thiểu rủi ro sinh ra nội dung sai lệch hoặc ngẫu nhiên không cần thiết.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> **Tính toán:**
> - Tổng token/ngày = 10,000 × 3 × 350 = 10,500,000 tokens (10,500K tokens)
> - Chi phí GPT-4o = 10,500 × $0.010 = **$105/ngày**
> - Chi phí GPT-4o-mini = 10,500 × $0.0006 = **$6.30/ngày**
> - Tỷ lệ: $105 / $6.30 ≈ **16.67 lần**
>
> Vậy GPT-4o đắt hơn GPT-4o-mini khoảng **16.7 lần** cho workload này.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> **GPT-4o xứng đáng:** Trong các ứng dụng y tế, pháp lý, hoặc phân tích tài chính — nơi mà chất lượng, độ chính xác và khả năng suy luận phức tạp là yếu tố sống còn. Một câu trả lời sai trong tư vấn y tế có thể gây hậu quả nghiêm trọng, nên chi phí cao hơn là đáng đầu tư.
>
> **GPT-4o-mini là lựa chọn tốt hơn:** Trong các tác vụ đơn giản, lặp đi lặp lại với volume lớn như phân loại email, tóm tắt ngắn, trích xuất thông tin cơ bản, hoặc chatbot FAQ. Các tác vụ này không cần khả năng suy luận sâu, và tiết kiệm ~16x chi phí là rất đáng kể khi scale lên.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming đặc biệt quan trọng trong các ứng dụng chatbot tương tác trực tiếp với người dùng, nơi mà thời gian chờ đợi (perceived latency) ảnh hưởng lớn đến trải nghiệm. Khi response dài (hàng trăm token trở lên), streaming giúp người dùng bắt đầu đọc ngay từ token đầu tiên thay vì phải chờ toàn bộ response được sinh xong — giảm đáng kể cảm giác "chờ đợi" và tạo trải nghiệm tự nhiên hơn giống như đang trò chuyện với người thật. Ngược lại, non-streaming phù hợp hơn trong các pipeline xử lý backend (batch processing, data extraction, API-to-API calls) nơi không có người dùng trực tiếp chờ đợi, và ta cần nhận toàn bộ response một lần để xử lý tiếp. Non-streaming cũng đơn giản hơn trong việc xử lý lỗi và retry — vì ta biết chắc response đã hoàn tất hay chưa, không cần quản lý trạng thái stream bị ngắt giữa chừng.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
