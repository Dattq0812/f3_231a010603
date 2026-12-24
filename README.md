# Lab F3 – Nhập liệu & Form trong Flutter (`f3_form`)

Dự án thực hành học phần **INT4211 – Lập trình trên các thiết bị di động**, xây dựng ứng dụng **Đăng ký học phần** bằng Flutter (Material 3) nhằm quản lý biểu mẫu, kiểm tra hợp lệ dữ liệu và làm việc với các control lựa chọn.

- **Sinh viên thực hiện:** Trần Quốc Đạt
- **MSSV:** `231A010603`

---

## 🌟 Các tính năng chính

- **Quản lý biểu mẫu tập trung:** Sử dụng `Form` kết hợp `GlobalKey<FormState>` để gọi `validate()` và `reset()` hàng loạt, bật `AutovalidateMode.onUserInteraction` để báo lỗi ngay khi người dùng nhập liệu.
- **Nhập liệu an toàn (2 lớp bảo vệ):**
  - `TextFormField` kết hợp `TextEditingController` (được giải phóng đầy đủ trong `dispose()`).
  - Dùng `keyboardType` và `inputFormatters` (`digitsOnly`, `LengthLimitingTextInputFormatter`) chặn ký tự sai ngay từ bàn phím.
  - Hàm `validator` kiểm tra logic cho **Họ tên**, **MSSV** (10 chữ số), **Email** và **Học phần**.
- **Đầy đủ các control chọn lựa (Material 3):**
  - `DropdownButtonFormField<String>` (Học phần đăng ký, sử dụng `ValueKey` để reset đúng trạng thái).
  - `RadioGroup` + `RadioListTile` (Hệ đào tạo: Chính quy / Vừa làm vừa học).
  - `CheckboxListTile` (Buổi học mong muốn: Sáng / Chiều / Tối, lưu bằng `Set<String>`).
  - `Slider` (Số tín chỉ từ 10 → 24).
  - `SwitchListTile` (Nhận thông báo qua email).
- **Xử lý Submit & Reset:**
  - Hiển thị `SnackBar` khi thiếu thông tin ngoài `Form`.
  - Hiển thị hộp thoại `AlertDialog` tóm tắt toàn bộ thông tin khi đăng ký hợp lệ.
  - Nút **Làm lại** đưa mọi ô nhập và control về trạng thái mặc định ban đầu.

---

## 🚀 Bài nâng cao đã thực hiện (NC1 & NC2)

### NC1: Chọn ngày sinh bằng `showDatePicker`
- Thêm ô chọn **Ngày sinh** sử dụng `InkWell` bọc `InputDecorator` đồng bộ giao diện với các trường `TextFormField`.
- Mở hộp thoại lịch hệ thống bằng `showDatePicker` (giới hạn từ năm `1950` đến ngày hiện tại).
- Tự động định dạng ngày theo chuẩn `dd/MM/yyyy` bằng hàm `_dinhDangNgay(DateTime d)` (`padLeft(2, '0')`), không cần cài thêm package ngoài.
- Kiểm tra bắt buộc đã chọn ngày sinh trước khi mở hộp thoại xác nhận, hiển thị ngày sinh trong `AlertDialog` và reset về `null` khi bấm **Làm lại**.

### NC2: Kiểm tra phụ thuộc theo hệ đào tạo
- Bổ sung quy tắc nghiệp vụ trong hàm `_dangKy()`: nếu người dùng chọn hệ **"Vừa làm vừa học"** thì bắt buộc phải chọn buổi **"Tối"**.
- Nếu thiếu buổi Tối, ứng dụng hiển thị `SnackBar` cảnh báo: *"Hệ Vừa làm vừa học bắt buộc phải chọn buổi Tối"* và chặn mở hộp thoại xác nhận.

---

## 🛠️ Cài đặt & Chạy dự án

1. Đảm bảo máy đã cài đặt Flutter (khuyến nghị **Flutter 3.35+**).
2. Di chuyển vào thư mục dự án và tải dependencies:
   ```bash
   cd f3_form
   flutter pub get
   ```
3. Chạy ứng dụng trên máy ảo hoặc thiết bị thật:
   ```bash
   flutter run
   ```

> **Lưu ý cấu hình Android (nếu gặp lỗi phiên bản Gradle/AGP):**
> - Cập nhật `com.android.application` lên phiên bản `9.1.1` trong `android/settings.gradle.kts`.
> - Cập nhật `distributionUrl` lên `gradle-9.5.0` trong `android/gradle/wrapper/gradle-wrapper.properties`.