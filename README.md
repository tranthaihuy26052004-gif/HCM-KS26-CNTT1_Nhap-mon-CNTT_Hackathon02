# AquaZone-Bán vé hồ bơi.

Website **bán vé** *hồ bơi*

| Thư mục | Nội dung |
| :--- | :--- | :--- |
| docs | Tài liệu bàn giao |
| data | Bảng tính bán vé |
| logs | Log truy cập website |

```PowerShell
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

- [x] Sắp xếp thư mục dự án.
- [ ] Upload dự án lên GitHub.

> Không upload file.env lên GitHub.

