# OFFICE AI-HKL KV XI – PWA lưu cục bộ (Android-first)

## Bản thử nghiệm PWA v1.0
- Giao diện tối ưu màn hình điện thoại Android.
- Cài như ứng dụng từ Chrome (Add to Home screen / Cài đặt ứng dụng).
- Kho dữ liệu cục bộ IndexedDB: hồ sơ, văn bản gốc, nhiệm vụ, danh mục vị trí.
- Tạo/sửa/xóa nhiệm vụ; cập nhật trạng thái và ngày hoàn thành thực tế; phân loại thời gian hoàn thành.
- Tra cứu danh mục công việc theo 07 vị trí; tạo nhiệm vụ từ danh mục nhưng người dùng phải xác nhận.
- Xuất CSV; sao lưu/khôi phục JSON gồm cả tệp gốc đã tải lên.
- Service Worker cache ứng dụng để mở lại ngoại tuyến sau lần truy cập đầu.

## Chạy thử nhanh
1. Giải nén ZIP và đưa toàn bộ thư mục lên một host HTTPS tĩnh như GitHub Pages.
2. Mở URL GitHub Pages trên Chrome Android, đợi tải trang lần đầu.
3. Menu Chrome → **Cài đặt ứng dụng** hoặc **Thêm vào màn hình chính**.
4. Tạo hồ sơ cá nhân, thêm thử một nhiệm vụ và một tệp PDF/ảnh.
5. Vào **Báo cáo & sao lưu** để xuất bản JSON kiểm tra.

GitHub Pages chỉ phục vụ file tĩnh; không cần backend trong cấu hình lưu cục bộ này. PWA/service worker yêu cầu HTTPS (localhost là ngoại lệ). Mở `index.html` trực tiếp từ trình quản lý tệp không đủ để cài PWA/offline.

## Cấu trúc
- `index.html`, `styles.css`, `app.js`: giao diện và logic.
- `sw.js`: cache offline.
- `manifest.webmanifest`: metadata cài đặt.
- `data/catalogs_seed.json`: bộ danh mục 07 vị trí được đóng gói.
- `assets/`: biểu tượng ứng dụng.

## Lưu trữ và riêng tư
- Tệp, nhiệm vụ lưu trong IndexedDB của trình duyệt trên chính điện thoại; mỗi hồ sơ có phân vùng dữ liệu riêng.
- Không có đồng bộ giữa các thiết bị, không có tài khoản dùng chung, không có AI đám mây, không có API key.
- Hồ sơ chỉ là phân vùng tiện ích trong cùng trình duyệt, không phải cơ chế bảo mật/đăng nhập. Người có quyền truy cập điện thoại/trình duyệt có thể đọc dữ liệu.
- Xóa dữ liệu trang web hoặc gỡ trình duyệt có thể xóa kho. Sao lưu JSON thường xuyên và cất ở nơi an toàn.

## Giới hạn bản v1.0 (cần nói rõ khi nghiệm thu)
- Chưa có OCR PDF scan/ảnh, chưa trích xuất nội dung PDF/DOCX/XLSX và chưa có AI bóc tách nhiệm vụ. Bản này lưu trữ tệp gốc và quản lý thủ công, không giả lập AI.
- Chưa xuất Word/Excel; CSV và JSON là định dạng xuất hiện có.
- Không chấm KPI. Chờ biểu mẫu, tiêu chí, trọng số và công thức chính thức.
- Kiểm tra ngày hoàn thành: trước hạn/đúng hạn/trễ hạn; không có ngày hoàn thành là chưa hoàn thành; không có hạn là chưa xác định hạn. Cần bổ sung trường riêng cho cụm hạn kiểu “trước ngày” trong phiên bản kế tiếp.

## Kiểm thử
Mở bằng HTTPS trên Android Chrome. Kiểm tra tạo hồ sơ, lưu nhiệm vụ, lưu tệp, tải lại trang, bật chế độ máy bay, mở lại ứng dụng, xuất/nhập backup. Khả năng cài đặt và chạy offline phụ thuộc Chrome/Android và chính sách bộ nhớ thiết bị.
