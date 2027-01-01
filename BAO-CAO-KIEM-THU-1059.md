# Báo cáo kiểm tra V.1.1.059

## Kiểm tra mã và cấu hình

- `node --check app.js`: đạt.
- `node --check scanner.worker.js`: đạt.
- `node --check sw.js`: đạt.
- `node --check usage-stats.js`: đạt.
- `manifest.webmanifest`: JSON hợp lệ.
- Các ID HTML: không trùng; có `geminiIdentityCropConsent`, `aiReviewBtn`, `exportOfficialExcelBtn`.
- Phiên bản PWA/cache/usage stats được bump lên 1.1.059.

## Kiểm thử hàng đợi AI với dữ liệu tổng hợp

Đã chạy `buildAiReviewCases()` cho cả ba profile:

- BGD-HTK mẫu mới.
- BGD-HTK mẫu cũ.
- BGD-TVL.

Mỗi profile đã xác nhận tạo đúng các loại trường hợp đại diện:

- Phần I: DOUBLE và EMPTY có bằng chứng dấu chì mờ.
- Phần II: RESIDUE.
- Phần III: UNCERTAIN và cột EMPTY nằm trong chuỗi ứng viên.
- SBD: cột chưa đọc.
- Mã đề: cột chưa đọc và cột MARKED có khoảng cách/độ tương phản sát ngưỡng trong vùng chất lượng thấp.

Kết quả: 9 case trên mỗi profile; không có `caseId` trùng; mọi crop đều nằm trong giới hạn ảnh 1400 × 2000; khi `readSbd=false`, không tạo crop SBD.

## Đối chiếu phần tính điểm

So sánh trực tiếp với V.1.1.058:

- Hàm `scoreRecord()` không thay đổi.
- Hàm `measureBubble()` không thay đổi.
- Hàm `classifyChoice()` không thay đổi.
- Hàm `readShortAnswer()` không thay đổi.

Các thay đổi chỉ mở rộng tạo danh sách crop hậu kiểm, lưu/hiển thị trạng thái AI, quyền gửi crop định danh và ghi chú nhật ký Excel.

## Giới hạn

Chưa có API Key Gemini thật nên chưa xác thực request trực tiếp tới Google Gemini. Chưa kiểm chứng thị giác trên bộ ảnh phiếu học sinh có nhãn đáp án chuẩn; kiểm thử hiện tại xác nhận mã tạo case, crop bounds, cú pháp và luồng cấu hình.
