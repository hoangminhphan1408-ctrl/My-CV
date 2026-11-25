# Ghi chú phát hành (Release Notes)

## v2.1.0 — 23/11/2026 (Bản chuẩn hóa tinh gọn & Trọng tâm học thuật)

Phiên bản tinh gọn hóa toàn diện mã nguồn theo định hướng "Đơn giản - Chuẩn mực - Dễ hiểu", tập trung 100% vào các tiêu chí cốt lõi của bài kiểm tra A2.1 môn **Thiết kế Web** và báo cáo `BAOCAO-A2.1.docx`.

### Các cải tiến trọng tâm:
1. **Tinh giản kiến trúc mã nguồn:**
   - Đưa cấu trúc dự án về chuẩn tĩnh thuần túy: `index.html` (~270 dòng) và `styles.css` (~490 dòng).
   - Xóa bỏ các tính năng dư thừa, cồng kềnh (hệ thống modal đa lớp, chuyển đổi theme phức tạp, menu drawer, thanh cuộn floating, các dependencies không cần thiết).
2. **Tuân thủ tuyệt đối chuẩn HTML5 ngữ nghĩa:**
   - 5 phân vùng nội dung rõ ràng: Giới thiệu (Hero), Điều hướng (Nav), Kỹ năng (Skills), Dự án (Projects), Liên hệ (Contact) + Footer.
3. **Bố cục Flexbox & CSS Grid Mobile-First:**
   - Nav sử dụng Flexbox với `flex-wrap: wrap`, tự co giãn xuống dòng đẹp mắt trên điện thoại di động mà không cần can thiệp script.
   - Lưới thẻ bài tập dùng CSS Grid: 1 cột (Mobile 360px) → 2 cột (Tablet 768px) → 3 cột (Desktop 1280px).
4. **Triệt tiêu lỗi hiển thị & Đảm bảo AC-03:**
   - Kiểm soát box model và kích thước ảnh chặt chẽ, đảm bảo `scrollWidth = 360px` trên di động, không xuất hiện thanh cuộn ngang.
   - Độ tương phản đạt chuẩn WCAG AA, hiển thị rõ ràng trên mọi màn hình.

---

## v2.0.0 — 23/11/2026 (Bản nâng cấp thử nghiệm)

- Thử nghiệm các tính năng mở rộng (Dark/Light mode, drawer menu, modal dialog). Sau khi đánh giá, nhận thấy cấu trúc quá phức tạp đối với yêu cầu bài tập năm nhất, nên đã được tái cấu trúc và tinh gọn lại trong bản v2.1.0.

---

## v1.0.0 — 05/11/2026 (Bản phát hành đầu tiên)

- Khung website tĩnh ban đầu với HTML5 và CSS3 cơ bản.
- Danh mục kỹ năng và hiển thị hình ảnh minh họa bài tập.
- Bố cục responsive bước đầu cho 3 kích thước màn hình.
