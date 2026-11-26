# Lấy comment Facebook & TikTok

## Cài đặt (khoảng 10 phút)
1. Tạo tài khoản Apify (apify.com), vào Settings > Integrations, copy API token.
2. Đẩy thư mục này lên GitHub, rồi import vào Vercel (vercel.com, gói miễn phí).
3. Trong Vercel > Settings > Environment Variables, thêm:
   - APIFY_TOKEN = token vừa copy
   - OPENAI_API_KEY = key OpenAI (platform.openai.com) cho nút Phân tích bằng GPT
   - OPENAI_MODEL = (tùy chọn) tên model muốn dùng, mặc định gpt-4o-mini
   - ACCESS_CODE = mã bí mật bạn tự đặt (tránh người lạ dùng hết credit Apify của bạn)
4. Deploy xong, mở link Vercel trên Mac, iPad hoặc iPhone. Trên Safari bấm Chia sẻ > Thêm vào Màn hình chính để dùng như app.

## Lưu ý
- Tên trường dữ liệu của Apify có thể thay đổi theo phiên bản actor. Nếu thiếu like hoặc tên, sửa hàm normalize trong api/comments.js.
- Chỉ dùng với bài công khai. Mỗi lần quét tốn credit Apify (gói free có credit hàng tháng).
