# Hướng dẫn kiểm thử Chấm TN V.1.1.052

## Mục tiêu
Kiểm tra việc giảm cảnh báo vàng và ưu tiên ô có dấu tô đậm, đồng thời giữ khả năng nhận diện hai lựa chọn thực sự được tô.

## Các tình huống cần thử
1. Một ô chỉ còn bụi chì rất mờ, thưa sau khi tẩy: không xuất hiện vòng vàng và không được ghép thành đáp án.
2. Một câu có ô cũ còn dấu graphite yếu và ô mới tô 2B đậm: chọn ô đậm; ô yếu chỉ vàng nếu đủ điều kiện tồn dư rõ.
3. Một câu có ô cũ đã tẩy, vệt còn tương đối rõ nhưng lõi đậm thấp, ô mới tô đậm: ô mới được chọn, vết cũ vàng.
4. Hai ô được tô gần tương đương về điểm, diện tích và lõi đậm: vẫn báo tô nhiều lựa chọn.
5. Một ô 2B tô nhẹ nhưng phân bố trên nhiều phần của ô: không bị loại chỉ vì điểm tổng thấp.
6. Một nét rất nhẹ, nhỏ, chỉ nằm ở một góc: có thể bị bỏ qua theo chính sách giảm cảnh báo; cần ghi nhận đây là trường hợp đánh đổi.
7. Thử riêng Phần I, Phần II, Phần III, SBD và mã đề ở cả ba mẫu phiếu.

## So sánh bắt buộc
Dùng cùng ảnh gốc, cùng điện thoại và cùng điều kiện ánh sáng để so sánh V.1.1.051 với V.1.1.052. Ghi lại số vòng vàng, số đáp án đúng/sai, câu tô hai lựa chọn và thời gian xử lý.

## Giới hạn
Ảnh đơn lẻ không cho biết chắc lịch sử tô/tẩy. Khi dấu tô cũ còn đậm hơn dấu mới, thuật toán ưu tiên dấu có bằng chứng đậm hơn theo yêu cầu; cần giáo viên rà soát nếu hai dấu gần tương đương hoặc chất lượng vùng đo thấp. Các phép thử logic tổng hợp không thay thế kiểm thử trên ảnh phiếu thực tế có đáp án chuẩn.
