# Financial Report Summarizer

Pipeline Python tự động trích xuất và tóm tắt báo cáo thường niên (annual report)
bằng LLM API — giảm thời gian đọc thủ công các báo cáo tài chính dài hàng trăm trang.

## Mục đích

Báo cáo thường niên của doanh nghiệp niêm yết thường dài 100–300 trang. Project này
tự động hóa việc trích xuất các phần quan trọng (thông điệp ban lãnh đạo, phân tích
hoạt động kinh doanh...) và tóm tắt lại thành các gạch đầu dòng ngắn gọn, tập trung
vào doanh thu, lợi nhuận, rủi ro và định hướng chiến lược.

## Công nghệ sử dụng

- Python 3
- pdfplumber — trích xuất text từ file PDF theo khoảng trang
- Google Gemini API — tóm tắt nội dung bằng LLM

## Các bước thực hiện

1. Tải file PDF báo cáo thường niên (nguồn: trang IR của công ty).
2. Xác định khoảng trang của từng phần cần tóm tắt dựa theo mục lục báo cáo.
3. Dùng pdfplumber trích xuất text từ các trang tương ứng.
4. Gửi đoạn text trích xuất lên Gemini API kèm prompt yêu cầu tóm tắt tập trung
   vào doanh thu, lợi nhuận, rủi ro và định hướng.
5. Lưu kết quả tóm tắt của từng phần vào file text.
6. Đối chiếu bản tóm tắt AI với nội dung gốc để đánh giá độ chính xác.
7. Trình bày lại kết quả dưới dạng báo cáo Word để dễ đọc và chia sẻ.

## Ví dụ kết quả

Đã chạy thử với Báo cáo thường niên 2025 của FPT (232 trang), tóm tắt 2 phần:
"Thông điệp Ban lãnh đạo" và "Phân tích hoạt động kinh doanh". Kết quả mẫu xem tại
[`summary_output.txt`](./summary_output.txt).

Bản trình bày dạng báo cáo (Word): [`BaoCao_FPT_2025_Tomtat.docx`](./BaoCao_FPT_2025_Tomtat.docx)

## Đánh giá kết quả

So sánh bản tóm tắt AI với nội dung gốc:
- Các số liệu tài chính cụ thể (doanh thu, lợi nhuận, EPS...) được trích xuất chính xác.
- Khi đoạn trích không chứa đủ dữ liệu chi tiết, mô hình chủ động ghi nhận điều đó
  thay vì suy diễn hoặc bịa số — một dấu hiệu tốt về độ tin cậy.
- Cần đối chiếu lại với báo cáo gốc trước khi dùng số liệu cho mục đích ra quyết định,
  vì mô hình có thể bỏ sót ngữ cảnh nằm ngoài phạm vi trang được trích xuất.

## Hướng phát triển tiếp theo

- Tự động xác định trang của từng mục từ mục lục thay vì nhập tay số trang.
- Chạy thử với báo cáo của nhiều công ty khác nhau để kiểm tra tính tổng quát.
- Thêm bước so sánh tự động (LLM chấm điểm độ chính xác của chính LLM khác).
