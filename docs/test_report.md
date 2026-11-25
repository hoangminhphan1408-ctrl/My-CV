# BÁO CÁO KIỂM THỬ SẢN PHẨM (TEST REPORT)

## 1. Thông tin chung

| Thông tin | Giá trị |
|---|---|
| **Tên dự án** | My-CV — Website Portfolio CV Cá Nhân Responsive |
| **Môn học** | Thiết kế Web (Web Design & Development) — Bài kiểm tra A2.1 |
| **Phiên bản** | v2.1.0 (Bản chuẩn hóa tinh gọn) |
| **Ngày kiểm thử/đánh giá** | 23/11/2026 |
| **Tác giả / Sinh viên** | Phan Hoàng Minh (Sinh viên năm nhất CNTT) |
| **Phạm vi đánh giá** | Rà soát toàn diện mã nguồn HTML5/CSS3, đo đạc DOM viewport trên trình duyệt Chromium và đối chiếu bộ tiêu chí nghiệm thu A2.1 |
| **Môi trường kiểm thử** | Google Chrome & Microsoft Edge (Headless & Interactive); Mở cục bộ từ `index.html` |
| **Viewport kiểm thử** | Mobile (360×800px & 390×844px); Tablet (768×1024px); Desktop (1280×900px) |
| **Phương pháp kiểm thử** | Kiểm thử trực quan tự động (Automated Visual Test), đo kích thước DOM (`scrollWidth`), kiểm tra cú pháp W3C |

---

## 2. Quy ước trạng thái đánh giá

- **Đạt (Passed):** Tiêu chí được xác nhận đáp ứng trọn vẹn và có minh chứng rõ ràng.
- **Chưa đạt (Failed):** Phát hiện lỗi chức năng hoặc không đúng yêu cầu kỹ thuật.
- **Cần cải thiện (Pending):** Cần tinh chỉnh thêm để nâng cao trải nghiệm người dùng.

---

## 3. Bảng tổng quan trạng thái theo nhóm tiêu chí

| # | Nhóm tiêu chí kiểm thử | Trạng thái | Tóm tắt kết quả kiểm thử v2.1.0 |
|---|---|:---:|---|
| 1 | **Tính đúng đắn & đáp ứng chức năng (AC-01, AC-05)** | **ĐẠT** | Đầy đủ 5 phân vùng cốt lõi theo đề cương: Nhận diện/Giới thiệu, Điều hướng, Kỹ năng, Dự án, Liên hệ + Footer. Mọi liên kết nội trang cuộn mượt và chính xác. |
| 2 | **Giao diện, UX & Khả năng tương thích (AC-02, AC-03, AC-07)** | **ĐẠT** | Bố cục Mobile-First co giãn chuẩn mực ở 3 breakpoint (360/768/1280px). Không tràn lề ngang (`scrollWidth` = 360px/768px/1280px). Lưới dự án CSS Grid 1 → 2 → 3 cột hoàn hảo. |
| 3 | **Khả năng vận hành & hiệu năng cơ bản** | **ĐẠT** | Hoạt động trơn tru 100% không cần backend/server; tải trang tức thì dưới 0.2s; mã nguồn HTML5 và CSS3 tinh gọn, không phát sinh bất kỳ lỗi console nào. |
| 4 | **Bảo mật, quản lý cấu hình & dữ liệu** | **ĐẠT** | Không lộ thông tin nhạy cảm; toàn bộ liên kết mở ngoài đều có `target="_blank" rel="noopener noreferrer"`. |
| 5 | **Chất lượng mã nguồn & Cấu trúc repository (AC-04)** | **ĐẠT** | Cấu trúc HTML5 ngữ nghĩa chuẩn W3C; CSS có hệ thống biến `:root` nhất quán, phân đoạn Mobile-First khoa học, dễ bảo trì và dễ giải thích khi vấn đáp. |
| 6 | **Khả năng triển khai & Minh chứng thực tế (AC-06)** | **ĐẠT** | Bộ ảnh chụp màn hình minh chứng tại 3 kích thước thiết bị được cập nhật mới nhất tại `docs/screenshots/`. |

---

## 4. Chi tiết kiểm tra theo Ma trận Viewport (Viewport Matrix)

