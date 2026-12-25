# HƯỚNG DẪN TRIỂN KHAI EDUOFFICE CLOUD LÊN VERCEL (0 ĐỒNG — CÔ LẬP TỪNG TÀI KHOẢN)

## Bước 1: Thiết lập Cơ sở dữ liệu & Đăng nhập trên Supabase (3 phút)
1. Truy cập https://supabase.com -> đăng nhập bằng GitHub -> bấm **New Project** (đặt tên ví dụ `eduoffice-cloud`, chọn Region **Singapore** cho tốc độ nhanh nhất ở Việt Nam).
2. Khi dự án khởi tạo xong, vào mục **SQL Editor** ở thanh bên trái -> bấm **New query**.
3. Mở tệp `supabase/schema.sql` trong thư mục dự án, sao chép toàn bộ nội dung dán vào SQL Editor rồi bấm **Run** (góc dưới bên phải).
   - Lệnh này tự tạo 3 bảng (`school_profiles`, `school_tasks`, `activity_logs`), bật khóa bảo mật **Row Level Security (RLS)** và cài đặt Trigger tự khởi tạo không gian trắng + 31 nhiệm vụ mới cho mỗi tài khoản đăng ký.
4. *(Khuyên làm nếu muốn trường/giáo viên đăng ký xong vào dùng ngay không cần mở email xác nhận)*: Vào **Authentication** -> **Providers** -> **Email** -> tắt công tắc **Confirm email** -> bấm **Save**.
5. Lấy 2 khóa kết nối: Vào **Project Settings** (biểu tượng bánh răng) -> **API**, sao chép:
   - **Project URL** (dùng cho `VITE_SUPABASE_URL`)
   - **anon / public key** (dùng cho `VITE_SUPABASE_ANON_KEY`)

## Bước 2: Đẩy mã nguồn lên GitHub (2 phút)
1. Tạo 1 kho mã nguồn mới trên GitHub (ví dụ `eduoffice-cloud`, có thể để **Private**).
2. Tải toàn bộ các tệp bên trong thư mục `eduoffice-vercel/` lên kho GitHub đó (bằng GitHub Desktop hoặc git push).

## Bước 3: Triển khai lên Vercel (2 phút)
1. Đăng nhập https://vercel.com -> bấm **Add New...** -> **Project** -> chọn kho GitHub `eduoffice-cloud` -> bấm **Import**.
2. Framework Preset tự nhận diện là **Vite** (giữ nguyên Build Command `npm run build`, Output Directory `dist`).
3. Mở mục **Environment Variables**, thêm đúng 2 biến sau:
   - `VITE_SUPABASE_URL` = dán Project URL của Supabase
   - `VITE_SUPABASE_ANON_KEY` = dán anon public key của Supabase
4. Bấm **Deploy** và chờ khoảng 45–60 giây.
5. Xong! Gửi đường link `https://<ten-du-an>.vercel.app` cho bất kỳ trường học hoặc giáo viên nào tự đăng ký tài khoản độc lập để sử dụng!
