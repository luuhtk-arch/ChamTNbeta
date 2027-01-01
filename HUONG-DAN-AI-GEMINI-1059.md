# Hướng dẫn AI hậu kiểm – Chấm TN V.1.1.060

## 1. Nguyên tắc hoạt động

- OpenCV vẫn xử lý và chấm toàn bộ phiếu như trước. Không gọi Gemini trong lúc camera đang quét/chấm.
- Gemini chỉ được gọi khi giáo viên mở mục **Kết quả** và bấm **Kiểm tra lại bằng AI**.
- Mỗi trường hợp được tạo thành một crop từ ảnh phiếu đã căn chỉnh trong IndexedDB. Nếu cùng một câu/ý/cột có nhiều ghi chú, ứng dụng gộp thành một crop theo `caseId`, không gửi lặp cho cùng một vị trí.
- Ứng dụng giới hạn tối đa 2 yêu cầu đồng thời để không tạo quá nhiều kết nối cùng lúc.

## 2. Những trường hợp được đưa vào hàng đợi AI

### Phần I và Phần II

- `DOUBLE`: hai lựa chọn có dấu tô đủ rõ, cần phân biệt tô hai đáp án hay vết tô cũ.
- `UNCERTAIN`: dấu tô có nhưng chưa đủ độ tin cậy.
- `RESIDUE`: có dấu chì tồn dư sau khi tẩy.
- `MISSING`: OpenCV đọc là trống nhưng vùng phần đó có dấu hiệu có thể bị bỏ sót do lóa/bóng/giấy cong hoặc có bằng chứng graphite cục bộ (độ tối, glare, nhiễu nền, gradient).

Crop của Phần I chứa cả A–D; crop Phần II chứa cả Đúng/Sai để Gemini so sánh tương quan.

### Phần III

- Các cột có trạng thái `DOUBLE`, `UNCERTAIN`, `RESIDUE`.
- Cột `EMPTY` nằm giữa chuỗi chữ số ứng viên.
- Cột trống có điểm dấu chì, token ứng viên hoặc vùng Phần III có chất lượng ảnh rủi ro.

Crop chứa toàn bộ cột số 0–9 và dấu đặc biệt có thể có ở cột đó. AI không tự ghép câu trả lời nếu kết quả tạo chuỗi không liên tục/hợp lệ.

### SBD và mã đề

- Cột chữ số chưa đọc được, có trạng thái nghi ngờ hoặc có vết tẩy.
- Cột đã được đọc nhưng có điểm tương phản/khoảng cách giữa lựa chọn quá sát trong khi vùng định danh có cảnh báo chất lượng ảnh.
- Mỗi crop chứa một cột 0–9 theo chiều dọc.

**Bảo vệ dữ liệu:** tùy chọn **Cho phép AI kiểm tra SBD và mã đề** mặc định tắt. Muốn gửi crop định danh, giáo viên phải chủ động bật trong mục Thiết lập → Cài đặt Gemini AI. Nếu tắt, các vùng trả lời vẫn được AI kiểm tra bình thường; SBD/mã đề còn thiếu tiếp tục chặn xuất bảng điểm chính thức.

## 3. Các trường hợp không gửi AI

- Câu bỏ trống bình thường, ảnh vùng đó rõ và không có dấu hiệu nét chì nghi ngờ.
- Lỗi cấu hình thuần túy như chưa nhập đáp án chuẩn, chưa có đáp án cho mã đề, hoặc chưa cấu hình số câu. Gemini không thể sửa cấu hình đáp án.
- Phiếu mất hình học nghiêm trọng, không có ảnh đã căn chỉnh/crop đáng tin cậy. Những phiếu này phải được chụp lại.
- Nếu toàn bộ vùng bị lóa trắng hoặc mất chi tiết đến mức không thể đọc, Gemini có thể trả `UNCERTAIN`; khi đó cần chụp lại hoặc giáo viên rà soát.

## 4. Cài đặt API Key

1. Mở **Thiết lập → Cài đặt Gemini AI**.
2. Dán API Key cá nhân.
3. Chọn **Lưu API Key trên thiết bị**.
4. Bấm **Kiểm tra kết nối**.
5. Nếu cần AI đọc SBD/mã đề, bật tùy chọn cho phép gửi crop định danh.

