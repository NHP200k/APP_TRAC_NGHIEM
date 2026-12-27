---
trigger: always_on
---

# Quy tắc tự động build mã hóa & đẩy lên GitHub

Trong workspace `APP_TRAC_NGHIEM`, mỗi khi hoàn thành **bất kỳ** chỉnh sửa tính năng, giao diện, hay sửa lỗi nào, AI **phải tự động** thực hiện đầy đủ quy trình sau **mà không chờ người dùng nhắc**:

1. **Sửa đúng file nguồn:** Mọi thay đổi mã nguồn giao diện/tính năng phải chỉnh trong `app_source.html` (không sửa trực tiếp file `index.html` đã mã hóa).
2. **Tăng phiên bản build:** Cập nhật `<meta name="app-build-version">` và hằng `APP_BUILD_VERSION` trong `app_source.html` lên timestamp mới lớn hơn bản cũ để `VersionGuard` tự nhận diện bản mới.
3. **Kiểm tra cú pháp:** Dùng Node.js kiểm tra toàn bộ thẻ `<script>` trong `app_source.html` đảm bảo **0 lỗi**.
4. **Build mã hóa & đồng bộ package:** Chạy `node build_encrypted.js` để mã hóa `app_source.html` sang `index.html` và tự động đồng bộ sang `trac_nghiem_package/index.html`.
5. **Kiểm tra an toàn trước khi đẩy:** Kiểm tra `git status` đảm bảo các file nhạy cảm/mã nguồn gốc (`.env`, `app_source.html`, `build_encrypted.js`) **không** bị commit lên GitHub.
6. **Tự động đẩy lên GitHub:** Chạy lệnh:
   ```bash
   python auto_push.py -m "<mô tả ngắn gọn không dấu về thay đổi vừa làm>"
   ```
   Báo lại ngắn gọn mã commit và nhánh đã đẩy thành công cho người dùng.
