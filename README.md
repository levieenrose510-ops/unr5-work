# UNR 5 Work Manager

Ứng dụng quản lý công việc & kênh YouTube nội bộ. Chạy trên máy của bạn, dữ liệu
lưu thật vào file `data/db.json` (không mất khi tắt máy).

## Cách chạy (làm 1 lần khi mới tải về)

1. Giải nén toàn bộ thư mục này ra một chỗ dễ nhớ, ví dụ `C:\Users\loile\Documents\work-manager`.
2. Mở PowerShell, di chuyển vào thư mục đó, ví dụ:
   ```
   cd C:\Users\loile\Documents\work-manager
   ```
3. Cài đặt các thư viện cần thiết (chỉ cần làm 1 lần, cần có Internet):
   ```
   npm install
   ```
4. Khởi động ứng dụng:
   ```
   npm run dev
   ```
5. Khi thấy dòng chữ tương tự `Local: http://localhost:3000`, mở trình duyệt
   và truy cập: **http://localhost:3000**

Lần sau muốn mở lại ứng dụng, bạn chỉ cần lặp lại bước 2 và bước 4 (không cần
`npm install` lại nữa, trừ khi có cập nhật thư viện mới).

Muốn dừng ứng dụng: quay lại cửa sổ PowerShell đang chạy, nhấn `Ctrl + C`.

## Tài khoản dùng thử

| Vai trò | Tên đăng nhập | Mật khẩu |
|---|---|---|
| Trưởng phòng | truongphong | 123456 |
| Trưởng nhóm 1 | truongnhom1 | 123456 |
| Trưởng nhóm 2 | truongnhom2 | 123456 |
| Thành viên 1 | thanhvien1 | 123456 |
| Thành viên 2 | thanhvien2 | 123456 |

Dữ liệu mẫu này được tự tạo trong lần chạy đầu tiên (file `data/db.json`).
Bạn có thể tự thêm nhóm, thành viên, kênh, công việc thật ngay trong giao diện.

## Đã có trong bản này (Giai đoạn 1)

- Đăng nhập, phân quyền theo 3 vai trò (Trưởng phòng / Trưởng nhóm / Thành viên)
- Quản lý nhóm và thành viên (thêm nhóm, thêm thành viên)
- Quản lý kênh YouTube (thêm/sửa/xóa, trạng thái, người phụ trách)
- Quản lý công việc (thêm/sửa/xóa, deadline, tiến độ, mức ưu tiên, trạng thái, bộ lọc)
- Dashboard tổng quan riêng cho từng vai trò

## Bật gửi email nhắc việc thật (tùy chọn)

Tính năng "Gửi email nhắc" (Trưởng nhóm/Trưởng phòng dùng cho công việc sắp
đến hạn mà chưa được tiếp nhận) cần 1 tài khoản email thật để gửi đi — mặc
định **chưa** gửi được cho tới khi bạn cấu hình.

1. Dùng Gmail: vào https://myaccount.google.com/apppasswords, tạo 1
   "Mật khẩu ứng dụng" (App Password) — không dùng mật khẩu Gmail thường.
2. Trong thư mục dự án, tạo file mới tên `.env.local` (cùng cấp với
   `package.json`), nội dung:
   ```
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_USER=diachi@gmail.com
   SMTP_PASS=matkhauungdungvuadanoc
   ```
3. Dừng server (`Ctrl + C`), chạy lại `npm run dev`.
4. Vào **Cài đặt tài khoản** của từng người, điền **"Email nhận thông báo"**
   — thiếu email này thì dù đã bật SMTP cũng không gửi được cho người đó.

Chưa cấu hình cũng không sao — nút "Gửi email nhắc" vẫn hiện, chỉ báo lỗi rõ
ràng thay vì gửi được, và **khung màu vàng/đỏ cảnh báo ngay trong app** (ở
trang Công việc và Tổng quan) vẫn hoạt động bình thường không cần email.

## Chưa có, sẽ làm ở giai đoạn sau

- Báo cáo tuần (nộp báo cáo, tổng hợp số liệu kênh theo tuần)
- Kho tài liệu nội bộ + trợ lý AI hỏi đáp tài liệu
- Nhiều người truy cập từ máy khác nhau qua Internet (hiện tại chỉ chạy trên máy bạn)

## Muốn xóa hết dữ liệu và làm lại từ đầu

Dừng server (`Ctrl + C`), sau đó chạy:
```
npm run reset-data
```
rồi chạy lại `npm run dev`. Dữ liệu mẫu ban đầu sẽ được tạo lại.

## Lưu ý quan trọng

- Ứng dụng này **chỉ chạy trên máy đang mở nó**. Nếu tắt cửa sổ PowerShell,
  ứng dụng ngừng chạy và các trình duyệt khác sẽ không mở được nữa.
- Khi khởi động lại server, tất cả mọi người đang đăng nhập sẽ bị đăng xuất
  (cần đăng nhập lại) — đây là giới hạn của bản chạy nội bộ đơn giản này.
- Đây là bản "chạy trên 1 máy". Để 29 người trong đội truy cập từ máy riêng
  của họ, cần thêm bước triển khai (deploy) lên Internet — sẽ làm sau khi
  bạn dùng thử ổn định trên máy mình trước.
