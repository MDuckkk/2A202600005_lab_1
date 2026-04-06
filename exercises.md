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
> *Câu trả lời của bạn*
Temperature thấp (0.0): Mô hình đưa ra câu trả lời có tính chính xác cao, cấu trúc chặt chẽ.

Temperature trung bình (0.5 - 1.0): Mô hình bắt đầu trở nên sáng tạo hơn nhưng bắt đầu xuất hiện các thông tin sai lệch (hallucination), ví dụ như cây cà phê 300 tuổi.

Temperature cao (1.5): Sự hỗn loạn tăng lên rõ rệt khi mô hình kết hợp các dữ liệu sai một cách ngẫu hứng hơn, cho thấy khi chỉ số này càng cao, tính ngẫu nhiên và độ tin cậy của thông tin càng trở nên khó kiểm soát.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Câu trả lời của bạn*
Đối với chatbot hỗ trợ khách hàng, em sẽ để mức temperature trong khoảng từ 0.0 đến 0.2 để đảm bảo tính chính xác tuyệt đối và sự nhất quán trong các câu trả lời về chính sách hay thông số kỹ thuật mà khách hàng cần hỏi. Việc hạn chế sự ngẫu nhiên sẽ giúp ngăn chặn tình trạng chatbot tự sáng tạo thông tin sai lệch, giúp duy trì uy tín cho doanh nghiệp.
---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Câu trả lời của bạn*
Với giá GPT-4o: input: 2.5$, output: 10$
Với giá GPT-4o-mini: input: 0.15$, output: 0.6$

Ta có: 10,000 × 3 × 350 = 10,500,000 tokens/ngày
Nếu input = output = 50/50 thì ta có mỗi loại: 5.25M tokens
Với GPT-4o:
Input: 5.25 × 2.50 = $13.125
Output: 5.25 × 10.00 = $52.50
=> Tổng: $65.63/ngày

Với GPT-4o-mini:
Input: 5.25 × 0.15 = $0.7875
Output: 5.25 × 0.60 = $3.15
=> Tổng: $3.94 / ngày

Vậy GPT-4o đắt hơn GPT-4o-mini tầm 16.6 lần

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*
GPT-4o đáng dùng trong các bài toán phức tạp như phân tích code hoặc xử lý logic nhiều bước, nơi độ chính xác cao quan trọng hơn chi phí. Ngược lại, GPT-4o-mini phù hợp cho chatbot, FAQ hoặc RAG cơ bản vì chi phí thấp và dễ scale, dù chất lượng có thể kém hơn một chút.
---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Câu trả lời của bạn*
Streaming quan trọng nhất trong các ứng dụng cần trải nghiệm phản hồi nhanh theo thời gian thực như chatbot, AI viết nội dung hoặc trợ lý code, nơi người dùng muốn thấy kết quả xuất hiện dần thay vì chờ toàn bộ hoàn tất. Ngược lại, non-streaming phù hợp hơn khi cần kết quả hoàn chỉnh, ổn định ngay từ đầu như gọi API backend hoặc các tác vụ yêu cầu kiểm tra output chính xác trước khi trả về.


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
