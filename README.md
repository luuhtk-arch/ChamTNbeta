# Chấm TN V.1.1.054

## V.1.1.054 – Bỏ điều kiện khung căn chỉnh khỏi cổng chụp; mở rộng khung hướng dẫn

### Thay đổi
- Bốn hình chữ nhật góc trên camera tăng khoảng 30% kích thước: 56×68 px thành 73×88 px.
- Nét viền giảm 50%: 4 px thành 2 px trên desktop; trên màn hình nhỏ 3 px thành 1,5 px.
- Giữ nguyên tâm của cả bốn hình chữ nhật đối với các mẫu BGD-TVL, BGD-HTK cũ và BGD-HTK mới.
- Bốn hình chữ nhật chỉ còn là hướng dẫn căn phiếu; không còn chặn nút chụp khi các ô vuông góc chưa nằm trong khung.
- Vẫn bắt buộc nhận diện đủ bốn góc thực tế, đủ số mốc định vị tối thiểu, hình học hợp lệ, ảnh đủ nét và phiếu ổn định trước khi chụp.
- Kiểm tra lại hình học và độ nét trên ảnh chụp cuối vẫn được giữ nguyên.

### Không thay đổi
- Thuật toán nhận dạng SBD/mã đề và các ngưỡng phân loại đáp án.
- Tọa độ, cấu trúc mẫu phiếu và công thức tính điểm.
- Quy tắc xử lý vết tẩy, cảnh báo vàng, lưu kết quả, xuất file và thống kê.

### Lưu ý
Khung căn chỉnh không còn là điều kiện cho phép chụp. Tuy nhiên, nếu thiếu góc phiếu thực tế hoặc thiếu mốc định vị, app vẫn không cho chụp để tránh sai phối cảnh.
