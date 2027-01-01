# Chấm TN V.1.1.058 — Kiểm tra lại trường hợp nghi ngờ bằng Gemini AI

## Nguyên tắc hoạt động

1. OpenCV tiếp tục nhận dạng và chấm toàn bộ phiếu như trước. Không gọi Gemini trong lúc camera đang quét hoặc trong bước chấm OpenCV.
2. Worker chỉ tạo danh sách metadata nhỏ cho các câu/ô có trạng thái `DOUBLE`, `UNCERTAIN` hoặc `RESIDUE`. Không tạo crop và không truyền ảnh trong lúc chấm.
3. Sau khi giáo viên chọn phiên/phòng/lớp ở mục **Kết quả** và bấm **Kiểm tra lại bằng AI**, ứng dụng đọc ảnh `warped` đã căn chỉnh từ IndexedDB, crop đúng vùng nghi ngờ, phóng lớn vừa phải và gửi từng crop trực tiếp tới Gemini qua HTTPS.
4. Mỗi yêu cầu chỉ chứa ảnh crop một câu/ô cùng chỉ dẫn vị trí. Không gửi toàn bộ phiếu, họ tên, SBD, mã đề, đáp án chuẩn hay điểm.
5. Gemini phải trả JSON có `decision`, `selected`, `confidence`, `reason`. Chỉ kết quả `MARKED`/`BLANK` có confidence từ 0.94 trở lên mới được tự động áp dụng. `DOUBLE`, `UNCERTAIN`, confidence thấp hoặc lỗi API đều được giữ để giáo viên rà soát.
6. Khi cập nhật đáp án, ứng dụng dùng lại `scoreRecord()` hiện có để tính lại điểm. Điểm không được tính bằng Gemini.
7. File Excel **Bảng điểm chính thức** có sheet `Bang diem chinh thuc`, `Nhat ky AI` và `Thong tin`. Cột `Ghi chú AI` ghi rõ bài/câu nào đã đổi. Nhật ký giữ giá trị OpenCV, giá trị AI/giáo viên, confidence, quyết định, lý do và thời điểm.

## Cấu hình API Key

1. Tạo Gemini API Key trong Google AI Studio / Google Cloud.
2. Trong Chấm TN, vào **Thiết lập → Cài đặt Gemini AI**.
3. Dán key của riêng người dùng, bấm **Lưu API Key trên thiết bị**.
4. Bấm **Kiểm tra kết nối**. Khi thành công, có thể sang mục Kết quả để dùng AI.
5. Nút **Xóa Key** xóa key khỏi localStorage của trình duyệt hiện tại.

Ứng dụng lưu theo khóa `localStorage['gemini_api_key']`. Key không được đưa vào localStorage của dữ liệu phiên, file Excel hoặc gói triển khai. Mỗi trình duyệt/thiết bị cần nhập key riêng.

**Quan trọng về bảo mật:** đây là website tĩnh, gọi Gemini trực tiếp từ trình duyệt theo yêu cầu của người dùng. Vì vậy key có thể được xem bởi người có quyền truy cập DevTools hoặc mã chạy cùng nguồn trên chính thiết bị đó. Google không khuyến nghị nhúng key vào ứng dụng web phía máy khách trong môi trường production. Hãy giới hạn key chỉ cho Gemini API và đặt HTTP referrer cho website đang triển khai; không dùng key có quyền rộng hoặc chia sẻ key giữa nhiều người. Không gửi API Key cho người hỗ trợ qua tin nhắn.

## Bảo vệ dữ liệu khi gọi Gemini

- Endpoint dùng Gemini Interactions API qua HTTPS.
- Mỗi yêu cầu có `store: false` để không lưu interaction phía dịch vụ theo chế độ stateless.
- Chỉ gửi crop JPEG, không gửi ảnh gốc hay ảnh overlay toàn phiếu.
- Chạy tối đa hai yêu cầu đồng thời để tránh gửi dồn quá nhiều request.
- AI không được xem đáp án chuẩn và được chỉ dẫn chỉ đọc dấu chì, không suy luận đáp án đúng.

## Xuất bảng điểm chính thức

- Nút xuất chỉ mở khi tất cả câu/ô cần rà soát đã được AI xác nhận hoặc giáo viên xác nhận trong cửa sổ chỉnh sửa, đồng thời mọi phiếu có điểm, SBD/mã đề và đáp án hợp lệ.
- Nếu Gemini trả `UNCERTAIN`, `DOUBLE`, confidence thấp hoặc gặp lỗi, giáo viên mở dòng kết quả để rà soát. Có thể chỉnh câu trả lời; nếu giữ nguyên sau khi đã kiểm tra, chọn ô xác nhận đã rà soát các trường hợp AI chưa kết luận rồi lưu.
- Excel chính thức gồm bảng điểm tổng hợp, nhật ký AI và thông tin/phạm vi xuất.
- Nút `Xuất Excel` hiện tại vẫn là file Excel thông thường; nút mới `Xuất Excel bảng điểm chính thức` là bản có kiểm soát hoàn tất rà soát.
- `Xuất PDF ảnh đã chấm` vẫn giữ nguyên, không phải PDF bảng điểm.

## Giới hạn

- AI chỉ rà soát các bản ghi OpenCV đã lưu. Phiếu bị từ chối trước khi lưu do thiếu SBD/mã đề hoặc ảnh không đạt điều kiện không nằm trong danh sách AI ở phiên bản này.
- Không có API Key thật trong gói triển khai nên chưa thể kiểm tra request thực tế tới Gemini hoặc đánh giá độ chính xác thị giác. Cần thử nghiệm bằng phiếu thật trước khi sử dụng bảng điểm chính thức.
- AI có thể đọc sai vết chì 2B, dấu tẩy hoặc ảnh lóa. Ngưỡng tự động chấp nhận được đặt cao (0.94); trường hợp không chắc chắn không tự thay đổi điểm.
