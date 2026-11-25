# AI Change Log

Ghi lại các thay đổi do AI thực hiện trong dự án bài kiểm tra A2.1.

## 2026-11-23

### Tinh gọn hóa toàn diện dự án bài kiểm tra A2.1 (Simplicity & Academic Focus)

- **Mục tiêu:** Tinh giản tối đa mã nguồn theo đúng yêu cầu của người dùng ("làm cho đơn giản hơn"), loại bỏ các tính năng dư thừa/phức tạp không phù hợp với bài tập thực hành năm nhất, bám sát 100% tài liệu `BAOCAO-A2.1.docx` và tiêu chuẩn AC-01 -> AC-07.
- **Các thay đổi cụ thể:**
  - `index.html`:
    - Rút gọn từ 554 dòng xuống còn ~270 dòng sạch sẽ, chuẩn ngữ nghĩa W3C.
    - Loại bỏ hệ thống Modal chi tiết, nút chuyển Dark/Light mode kèm SVG phức tạp, drawer menu di động và các khối chỉ số rườm rà.
    - Giữ trọn vẹn 5 phân vùng chuẩn: Giới thiệu (Hero), Điều hướng (Nav), Kỹ năng (Skills), Dự án (Projects - 4 thẻ), Liên hệ (Contact) + Footer.
    - Thanh điều hướng sử dụng Flexbox với `flex-wrap: wrap` tự nhiên, thân thiện với thiết bị di động mà không cần can thiệp JavaScript.
  - `assets/css/styles.css`:
    - Rút gọn từ hơn 1.200 dòng xuống ~490 dòng được chú thích mạch lạc, phân đoạn rõ ràng.
    - Bố cục thuần Mobile-First: Base (di động ≥360px) → Tablet (`min-width: 768px`) → Desktop (`min-width: 1280px`).
    - Lưới thẻ dự án thực thi chuẩn xác CSS Grid: 1 cột (Mobile) → 2 cột (Tablet) → 3 cột (Desktop).
    - Triệt tiêu hoàn toàn nguy cơ cuộn ngang trên màn hình hẹp (AC-03).
  - Loại bỏ hoàn toàn thư mục `assets/js`:
    - Website trở về bản chất tĩnh thuần túy (HTML5 + CSS3), đúng với tuyên bố công nghệ trong file báo cáo: `Công nghệ: HTML5 ngữ nghĩa + CSS3 (Flexbox/Grid), mobile-first; File nguồn: index.html, styles.css`.
    - Biểu mẫu liên hệ chỉ sử dụng một đoạn script nội dòng ngắn gọn (~15 dòng) để mô phỏng phản hồi khi gửi thông tin.
  - `README.md` & `docs/`:
    - Loại bỏ các thiết lập môi trường phức tạp (Docker, Node, v.v.).
    - Bổ sung cẩm nang 4 câu hỏi - đáp trọng tâm phục vụ sinh viên bảo vệ bài tập trước giảng viên.
    - Cập nhật bộ ảnh chụp minh chứng responsive sắc nét bằng Chromium headless.

## 2026-11-08

### Khởi tạo cấu trúc và hoàn thiện phiên bản ban đầu
- Hoàn thành bộ khung portfolio cá nhân, thiết lập responsive 3 breakpoint.
