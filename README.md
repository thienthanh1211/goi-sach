# GÓI SẠCH – Digital Waste Passport (Online)

Ứng dụng Next.js + Supabase để triển khai website công khai, có khu vực nhân viên đăng nhập, quản lý lô bao bì và hộ chiếu QR.

## 1. Mô hình truy cập

- **Public:** xem trang chủ, danh sách lô được công khai và hộ chiếu QR đã bật `is_public`.
- **Collector:** tạo và cập nhật hồ sơ lô.
- **Inspector:** xem hồ sơ nội bộ và cập nhật thông tin kiểm định.
- **Admin:** toàn quyền quản lý hồ sơ và xóa lô.
- Không mở đăng ký tài khoản công khai. Admin tạo user trong Supabase Auth; trigger tự tạo profile với role mặc định `collector`. Sau đó admin nâng role bằng SQL.

## 2. Tạo Supabase (cơ sở dữ liệu trực tuyến)

1. Truy cập https://supabase.com/ và tạo tài khoản.
2. Chọn **New project**, đặt tên `goi-sach`, chọn mật khẩu database mạnh và region gần Việt Nam nếu có.
3. Vào **SQL Editor > New query**, mở file `supabase/schema.sql`, dán toàn bộ nội dung và nhấn **Run**.
4. Vào **Project Settings > API** (hoặc **Data API**) lấy:
   - Project URL
   - anon / publishable key
5. Không bao giờ đưa `service_role` key vào website hoặc biến môi trường có tiền tố `NEXT_PUBLIC_`.

## 3. Tạo tài khoản quản trị đầu tiên

1. Trong Supabase, vào **Authentication > Users > Add user**.
2. Tạo user bằng email của quản trị viên và mật khẩu mạnh.
3. Sau khi tạo, trigger sẽ tạo profile mặc định role `collector`.
4. Vào **SQL Editor**, chạy câu lệnh dưới đây, thay email bằng email quản trị viên:

```sql
update public.profiles
set role = 'admin', display_name = 'Quản trị Gói Sạch'
where id = (
  select id from auth.users where email = 'admin@example.com'
);
```

5. Tạo thêm user cho nhân viên tại Authentication > Users > Add user. Role mặc định là `collector`. Để cấp quyền kiểm định:

```sql
update public.profiles
set role = 'inspector'
where id = (select id from auth.users where email = 'inspector@example.com');
```

## 4. Chạy thử trên máy trước khi xuất bản

Yêu cầu Node.js 20 LTS trở lên.

```bash
npm install
cp .env.example .env.local
```

Mở `.env.local`, điền URL và anon key từ Supabase:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

Chạy:

```bash
npm run dev
```

Mở http://localhost:3000.

## 5. Xuất bản miễn phí lên Vercel

1. Tạo tài khoản GitHub và Vercel.
2. Tạo repository GitHub mới, upload toàn bộ nội dung thư mục dự án này.
3. Vào https://vercel.com/ > Add New > Project > Import repository.
4. Framework tự nhận diện Next.js. Giữ Build Command mặc định `next build`.
5. Trong **Environment Variables**, thêm:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `NEXT_PUBLIC_SITE_URL` = URL Vercel sau khi deploy, ví dụ `https://goi-sach-demo.vercel.app`
6. Nhấn Deploy. Vercel cấp URL miễn phí dạng `ten-du-an.vercel.app`.
7. Sau khi có URL, cập nhật `NEXT_PUBLIC_SITE_URL` thành URL đó và Redeploy.

## 6. Cấu hình Auth sau khi có domain

Trong Supabase > Authentication > URL Configuration:
- Site URL: URL Vercel, ví dụ `https://goi-sach-demo.vercel.app`
- Redirect URLs: thêm `https://goi-sach-demo.vercel.app/**`
- Khi thử local, thêm `http://localhost:3000/**`.

## 7. Luồng vận hành

1. Nhân viên đăng nhập tại `/login`.
2. Vào `/dashboard`, tạo lô mới.
3. Chọn `Công khai hộ chiếu` nếu lô được phép công khai.
4. Hộ chiếu xuất hiện tại `/batches`.
5. Trang chi tiết và QR tại `/passport/MA_LO`.
6. QR dùng URL website đã triển khai nên có thể quét từ điện thoại/máy tính khác.

## 8. Các điểm cần hoàn thiện trước khi dùng thật

- Bản này là nền tảng MVP có backend và RLS, nhưng chưa phải hệ thống vận hành đã được kiểm thử bảo mật độc lập.
- Trước khi nhập dữ liệu thật, cần kiểm thử các vai trò và chính sách RLS bằng tài khoản riêng.
- UI hiện có chưa triển khai upload ảnh/chứng từ, nhật ký kiểm toán chi tiết, xác nhận giao nhận bằng chữ ký số hoặc thông báo.
- Chức năng phân luồng chỉ ghi nhận lựa chọn của người dùng; không tự kết luận chất lượng vật liệu. Độ dẫn điện không thay thế xét nghiệm muối/clo.
- T và N phải được báo cáo riêng; N là đồng xử lý, không phải tái chế vật liệu.
- Chỉ công khai dữ liệu không nhạy cảm; không đưa thông tin cá nhân hoặc hồ sơ thương mại nội bộ lên hộ chiếu công khai.
- Vercel và Supabase có gói miễn phí nhưng có giới hạn sử dụng và điều khoản có thể thay đổi; kiểm tra hạn mức hiện hành trước khi mở rộng.

## 9. Cấu trúc thư mục

```text
goi-sach-online/
  app/
    page.tsx
    login/page.tsx
    dashboard/page.tsx
    dashboard/new/page.tsx
    batches/page.tsx
    passport/[code]/page.tsx
    layout.tsx
    globals.css
  components/AuthGate.tsx
  lib/supabase.ts
  lib/types.ts
  supabase/schema.sql
  .env.example
  package.json
  README.md
```

## 10. Chính sách dữ liệu quan trọng

RLS trong `supabase/schema.sql` giới hạn:
- Người chưa đăng nhập chỉ đọc được lô có `is_public = true`.
- Nhân viên đã đăng nhập được đọc hồ sơ nội bộ theo vai trò.
- Collector tạo/cập nhật hồ sơ.
- Inspector cập nhật dữ liệu kiểm định.
- Admin có thể xóa hồ sơ và quản lý role qua Supabase dashboard/SQL.

**Lưu ý:** SQL là cấu hình bảo mật nền tảng, cần được rà soát và kiểm thử trước khi đưa vào vận hành chính thức.