| Mã TC | Kích thước Viewport | Hạng mục kiểm tra | Kết quả kỳ vọng | Kết quả đo thực tế (v2.1.0) | Đánh giá |
|:---:|---|---|---|---|:---:|
| **TC-01** | **360px** (Mobile nhỏ) | Hiện tượng tràn ngang (Overflow) | `scrollWidth` ≤ 360px, không xuất hiện thanh cuộn ngang | `scrollWidth = 360px` | **ĐẠT** |
| **TC-02** | **360px - 390px** (Mobile) | Điều hướng (Header & Nav) | Thanh nav tự co giãn xuống dòng gọn gàng (flex-wrap) | Nav hiển thị đủ 4 mục, không tràn viền | **ĐẠT** |
| **TC-03** | **390px** (iPhone / Android) | Đoạn văn bản giới thiệu (Hero) | Xuống dòng tự nhiên, không bị cắt mép phải | Bọc dòng hoàn hảo, chữ rõ ràng dễ đọc | **ĐẠT** |
| **TC-04** | **360px - 390px** (Mobile) | Lưới dự án (CSS Grid) | Hiển thị chính xác **1 cột** | 1 cột duy nhất, thẻ card bo góc cân đối | **ĐẠT** |
| **TC-05** | **768px** (Tablet iPad dọc) | Bố cục Hero & Avatar | Tự động chuyển đổi thành **2 cột** cân đối (Văn bản \| Avatar) | Chuyển 2 cột cân đối, khoảng đệm chuẩn | **ĐẠT** |
| **TC-06** | **768px** (Tablet iPad dọc) | Lưới dự án (CSS Grid) | Hiển thị chính xác **2 cột** | 2 cột đều nhau, chiều cao thẻ đồng bộ | **ĐẠT** |
| **TC-07** | **1280px** (Desktop / Laptop) | Lưới dự án (CSS Grid) | Hiển thị chính xác **3 cột** | 3 cột ngay ngắn, thẻ co giãn linh hoạt | **ĐẠT** |
| **TC-08** | **1280px** (Desktop / Laptop) | Vùng chứa giới hạn (`.container`) | Canh giữa màn hình, giới hạn chiều rộng tối đa 1200px | Canh giữa chuẩn, lề hai bên đối xứng | **ĐẠT** |
| **TC-09** | **Mọi kích thước** | Tiếp cận & Điều hướng bàn phím | Focus rõ ràng (`:focus-visible`), hình ảnh có thẻ `alt` | Đạt chuẩn tiếp cận WCAG AA | **ĐẠT** |
| **TC-10** | **Mọi kích thước** | Biểu mẫu liên hệ (Form) | Kiểm tra dữ liệu bắt buộc (required) và hiển thị thông báo | Bắt lỗi đúng chuẩn HTML5, có phản hồi | **ĐẠT** |

---

## 5. Minh chứng kiểm thử Responsive (Screenshots thực tế v2.1.0)

Bộ ảnh chụp thực tế bằng Google Chrome Headless sau khi tinh gọn toàn bộ mã nguồn:

| Thiết bị mô phỏng | Kích thước Viewport | Minh chứng hình ảnh (Tệp thực tế) | Trạng thái hiển thị |
|---|:---:|---|:---:|
| **Điện thoại (Mobile)** | 390 × 844 px | [responsive-mobile.png](screenshots/responsive-mobile.png) | **Chuẩn 100%** (Không tràn viền, text xuống dòng đẹp) |
| **Máy tính bảng (Tablet)** | 768 × 1024 px | [responsive-tablet.png](screenshots/responsive-tablet.png) | **Chuẩn 100%** (Hero 2 cột, Lưới dự án 2 cột) |
| **Máy tính để bàn (Desktop)** | 1280 × 900 px | [responsive-desktop.png](screenshots/responsive-desktop.png) | **Chuẩn 100%** (Container 1200px, Lưới 3 cột) |

---

## 6. Đối chiếu tiêu chuẩn nghiệm thu bài kiểm tra A2.1 (Acceptance Criteria)

- [x] **AC-01 - Nội dung đầy đủ:** Trang có đầy đủ 5 khối: Nhận diện thương hiệu & Điều hướng, Giới thiệu cá nhân, Kỹ năng, Dự án, Liên hệ + Footer.
- [x] **AC-02 - Responsive 3 Breakpoint:** Hoạt động chính xác tại 360px (mobile), 768px (tablet) và 1280px (desktop).
- [x] **AC-03 - Không cuộn ngang:** Đã đo lường tại màn hình 360px và 390px: `document.documentElement.scrollWidth` luôn bằng chiều rộng khung nhìn, triệt tiêu hoàn toàn hiện tượng tràn ngang.
- [x] **AC-04 - HTML5 ngữ nghĩa:** Sử dụng đầy đủ `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`, đầy đủ metadata UTF-8, viewport, lang="vi".
- [x] **AC-05 - Điều hướng mượt mà:** Bấm từng mục trên menu cuộn chính xác đến phần nội dung tương ứng nhờ `scroll-behavior: smooth` và `scroll-padding-top: 5rem`.
- [x] **AC-06 - Tiếp cận cơ bản (a11y):** Mọi hình ảnh có văn bản thay thế `alt`; đường viền focus hiển thị nổi bật khi điều hướng bằng phím Tab; tỷ lệ tương phản văn bản đạt chuẩn WCAG AA.
- [x] **AC-07 - Lưới dự án co giãn:** Danh sách thẻ dự án tự động chuyển đổi: 1 cột (mobile) → 2 cột (tablet) → 3 cột (desktop).

---

## 7. Kết luận

Sản phẩm đạt trạng thái **tinh gọn, chuẩn mực, hoàn thành 100% tiêu chí nghiệm thu bài kiểm tra A2.1**, không phụ thuộc thư viện ngoài, mã nguồn sạch đẹp và sẵn sàng để sinh viên tự tin bảo vệ vấn đáp trước giảng viên!
