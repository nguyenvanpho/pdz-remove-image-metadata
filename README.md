# PDZ Remove Image Metadata

Plugin xoá metadata ảnh cho **ChatGPT Work / Codex có môi trường chạy Python**.
Repo này chứa đầy đủ plugin, script, kiểm thử và quy trình phát hành ZIP.

Plugin dùng Pillow để dựng lại ảnh từ pixel đã giải mã. Mã xử lý chạy trong
môi trường thực thi của phiên làm việc; plugin không gọi API hay gửi ảnh đến
máy chủ riêng của tác giả.

## Cài từ GitHub

Với Codex CLI có hỗ trợ plugin marketplace:

```sh
codex plugin marketplace add nguyenvanpho/pdz-remove-image-metadata
```

Mở Plugins trong ứng dụng desktop hỗ trợ marketplace, chọn nguồn
**PDZ Remove Image Metadata**, cài plugin và mở chat mới. Trong ChatGPT Work,
chọn plugin bằng `@` khi giao diện hỗ trợ. Ví dụ:

> Xoá metadata của các ảnh đính kèm và trả lại file PNG, gom thành một ZIP.

## Nhập ZIP vào ChatGPT

1. Tải ZIP plugin trong [Releases](https://github.com/nguyenvanpho/pdz-remove-image-metadata/releases/latest).
2. Trong ChatGPT Work có Plugin Creator, đính kèm ZIP và yêu cầu:

   > Dùng Plugin Creator để nhập gói plugin đính kèm vào tài khoản của tôi.

3. Cài plugin đã tạo và dùng trong một chat có công cụ thực thi Python và truy
   cập các file đính kèm.

Khả năng nhập plugin, marketplace và thực thi mã phụ thuộc vào phiên bản ứng
dụng, tài khoản và chính sách workspace. Gói này chứa skill và script; cần môi
trường thực thi Python để xử lý ảnh.

Xem tài liệu chính thức về [đóng gói và marketplace](https://developers.openai.com/plugins/build/plugins)
và [skill kèm script xử lý file](https://developers.openai.com/plugins/build/skills).

## Chức năng

- Xử lý một hoặc nhiều file do người dùng cung cấp.
- Loại EXIF/GPS, XMP, IPTC, text chunk PNG và metadata nhúng khác bằng cách
  tạo ảnh mới chỉ từ pixel đã giải mã.
- Áp dụng EXIF orientation trước khi bỏ EXIF để giữ đúng chiều xoay.
- Mặc định xuất PNG; hỗ trợ JPEG, WebP hoặc giữ PNG/JPEG/WebP của nguồn.
- Giữ kích thước gốc; chỉ resize khi người dùng yêu cầu.
- Giữ alpha cho PNG/WebP; chọn màu nền khi xuất JPEG.
- Tạo tên mới để bảo toàn ảnh nguồn và đầu ra đã tồn tại; có thể gom file vào ZIP.
- Trả báo cáo JSON theo từng file; ảnh lỗi không chặn các ảnh còn lại.

JPEG/WebP được mã hoá lại khi xuất ra các định dạng này, có thể thay đổi chất
lượng. ICC bị loại mặc định; `--keep-icc` giữ lại profile màu khi cần.
`--format preserve` chuyển các định dạng tĩnh khác như BMP/GIF/TIFF sang PNG.
Ảnh động và TIFF nhiều trang được báo lỗi để tránh mất frame/trang.
Giới hạn mỗi file: 100 MiB và 50 megapixel.

Plugin chỉ xoá metadata nhúng; không xoá watermark nhìn thấy hoặc watermark
nằm trong pixel và không xác nhận nguồn gốc ảnh.

## Chạy trực tiếp bằng Python

Yêu cầu Python 3.9+ và Pillow. Sau khi clone repo và vào thư mục dự án:

```sh
python -m pip install -r requirements.txt
python skills/remove-image-metadata/scripts/clean_images.py "anh.png" "anh 2.jpg" --output-dir output/cleaned --zip output/cleaned-images.zip
```

Chọn định dạng, chất lượng hoặc resize:

```sh
python skills/remove-image-metadata/scripts/clean_images.py "anh.png" --output-dir output/cleaned --format jpeg --quality 95 --max-size 2048 --background "#ffffff"
```

Script in JSON ra stdout. Exit code `0`: tất cả ảnh và ZIP thành công;
`1`: có lỗi xử lý ảnh hoặc tạo ZIP; `2`: đối số dòng lệnh không hợp lệ.
`failed` đếm ảnh lỗi; lỗi ZIP nằm trong `errors` với trường `archive`.
Ảnh thành công vẫn có trong `files` khi batch có lỗi.
Lệnh chỉ đọc các file được chỉ định, không tự quét thư mục hay tải URL.

## Kiểm thử và đóng gói

```sh
python -m unittest discover -s tests -v
python tools/package_metadata_plugin.py
```

ZIP nằm trong `release/`, tên theo phiên bản trong `plugin.json`.
Workflow `Metadata Plugin` kiểm thử trên Windows/Linux và đóng gói; tag
`vX.Y.Z` khớp phiên bản manifest sẽ tạo GitHub Release kèm ZIP.

```text
plugin.json                  # Manifest của plugin
skills/remove-image-metadata/ # Skill và script Pillow
.agents/plugins/             # Marketplace để cài từ GitHub
tests/                       # Kiểm thử xử lý ảnh và gói ZIP
tools/                       # Lệnh đóng gói plugin
```

Giấy phép [MIT](LICENSE). Thuật toán được tách từ
[ứng dụng desktop PDZ](https://github.com/nguyenvanpho/download-and-remove-metadata-image-chatgpt).
