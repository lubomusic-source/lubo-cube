# LuBo Cube

Chơi ngay trên điện thoại hoặc máy tính: **https://lubomusic-source.github.io/lubo-cube/**

Toàn bộ game nằm trong một file duy nhất `index.html`, không cần server.

## Cập nhật game

1. Chép file `index.html` mới đè lên file cũ trong thư mục `D:\Lu Bo Cube`.
2. Mở PowerShell trong thư mục đó và chạy:

```powershell
git add . ; git commit -m "Cap nhat game" ; git push
```

3. Đợi 1–2 phút rồi tải lại trang web.

## Đổi logo

Điện thoại giữ logo cũ rất lâu, nên mỗi lần đổi logo phải **đổi tên file** (ví dụ `logo-v4-…` thành `logo-v5-…`),
rồi sửa tên mới trong `index.html` và trong file `app-v….webmanifest`. Các file logo hiện tại:
`logo-v4.svg` (bản gốc), `logo-v4-512.png`, `logo-v4-192.png` (Android), `logo-v4-180.png` (iPhone).
