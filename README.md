# Chấm TN V.1.1.058

## Gemini AI hậu kiểm sau khi OpenCV chấm xong

- OpenCV vẫn nhận dạng và chấm toàn bộ phiếu theo quy trình hiện có.
- Trong lúc quét/chấm, ứng dụng không gọi Gemini và không tạo ảnh crop. Worker chỉ ghi nhận metadata nhỏ cho các câu/ô có trạng thái `DOUBLE`, `UNCERTAIN` hoặc `RESIDUE`.
- Ở mục **Kết quả**, giáo viên bấm **Kiểm tra lại bằng AI** để chỉ gửi các crop vùng nghi ngờ từ ảnh đã căn chỉnh.
- Gemini dùng model `gemini-3.8-flash` qua Interactions API. Kết quả bắt buộc theo JSON schema; chỉ trường hợp rõ ràng và confidence >= 0.94 mới được tự áp dụng.
- Các trường hợp AI không chắc chắn cần giáo viên rà soát hoặc xác nhận trong cửa sổ sửa kết quả.
- Khi đáp án thay đổi, Chấm TN tính lại bằng `scoreRecord()` hiện hành, không dùng AI để tính điểm.
- Nút **Xuất Excel bảng điểm chính thức** chỉ mở khi toàn bộ bài trong phạm vi hợp lệ và mọi trường hợp nghi ngờ đã được giải quyết. File có sheet bảng điểm, ghi chú AI theo từng bài và nhật ký kiểm toán.

## Cấu hình Gemini

Mở **Thiết lập → Cài đặt Gemini AI**, dán API Key cá nhân, bấm **Lưu API Key trên thiết bị**, sau đó bấm **Kiểm tra kết nối**. Key được lưu trong `localStorage['gemini_api_key']` trên trình duyệt hiện tại, không đi kèm gói ZIP hoặc file Excel. Mỗi thiết bị/trình duyệt cần cấu hình riêng.

Vì đây là ứng dụng web tĩnh, key chạy ở phía trình duyệt và có thể bị xem bởi người có quyền truy cập thiết bị/DevTools hoặc mã cùng nguồn. Hãy giới hạn key chỉ cho Gemini API và giới hạn HTTP referrer theo tên miền website. Google không khuyến nghị nhúng API key trong ứng dụng web phía máy khách cho môi trường production; phần tích hợp này làm theo yêu cầu giáo viên tự dùng key riêng trên thiết bị. Xem thêm `HUONG-DAN-AI-GEMINI-1058.md`.

## Dữ liệu gửi đi

Khi người dùng chủ động bấm AI, chỉ ảnh crop vùng trả lời nghi ngờ được gửi đến Google Gemini. Không gửi toàn bộ phiếu, họ tên, SBD, mã đề, đáp án chuẩn hay điểm. Request dùng `store:false`. Vẫn có thể phát sinh hạn mức/chi phí theo API Key.

## Giới hạn

AI chỉ xem lại các bản ghi OpenCV đã lưu. Phiếu bị từ chối trước khi lưu (ví dụ SBD/mã đề không đọc được hoặc ảnh không đạt điều kiện) không thuộc hàng đợi AI ở phiên bản này. Chưa có API Key thật trong gói nên chưa thể thử request trực tiếp đến Gemini; phải kiểm tra bằng key riêng và phiếu thực tế trước khi dùng bảng điểm chính thức.

## Những phần được giữ nguyên

- Công thức và hàm tính điểm `scoreRecord()`.
- Bộ phân loại đáp án OpenCV, tọa độ/hình học ba mẫu phiếu, xử lý camera.
- Quy tắc cảnh báo vàng/vết tẩy và bỏ qua ô vàng khi ghép đáp án.
- Độ phân giải xử lý 1800/1400 px.
- Xuất PDF ảnh đã chấm, ảnh gốc/overlay, thống kê Cloudflare và dữ liệu phiên.

## Triển khai

1. Sao lưu bản hiện tại.
2. Giải nén và tải toàn bộ nội dung bản V.1.1.058 lên hosting tĩnh.
3. Nếu đã cấu hình thống kê Cloudflare, giữ nguyên giá trị endpoint thật trong `usage-stats-config.js`; bản gói phát hành có thể để trường này trống.
4. Mở lại PWA để nhận Service Worker mới.
5. Nhập Gemini API Key trong mục Thiết lập, kiểm tra kết nối, sau đó thử với một phiên nhỏ trước khi xuất bảng điểm chính thức.
