# Chấm TN V.1.1.056 – Bỏ xác nhận thủ công SBD/mã đề

## Thay đổi
- Bỏ hộp thoại nhập/xác nhận SBD và mã đề trong quy trình quét.
- Nếu SBD hoặc mã đề không đọc đủ tin cậy, ứng dụng hiển thị nguyên nhân, từ chối lần quét và yêu cầu căn lại/chụp lại.
- Lần quét bị từ chối không tạo bản ghi kết quả, không lưu ảnh đã chấm và không tính điểm.
- Giữ chức năng chỉnh sửa thông tin của một bản ghi đã lưu trong màn hình Kết quả; không thay đổi chức năng nhập/sửa đáp án ở Bước 1.
- Giữ nguyên chọn ảnh tốt nhất từ 3 khung hình, hiệu chỉnh cục bộ SBD/mã đề, phân loại đáp án, quy tắc ô vàng và công thức tính điểm.

## Checklist kiểm thử
1. Quét phiếu có đủ SBD và mã đề rõ: phải nhận dạng, tính điểm và lưu như trước.
2. Làm lóa hoặc che một chữ số SBD: app phải báo chưa quét được SBD; không xuất hiện hộp nhập; không lưu kết quả.
3. Làm mờ một chữ số mã đề: app phải báo chưa quét được mã đề; không xuất hiện hộp nhập; không lưu kết quả.
4. Mã đề đọc đủ bốn số nhưng không có trong đáp án phiên: app phải từ chối và yêu cầu quét lại.
5. Tắt tùy chọn quét SBD: app không bắt buộc đọc SBD, nhưng vẫn phải đọc mã đề hợp lệ.
6. Vào màn hình Kết quả và sửa một bản ghi đã lưu: chức năng chỉnh sửa SBD/mã đề vẫn hoạt động.
7. Kiểm tra phần I/II/III và cảnh báo vàng: kết quả phải tương đương V.1.1.055.

## An toàn dữ liệu
Khi SBD/mã đề không đạt điều kiện, lần quét bị từ chối trước bước lưu ảnh và lưu bản ghi. Giáo viên cần chỉnh vị trí phiếu, giảm lóa, giữ phẳng giấy hoặc lấy nét lại rồi quét lại.

## Lưu ý triển khai
Nếu website đang dùng thống kê Cloudflare, giữ nguyên URL Worker API đã cấu hình trong `usage-stats-config.js` trước khi tải bản mới lên hosting. Kiểm tra Service Worker đã cập nhật cache `v1.1.056` sau khi triển khai.

Các bước trên là checklist cần kiểm tra với camera và phiếu thật; kiểm tra cú pháp mã không thay thế kiểm thử thực tế.