API Key được lưu bằng `localStorage['gemini_api_key']` trên trình duyệt/thiết bị hiện tại. Đây không phải kho bí mật: người có quyền truy cập trình duyệt hoặc DevTools có thể xem key. Hãy giới hạn key chỉ dùng Gemini API và giới hạn HTTP referrer theo tên miền website. Không chia sẻ file ZIP hoặc màn hình có lộ key.

## 5. Cách chạy hậu kiểm

1. Chấm phiếu như bình thường. OpenCV không cần mạng Gemini.
2. Vào **Kết quả**, chọn phiên và phòng/lớp cần xử lý.
3. Xem số vùng nghi ngờ, số vùng có thể bị bỏ sót dấu tô và số cột SBD/mã đề.
4. Bấm **Kiểm tra lại bằng AI**.
5. Gemini trả về `MARKED`, `BLANK`, `DOUBLE` hoặc `UNCERTAIN` kèm độ tin cậy và lý do.
6. Chỉ kết quả đạt điều kiện tự động mới được áp dụng. `DOUBLE`, `UNCERTAIN` hoặc kết quả thấp hơn ngưỡng tin cậy tiếp tục cần giáo viên rà soát.
7. Ứng dụng tính lại điểm bằng chính hàm `scoreRecord()` hiện hành, không dùng AI để tính điểm.
8. Khi tất cả trường hợp, điểm, mã đề/SBD và đáp án hợp lệ, nút **Xuất Excel bảng điểm chính thức** mới được mở.

## 6. Dữ liệu và riêng tư

- Chỉ crop các vùng cần kiểm tra được gửi tới Gemini; không gửi toàn bộ tờ phiếu.
- Không gửi họ tên, đáp án chuẩn hoặc bảng đáp án của phiên.
- Crop SBD/mã đề chỉ gửi khi giáo viên bật tùy chọn riêng.
- Request dùng `store:false`. Việc gửi ảnh vẫn tiêu thụ quota/có thể phát sinh chi phí theo tài khoản Gemini.
- Ảnh crop được tạo từ `warped` (ảnh đã căn chỉnh) chứ không dùng ảnh có overlay vòng màu để tránh ảnh hưởng AI.

## 7. Excel bảng điểm chính thức

File gồm:

- **Bảng điểm chính thức:** thông tin học sinh, SBD, mã đề, phòng/lớp, điểm các phần, tổng điểm và ghi chú AI. Nếu AI/giáo viên đổi đáp án, ghi chú hiển thị giá trị trước → sau và vị trí câu/cột.
- **Nhật ký AI:** giá trị OpenCV, giá trị AI/giáo viên xác nhận, quyết định, độ tin cậy, trạng thái, lý do và thời điểm.
- **Thông tin:** phiên, phạm vi xuất và nguyên tắc xử lý riêng tư.

## 8. Giới hạn cần lưu ý

- Khi ảnh bị lóa trắng hoàn toàn hoặc giấy cong che khuất quá nhiều, AI không thể khôi phục thông tin không còn trong ảnh.
- Confidence Gemini trả về là chỉ số do mô hình tự khai báo, không phải xác suất đã được hiệu chuẩn. Cần đối chiếu trên bộ phiếu thật trước khi sử dụng đại trà.
- Phiếu bị từ chối do không nhận diện được hình học hoặc không lưu được ảnh đã căn chỉnh không thuộc hàng đợi AI.
- Các trường hợp SBD/mã đề chưa chắc chắn chỉ được gửi khi tùy chọn định danh được bật.


## Bổ sung trong V.1.1.060: xử lý lỗi Gemini

- Nút **Kiểm tra kết nối** gửi một yêu cầu nhỏ đến đúng `POST /v1beta/interactions` với `response_format` object; thao tác này có thể dùng một lượng token nhỏ.
- Khi có lỗi, mở **Chi tiết lỗi Gemini** trong mục Kết quả để xem phân loại, HTTP status, thông điệp máy chủ và request ID nếu có.
- Tự thử lại tối đa 2 lần bổ sung cho lỗi mạng, timeout, HTTP 408, 429 và 5xx. Không tự thử lại lỗi 400/401/403/404.
- Sau khi sửa nguyên nhân, bấm nút **Thử lại**; ứng dụng chỉ gửi lại các mục `ERROR`/`PENDING`, không gửi lại các mục đã xác nhận.
