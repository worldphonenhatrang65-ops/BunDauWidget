# Bún Đậu Widget — Samsung Galaxy Note 9 / Android 10

Widget màn hình chính dạng lịch: ngày trong tháng, thứ, tháng/năm và mô tả theo dõi các cột mốc trên website https://bundau2026.blogspot.com/ . Chạm vào widget để mở website trong WebView; biểu tượng ↻ mở trang để xem dữ liệu mới nhất.

- Android tối thiểu: 8.0 (API 26)
- Mục tiêu: Android 10 (API 29)
- Không cần root.
- Không chạy dịch vụ nền liên tục.

## Tạo APK tự động bằng GitHub Actions

1. Tạo tài khoản/đăng nhập tại https://github.com/ .
2. Tạo repository mới, đặt tên `BunDauWidget` và chọn Public hoặc Private.
3. Giải nén ZIP này trên điện thoại hoặc máy tính; tải toàn bộ nội dung bên trong thư mục `BunDauWidget` lên repository, giữ nguyên cấu trúc thư mục (đặc biệt `.github/workflows/build-apk.yml`).
4. Mở tab **Actions** của repository. Nếu GitHub hỏi xác nhận workflow, chọn **I understand my workflows, go ahead and enable them**.
5. Chọn workflow **Build Bún Đậu Widget APK** → **Run workflow** → **Run workflow**.
6. Chờ chạy xong trạng thái xanh **Success**. Mở lần chạy đó, kéo xuống **Artifacts**, tải `BunDauWidget-APK`.
7. Giải nén artifact vừa tải để lấy `app-debug.apk`, chép vào Samsung Note 9 và cài đặt.

APK được tạo tại `app/build/outputs/apk/debug/app-debug.apk` trong máy build GitHub. Không đổi tên ZIP nguồn thành APK.
