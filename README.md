# Chấm TN V.1.1.061

## Mở rộng AI hậu kiểm sau khi OpenCV chấm xong

- OpenCV tiếp tục nhận dạng và chấm toàn bộ phiếu theo quy trình hiện tại. Không gọi Gemini trong lúc camera quét/chấm.
- Nút **Kiểm tra lại bằng AI** ở mục Kết quả chỉ gửi crop sau khi giáo viên chủ động bấm.
- Danh sách AI bao gồm các trường hợp DOUBLE, UNCERTAIN, RESIDUE; các câu trả lời bị đọc trống nhưng vùng ảnh có dấu hiệu nét chì mờ hoặc chất lượng ảnh có rủi ro; các cột SBD/mã đề chưa đọc chắc chắn hoặc có bất thường.
- Nhiều ghi chú cùng một câu/ý/cột được gộp thành một crop để tránh gửi lặp.
- Các lỗi thuần cấu hình như chưa nhập đáp án chuẩn cho mã đề không gửi Gemini. Phiếu mất hình học nghiêm trọng, không có ảnh đã căn chỉnh vẫn cần chụp lại.
- Câu trả lời trống bình thường, không có dấu hiệu hình ảnh bất thường, không được gửi để tránh phát sinh yêu cầu không cần thiết.

## SBD và mã đề

- Các cột SBD/mã đề chưa đọc được, có trạng thái nghi ngờ hoặc vùng chất lượng kém được đưa vào hàng đợi AI.
- Vì đây là dữ liệu định danh học sinh, việc gửi crop SBD/mã đề mặc định **tắt**. Giáo viên phải bật **Cho phép AI kiểm tra SBD và mã đề** trong Cài đặt Gemini AI. Tùy chọn được lưu riêng trên thiết bị bằng localStorage.
- Nếu không bật tùy chọn, AI vẫn kiểm tra các vùng đáp án; các cột định danh còn thiếu tiếp tục chặn xuất Excel chính thức.

## Câu bị OpenCV đọc trống

- Phần I/II: câu EMPTY được thêm vào AI nếu vùng phần đó có rủi ro chất lượng hoặc có bằng chứng nét chì cục bộ.
- Phần III: cột EMPTY được thêm nếu vùng có rủi ro chất lượng, cột nằm giữa chuỗi ứng viên, có điểm dấu chì hoặc token ứng viên.
- Điều này giúp tìm dấu tô có thể bị bỏ sót do lóa/bóng/giấy cong, nhưng không gửi hàng loạt câu bỏ trống rõ ràng.

## Cách sử dụng

1. Mở **Thiết lập → Cài đặt Gemini AI**.
2. Dán Gemini API Key cá nhân, lưu và kiểm tra kết nối.
3. Nếu muốn AI đọc cả SBD/mã đề, bật tùy chọn riêng về định danh.
4. Chấm phiếu như bình thường; OpenCV không gọi AI và không chờ mạng.
5. Vào **Kết quả**, chọn phiên/phòng/lớp, bấm **Kiểm tra lại bằng AI**.
6. Các trường hợp Gemini không đủ tin cậy cần giáo viên rà soát. Chỉ khi mọi trường hợp đã giải quyết và thông tin/đáp án hợp lệ mới xuất được **Excel bảng điểm chính thức**.

## Bảo mật và dữ liệu

- API Key lưu trong `localStorage['gemini_api_key']` trên trình duyệt của từng thiết bị, không được đóng gói trong mã nguồn. Đây không phải kho bí mật; người có quyền truy cập thiết bị/trình duyệt có thể xem key. Hạn chế key theo API và HTTP referrer.
- Chỉ ảnh crop của vùng nghi ngờ được gửi tới Gemini. Không gửi cả phiếu, họ tên hay đáp án chuẩn. Crop SBD/mã đề chỉ gửi khi giáo viên bật quyền riêng trong Cài đặt.
- Request dùng `store:false`. Việc gửi ảnh vẫn sử dụng quota/chi phí Gemini theo API Key.

## Xuất Excel chính thức

File có sheet **Bảng điểm chính thức**, **Nhật ký AI** và **Thông tin**. Cột Ghi chú AI ghi rõ bài/câu/cột có đáp án thay đổi do AI hoặc giáo viên. Nhật ký lưu đáp án OpenCV ban đầu, giá trị AI/giáo viên chốt, độ tin cậy, quyết định, lý do và thời điểm.

## Sửa lỗi Gemini API ở V.1.1.061

- Sửa `response_format` theo public Gemini API Interactions `v1beta`: dùng một object `{type, mime_type, schema}` thay vì array.
- Nút kiểm tra kết nối gửi một yêu cầu Interactions JSON nhỏ, không chỉ kiểm tra metadata mô hình.
- Khi lỗi, mục Kết quả hiển thị chi tiết theo từng vùng: nhóm lỗi, mã HTTP, thông điệp Google, request ID (nếu có) và trạng thái có thể thử lại.
- Tự thử lại tối đa 2 lần bổ sung chỉ với lỗi mạng/timeout/408/429/5xx, dùng exponential backoff + jitter và tôn trọng Retry-After trong giới hạn 30 giây.
- Lỗi 400/401/403/404 không tự thử lại; sau khi sửa cấu hình/API Key/quyền, giáo viên có thể bấm nút để gửi lại các mục ERROR. Mục đã ACCEPTED không bị gửi lại.

## Những phần giữ nguyên

- Công thức và hàm tính điểm `scoreRecord()`.
- Bộ nhận dạng OpenCV và camera.
- Ba mẫu phiếu và tọa độ hình học.
- Quy tắc giảm cảnh báo vàng, xử lý vết tẩy 2B.
- Độ phân giải xử lý 1800/1400 px.
- PDF ảnh đã chấm, Excel thông thường, ảnh gốc/overlay và thống kê Cloudflare.

## Triển khai

1. Sao lưu website hiện tại.
2. Giải nén và tải toàn bộ nội dung V.1.1.061 lên hosting tĩnh.
3. Nếu đã cấu hình Cloudflare thống kê, giữ endpoint thật trong `usage-stats-config.js`; gói phát hành để trống endpoint mặc định.
4. Mở lại PWA để nhận cache mới.
5. Thử AI trên một nhóm phiếu thực tế, đối chiếu với giáo viên trước khi xuất điểm chính thức.


## Sửa lỗi mạng/CORS Gemini ở V.1.1.061

- Bỏ header tùy chỉnh `Api-Revision` khỏi lệnh `fetch` gọi Interactions API. Header này làm trình duyệt gửi CORS preflight `OPTIONS`; Gemini API không cho phép header `api-revision` trong preflight trên đường gọi trực tiếp từ browser, vì vậy trình duyệt chặn request trước khi API xử lý.
- Giữ lại hai header cần thiết: `Content-Type` và `x-goog-api-key`.
- Không cần thay API Key chỉ vì lỗi CORS này. Sau khi cập nhật, tải lại trang/PWA để nhận `app.js` và Service Worker mới, rồi bấm **Kiểm tra kết nối**.
- Nếu vẫn xuất hiện `Failed to fetch`, kiểm tra DevTools → Network xem request `OPTIONS` có bị mạng/trình duyệt/extension chặn hay không; khi đó cần phân biệt lỗi CORS còn lại với mất kết nối Internet hoặc DNS.
