# Milo AI Chat Mini

Ứng dụng chat tiếng Việt với tính cách vui vẻ, có bộ nhớ cá nhân lưu trong trình duyệt.

## Chạy thử trên máy tính

1. Cài Node.js 20 trở lên.
2. Giải nén dự án, mở terminal tại thư mục dự án.
3. Chạy `npm install`.
4. Sao chép `.env.example` thành `.env.local`.
5. Điền API key vào `OPENAI_API_KEY` trong `.env.local`.
6. Chạy `npm run dev`, sau đó mở http://localhost:3000.

## Đưa mã nguồn lên GitHub

1. Tạo repository mới trên GitHub.
2. Upload toàn bộ mã nguồn (không upload `.env.local`).
3. Kết nối repository với Vercel và import dự án.
4. Trong Vercel → Settings → Environment Variables, thêm `OPENAI_API_KEY` và tùy chọn `OPENAI_MODEL`.
5. Deploy. Mỗi lần cập nhật GitHub, Vercel có thể tự triển khai lại.

## Lưu ý quan trọng

- GitHub là nơi lưu mã nguồn; GitHub Pages chỉ phục vụ website tĩnh, không chạy được API route bảo vệ khóa AI. Dự án này cần host có backend như Vercel.
- Không bao giờ đưa API key vào mã frontend hoặc commit lên GitHub.
- Sử dụng API AI có thể phát sinh phí theo mức sử dụng; cần thiết lập giới hạn ngân sách tại nhà cung cấp.
- Bản MVP lưu lịch sử và ghi chú bộ nhớ trên trình duyệt của từng người. Dữ liệu chưa đồng bộ giữa thiết bị, chưa có tài khoản đăng nhập, cơ sở dữ liệu chung hay cơ chế huấn luyện mô hình tự động.
- Trước khi mở cho nhiều nhân viên sử dụng, nên bổ sung đăng nhập, giới hạn tốc độ, hạn mức sử dụng, chính sách lưu trữ và kiểm soát dữ liệu.
