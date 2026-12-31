# Hướng dẫn kiểm thử Chấm TN V.1.1.051 – giảm cảnh báo vàng

## Mục tiêu
Giảm cảnh báo vàng do bụi chì/vết tẩy gần hết, nhưng vẫn giữ khả năng phát hiện vết chì cũ còn rõ khi học sinh tô lại đáp án khác.

## Thay đổi
- Dấu tồn dư đơn lẻ: ngưỡng điểm tăng từ 0,13 lên 0,18; tỷ lệ phủ tăng từ 0,06 lên 0,085; giới hạn hình thái được nới theo hướng chỉ bắt dấu thưa, ít vùng.
- Dấu phụ cạnh đáp án đậm hơn: điểm dấu phụ tối thiểu tăng từ 0,12 lên 0,16; độ phủ từ 0,055 lên 0,075; yêu cầu tỷ lệ điểm phụ/điểm chính không quá 0,68 và khoảng cách điểm tối thiểu lớn hơn.
- Không thay đổi độ phân giải xử lý 1800/1400, tọa độ phiếu, phép đo nền cục bộ hay công thức tính điểm.

## Bộ phiếu cần thử
1. Tẩy gần hết, chỉ còn bụi chì rất mờ.
2. Tẩy còn vệt nhìn thấy rõ, sau đó tô đáp án mới đậm.
3. Tẩy còn vệt nhìn thấy rõ, sau đó tô đáp án mới bằng 2B mức vừa.
4. Tô 2B nhẹ nhưng chưa từng có đáp án cũ.
5. Cố ý tô hai đáp án gần tương đương.

## Tiêu chí đạt
- Trường hợp 1: giảm đáng kể vòng vàng so với V.1.1.050.
- Trường hợp 2: chọn ô mới đậm hơn; ô cũ còn rõ có thể vàng, không tham gia ghép đáp án/tính điểm.
- Trường hợp 3: không làm mất đáp án mới nếu bằng chứng tô đủ rõ; nếu hai dấu gần nhau thì giữ trạng thái cần rà soát.
- Trường hợp 4: không đánh dấu vàng chỉ vì nét chì 2B nhẹ.
- Trường hợp 5: vẫn nhận diện tô nhiều lựa chọn, không tự ý chọn một ô.

Nên dùng cùng ảnh gốc/cùng điện thoại/cùng ánh sáng để so sánh V.1.1.050 và V.1.1.051. Chưa có dữ liệu phiếu gốc kèm đáp án chuẩn trong lần chỉnh sửa này, vì vậy chưa thể xác nhận tỷ lệ cải thiện trên thực tế.

## Kiểm tra mã cục bộ
Đã chạy 8 phép thử logic trên đặc trưng đo ô mô phỏng:
- Bỏ qua graphite rất mờ sau khi tẩy.
- Vẫn phát hiện vết chì tồn dư nhìn thấy rõ và thưa.
- Không gắn nhãn vết tẩy cho nét 2B nhẹ có phân bố rộng.
- Chọn ô mạnh hơn và để vết yếu hơn ở trạng thái vàng-only.
- Không gắn residue cho hai ô tô gần tương đương; vẫn giữ DOUBLE.

Tất cả 8 phép thử đạt; cú pháp `scanner.worker.js`, `app.js`, `sw.js`, `usage-stats.js` và cấu hình manifest hợp lệ. Đây là kiểm thử logic tổng hợp, không phải đo độ chính xác trên ảnh quét thực tế.
