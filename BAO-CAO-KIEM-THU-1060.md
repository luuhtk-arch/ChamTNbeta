# Báo cáo kiểm thử V.1.1.060

## Đạt
- `node --check app.js`.
- `node --check scanner.worker.js`.
- `node --check sw.js`.
- `node --check usage-stats.js`.
- Test harness mock: response thành công và đọc model_output.
- Test HTTP 400: phân loại REQUEST_INVALID, không retry, giữ request ID.
- Test HTTP 429: đọc Retry-After và đánh dấu retryable.
- Test HTTP 503: tự retry đúng 2 lần bổ sung rồi thành công ở lần 3.
- Test HTTP 401: dừng sau lần đầu, không auto retry.
- `response_format` dùng object, không còn array.
- `scanner.worker.js` giống hệt V.1.1.059 (SHA-256: `0ab59e150b128edea6e0534c3acf8f27bd63dbc4eb7d8c53a427e68a79f3f776`).
- `scoreRecord()` giống hệt V.1.1.059.

## Chưa thể xác nhận
- Chưa gửi yêu cầu trực tiếp tới Gemini vì không có API Key thật.
- Chưa đo tỷ lệ Gemini đọc đúng các vùng chì 2B trên ảnh thực tế.
- Chưa kiểm thử CORS/referrer trên website production cụ thể.

Vì vậy, bản này được kiểm thử ở cấp mã nguồn và mô phỏng giao thức; cần một lần gọi thực tế bằng API Key của giáo viên để xác nhận đầu cuối.
