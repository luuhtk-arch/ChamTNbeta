# Chấm TN V.1.1.060

## Sửa Gemini AI hậu kiểm
- Public Gemini API Interactions v1beta sử dụng `response_format` là một đối tượng `TextResponseFormat`, không phải mảng.
- Giữ model `gemini-3.8-flash`, `store:false`, input text + ảnh crop và `Api-Revision: 2026-05-20`.
- Kiểm tra API Key bằng một yêu cầu Interactions nhỏ có JSON schema, thay vì chỉ gọi Models GET.
- Phân loại lỗi HTTP/network/model response; lưu status, API status, category, thông điệp, request ID, Retry-After, số lần thử và thời điểm. Không lưu API Key trong nhật ký.
- Tự thử lại tối đa 2 lần bổ sung cho lỗi mạng, timeout, HTTP 408, 429 và 5xx. Dùng exponential backoff + jitter; tôn trọng Retry-After tối đa 30 giây. Không tự thử lại 400/401/403/404.
- Lần chạy tiếp theo chỉ xử lý PENDING/ERROR, không gửi lại các ca ACCEPTED/UNRESOLVED.
- Mục Kết quả có bảng chi tiết lỗi Gemini theo từng phiếu/câu/cột, nhóm theo loại và hiển thị request ID nếu Google trả về.

## Không thay đổi
`scanner.worker.js` được giữ nguyên. Các hàm OpenCV, nhận dạng và tính điểm (`scoreRecord`) không bị thay đổi.

## Chẩn đoán
- HTTP 400: xem nội dung lỗi yêu cầu; phiên bản này đã sửa `response_format` cho public Gemini API.
- HTTP 401: kiểm tra API Key.
- HTTP 403: kiểm tra quyền, API/billing hoặc giới hạn key/referrer.
- HTTP 404: kiểm tra tên mô hình/endpoint.
- HTTP 429: quota/rate limit; phiên bản tự backoff tối đa 2 lần.
- HTTP 5xx/408, mạng/CORS: tự thử lại tối đa 2 lần.
- Lỗi CORS thường chỉ hiện `Failed to fetch`; thử nút Kiểm tra API và kiểm tra key restriction/referrer trong Google AI Studio.

Kiểm thử trực tiếp bằng Gemini cần API Key hợp lệ và mạng Internet; gói phát hành không chứa API Key.
