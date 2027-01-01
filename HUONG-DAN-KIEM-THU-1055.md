# Hướng dẫn kiểm thử Chấm TN V.1.1.055

## 1. Kiểm tra loạt chụp 3 khung hình
1. Dùng camera với một phiếu phẳng và đủ sáng.
2. Chụp ở chế độ tự động và thủ công.
3. Quan sát trạng thái “Đang chọn ảnh rõ nhất trong 3 khung hình”.
4. Kiểm tra ảnh lưu là ảnh của khung có độ nét tốt nhất, không phải ảnh ghép.
5. Lặp lại với rung tay nhẹ và ánh sáng thay đổi thoáng qua.

## 2. Kiểm tra HTK giấy cong/lóa nhẹ
- Uốn cong nhẹ vùng SBD/mã đề, không che các góc vuông.
- Thử ánh sáng chiếu lệch nhẹ vào các vạch ngang căn hàng.
- Theo dõi số vạch nhận diện và `identityAdjustmentSource` trong diagnostics.
- Khi có ít nhất 4 vạch phân bố đủ chiều cao, kiểm tra bộ điều chỉnh hàng được áp dụng.
- Nếu chỉ còn ít vạch tập trung ở một đoạn ngắn, app phải dùng homography fallback, không nội suy quá mức.

## 3. Kiểm tra TVL
- Kiểm tra phiếu phẳng và phiếu cong nhẹ.
- Xác nhận chẩn đoán có thể ghi `tvl-internal-anchors` khi hai mốc neo vùng định danh được nhận diện.
- Khi thiếu mốc neo, phải quay về `homography-fallback`.

## 4. Kiểm tra xác nhận SBD/mã đề
1. Chụp phiếu có một cột SBD không rõ nhưng mã đề có đáp án.
2. App phải mở hộp xác nhận, không bỏ toàn bộ phần trả lời đã nhận dạng.
3. Nhập đúng 8 chữ số SBD và mã đề 4 chữ số đang có đáp án.
4. Xác nhận; kiểm tra kết quả được lưu và có ghi chú giáo viên xác nhận thủ công.
5. Thử nhập mã đề không có đáp án; app phải không cho chấm.
6. Thử hủy; app không được lưu kết quả.
7. Tắt yêu cầu đọc SBD; hộp chỉ yêu cầu xác nhận mã đề nếu mã đề chưa đọc chắc chắn.

## 5. Kiểm tra an toàn tính điểm
- Dùng cùng phiếu đã chấm ở V.1.1.054 để so sánh điểm và các phần trả lời.
- Kiểm tra các dấu vàng ở Phần I/II/III vẫn không tham gia đáp án hay tính điểm.
- Kiểm tra phiếu thiếu góc, thiếu mốc định vị hoặc phần đáp án quá mờ vẫn bị từ chối.

Lưu ý: kiểm tra mã nguồn và dữ liệu tổng hợp không thay thế kiểm thử trên phiếu thật có SBD/mã đề chuẩn đã xác minh. Đặc biệt kiểm tra giấy cong, lóa trên vạch định vị và bút chì 2B tô nhẹ.

## 6. Kiểm tra kết quả xác nhận thủ công trên ảnh đã lưu
- Tạo một phiếu có SBD hoặc mã đề cố ý khó đọc, nhưng phần trả lời còn đủ rõ.
- Khi app yêu cầu, đối chiếu phiếu gốc và nhập đúng thông tin.
- Mở ảnh đánh dấu đã lưu; dòng SBD/mã đề trên ảnh phải hiển thị thông tin đã xác nhận, không còn hiển thị dấu `?` của lần đọc tự động.
- Kiểm tra các vòng tô, dấu vàng và điểm trên ảnh không bị thay đổi bởi bước cập nhật dòng định danh.

## 7. Xử lý khi loạt 3 ảnh không tạo được ảnh hợp lệ
- Thử chụp khi camera vừa bật hoặc thiết bị đang tự lấy nét.
- Nếu cả ba ảnh không tạo được, camera hiển thị thông báo và tự mở lại cơ hội thử sau khoảng 0,9 giây; không cần tắt/mở camera.

## 8. Kiểm tra việc chọn ảnh theo chất lượng riêng SBD/mã đề
- Tạo một loạt ảnh chụp trong đó có khung rõ phần trả lời nhưng SBD hơi lóa, và khung khác rõ SBD/mã đề hơn.
- App chấm điểm từng khung theo độ nét toàn trang, mốc hình học và độ nét hai vùng định danh; không chỉ chọn theo độ nét tổng thể.
- Xem diagnostics `identityQuality.sbd` và `identityQuality.code` từ kết quả `captureQuality` trong môi trường kiểm thử.
- Đây là tiêu chí chọn tương đối giữa ba ảnh, không phải điều kiện bắt buộc mới và không thay thế việc chụp lại khi lóa che mất nét.
