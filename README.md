# Douyin Downloader

Bản cài và nhật ký thay đổi của Douyin Downloader. Tải bản mới nhất ở mục [Releases](https://github.com/tongducminh/douyin-downloader-releases/releases/latest).

Installers and the changelog for Douyin Downloader. Download the latest version from [Releases](https://github.com/tongducminh/douyin-downloader-releases/releases/latest).

## Tiếng Việt

Douyin Downloader là app trên máy tính để tải video và album ảnh từ các kênh Douyin về máy: dán link kênh hoặc link video, chọn bài rồi tải. App còn làm được phụ đề tiếng Trung và dịch sang tiếng Việt.

Chạy trên macOS 14 trở lên (máy chip Apple và máy Intel) và Windows 10/11 64-bit.

Ở mỗi bản phát hành, chỉ cần tải một file: trên Mac là `Douyin-Downloader-<phiên bản>-universal.dmg`, trên Windows là `Douyin-Downloader-<phiên bản>-x64-setup.exe`. File `.msi` là cách cài khác cho Windows, dành cho máy công ty; `.app.tar.gz` và `latest.json` là để app tự cập nhật. Bạn không cần tải các file đó.

### Cài trên Mac

Tải file `.dmg`, mở ra rồi kéo **Douyin Downloader** vào thư mục **Applications**. App chưa được Apple xác minh, nên lần mở đầu tiên macOS sẽ chặn:

1. Nhấp đúp **Douyin Downloader** trong Applications. macOS báo không mở được: bấm **Done** (Xong), đừng bấm Move to Trash.
2. Mở **System Settings** → **Privacy & Security**, kéo xuống mục **Security**.
3. Bấm **Open Anyway** cạnh dòng báo Douyin Downloader bị chặn, nhập mật khẩu máy, rồi bấm **Open**.

Chỉ cần làm một lần. Từ đó app tự kiểm tra bản mới mỗi ngày và cập nhật chỉ với một nút bấm.

### Cài trên Windows

App chưa có chữ ký số của Microsoft, nên khi mở file `-x64-setup.exe` vừa tải, Windows hiện hộp **Windows protected your PC** và chỉ có nút **Don't run**:

1. Bấm dòng chữ **More info** ngay dưới lời cảnh báo.

   ![Hộp Windows protected your PC, bấm More info](images/windows-smartscreen-1.png)

2. Hộp hiện thêm tên file `Douyin-Downloader-<phiên bản>-x64-setup.exe` và nút **Run anyway**. Kiểm tra đúng tên file rồi bấm **Run anyway**.

   ![Bấm Run anyway để cài](images/windows-smartscreen-2.png)

3. Làm theo trình cài đặt. Xong, app tự mở.

Chỉ cần làm một lần khi cài lần đầu. Các bản sau app tự tải và cài trong app, không đi qua trình duyệt nên hộp này không hiện lại.

Xem các thay đổi ở [CHANGELOG.md](CHANGELOG.md).

## English

Douyin Downloader is a desktop app that downloads videos and photo albums from Douyin channels: paste a channel or video link, pick the posts and download them. It can also make Chinese subtitles and translate them into Vietnamese.

It runs on macOS 14 or later (Apple silicon and Intel) and on 64-bit Windows 10/11.

In each release, you only need one file: `Douyin-Downloader-<version>-universal.dmg` on a Mac, `Douyin-Downloader-<version>-x64-setup.exe` on Windows. The `.msi` is another Windows installer, meant for managed company PCs; `.app.tar.gz` and `latest.json` are for the app's own updates. You don't need to download those.

### Installing on a Mac

Download the `.dmg`, open it and drag **Douyin Downloader** into **Applications**. The app is not verified by Apple, so macOS blocks the first launch:

1. Double-click **Douyin Downloader** in Applications. When macOS says it can't be opened, click **Done**, not Move to Trash.
2. Open **System Settings** → **Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** next to the message about Douyin Downloader, enter your Mac password, then click **Open**.

You only do this once. After that, the app checks for new versions daily and updates with one click.

### Installing on Windows

The app is not yet signed with a Microsoft-trusted certificate, so when you open the downloaded `-x64-setup.exe`, Windows shows **Windows protected your PC** with only a **Don't run** button:

1. Click **More info** under the warning.
2. The dialog now shows the file name `Douyin-Downloader-<version>-x64-setup.exe` and a **Run anyway** button. Check the file name, then click **Run anyway**.
3. Follow the installer. When it finishes, the app opens.

You only do this for the first install. Later versions download and install inside the app, not through a browser, so this dialog doesn't come back.

See what changed in [CHANGELOG.md](CHANGELOG.md).
