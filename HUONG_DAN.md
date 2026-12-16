# Build IPA cho RPF Tuner (py dandan)

Bạn không cần Mac. GitHub sẽ build giúp trên máy Mac của họ (miễn phí cho repo của bạn).

## Bước 1. Đưa project lên GitHub
1. Vào github.com, đăng nhập, bấm **New repository**, đặt tên `rpftuner`, chọn Private, bấm Create.
2. Giải nén file zip này trên máy tính.
3. Trong repo vừa tạo bấm **Add file > Upload files**, rồi kéo thả TOÀN BỘ nội dung thư mục đã giải nén vào (gồm `project.yml`, `HUONG_DAN.md`, thư mục `RPFTuner` và thư mục `.github`). Bấm **Commit changes**.
4. Nếu thư mục `.github` không lên: bấm **Add file > Create new file**, gõ tên `.github/workflows/build-ipa.yml`, dán nội dung file `build-ipa.yml` trong zip, rồi Commit.

## Bước 2. Build
1. Vào tab **Actions** của repo. Nếu GitHub hỏi bật Actions thì bấm đồng ý.
2. Chọn **Build IPA** ở cột trái, bấm **Run workflow**.
3. Đợi khoảng 5 đến 10 phút cho đến khi có dấu tích xanh.
4. Bấm vào lần chạy đó, kéo xuống mục **Artifacts**, tải **RPFTuner-ipa** (là file zip). Giải nén sẽ ra `RPFTuner.ipa`.

Nếu báo đỏ: bấm vào bước bị lỗi, chép phần lỗi gửi lại cho Claude để sửa.

## Bước 3. Cài vào iPhone
File IPA này chưa ký. Dùng một trong các cách sideload bạn đang dùng:
- **Sideloadly hoặc AltStore** (từ Windows): đăng nhập Apple ID rồi kéo `RPFTuner.ipa` vào. Với Apple ID miễn phí, app hết hạn sau 7 ngày, cần cài lại.
- **TrollStore** (nếu máy bạn hỗ trợ): mở IPA bằng TrollStore.

## Dùng app
- Bấm chọn file `.rpf`, chỉnh, rồi bấm **Xuất file .rpf**. Bảng chia sẻ của iPhone hiện ra, chọn **Lưu vào Tệp**. File lưu ra đã có đúng đuôi `.rpf`.
- Cảnh 3D tải thư viện Three.js từ mạng, nên cần có internet khi mở app.
