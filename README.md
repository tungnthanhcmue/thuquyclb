# Hệ Thống Quản Lý Thu Quỹ Câu Lạc Bộ & Thu Tiền Liên Hoan (V1.0 Direct Turbo)

Dựng lại từ kiến trúc **V5.5 Direct Turbo** (Google Apps Script + Google Sheets + Web tĩnh GitHub / Cloudflare Pages), tinh gọn 100% cho nghiệp vụ **Thu Quỹ Câu Lạc Bộ** và **Thu Tiền Liên Hoan**.

## Tính năng chính
1. **Chỉ tập trung 2 loại quỹ**: **Quỹ Câu Lạc Bộ** (`QUY_CLB`) và **Tiền Liên Hoan** (`LIEN_HOAN`).
2. **Tạo đợt thu mới & tích chọn từng nhóm cần thu**:
   - Tạo đợt thu theo loại quỹ, nhập mức thu mặc định, hạn đóng và **tích chọn từng nhóm/ban cần thu**.
   - Tự động hiển thị số lượng thành viên & tổng dự thu của các nhóm đã tích chọn.
   - Hỗ trợ **tự động sinh phiếu thu hàng loạt** ngay khi tạo đợt thu, hoặc sinh bổ sung thêm nhóm sau đó (tự chống trùng lặp).
3. **Thống kê từng loại quỹ trực quan**:
   - Tách riêng số liệu **Quỹ Câu Lạc Bộ** và **Tiền Liên Hoan** (Tổng dự thu, Thực thu, Còn thiếu, Tỷ lệ hoàn thành `%`).
   - Bảng thống kê chi tiết theo **từng Đợt thu** và theo **từng Nhóm / Ban**, hỗ trợ xuất báo cáo Excel (`.xls`) & CSV.
4. **Quản lý phiếu thu, VietQR & đối soát tự động**:
   - Xác nhận thanh toán lẻ hoặc hàng loạt, lưu đầy đủ **Lịch sử thanh toán**.
   - Cổng công khai ngoài màn hình đăng nhập để thành viên tra cứu khoản đóng và quét **mã VietQR chuẩn NAPAS**.
   - Hỗ trợ gửi Email đề nghị thanh toán kèm link QR và gạch nợ tự động qua **BankOpenAPI.com**.

## Hướng dẫn triển khai nhanh
1. **Tạo Google Sheet mới** → Mở **Tiện ích mở rộng → Apps Script** → Dán toàn bộ nội dung tệp `Code.gs` vào và **Lưu**.
2. Chạy hàm `setupDatabase` 1 lần (cấp quyền cho script) để tự động tạo các sheet (`Users`, `NhomCLB`, `ThanhVien`, `DotThu`, `PhieuThu`, `LichSuThanhToan`, `CaiDat`, ...).
3. Bấm **Triển khai → Triển khai mới → Ứng dụng web**:
   - Thực thi dưới dạng: **Tôi**
   - Ai có quyền truy cập: **Bất kỳ ai (Anyone)**
   - Sao chép đường dẫn `.../exec`.
4. Dán đường dẫn `.../exec` vào `config.js` (`GAS_API_URL`) hoặc dòng 6 của `app.js` (hoặc đăng nhập Admin → **Tab 6 Cài đặt → Mục 0**).
5. Đẩy thư mục web lên **GitHub Pages** hoặc **Cloudflare Pages/Workers**.
6. **Tài khoản Admin mặc định khởi tạo**: `admin@clb.local` / `Admin@1234` *(hãy đổi mật khẩu ngay sau khi đăng nhập lần đầu)*.
