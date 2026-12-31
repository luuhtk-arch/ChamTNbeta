# Chấm TN V.1.1.050 – tăng độ phân giải xử lý ảnh

## Mục tiêu

Thử nghiệm tăng chi tiết ảnh được dùng để nhận dạng dấu tô, đặc biệt với bút chì 2B và vết chì sau khi tẩy. Đây là nâng cấp độ phân giải xử lý, không phải phóng to ảnh bằng nội suy.

## Thay đổi

- Ưu tiên camera sau với độ phân giải nguồn `1920 × 1440` (ideal, không bắt buộc); trình duyệt/thiết bị có thể trả về độ phân giải khác. Giao diện hiển thị kích thước nguồn thực tế.
- Giữ ảnh nguồn nguyên bản; không phóng lớn ảnh nguồn trước bước phát hiện. Nếu camera trả độ phân giải thấp, phần mềm không thể tạo thêm chi tiết thật; ảnh sau nắn vẫn xuất về khung 1400 px để giữ hệ tọa độ phiếu.
- Tăng chiều rộng ảnh định hướng trước nhận dạng từ 1400 lên tối đa 1800 px.
- Tăng ảnh sau hiệu chỉnh phối cảnh từ 1100 lên 1400 px: TVL `1400 × 2034`; HTK cũ/mới `1400 × 1999`.
- Tự scale cửa sổ dò tâm ô, bán kính vòng ô, vùng đo graphite, vùng ước lượng nền, dò mốc nội bộ, dò vạch SBD HTK và kích thước overlay theo hệ số `1400/1100`.
- Giữ ảnh preview camera 720 px để theo dõi hình học nhẹ; phép nhận dạng cuối cùng chạy trên ảnh độ phân giải cao hơn.
- Giữ tương thích khi tạo ảnh điểm cho dữ liệu HTK cũ 1100 px và HTK mới 1400 px.

## Không thay đổi

- Tọa độ gốc/hình học mẫu TVL, HTK cũ, HTK mới.
- Thuật toán phân loại dấu tẩy ở V.1.1.049 và bộ tính điểm.
- Cơ chế ổn định camera, lưu dữ liệu, xuất kết quả và thống kê Cloudflare.

## Lưu ý hiệu năng

Ảnh sau nắn có khoảng 1,62 lần số pixel so với bản 1100 px. Thời gian xử lý, sử dụng bộ nhớ và dung lượng ảnh lưu có thể tăng. Cần thử trên điện thoại thực tế, đặc biệt thiết bị RAM thấp. Thiết bị không hỗ trợ độ phân giải camera đề xuất vẫn hoạt động ở độ phân giải tốt nhất mà trình duyệt cấp.

## Kiểm thử khuyến nghị

1. Dùng cùng một phiếu và cùng vị trí camera so sánh V.1.1.049 với V.1.1.050.
2. Thử tô 2B nhẹ/đậm, tô lại sau khi tẩy gần hết, và hai lựa chọn thật sự.
3. Thử cả ba mẫu phiếu, kiểm tra SBD/mã đề, Phần I, II, III.
4. Kiểm tra ảnh kết quả, vòng đánh dấu, PDF và dòng `nguồn ... · nhận dạng tối đa 1800 px`.
5. Ghi lại thời gian xử lý toàn phiếu và thiết bị dùng thử.

**Phạm vi xác minh:** mã nguồn được kiểm tra cú pháp và các phép đo tổng hợp; chưa thể khẳng định cải thiện độ chính xác trên ảnh thực tế nếu chưa có bộ ảnh gốc cùng đáp án chuẩn.
