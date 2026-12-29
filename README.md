# Tiny Hive: tải app

Chat với bot của bạn trên máy tính, điện thoại và trình duyệt. Kho này chỉ chứa tệp cài và mã băm, không có mã nguồn.

## Bản nào cho máy nào

| Máy | Cách lấy |
|---|---|
| Mac chip Apple (M1 trở lên), macOS 12 trở lên | `hive-link-app-macos-<bản>.dmg` |
| Windows 10, 11 (64-bit) | `hive-link-app-windows-x64-<bản>-setup.exe` |
| Linux x64 | `hive-link-app-linux-x64-<bản>.tar.gz` |
| Android 7 trở lên | `hive-link-app-android-<bản>.apk` |
| iPhone, iPad (iOS 15 trở lên) | [TestFlight](https://testflight.apple.com/join/cMcGyZpJ), mở link ngay trên máy đó |
| Mac chip Intel, hoặc không muốn cài | [Bản web](https://okiya-web.superunderwear.org) |

Các tệp cài nằm ở **[bản mới nhất](https://github.com/Tiny-Hive/hive-link-releases/releases/latest)**, mục **Assets**.

## Cài

- **Mac:** mở tệp `.dmg`, kéo **Tiny Hive** vào **Applications**, rồi mở app từ đó.
- **Windows:** chạy tệp `-setup.exe`. Windows hiện «Windows protected your PC» vì app chưa có chữ ký nhà phát hành: bấm **More info**, rồi **Run anyway**.
- **Linux:** giải nén vào một thư mục riêng, chạy tệp `hive_link_app`.
- **Android:** mở tệp `.apk`. Máy hỏi thì cho phép cài ứng dụng từ nguồn này.
- **iPhone, iPad:** cài ứng dụng **TestFlight** của Apple trước, rồi mở link ở trên, bấm **Accept**, **Install**.

## Đăng nhập

Cần có tài khoản Hive Control của Tiny Hive. Chưa có thì xin người quản trị.

1. Ô **Hive Control address**: `https://okiya.superunderwear.org` (bản web đã điền sẵn).
2. Đặt tên cho máy, bấm **Sign in**.
3. Trang Hive Control mở ra: đăng nhập rồi cho phép. Nếu có mã thì xem mã trên trang có giống mã trong app không.

Báo tên máy đã có người dùng thì đặt tên khác.

## Cập nhật

- **Mac, Windows, Android:** app tự báo khi có bản mới, bấm **Update** là xong.
- **iPhone, iPad:** cập nhật trong TestFlight.
- **Linux:** tải lại ở trang này. **Web:** tải lại trang.

## Cho bot dùng công cụ trên máy tính của bạn

Có trên Mac, Windows và Linux.

1. Bấm **≡**, chọn **Manage bots**, rồi **This Machine** ở cột trái.
2. Gõ tên bot vào ô **Bind a bot**, bấm **Bind**.
3. Nhờ bot gọi thử một công cụ: hộp duyệt hiện trên máy.
   - **Allow Once**: cho lần này.
   - **Always Allow**: cho luôn cả server ấy.
   - **Deny**: từ chối. Quá 2 phút không trả lời cũng là từ chối.

Mỗi server MCP chạy với toàn quyền tài khoản máy của bạn: chỉ cho bot bạn tin.

## Kiểm tệp tải về (không bắt buộc)

Tải thêm `SHA256SUMS.txt` vào cùng thư mục Downloads.

- **Mac**, dán vào Terminal, phải in ra `OK`:
  ```
  cd ~/Downloads && grep macos SHA256SUMS.txt | shasum -a 256 -c
  ```
- **Windows**, dán vào PowerShell, phải in ra `True`:
  ```powershell
  cd $HOME\Downloads
  $f = Get-ChildItem .\hive-link-app-windows-x64-*-setup.exe | Sort-Object LastWriteTime | Select-Object -Last 1
  $line = (Select-String -Path .\SHA256SUMS.txt -SimpleMatch $f.Name).Line
  (Get-FileHash $f.FullName -Algorithm SHA256).Hash -eq $line.Split(' ')[0]
  ```

In ra `FAILED` hoặc `False` thì dừng lại, đừng cài.
