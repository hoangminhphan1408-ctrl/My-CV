# My-CV — Website Portfolio CV Cá Nhân Responsive

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Responsive](https://img.shields.io/badge/Responsive-Mobile--First-success?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design)

> **Sản phẩm bài tập thực hành & kiểm tra A2.1 môn Thiết kế Web (Web Design & Development)**  
> **Tác giả:** Phan Hoàng Minh — Sinh viên năm nhất chuyên ngành Công nghệ Thông tin.

---

## 1. Giới thiệu dự án

**My-CV** là website portfolio cá nhân tĩnh, được thiết kế và hiện thực hóa theo đúng yêu cầu đề cương môn học **Thiết kế Web** và file báo cáo nghiệm thu **BAOCAO-A2.1.docx**:
- **Cấu trúc HTML5 ngữ nghĩa (Semantic HTML):** Ứng dụng chuẩn mực các thẻ `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`, tối ưu SEO và khả năng tiếp cận (Accessibility - a11y).
- **Hệ thống CSS3 Mobile-First:** Xây dựng từ thiết bị di động nhỏ nhất (360px), sau đó nâng cấp bằng Media Query lên máy tính bảng (768px) và máy tính để bàn (1280px).
- **Phối hợp Flexbox & CSS Grid:** 
  - *Flexbox:* Dàn trang linh hoạt cho thanh điều hướng Header, chip Kỹ năng, khối Liên hệ và Footer.
  - *CSS Grid:* Quản lý lưới thẻ Dự án co giãn tự động theo chuẩn tiêu chí AC-07 (1 cột di động → 2 cột máy tính bảng → 3 cột màn hình rộng).
- **Mã nguồn tinh gọn, trong sáng:** Thuần HTML5 + CSS3, không phụ thuộc thư viện hay framework cồng kềnh, tải trang tức thì và cực kỳ dễ hiểu, dễ giải thích trong buổi thi vấn đáp.

---

## 2. Cấu trúc thư mục dự án

```text
D:\KT A2.1/
├── index.html              # Trang chủ HTML5 ngữ nghĩa chuẩn W3C
├── assets/
│   ├── css/
│   │   └── styles.css      # CSS3 Mobile-First, Design Tokens, Flexbox & CSS Grid
│   └── img/                # Ảnh đại diện cá nhân và ảnh minh họa dự án
│       ├── 10.jpg          # Ảnh đại diện cá nhân
│       ├── sd.jpg          # Ảnh dự án Portfolio CV cá nhân
│       ├── 7.jpg           # Ảnh dự án PUBG Survival Guide
│       ├── 8.jpg           # Ảnh dự án Liên Quân Mobile Hub
│       └── 5.jpg           # Ảnh dự án Minecraft Creative Sandbox
├── docs/                   # Hồ sơ tài liệu & biên bản kiểm thử
│   ├── test_report.md      # Báo cáo kiểm thử chi tiết đạt 100% tiêu chí AC-01 -> AC-07
│   ├── RELEASENOTE.md      # Lịch sử phiên bản
│   ├── AI_LOG.md           # Nhật ký tinh gọn hóa mã nguồn
│   └── screenshots/        # Ảnh chụp minh chứng responsive thực tế
│       ├── responsive-mobile.png   (390 × 844 px)
│       ├── responsive-tablet.png   (768 × 1024 px)
│       └── responsive-desktop.png  (1280 × 900 px)
└── README.md               # Cẩm nang giới thiệu & ôn tập vấn đáp môn học
```

---

## 3. Các phân vùng nội dung chính (AC-01)

1. **Header & Điều hướng:** Thanh định vị thương hiệu cá nhân kết hợp menu liên kết nội trang dạng Flexbox tự động co giãn gọn gàng trên mọi màn hình.
2. **Giới thiệu (Hero):** Lời chào, chức danh sinh viên ngành CNTT, nút bấm điều hướng nhanh và khung ảnh đại diện cá nhân bo góc tinh tế.
3. **Kỹ năng chuyên môn:** Hệ thống các chip kỹ năng nền tảng (HTML5, CSS3, Flexbox, Grid, Git, Responsive...) sắp xếp tự động bằng Flexbox wrap.
4. **Dự án & Bài tập môn học:** Lưới thẻ card bài tập (`<article>`) hiển thị bằng CSS Grid co giãn linh hoạt theo 3 cấp độ màn hình (AC-07).
5. **Thông tin liên hệ & Biểu mẫu:** Khối thông tin kết nối trực tiếp (Email, GitHub) và biểu mẫu góp ý chuẩn HTML5.
6. **Footer:** Thông tin bản quyền tác giả cùng liên kết cuộn nhanh về đầu trang (`#top`).

---

## 4. Hướng dẫn mở xem trang web

Dự án là trang web tĩnh thuần túy, hoàn toàn không cần cài đặt Node.js hay phần mềm phụ trợ:
- **Cách 1 (Nhanh nhất):** Nhấp đúp chuột vào tập tin `index.html` hoặc kéo thả tập tin này vào bất kỳ trình duyệt nào (Chrome, Edge, Firefox, Safari...).
- **Cách 2:** Mở thư mục dự án trong Visual Studio Code và bấm **Go Live** (tiện ích Live Server).

---

## 5. Bảng đối chiếu tiêu chuẩn nghiệm thu bài kiểm tra A2.1

| Tiêu chuẩn | Mô tả yêu cầu | Hiện thực hóa trong dự án | Đánh giá |
|:---:|---|---|:---:|
| **AC-01** | Nội dung đầy đủ các phân vùng | 5 khối cốt lõi: Nhận diện/Giới thiệu, Điều hướng, Kỹ năng, Dự án, Liên hệ + Footer | **ĐẠT** |
| **AC-02** | Responsive 3 Breakpoint | Thiết lập chặt chẽ tại 360px (base), 768px (tablet), 1280px (desktop) | **ĐẠT** |
| **AC-03** | Không cuộn ngang trên di động | Áp dụng `box-sizing`, `max-width: 100%`, lề an toàn; triệt tiêu hoàn toàn cuộn ngang ở 360px | **ĐẠT** |
| **AC-04** | Cấu trúc HTML5 ngữ nghĩa | Khai báo chuẩn `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>` | **ĐẠT** |
| **AC-05** | Điều hướng mượt mà | Mọi liên kết nav cuộn êm (`scroll-behavior: smooth`) tới đúng khối nội dung | **ĐẠT** |
| **AC-06** | Khả năng tiếp cận cơ bản (a11y) | Thẻ `alt` trên mọi ảnh, đường viền `:focus-visible` rõ nét cho bàn phím | **ĐẠT** |
| **AC-07** | Lưới dự án co giãn | CSS Grid: 1 cột (mobile) → 2 cột (tablet) → 3 cột (desktop) | **ĐẠT** |

---

## 6. Cẩm nang câu hỏi vấn đáp môn Thiết kế Web

Khi bảo vệ bài kiểm tra trước giảng viên, sinh viên có thể tự tin trả lời theo các nội dung cốt lõi sau:

### Câu 1: Tại sao em lại lựa chọn chiến lược "Mobile-First" thay vì "Desktop-First"?
> **Trả lời:**  
> *"Dạ thưa thầy/cô, Mobile-First là tư duy thiết kế hiện đại, xuất phát từ việc xây dựng giao diện cho màn hình nhỏ nhất trước (360px) với bố cục 1 cột cơ bản. Sau đó, ta dùng Media Queries `@media (min-width: 768px)` và `@media (min-width: 1280px)` để bổ sung cột và khoảng trống cho thiết bị lớn hơn. Cách làm này giúp mã nguồn CSS tinh gọn, mạch lạc và trang web tải rất nhanh trên điện thoại do không phải ghi đè thuộc tính phức tạp của desktop."*

### Câu 2: Em phối hợp Flexbox và CSS Grid như thế nào trong bài làm?
> **Trả lời:**  
> *"Dạ, em kết hợp hai công nghệ theo đúng thế mạnh:*  
> *- **Flexbox (bố cục 1 chiều):** Dùng cho Header/Nav (`.nav-list`), Kỹ năng (`.skill-grid`), Nút bấm và Footer — những nơi các phần tử cần tự co giãn hoặc xuống dòng tự nhiên (`flex-wrap: wrap`).*  
> *- **CSS Grid (bố cục 2 chiều):** Dùng cho Lưới dự án (`.project-grid`) để kiểm soát số cột chặt chẽ: 1 cột ở di động (`1fr`), 2 cột ở máy tính bảng (`repeat(2, 1fr)`) và 3 cột ở màn hình lớn (`repeat(3, 1fr)`)."*

### Câu 3: Làm thế nào em đảm bảo trang web không bao giờ bị tràn lề/cuộn ngang trên điện thoại (AC-03)?
> **Trả lời:**  
> *"Dạ thưa thầy/cô, em kiểm soát đồng bộ các yếu tố:*  
> *1. Toàn trang dùng `box-sizing: border-box` để padding và border không làm tăng bề rộng phần tử.*  
> *2. Ảnh luôn có `max-width: 100%; height: auto;` để không tràn khung cha.*  
> *3. Vùng chứa `.container` có `padding-inline` bảo vệ lề hai bên mép màn hình.*  
> *4. Thiết lập `overflow-x: hidden` trên thẻ body làm lớp bảo vệ dự phòng."*

### Câu 4: Vì sao việc dùng các thẻ HTML5 ngữ nghĩa (Semantic HTML) lại quan trọng?
> **Trả lời:**  
> *"Dạ, các thẻ ngữ nghĩa như `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` giúp phân định rõ vai trò của từng vùng nội dung. Việc này giúp công cụ tìm kiếm (SEO) hiểu đúng cấu trúc trang, đồng thời hỗ trợ các phần mềm đọc màn hình (Screen Reader) của người khiếm thị định hướng dễ dàng."*

---

## 7. Thông tin liên hệ

- **Tác giả:** Phan Hoàng Minh
- **Ngành học:** Công nghệ Thông tin (Năm 1)
- **Hòm thư:** [hoangminhphan1408@gmail.com](mailto:hoangminhphan1408@gmail.com)
- **GitHub cá nhân:** [github.com/hoangminhphan1408-ctrl](https://github.com/hoangminhphan1408-ctrl)
