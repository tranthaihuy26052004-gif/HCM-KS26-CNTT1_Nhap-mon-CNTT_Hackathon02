# BÀI LÀM – HACKATHON 02

- **Mã đề:** 01
- **Họ tên:** Trần Thái Huy
- **Lớp:** CNTT1-HCM-KS26
- **Link repository:** https://github.com/tranthaihuy26052004-gif/HCM-KS26-CNTT1_Nhap-mon-CNTT_Hackathon02.git
- **Hệ điều hành (Windows/macOS):** Windows

## 4.2. Thao tác máy tính cơ bản bằng CLI

### Các lệnh đã chạy

```shell
pwd
ls -Force
mv .\ghi_chu_ban_giao.txt docs
mkdir backup
cp .\data\ban_ve_thang_1.xlsx .\backup
rm *.tmp
cd logs
ls -Force
cd ..
Get-ChildItem -Recurse -Force

```

### Kết quả liệt kê toàn bộ dự án (Windows: Get-ChildItem -Recurse -Force; macOS: ls -aR)

```text
  Directory: D:\PTIT_RIKKEI\starter-kit\starter-kit\ho-boi-website


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        12/19/2026   9:16 AM                backup
d-----        12/19/2026   9:06 AM                data
d-----        12/19/2026   9:14 AM                docs
d-----        12/19/2026   9:04 AM                evidence
d-----        12/19/2026   9:06 AM                logs
d-----         11/3/2026   7:06 AM                web
-a----         11/3/2026   7:06 AM             74 .env
-a----        12/19/2026   9:18 AM           2508 bai_lam.md


    Directory: D:\PTIT_RIKKEI\starter-kit\starter-kit\ho-boi-website\backup


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM           6106 ban_ve_thang_1.xlsx


    Directory: D:\PTIT_RIKKEI\starter-kit\starter-kit\ho-boi-website\data


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM           6106 ban_ve_thang_1.xlsx


    Directory: D:\PTIT_RIKKEI\starter-kit\starter-kit\ho-boi-website\docs


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM            158 ghi_chu_ban_giao.txt


    Directory: D:\PTIT_RIKKEI\starter-kit\starter-kit\ho-boi-website\logs


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM            972 visit.log


    Directory: D:\PTIT_RIKKEI\starter-kit\starter-kit\ho-boi-website\web


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         11/3/2026   7:06 AM                images
-a----         11/3/2026   7:06 AM            574 app.js
-a----         11/3/2026   7:06 AM            507 index.html
-a----         11/3/2026   7:06 AM            460 style.css


    Directory: D:\PTIT_RIKKEI\starter-kit\starter-kit\ho-boi-website\web\images


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM           3061 logo-aquazone.png


```

## 4.3. Lọc log truy cập website

### a) Lệnh lọc các dòng status=500

```shell
 Get-Content .\logs\visit.log | Select-String "status=500" >.\logs\loi_500.txt
 Get-Content .\logs\loi_500.txt

```

### 2 dòng đầu tiên trong logs/loi_500.txt

```text
2026-01-28 08:24:34 POST /api/thanh-toan status=500
2026-01-28 08:28:45 POST /api/thanh-toan status=500

```

### b) Lệnh đếm số dòng status=404 và kết quả

```shell

Get-Content .\logs\visit.log | Select-String "status=404" | Measure-Object

```

```text
Count    : 4
Average  :
Sum      :
Maximum  :
Minimum  :
Property :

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
| 1 | Console | [app.js:18 Uncaught ReferenceError: hienThiBangGia is not defined
(anonymous) @ app.js:18] & index.html:10  GET file:///D:/PTIT_RIKKEI/starter-kit/starter-kit/ho-boi-website/web/images/logo.png net::ERR_FILE_NOT_FOUND | Đổi tên trong thư  mục images của file .png thành logo.png |
| 2 | Network  |  |  |

> Ảnh chụp màn hình lưu trong thư mục `evidence/` (network.png, console.png).

### Báo cáo lỗi gửi trưởng nhóm

- **Context:** 
- **Expected:** 
- **Actual:** 
- **Log:** [index.html:10  GET file:///D:/PTIT_RIKKEI/starter-kit/starter-kit/ho-boi-website/web/images/logo.png net::ERR_FILE_NOT_FOUND]

[app.js:18 Uncaught ReferenceError: hienThiBangGia is not defined
(anonymous) @ app.js:18]


### Câu tìm kiếm Google

```text
(Ghi câu tìm kiếm vào đây – xoá dòng này)

```

## 4.7. Excel

> Phần Excel được chấm trực tiếp trên file `data/ban_ve_thang_1.xlsx`, không cần ghi vào đây.
