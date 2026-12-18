# Giải trình bộ chọn trong `css/style.css`

| Quy tắc / Bộ chọn | Số phần tử khớp trên trang | Vì sao không dùng bộ chọn rộng hơn |
|---|---|---|
| h1, h2 | 4 (1 thẻ h1, 3 thẻ h2) | Dùng h1, h2 thay cho bộ chọn toàn cục * hay body để tránh ép màu #1b4f72 lên các đoạn văn, liên kết và danh sách khác. |
| .schedule > li | 4 (các mục mốc giờ cấp 1 của lịch) | Dùng con trực tiếp > thay cho .schedule li` để không ghi đè các trận con cấp 2 bên trong. |
| .schedule li li | 4 (các mục trận cấp 2 của lịch) | Dùng hậu duệ lồng trong .schedule thay cho li li để không làm đổi kiểu các danh sách khác trên trang. |