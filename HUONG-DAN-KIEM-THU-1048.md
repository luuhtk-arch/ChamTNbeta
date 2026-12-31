# Hướng dẫn kiểm thử V.1.1.048 – Sửa đáp án bằng cách tẩy

## Quy tắc mới

Khi một câu có một ô được tô đậm hơn và một ô còn dấu chì yếu hơn do học sinh đã tẩy đáp án cũ, Chấm TN chọn ô đậm hơn. Ô yếu hơn chỉ được khoanh vàng để cảnh báo; không được đưa vào đáp án, không ghép vào chuỗi câu trả lời và không tính điểm.

Nếu hai ô đều đậm và có độ mạnh gần nhau, ứng dụng vẫn báo tô nhiều lựa chọn. Nếu chỉ còn một vết chì mờ, thưa và không có ô được tô đủ rõ, ứng dụng không tự tạo đáp án.

## 5 trường hợp cần chụp thử

1. Tô A đậm, tẩy A, sau đó tô B đậm hơn: B phải được chọn màu xanh; A chỉ màu vàng.
2. Tô A, tẩy gần hết, tô B: B phải được chọn; A chỉ màu vàng.
3. Tô A và B đều đậm gần tương đương: phải báo tô nhiều lựa chọn, không tự chọn.
4. Chỉ còn vết chì mờ sau khi tẩy, không có ô tô lại: không được sinh đáp án; vết còn lại màu vàng.
5. Tô lại bằng 2B tương đối nhẹ, bên cạnh một vết tẩy yếu hơn: nếu dấu 2B mới vượt điều kiện nhận dạng, chọn dấu mạnh hơn và cảnh báo vết cũ.

## Phạm vi kiểm thử

Thử trên Phần I, Phần II, SBD/mã đề và Phần III. Với Phần III, kiểm tra kỹ rằng dấu vết tẩy ở cột khác không được nối vào chuỗi chữ số. Đối chiếu điểm với đáp án chuẩn; giữ lại cả ảnh gốc chưa phủ vòng nhận dạng.

## Lưu ý giới hạn

Quy tắc dựa trên cường độ dấu chì và chênh lệch giữa các ô. Nếu học sinh tô đáp án mới nhẹ hơn vết cũ còn sót, thuật toán không thể biết lịch sử thao tác tẩy chỉ từ một ảnh đơn lẻ; cần rà soát thủ công khi hai dấu có mức độ tương đương hoặc trái với giả định đáp án mới đậm hơn.
