# Giám Sát BHX (web app)

Gồm: `index.html` (app), `manifest.webmanifest` + `sw.js` (cài như app, chạy offline), `icons/` (icon kính lỏng).

## Đưa lên GitHub Pages
1. Vào github.com, bấm **New repository**, đặt tên (ví dụ `giam-sat-bhx`), chọn Public, bấm Create.
2. Bấm **uploading an existing file**, kéo toàn bộ nội dung đã giải nén (giữ nguyên thư mục `icons`, có cả file `.nojekyll`), bấm **Commit changes**.
3. Vào **Settings > Pages**, mục Source chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`, bấm Save.
4. Chờ 1-2 phút, app có địa chỉ `https://<tên-github>.github.io/giam-sat-bhx/`.

## Cài lên điện thoại
- **iPhone (Safari):** nút Chia sẻ > Thêm vào Màn hình chính.
- **Android (Chrome):** menu ⋮ > Cài đặt ứng dụng (hoặc Thêm vào màn hình chính).

## Lưu ý
- Dữ liệu và ghi chú lưu trong trình duyệt của từng máy và từng địa chỉ web. Đổi máy hoặc đổi địa chỉ thì dùng Tiện ích > Sao lưu rồi Khôi phục.
- Khi sửa `index.html`, tăng số phiên bản trong `sw.js` (`gsbhx-v1` thành `gsbhx-v2`) để máy đang cài nhận bản mới.
- Lần mở đầu cần mạng để tải thư viện Excel và font. Sau đó app mở được cả khi mất mạng, riêng nạp file Excel cần thư viện này đã được lưu từ lần trước.
