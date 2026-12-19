# BÀI LÀM – HACKATHON 02

- **Mã đề:** 03
- **Họ tên: Lê Ngô Hoàng Mạnh 
- **Lớp:CNTT2 
- **Link repository:**
- **Hệ điều hành (Windows/macOS):Windows

## 4.2. Thao tác máy tính cơ bản bằng CLI

### Các lệnh đã chạy

```shell
# Ghi lần lượt các lệnh đã chạy, mỗi lệnh một dòng
  pwd 
  ls
  ls -Force
  cd
  mkdir
  rm .tmp
  cp
  mv

### Kết quả liệt kê toàn bộ dự án (Windows: Get-ChildItem -Recurse -Force; macOS: ls -aR)

```text
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        19/12/2026   9:17 AM                data
d-----        19/12/2026   9:07 AM                docs
d-----        19/12/2026   9:08 AM                evidence
d-----        19/12/2026   9:17 AM                logs
d-----        19/12/2026   9:17 AM                web
-a----        03/11/2026   7:07 AM             70 .env
-a----        03/11/2026   7:07 AM           2410 bai_lam.md
-a----        03/11/2026   7:07 AM            163 ghi_chu_ki_thuat.txt
-a----        03/11/2026   7:07 AM             22 temp_303.tmp


    Directory: D:\Hoangmanh\starter-kit (8)\starter-kit\karaoke-website\data


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        03/11/2026   7:07 AM           6113 dat_phong_thang_3.xlsx


    Directory: D:\Hoangmanh\starter-kit (8)\starter-kit\karaoke-website\logs


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        03/11/2026   7:07 AM            994 booking.log


    Directory: D:\Hoangmanh\starter-kit (8)\starter-kit\karaoke-website\web


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        19/12/2026   9:17 AM                images
-a----        03/11/2026   7:07 AM            599 app.js
-a----        03/11/2026   7:07 AM            530 index.html
-a----        03/11/2026   7:07 AM            460 style.css


    Directory: D:\Hoangmanh\starter-kit (8)\starter-kit\karaoke-website\web\images


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        03/11/2026   7:07 AM           3072 logo-melodybox.png

```

## 4.3. Lọc log truy cập website

### a) Lệnh lọc các dòng status=500

```shell
grep "satus=500" log/booking.log

```

### 2 dòng đầu tiên trong logs/loi_500.txt

```text
(Dán kết quả vào đây – xoá dòng này)

```

### b) Lệnh đếm số dòng status=404 và kết quả

```shell
grep "status=404" logs/booking.log |
```

```text
(Dán kết quả đếm vào đây – xoá dòng này)

```

## 4.4. Chạy script tong_hop (.ps1 hoặc .sh)

### Lệnh chạy (Windows: nếu dùng Phụ lục 2 thì ghi cả 2 lệnh)

```shell
# Ghi lệnh vào đây (xoá dòng này)

```

### Nội dung file logs/tong_hop.txt

```text
(Dán nội dung file vào đây – xoá dòng này)

```

## 4.5. README.md và bảo vệ thông tin bí mật

> README.md, .gitignore và .env.example được chấm trực tiếp trên file ở gốc dự án. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [ ] README.md: Heading 1, mô tả có **in đậm** và *in nghiêng*, bảng, code block, task list, blockquote
- [ ] .gitignore có dòng `.env` (tên file đúng, không có đuôi .txt)
- [ ] .env.example có đủ tên biến, giá trị để trống (tên file đúng, không có đuôi .txt)

## 4.6. Kiểm tra trang web bằng DevTools (F12) và báo cáo lỗi

### Bảng lỗi

| STT | Tab DevTools phát hiện lỗi | Tên file hoặc thông báo lỗi | Cách khắc phục |
| --- | --- | --- | --- |
| 1 |  |  |  |
| 2 |  |  |  |

> Ảnh chụp màn hình lưu trong thư mục `evidence/` (network.png, console.png).

### Báo cáo lỗi gửi trưởng nhóm

- **Context:** 
- **Expected:** 
- **Actual:** 
- **Log:** 

### Câu tìm kiếm Google

```text
Tìm và sửa lỗi khi nhận được chứa thông báo lỗi 
```

## 4.7. Excel

> Phần Excel được chấm trực tiếp trên file `data/dat_phong_thang_3.xlsx`, không cần ghi vào đây.
