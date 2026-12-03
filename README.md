# PendEd

Tiện ích hỗ trợ học English Discoveries, có Codex AI hỗ trợ Writing và xử lý bài bị kẹt.

## Tải và cài

Tải gói PendEd-Key-v*.zip trong Releases, giải nén vào một thư mục cố định.
Mở chrome://extensions, brave://extensions hoặc edge://extensions.
Bật Developer mode, chọn Load unpacked và chọn thư mục chứa manifest.json.

Đã cài bản ED Test Helper từ trước? Cập nhật vào đúng thư mục đang dùng để giữ đường dẫn cài đặt.
Sau khi cập nhật, bấm Tải lại trên thẻ tiện ích và làm mới tab bài học.
Bản key cần được kích hoạt trong Cài đặt.

## App tải và cập nhật

App PendEd được cung cấp riêng. Ghi chú phiên bản và tệp tải về được lấy từ Releases.
Repo chỉ chứa các gói tool, thông tin cập nhật và cấu hình xác minh admin đã băm.

## Phát hành

Thay gói trong packages, cập nhật release.json cùng SHA-256, sửa RELEASE_NOTES.md, đẩy tag v<phiên-bản>.
GitHub Actions tạo Release từ các gói được chỉ định trong release.json.
