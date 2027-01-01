# Chấm TN V.1.1.061

## Hotfix Gemini CORS

Nguyên nhân: V.1.1.060 gửi header `Api-Revision: 2026-05-20` khi gọi `https://generativelanguage.googleapis.com/v1beta/interactions`. Header tùy chỉnh này khiến browser preflight đưa `api-revision` vào `Access-Control-Request-Headers`; Gemini endpoint không chấp nhận header này, trả preflight bị chặn và JavaScript chỉ nhận `TypeError: Failed to fetch`.

Sửa: bỏ `Api-Revision`; giữ `Content-Type` và `x-goog-api-key`. Không đổi endpoint, model, body/schema, API Key storage, thuật toán OpenCV, crop AI, xử lý retry, hoặc công thức tính điểm.

## Kiểm tra sau cập nhật

1. Đóng tab/PWA cũ và tải lại website.
2. Trong Cài đặt Gemini AI, bấm **Kiểm tra kết nối**.
3. DevTools → Network: preflight (nếu trình duyệt thực hiện) chỉ yêu cầu `content-type,x-goog-api-key`, không còn `api-revision`.
4. Nếu API trả HTTP 400/401/403/429, giao diện phải hiện mã HTTP và nội dung lỗi thay vì báo chung mạng/CORS.
