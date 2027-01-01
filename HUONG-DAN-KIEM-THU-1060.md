# Hướng dẫn kiểm thử – Chấm TN V.1.1.060

## Mục tiêu
Sửa đường gọi Gemini Interactions API, làm rõ lỗi theo từng vùng crop và thêm cơ chế thử lại có giới hạn. Không thay đổi OpenCV, nhận dạng phiếu hoặc công thức tính điểm.

## 1. Cập nhật ứng dụng
1. Sao lưu bản đang dùng.
2. Giải nén `Cham-TN_V.1.1.060.zip`.
3. Tải toàn bộ nội dung thư mục `Cham-TN_V.1.1.060` lên hosting.
4. Nếu website đã cài PWA, đóng ứng dụng và mở lại để Service Worker nhận cache `v1.1.060`.
5. Giữ URL Cloudflare thống kê riêng của website trong `usage-stats-config.js` nếu trước đây đã cấu hình.

## 2. Kiểm tra Gemini API Key
1. Vào **Thiết lập → Cài đặt Gemini AI**.
2. Kiểm tra API Key đã lưu trên thiết bị hoặc dán lại key.
3. Bấm **Kiểm tra API (gửi thử yêu cầu nhỏ)**.
4. Chờ thông báo kết nối thành công hoặc mở trạng thái để xem mã lỗi.

Nút kiểm tra hiện gửi một request nhỏ qua đúng `POST https://generativelanguage.googleapis.com/v1beta/interactions`, với `store:false` và structured output. Request kiểm tra có thể tiêu thụ một lượng token nhỏ.

## 3. Chạy lại 35 trường hợp lỗi cũ
Sau khi cập nhật, không cần chấm lại ảnh và không cần nhập lại API Key nếu key vẫn hợp lệ:
1. Vào **Kết quả**, chọn đúng phiên và phòng/lớp đã chạy AI trước đó.
2. Bấm **Thử lại ... lỗi**. Ứng dụng chỉ gửi những mục `PENDING` hoặc `ERROR`; các mục đã `ACCEPTED` không gửi lại.
3. Nếu còn lỗi, mở **Chi tiết lỗi Gemini** để xem từng mục, mã HTTP, loại lỗi, thông điệp Google và request ID (nếu response cung cấp).

## 4. Quy tắc thử lại
- Tự thử lại tối đa **2 lần bổ sung** (tối đa 3 lần gọi cho một crop) đối với lỗi mạng/CORS dạng kết nối gián đoạn, timeout, HTTP 408, 429 và 5xx.
- Khoảng chờ tăng dần khoảng 1 giây rồi 2 giây, có jitter; nếu máy chủ trả `Retry-After`, ứng dụng tôn trọng tối đa 30 giây. Nếu máy chủ yêu cầu chờ lâu hơn, ứng dụng dừng tự thử lại để không khóa giao diện quá lâu.
- HTTP 400, 401, 403, 404 và phản hồi JSON không hợp lệ **không tự thử lại** vì phải sửa nội dung yêu cầu, API Key, quyền, mô hình hoặc cấu hình trước.
- Giáo viên có thể bấm nút thử lại thủ công sau khi đã khắc phục nguyên nhân. Không có vòng lặp thử lại vô hạn.

## 5. Đọc mã lỗi
| Lỗi | Ý nghĩa thường gặp | Xử lý |
|---|---|---|
| HTTP 400 | Body/structured output không hợp lệ | V.1.1.060 đã sửa `response_format` về object theo public Gemini API; nếu còn, xem thông điệp máy chủ |
| HTTP 401 | API Key không hợp lệ/hết hiệu lực | Tạo hoặc dán lại API Key |
| HTTP 403 | Key bị giới hạn, không có quyền, API/billing chưa bật | Kiểm tra Google AI Studio, quyền API, HTTP referrer restriction và billing |
| HTTP 404 | Sai tên model hoặc endpoint | Kiểm tra tên mô hình/đường dẫn |
| HTTP 408 | Máy chủ hết thời gian chờ | App tự thử lại tối đa 2 lần |
| HTTP 429 | Vượt RPM/TPM/quota hoặc billing/spend cap | Kiểm tra quota và billing; app backoff rồi thử lại tối đa 2 lần |
| HTTP 5xx | Gemini gặp lỗi máy chủ tạm thời | App tự thử lại tối đa 2 lần |
| Failed to fetch / Network/CORS | Mất mạng, CORS hoặc key/referrer bị chặn ở trình duyệt | Kiểm tra mạng, extension chặn request, giới hạn HTTP referrer của key |
| INVALID_RESPONSE | Gemini trả phản hồi thiếu hoặc JSON không đọc được | Không tự áp dụng đáp án; xem chi tiết và thử lại thủ công sau |

## 6. Nội dung thay đổi kỹ thuật
- Public Gemini API endpoint giữ nguyên: `v1beta/interactions`.
- `response_format` đổi từ array thành object: `{ type: 'text', mime_type: 'application/json', schema }`.
- Nút test API dùng cùng Interactions endpoint và cùng cấu trúc structured output.
- Thu thập `HTTP status`, `error.status/code`, `error.message`, `requestId`, `Retry-After` và chi tiết lỗi có thể đọc được; không ghi API Key vào log.
- UI có bảng lỗi theo từng phiếu/câu/cột và nhóm lỗi.
- Lỗi từ dữ liệu V.1.1.060 vẫn hiển thị theo nội dung cũ, không bị gán nhầm thành lỗi mạng.

## 7. Các phần được giữ nguyên
- `scanner.worker.js` giữ nguyên byte-for-byte.
- Hàm `scoreRecord()` giữ nguyên byte-for-byte.
- Không thay đổi hàm đo/nhận dạng OpenCV, tọa độ ba mẫu phiếu, cách chấm, độ phân giải 1800/1400, quy tắc vết tẩy 2B, crop queue và Excel chính thức.

## 8. Giới hạn kiểm thử
Đã chạy kiểm thử mô phỏng request/response: đúng dạng `response_format` object; HTTP 400 không retry; HTTP 429 đọc `Retry-After`; HTTP 503 retry tối đa 2 lần; HTTP 401 không retry. Đã kiểm tra cú pháp JS và đối chiếu mã OpenCV/tính điểm.

Chưa có API Key của giáo viên nên không thể gọi Gemini thật từ môi trường đóng gói. Kiểm thử thật cần thực hiện trên website sau khi anh nhập API Key của mình.
