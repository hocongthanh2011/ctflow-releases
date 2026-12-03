# ctFlow — bản cài và cập nhật cho Microsoft Edge

[Mở bản phát hành mới nhất](https://github.com/hocongthanh2011/ctflow-releases/releases/latest).

## Từ 0.17.0: cập nhật bằng một nút

Trên Windows, cài **ctFlow-Updater-Setup.exe** một lần, chọn đúng thư mục ctFlow đang cài và ID tiện ích trong Edge. Nếu đã cài ctFlow, bộ cài sẽ thử nhận diện đường dẫn/ID. Reload ctFlow một lần sau khi nhận bản 0.17.0; khi Edge hỏi quyền kết nối bộ hỗ trợ, chọn cho phép. Sau đó bấm **Cập nhật** trong sidebar: tự tải gói có chữ ký, kiểm tra, áp dụng và tự nạp lại; không tải ZIP/chép tay.

Updater giữ nguyên toàn bộ **models** và dữ liệu các **Render** trong Edge. Dữ liệu chỉ được giữ khi dùng cùng đường dẫn, ID và hồ sơ Edge. Không Remove tiện ích để cập nhật. Chỉ dùng bộ cài từ trang phát hành này.

## Máy mới hoặc bản trước 0.17.0

- Máy mới: tải **Edge-portable.zip**, giải nén vào thư mục cố định; trong Edge bật Developer mode → Load unpacked → chọn thư mục có `manifest.json`. Sau đó cài bộ hỗ trợ một lần.
- Máy đã có model nhưng dùng bản trước 0.17: nhận **Cap-nhat.zip** một lần, chép nội dung thư mục `ctflow-v1` vào đúng thư mục đang cài, giữ `models`/`vendor`, Reload rồi cài bộ hỗ trợ. Các lần sau dùng nút Cập nhật.
- Không tải **Source code ZIP** tự tạo của GitHub: repo này chỉ chứa hướng dẫn, không phải thư mục tiện ích.

Gói cập nhật có chữ ký RSA-SHA256 và kiểm tra từng tệp; helper sao lưu/khôi phục chương trình nếu cập nhật lỗi. Không thay model; model khác phiên bản thì dừng và báo lỗi. Bộ cài Windows hiện chưa có chứng thư Authenticode thương mại.

Kho nguồn và lịch sử phát triển được giữ riêng tư; kho này chỉ có hướng dẫn, gói chạy, chữ ký và SHA-256. Gói tiện ích vẫn có mã JavaScript để Edge chạy; không phải cách giấu toàn bộ mã. Giấy phép thư viện/model đi kèm gói đầy đủ.
