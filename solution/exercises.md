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

> Sau quá trình chạy thử nhiều lần thì em nhận thấy ở mức độ temperature trong khoảng từ 0.0, 0.5 và 1.0 thì các nội dung phản hồi khá tương tự nhau. Ở 0.0 đưa ra các thông tin số liệu mô tả, còn ở 0.5, 1.0 thì trả về nội dung khá giống với ở mức 0.0 nhưng có lối tả, chi tiết khác đi một chút. Còn ở 1.5, các nội dung có tính thay đổi không chỉ ở hang Sơn Đoòng mà đôi khi là cà phê, lúa gạo ở Việt Nam, có tính đa dạng hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

> Theo em, tùy thuộc vào nhu cầu và đối tượng khách hàng để thiết lập temperature thích hợp. Đối với các phản hồi yêu cầu tính chính xác cao như trong y tế, ngân hàng, ... thì cần đặt ở 0.0 - 0.5. Đối với các tác vụ cần trôi chảy trong giao tiếp có thể đặt ở 0.5-1.0. Còn đối với các tác vụ cần sự sáng tác, thì lúc này có thể thiết lập ở mức trên 1.0

---

### Bài tập 2.2 — Đánh Đổi Chi Phí

Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

> Tổng tokens/ngày = 10,000 × 3 × 350 = 10,500,000 tokens.
>
> Chi phí GPT-4o: $105/ngày, GPT-4o-mini: $6.30/ngày.
>
> GPT-4o đắt hơn khoảng 16.7 lần .

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

> - Các tác vụ yêu cầu suy luận phức tạp, phân tích chuyên sâu, ví dụ: tư vấn pháp lý, chẩn đoán y tế, viết code phức tạp, ... khi mà chất lượng output ảnh hưởng trực tiếp đến quyết định quan trọng và sai sót có chi phí lớn hơn nhiều so với tiền API.
> - Các tác vụ đơn giản, lặp lại với khối lượng lớn, ví dụ: phân loại email, trả lời FAQ, tóm tắt nội dung ngắn, trích xuất thông tin có cấu trúc, .. mô hình mini cho kết quả đủ tốt mà tiết kiệm gấp 16 lần chi phí.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

> - Streaming quan trọng khi phản hồi của LLMs tương tác trực tiếp với người dùng giúp tăng trải nghiệm người dùng: giảm thời gian chờ đợi, người dùng có thể đọc được phản hồi ngay thay vì chờ đợi
> - Non-streaming phù hợp với các tác vụ xử lý ngầm, không có sự tương tác trực tiếp của người dùng hoặc khi hệ thống cần trích xuất dữ liệu có định dạng cấu trúc nghiêm ngặt (như JSON, XML) đòi hỏi tính toàn vẹn của toàn bộ đoạn văn bản trước khi đưa vào các bước phân tích

## Danh Sách Kiểm Tra Nộp Bài

- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
