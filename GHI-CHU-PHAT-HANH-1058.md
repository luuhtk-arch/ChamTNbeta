# Chấm TN V.1.1.058 — Gemini AI hậu kiểm và Excel chính thức

- Giữ nguyên OpenCV chấm toàn bộ phiếu; không gọi AI trong quá trình quét/chấm.
- Thêm metadata crop cho các câu/ô Phần I, II, III có trạng thái nghi ngờ.
- Thêm cài đặt Gemini API Key theo thiết bị qua `localStorage['gemini_api_key']`.
- Thêm nút `Kiểm tra lại bằng AI` cho phạm vi phiên/phòng/lớp đang chọn.
- Crop ảnh `warped` theo từng câu/ô; gọi Gemini 3.8 Flash qua Interactions API, tối đa hai yêu cầu đồng thời, `store:false`.
- Chỉ tự áp dụng kết luận MARKED/BLANK có confidence >= 0.94; trường hợp còn nghi ngờ cần giáo viên xác nhận.
- Tính lại điểm bằng `scoreRecord()` hiện hành; lưu nhật ký OpenCV/AI/giáo viên.
- Thêm `Xuất Excel bảng điểm chính thức` gồm bảng điểm, ghi chú AI theo từng bài và nhật ký thay đổi. Giữ nguyên PDF ảnh đã chấm.
- Không thay đổi `scanner.worker.js` scoring/classification paths ngoài việc bổ sung metadata crop `aiReviewCases`; không thay đổi công thức tính điểm.
