# ED Test Helper

Tải extension trong [Releases](https://github.com/MaruchiVN/ed-PTIT_AI/releases/latest).

- **Bản thường** dùng gói ED-Test-Helper-v*.zip.
- **Bản key** dùng gói ED-Test-Helper-Key-v*.zip.

## Cài lần đầu

1. Tải gói phù hợp và giải nén vào thư mục cố định.
2. Mở chrome://extensions, brave://extensions hoặc edge://extensions.
3. Bật Developer mode.
4. Bấm Load unpacked và chọn thư mục chứa manifest.json.
5. Làm mới tab English Discoveries.

## Cập nhật

Giải nén bản mới vào đúng thư mục extension đang dùng, bấm Tải lại trên thẻ ED Test Helper rồi làm mới tab bài học. Giữ cùng đường dẫn để trình duyệt tiếp tục dùng bản cài hiện tại.

App tải và cập nhật được cung cấp riêng. App đọc release.json và tải các gói trong GitHub Releases.

## Phát hành bản mới

Thay hai gói trong packages/, cập nhật phiên bản và SHA-256 trong release.json, sửa RELEASE_NOTES.md, rồi đẩy tag v<phiên-bản>. GitHub Actions sẽ tạo Release với các gói tương ứng.

Repo cần bật GitHub Actions. Workflow dùng quyền contents write của repo để đính kèm tệp vào Release.
