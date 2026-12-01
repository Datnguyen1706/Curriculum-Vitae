# Hướng Dẫn Thiết Lập Website ChiDat.Nexus Trên Google Sites
(Chuẩn cấu trúc mẫu `tandien-nexus` — Thư mục riêng `c:\Users\admin\Downloads\nguyenchidat-nexus`)

## Cấu trúc thư mục mới đã tạo
- `images/trang-chu-so-mi-trang.jpg` -> Ảnh sơ mi trắng (dùng cho **Trang Chủ**)
- `images/gioi-thieu-cafe.jpg` -> Ảnh quán cà phê áo xanh (dùng cho **Trang Giới Thiệu**)
- `embeds/` -> 12 file mã HTML độc lập để copy dán vào `Chèn -> Nhúng -> Nhúng mã` trên Google Sites.
- `index.html` / `trang-chu.html`, `gioi-thieu.html`, `portfolio.html`, `lien-he.html` -> Bản xem trước đầy đủ 4 trang trên máy.

---

## Bước 1: Tạo Website & Thiết lập Giao diện (Theme)
1. Truy cập https://sites.google.com → chọn **Trang web trống (Blank site)**.
2. Đổi tên trang ở góc trên trái thành **ChiDat.Nexus** (tên hiển thị trên thanh menu).
3. Ở thanh bên phải chọn tab **Giao diện (Themes)** → chọn mẫu **Đơn giản (Simple)**, giữ nền thanh điều hướng phía trên màu trắng, phông chữ `Lato`.
4. Trỏ chuột vào logo bên trái chữ `ChiDat.Nexus` → bấm **Thêm biểu trưng (Add logo)** → tải lên ảnh đại diện (`images/trang-chu-so-mi-trang.jpg`).

---

## Bước 2: Tạo đủ 4 Trang trên Thanh Điều Hướng
Vào tab **Trang (Pages)** ở cột bên phải → đổi tên trang đầu tiên thành **Trang Chủ**, rồi bấm nút `+` tạo thêm 3 trang mới:
1. `Trang Chủ`
2. `Giới Thiệu`
3. `Portfolio`
4. `Liên Hệ`

> **Mẹo giống hệt mẫu `tandien-nexus`:** Ở mỗi trang mới tạo, trỏ vào khối **Tiêu đề trang (Banner)** mặc định của Google Sites → bấm biểu tượng **Thùng rác (Xóa tiêu đề)** để trang đi thẳng vào phần nội dung tối màu giống mẫu.

---

## Bước 3: Lắp ghép từng Trang bằng Ảnh + Mã Nhúng

### A. Trang 1: `Trang Chủ`
1. **Khối 1 (Hero 2 cột):**
   - Trong tab **Chèn (Insert)** → bấm chọn bố cục **2 cột (1 hình + 1 nội dung)**.
   - Bấm bảng màu bên trái hàng đó (**Màu phần / Section colors**) → **Hình ảnh -> Tải lên** ảnh nền tối/bokeh xanh đậm (hoặc chọn màu nhấn tối).
   - **Cột trái:** Bấm tải lên ảnh `images/trang-chu-so-mi-trang.jpg` (kéo gọn khung cho vừa dáng đứng).
   - **Cột phải:** Chọn **Nhúng (Embed) → Nhúng mã (Embed code)** → mở file `embeds/01-trang-chu-hero.html`, copy toàn bộ code dán vào.
2. **Khối 2 (Thanh Laser phân cách):**
   - Tạo phần mới phía dưới (cùng nền tối) → **Nhúng mã** nội dung file `embeds/02-laser-divider.html`.
3. **Khối 3 (Lưới Bento 4 ô):**
   - Tạo phần mới (cùng nền tối) → **Nhúng mã** nội dung file `embeds/03-trang-chu-bento.html`.
   - *(Lưu ý: Sau khi Xuất bản Google Sites, bạn nhớ kiểm tra xem đường dẫn trang Portfolio trên URL của bạn có phải là `/portfolio` hay không và sửa lại `href` trong file này nếu bạn đặt tên đường dẫn khác).*
4. **Khối 4 (3 Nút điều hướng gốc của Google Sites):**
   - Tạo phần mới nền **trắng mặc định** → vào **Chèn → Nút (Button)** tạo lần lượt 3 nút kéo xếp ngang 3 cột:
     - Nút 1: Tên `Giới thiệu` → Liên kết tới trang **Giới Thiệu**
     - Nút 2: Tên `Portfolio` → Liên kết tới trang **Portfolio**
     - Nút 3: Tên `Liên hệ` → Liên kết tới trang **Liên hệ**
5. **Khối 5 (Chân trang dùng chung):**
   - Tạo phần cuối trang (nền tối) → **Nhúng mã** file `embeds/00-footer-global.html`.

---

### B. Trang 2: `Giới Thiệu`
1. **Khối 1 (Bản Thân Tôi 2 cột):**
   - Chọn bố cục **2 cột** + nền tối.
   - **Cột trái:** Tải lên ảnh `images/gioi-thieu-cafe.jpg`.
   - **Cột phải:** **Nhúng mã** toàn bộ nội dung file `embeds/04-gioi-thieu-ban-than-toi.html`.
2. **Khối 2 (Profile Tương tác 6 phần):**
   - Tạo phần mới toàn chiều rộng (nền tối) → **Nhúng mã** file `embeds/05-gioi-thieu-deep-dive.html`, kéo khung nhúng cao lên để hiển thị trọn vẹn (có chế độ chuyển *Human Mode / SQL Query Mode* và popup Sở thích).
3. **Khối 3 (Chân trang):**
   - **Nhúng mã** `embeds/00-footer-global.html`.

---

### C. Trang 3: `Portfolio`
1. **Khối 1 (Header Banner):** Tạo phần nền tối → **Nhúng mã** `embeds/06-portfolio-header.html`.
2. **Khối 2 (4 Dự án tiêu biểu — nền sáng xanh nhạt):**
   - Tạo phần mới nền sáng → thêm 4 hàng bố cục **2 cột**:
     - Hàng 1: Trái = ảnh minh họa Xe tự hành của bạn | Phải = **Nhúng mã** `embeds/07-portfolio-du-an-01.html`
     - Hàng 2: Trái = ảnh Camera phạt nguội AI | Phải = **Nhúng mã** `embeds/08-portfolio-du-an-02.html`
     - Hàng 3: Trái = ảnh Website Fullstack | Phải = **Nhúng mã** `embeds/09-portfolio-du-an-03.html`
     - Hàng 4: Trái = ảnh Figma / Video Editing | Phải = **Nhúng mã** `embeds/10-portfolio-du-an-04.html`
3. **Khối 3 (Tổng hợp Kỹ năng & GitHub CTA):** **Nhúng mã** `embeds/11-portfolio-skills-cta.html`.
4. **Khối 4 (Chân trang):** **Nhúng mã** `embeds/00-footer-global.html`.

---

### D. Trang 4: `Liên Hệ`
1. Xóa tiêu đề banner mặc định, có thể để 1 khoảng trắng gọn hoặc dòng giới thiệu ngắn ở trên.
2. Thêm khối nền tối ở dưới → **Nhúng mã** `embeds/00-footer-global.html` (hiển thị đầy đủ Thông tin ĐH Lạc Hồng, MSSV 125000004, Email, Zalo, nút Copy Email và Google Maps tối màu).

---

## Bước 4: Xuất bản (Publish)
Bấm nút **Xuất bản (Publish)** ở góc trên phải → đặt địa chỉ web (ví dụ: `chidat-nexus`) → bấm **Xuất bản**.
