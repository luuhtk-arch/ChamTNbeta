# Chấm TN V.1.1.055

## V.1.1.055 – Tăng độ bền nhận dạng SBD/mã đề khi lóa nhẹ hoặc giấy cong nhẹ

### Thay đổi
- Dò viền tâm ô trong vùng SBD/mã đề với cửa sổ hiệu chỉnh rộng hơn; các phần trả lời giữ nguyên cửa sổ cũ.
- Nhận diện 11 vạch căn HTK bằng ngưỡng tương phản thích nghi theo nền cục bộ; giảm số vạch tối thiểu từ 6 xuống 4 nhưng bắt buộc các vạch phát hiện phải phủ đủ chiều cao vùng SBD/mã đề.
- Với phiếu BGD-TVL, dùng hai mốc neo nội bộ trong vùng định danh để ước lượng trôi hàng SBD/mã đề một cách giới hạn.
- Lấy 3 khung hình camera liên tiếp, đánh giá hình học và độ nét, rồi chọn khung hình tốt nhất trước khi nhận dạng cuối cùng.
- Khi phiếu đã định vị hợp lệ nhưng SBD hoặc mã đề không đọc chắc chắn, app mở hộp xác nhận để giáo viên nhập lại. Mã đề chỉ được chấp nhận khi tồn tại đáp án hợp lệ trong phiên; không tự chấm theo mã đề không xác nhận.
- Nếu chỉ vùng SBD/mã đề quá mờ, giữ lại phần trả lời và yêu cầu xác nhận thủ công thay vì từ chối toàn bộ ảnh. Vùng trả lời quá mờ vẫn bị từ chối như trước.

### Không thay đổi
- Công thức tính điểm và luồng tính điểm.
- Tọa độ/hình học của ba mẫu phiếu.
- Quy tắc nhận dạng dấu tẩy, cảnh báo vàng và loại bỏ ô vàng khỏi đáp án.
- Độ phân giải xử lý 1800/1400 px.
- Hệ thống lưu trữ cục bộ và endpoint thống kê Cloudflare.

### Lưu ý
Hiệu chỉnh giấy cong ở bản này là hiệu chỉnh cục bộ giới hạn theo các mốc in hiện có, không phải mô hình dewarping phi tuyến toàn trang. Với giấy gấp mạnh, lóa trắng che mất nét hoặc thiếu mốc hình học, app vẫn có thể yêu cầu chụp lại. Hộp xác nhận thủ công chỉ giải quyết SBD/mã đề; giáo viên phải đối chiếu với phiếu gốc.

### Kiểm soát bổ sung
- Nếu không tạo được ảnh đánh giá trong loạt chụp 3 khung hình, camera tự mở lại cơ hội thử sau thời gian chờ ngắn; không giữ nút chụp ở trạng thái khóa.
- Khi giáo viên xác nhận SBD/mã đề thủ công, dòng định danh trên ảnh đánh dấu được cập nhật theo thông tin xác nhận, còn vùng đáp án và điểm được giữ nguyên.
- Ngưỡng nhận vạch ngang HTK được hiệu chỉnh để hỗ trợ vạch mảnh ở kích thước phiếu 1400 px.
- Chấm điểm chọn khung hình camera ưu tiên độ nét của cả hai vùng SBD và mã đề, có phạt tương đối khi vùng định danh bị bão hòa sáng; đây chỉ là tiêu chí xếp hạng 3 khung hình, không tự phục hồi vùng lóa đã mất chi tiết.
