# Báo cáo kiểm thử V.1.1.061

- [x] `app.js` loại bỏ header `Api-Revision` khỏi `fetch` Gemini.
- [x] Giữ `Content-Type: application/json` và `x-goog-api-key`.
- [x] Không còn chuỗi header `Api-Revision` trong mã runtime.
- [x] Cập nhật version query, Service Worker cache và appVersion lên 1.1.061.
- [x] `scanner.worker.js` giữ nguyên byte so với V.1.1.060.
- [x] Body yêu cầu Interactions, response_format, model, API Key localStorage, retry logic và công thức chấm không bị sửa.

Lưu ý: môi trường đóng gói hiện không có kết nối DNS trực tiếp tới `generativelanguage.googleapis.com`, vì vậy không thể chạy request thật từ đây. Hotfix được xác minh bằng mã nguồn và đối chiếu với lỗi CORS đã được xác nhận công khai trong issue/PR của thư viện `googleapis/js-genai`. Cần bấm **Kiểm tra kết nối** trên website sau khi cập nhật để xác nhận với mạng và API Key của người dùng.
