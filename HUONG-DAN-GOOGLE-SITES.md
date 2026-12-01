# Hướng Dẫn Thiết Lập Website ChiDat.Nexus Trên Google Sites (7 Trang)
(Giao diện `ChiDat.Nexus` kết hợp đủ 7 trang chuẩn: **Trang Chủ, Giới Thiệu, Kỹ Năng, Dự Án, Kinh Nghiệm, Blog, Liên Hệ**)

## Cấu trúc thư mục `c:\Users\admin\Downloads\nguyenchidat-nexus`
- `images/trang-chu-so-mi-trang.jpg` -> Ảnh sơ mi trắng (dùng cho **Trang Chủ**)
- `images/gioi-thieu-cafe.jpg` -> Ảnh quán cà phê áo xanh (dùng cho **Trang Giới Thiệu**)
- `embeds/` -> 15 file mã HTML độc lập để copy dán vào `Chèn -> Nhúng -> Nhúng mã` trên Google Sites.
- 7 trang web đầy đủ (xem trước & chạy trực tiếp trên GitHub Pages):
  - `index.html` / `trang-chu.html` (Trang Chủ)
  - `gioi-thieu.html` (Giới Thiệu)
  - `ky-nang.html` (Kỹ Năng)
  - `du-an.html` (Dự Án — kèm bản tương thích `portfolio.html`)
  - `kinh-nghiem.html` (Kinh Nghiệm)
  - `blog.html` (Blog)
  - `lien-he.html` (Liên Hệ)

---

## Bước 1: Tạo Website & Thiết lập Giao diện (Theme)
1. Truy cập https://sites.google.com → chọn **Trang web trống (Blank site)**.
2. Đổi tên trang ở góc trên trái thành **ChiDat.Nexus**.
3. Trong tab **Giao diện (Themes)** → chọn **Đơn giản (Simple)**, giữ nền thanh điều hướng phía trên màu trắng, phông chữ `Lato`.
4. Thêm biểu trưng (logo) góc trái bằng ảnh `images/trang-chu-so-mi-trang.jpg`.

---

## Bước 2: Tạo đủ 7 Trang trên Thanh Điều Hướng
Vào tab **Trang (Pages)** ở cột bên phải → đổi tên trang đầu tiên thành **Trang Chủ**, rồi bấm nút `+` tạo tiếp 6 trang:
1. `Trang Chủ`
2. `Giới Thiệu`
3. `Kỹ Năng`
4. `Dự Án`
5. `Kinh Nghiệm`
6. `Blog`
7. `Liên Hệ`

> **Mẹo:** Trên mỗi trang mới tạo, trỏ vào khối **Tiêu đề trang (Banner)** mặc định của Google Sites → bấm **Thùng rác (Xóa tiêu đề)** để trang đi thẳng vào phần nội dung tối màu giống mẫu.

---

## Bước 3: Lắp ghép từng Trang bằng Ảnh + Mã Nhúng
- **Trang Chủ:** Cột trái = `images/trang-chu-so-mi-trang.jpg`, Cột phải = `embeds/01-trang-chu-hero.html` -> `embeds/02-laser-divider.html` -> `embeds/03-trang-chu-bento.html` -> Dãy nút xanh gốc Google Sites -> cuối trang `embeds/00-footer-global.html`.
- **Giới Thiệu:** Cột trái = `images/gioi-thieu-cafe.jpg`, Cột phải = `embeds/04-gioi-thieu-ban-than-toi.html` -> `embeds/05-gioi-thieu-deep-dive.html` -> cuối trang `embeds/00-footer-global.html`.
- **Kỹ Năng:** **Nhúng mã** `embeds/12-ky-nang.html` -> cuối trang `embeds/00-footer-global.html`.
- **Dự Án:** `embeds/06-portfolio-header.html` -> 4 hàng **2 cột** (trái = ảnh dự án của bạn, phải = `embeds/07` → `10`) -> `embeds/11-portfolio-skills-cta.html` -> cuối trang `embeds/00-footer-global.html`.
- **Kinh Nghiệm:** **Nhúng mã** `embeds/13-kinh-nghiem.html` -> cuối trang `embeds/00-footer-global.html`.
- **Blog:** **Nhúng mã** `embeds/14-blog.html` -> cuối trang `embeds/00-footer-global.html`.
- **Liên Hệ:** Chừa khoảng trắng nhẹ phía trên và **Nhúng mã** `embeds/00-footer-global.html` ở dưới.

---

## Bước 4: Xuất bản (Publish)
Bấm nút **Xuất bản (Publish)** ở góc trên phải → đặt địa chỉ web (ví dụ: `chidat-nexus`) → bấm **Xuất bản**.
