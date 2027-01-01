# Hướng dẫn kiểm thử Chấm TN V.1.1.054

## A. Kiểm tra cổng chụp
1. Mở từng mẫu BGD-TVL, BGD-HTK cũ và BGD-HTK mới.
2. Đặt phiếu sao cho đủ bốn góc thực tế được camera nhìn thấy và app nhận diện, nhưng một hoặc nhiều ô vuông góc nằm ngoài bốn khung chữ nhật hướng dẫn.
3. Giữ phiếu ổn định. App vẫn phải cho phép chụp khi đã xác nhận đủ 4/4 góc, đủ mốc định vị và ảnh đạt độ nét.
4. Che hoặc đưa một góc phiếu ra khỏi khung camera. App phải tiếp tục từ chối chụp.
5. Giữ ảnh mờ hoặc phiếu dịch chuyển. App vẫn phải từ chối cho đến khi ảnh đủ nét và ổn định.
6. Thử nhiều phiếu cùng khung hình; app vẫn phải yêu cầu chọn đúng phiếu khi nhận diện mơ hồ.

## B. Kiểm tra giao diện căn chỉnh
1. So sánh kích thước khung chữ nhật trước/sau: 56×68 px thành 73×88 px (xấp xỉ +30%).
2. Đo viền: desktop 4 px thành 2 px; mobile 3 px thành 1,5 px.
3. Kiểm tra tâm khung giữ nguyên tại các vị trí mốc ở cả ba mẫu phiếu.
4. Kiểm tra khung không bị lệch khi đổi kích thước cửa sổ hoặc xoay thiết bị.

## C. Kiểm tra hồi quy
- Quét một phiếu chuẩn cho mỗi mẫu.
- Đối chiếu SBD, mã đề, câu trả lời, cảnh báo vàng và điểm với V.1.1.053.
- Xác nhận công thức chấm điểm không thay đổi.
- Mở lại ứng dụng sau khi cập nhật để xác nhận service worker tải cache `1.1.054`.

Lưu ý: mã nguồn được kiểm tra cú pháp và các điều kiện logic tĩnh; cần chạy thử camera trên thiết bị thật để xác nhận luồng căn chỉnh và lấy nét.
