# Chấm TN V.1.1.064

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
- Tự thử lại tối đa 2 lần bổ sung chỉ với lỗi mạng/timeout/408/429/5xx, dùng exponential backoff + jitter và tôn trọng Retry-After trong giới hạn 60 giây.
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
2. Giải nén và tải toàn bộ nội dung V.1.1.064 lên hosting tĩnh.
3. Nếu đã cấu hình Cloudflare thống kê, giữ endpoint thật trong `usage-stats-config.js`; gói phát hành để trống endpoint mặc định.
4. Mở lại PWA để nhận cache mới.
5. Thử AI trên một nhóm phiếu thực tế, đối chiếu với giáo viên trước khi xuất điểm chính thức.


## Sửa lỗi mạng/CORS Gemini ở V.1.1.061

- Bỏ header tùy chỉnh `Api-Revision` khỏi lệnh `fetch` gọi Interactions API. Header này làm trình duyệt gửi CORS preflight `OPTIONS`; Gemini API không cho phép header `api-revision` trong preflight trên đường gọi trực tiếp từ browser, vì vậy trình duyệt chặn request trước khi API xử lý.
- Giữ lại hai header cần thiết: `Content-Type` và `x-goog-api-key`.
- Không cần thay API Key chỉ vì lỗi CORS này. Sau khi cập nhật, tải lại trang/PWA để nhận `app.js` và Service Worker mới, rồi bấm **Kiểm tra kết nối**.
- Nếu vẫn xuất hiện `Failed to fetch`, kiểm tra DevTools → Network xem request `OPTIONS` có bị mạng/trình duyệt/extension chặn hay không; khi đó cần phân biệt lỗi CORS còn lại với mất kết nối Internet hoặc DNS.


## Chuyển sang Gemini 3.5 Flash-Lite ở V.1.1.062

- Mô hình hậu kiểm mặc định: `gemini-3.5-flash-lite`; dùng `thinking_level: minimal` cho tác vụ phân loại dấu tô và trích xuất JSON.
- Tất cả yêu cầu Gemini được xếp hàng tuần tự, tối đa một request đang chạy, với khoảng cách tối thiểu 4,2 giây giữa thời điểm bắt đầu các request. Điều này làm AI hậu kiểm chậm hơn khi có nhiều crop nhưng giúp tránh tăng đột biến RPM; không ảnh hưởng tốc độ OpenCV/camera.
- Lỗi HTTP 429 dùng backoff dài hơn (5 giây, sau đó 10 giây, có jitter), có tôn trọng `Retry-After`/`google.rpc.RetryInfo` nếu máy chủ trả về.
- Nếu máy chủ yêu cầu chờ trên 60 giây, không giữ giao diện chờ lâu; mục được đánh dấu lỗi có thể thử lại thủ công sau.
- Không tự thử lại lỗi cấu hình/xác thực 400/401/403/404.
- Lưu ý: model khác có quota riêng nhưng không loại bỏ RPM/TPM/RPD hoặc giới hạn chi tiêu của project. Nếu vẫn HTTP 429 sau khi đổi model, kiểm tra quota tương ứng với project và model trong AI Studio.


## Gom lô Gemini theo 5 nhóm và xuất PDF phiếu AI ở V.1.1.064

- Xếp riêng 5 nhóm SBD, mã đề, Phần I, Phần II, Phần III; nhóm không có trường hợp nghi ngờ được bỏ qua.
- Mỗi request chứa tối đa 5 ảnh crop cùng nhóm. Các request vẫn gửi tuần tự theo hàng đợi có kiểm soát tốc độ.
- Mỗi crop có CASE_ID; kết quả Gemini được ánh xạ trở lại đúng câu/cột. Nếu thiếu một CASE_ID hoặc phản hồi sai cấu trúc, chỉ crop đó chuyển lỗi; các crop hợp lệ khác trong lô vẫn được áp dụng.
- Lần bấm thử lại chỉ gom các mục PENDING/ERROR, không gửi lại crop đã AI xác nhận.
- Bổ sung nút **Xuất PDF phiếu đã chọn AI**: xuất mọi phiếu trong phạm vi phiên/phòng/lớp đang chọn có ít nhất một trường hợp trong hàng đợi AI. Mỗi trang có SBD, mã đề, điểm, trạng thái hậu kiểm và tóm tắt thay đổi AI. PDF dùng ảnh đã căn chỉnh sạch rồi vẽ lại điểm hiện tại để tránh hiển thị vòng đánh dấu OpenCV cũ sau khi AI sửa đáp án.
- Không thay đổi OpenCV, `scanner.worker.js`, `scoreRecord()` hoặc công thức tính điểm.


## Nâng cấp V.1.1.064 – Xuất Excel khi AI chưa hoàn tất và PDF chú thích tại vị trí AI

- Cho phép xuất Excel bảng điểm chính thức khi còn crop AI đang chờ, lỗi API hoặc cần rà soát; trạng thái từng bài/crop được ghi rõ trong sheet bảng điểm và nhật ký AI. Phiếu chưa đọc được mã đề nhưng còn crop định danh AI đang chờ có thể được xuất với điểm để trống và cảnh báo rõ.
- PDF phiếu hậu kiểm AI dùng ảnh đã chấm có overlay OpenCV; từng vùng AI kiểm tra được khoanh khung và gắn nhãn tại chỗ, ghi đáp án trước/sau khi thay đổi, hoặc trạng thái chờ/lỗi/rà soát.
- Không thay đổi scanner.worker.js, scoreRecord() hoặc công thức tính điểm.
