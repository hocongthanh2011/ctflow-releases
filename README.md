# ctFlow — bản cài và cập nhật cho Microsoft Edge

[Mở bản mới nhất và tải ZIP tại đây](https://github.com/hocongthanh2011/ctflow-releases/releases/latest).

- **Máy đã có model:** tải tệp có tên `Cap-nhat.zip`, dung lượng nhỏ hơn.
- **Máy mới / thiếu model:** tải `Edge-portable.zip`, đã kèm đầy đủ model chạy offline.
- **Không tải “Source code”** do GitHub tự tạo: repo này chỉ chứa hướng dẫn, không phải thư mục tiện ích.

Để cập nhật, đóng sidebar, giải nén ZIP rồi chép **nội dung thư mục `ctflow-v1`** vào đúng thư mục tiện ích đang cài, đồng ý thay tệp trùng. Giữ nguyên `models`, `vendor`, đường dẫn và hồ sơ Edge. Mở `edge://extensions`, bấm **Reload** ở ctFlow rồi mở lại sidebar. Không Remove tiện ích để cập nhật. Có thể xuất tất cả Render trước khi cập nhật.

Máy mới: giải nén ZIP đầy đủ vào thư mục cố định; trong Edge bật Developer mode → Load unpacked → chọn thư mục có `manifest.json`.

Nút **Cập nhật** trong ctFlow từ bản 0.16.0 mở thẳng trang bản mới nhất của repo này. Với bản đang cài bằng Load unpacked, nút này mở nơi tải; người dùng chép đè và Reload theo hướng dẫn trên.

Kho này chỉ phát hành gói chạy, hướng dẫn và SHA-256; kho nguồn và lịch sử phát triển được quản lý riêng. Gói tiện ích vẫn chứa mã JavaScript để Edge chạy, không phải cách giấu toàn bộ mã. Giấy phép các thư viện và model nằm trong gói đầy đủ.
