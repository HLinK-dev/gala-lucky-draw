# Gala Lucky Draw — Hệ thống quay số vinh danh

Trang web quay số may mắn theo **MSSV 8 ký tự** dành cho đêm Gala và lễ vinh danh. Toàn bộ nằm trong một file `index.html`, không cần cài đặt hay máy chủ.

## Cách dùng

1. Mở `index.html` bằng Chrome, Edge hoặc Safari.
2. Bấm biểu tượng ⚙️ → tab **1. Dữ liệu** để nhập danh sách, theo một trong hai cách:
   - Tải file Excel/CSV lên. Cột 1 là MSSV, cột 2 là Họ và tên.
   - Copy–paste thẳng từ Excel hoặc Google Sheets.
3. Chọn hạng giải ở giữa màn hình. Bấm **QUAY SỐ** hoặc nhấn phím **Space**.
4. Xem và xuất danh sách trúng giải ra Excel/CSV trong tab **5. Trúng giải**.

## Tính năng

- Quay lần lượt từng ký tự MSSV. Chọn thời lượng 3, 5, 10 hoặc 15 giây.
- Người đã trúng giải tự động bị loại khỏi các lượt quay sau.
- Tùy chỉnh hạng giải và số lượng giải, lọc trùng theo MSSV + Họ tên.
- 4 kiểu pháo hoa và 4 bộ âm thanh (tạo bằng Web Audio, không cần file MP3).
- Tùy chỉnh logo, tiêu đề, màu chủ đạo, hình nền, chế độ sáng/tối, toàn màn hình.
- Dữ liệu tự lưu trong trình duyệt (localStorage). Tải lại trang không bị mất.

## Lưu ý

- Trang tải phông chữ và thư viện (Tailwind, SheetJS, canvas-confetti, Lucide) từ CDN, nên **cần có Internet khi mở trang**.
- Dữ liệu chỉ lưu trên trình duyệt của máy đang mở trang. Hãy xuất file kết quả để dự phòng sau sự kiện.
- Có thể đưa lên web miễn phí bằng **GitHub Pages**: repo → *Settings → Pages* → *Deploy from a branch* → `main` / `(root)`. Với tài khoản GitHub miễn phí, repo phải để **Public** thì mới bật được Pages.
