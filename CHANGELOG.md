# Douyin Downloader – Nhật ký thay đổi / Changelog

## 0.3.48 (2027-01-02)

- Trình phát nhớ vị trí phụ đề “Dưới” sau khi mở lại app.
- Cập nhật cách chép lời Nhanh: sửa lỗi có lúc mất chữ đầu câu hoặc bỏ trống đoạn nói nhanh.

- The player remembers the “Bottom” subtitle position after you reopen the app.
- Updated Fast transcription: it could drop the first words of a sentence or leave a stretch of fast speech blank.

## 0.3.47 (2026-12-31)

- Nút Trang chủ đứng trước cụm nút lùi và tiến. Ở cửa sổ Trình duyệt Douyin, nút Tải lại nằm sau ô đường dẫn.
- Biểu tượng của nút Kiểm tra cập nhật và Kiểm tra bài mới xoay trong lúc app đang kiểm tra.
- Khi chưa kiểm tra được bản mới của một gói hỗ trợ, app nói rõ đó là gói nào và vì sao.

- The Home button comes before Back and Forward. In the Douyin Browser window, Reload comes after the address.
- The icons of Check for Updates and Check for New Posts turn while the app is checking.
- When the app can't check a support package for updates, it says which one and why.

## 0.3.46 (2026-12-31)

- Máy cài mới dùng sẵn cách chép lời Nhanh, chỉ cần tải một gói khoảng 40 MB. Máy đang dùng app giữ nguyên cách đã chọn; đổi ở Cài đặt › Phụ đề và dịch.
- Cài đặt ghi rõ mỗi cách chép lời dùng gói nào: Nhanh dùng tinyasr, Chính xác dùng Whisper large-v3-turbo.

- New installs start with Fast transcription, which needs only one pack of about 40 MB. If you already use the app, your choice stays as it is; change it in Settings › Subtitles and Translation.
- Settings now names what each way of transcribing uses: tinyasr for Fast, Whisper large-v3-turbo for Accurate.

## 0.3.45 (2026-12-31)

- Trang Cài đặt mới: mở ra là tổng quan, mỗi mục một thẻ cho biết đang đặt thế nào, bấm vào để chỉnh.
- Gói chép lời Nhanh tự cập nhật khi có bản mới, không cần chờ bản mới của app. App chạy thử gói mới rồi mới thay, và xoá gói cũ.
- Nút Kiểm tra cập nhật ở Cài đặt › Gói hỗ trợ xem cả gói chép lời Nhanh.

- A new Settings page: it opens on an overview with a card for each section that tells how it is set; click one to change it.
- The Fast transcription pack updates itself when a new version is out, without waiting for a new version of the app. The app tries the new pack before it replaces the old one.
- Check for Updates in Settings › Support Packages also looks at the Fast transcription pack.

## 0.3.44 (2026-12-30)

- Có thêm cách chép lời Nhanh cho phụ đề, chọn ở Cài đặt › Phụ đề và dịch. Với gói tiếng Trung khoảng 40 MB, video 3 phút chép lời xong trong vài giây, nhưng sai nhiều chữ hơn cách Chính xác. Cách Chính xác vẫn là mặc định.
- Trên Windows, chép lời bằng cách Chính xác nhanh hơn nhiều lần so với các bản trước.

- A new Fast way to transcribe speech for subtitles, in Settings › Subtitles and Translation. With a Chinese pack of about 40 MB, a 3-minute video is transcribed in a few seconds, but with more wrong words than Accurate. Accurate is still the default.
- On Windows, Accurate transcription is many times faster than in earlier versions.

## 0.3.43 (2026-12-29)

- Bấm chuột phải vào video ở màn Tải xuống, khung nhỏ Tải xuống, trang Bộ nhớ và trong trình phát để mở menu: Phát, Mở bằng app mặc định, Hiện trong Finder (hoặc File Explorer), Tạo phụ đề, sao chép link, Chuyển vào Thùng rác.
- Huỷ được riêng một video đang tải, các video khác vẫn tải tiếp.
- Bỏ được từng bài đã xong hoặc bị lỗi khỏi danh sách; file và lịch sử tải vẫn giữ.

- Right-click a video on the Downloads screen, in the small Downloads panel, on the Storage page or in the player for its menu: Play, Open With Default App, Show in Finder (or File Explorer), Create Subtitles, copy the link, Move to Trash.
- Cancel one video while it downloads; the others carry on.
- Remove a finished or failed post from the list one at a time; files and download history stay.

## 0.3.42 (2026-12-28)

- Danh sách dài không còn dừng sau trang đầu với thông báo yêu cầu không hợp lệ: app đọc tiếp tới hết.
- Khi mạng chậm hoặc máy đang bận, app tự thử đọc danh sách thêm một lần trước khi dừng.
- Danh sách dài của tài khoản đang đọc dở thì được đọc tiếp từ chỗ cũ khi bấm Thử lại hoặc mở lại app, và được lưu khi đọc xong, kể cả ở lần đọc đầu tiên.

- A long list no longer stops after its first page with a message about an invalid request: the app reads on to the end.
- On a slow network or a busy computer, the app tries once more to read a list before it stops.
- A long account list read only part way goes on from where it stopped when you press Try Again or reopen the app, and is kept once read to the end, even on its first read.

## 0.3.41 (2026-12-28)

- Bấm Tải lại trong Lịch sử tải thì bài hiện ngay ở màn Tải xuống, kèm dòng "Đang lấy link tải…". Lúc đó đã huỷ, tạm dừng hoặc đưa bài lên trước được.
- Nút Tải video trên thanh của Trình duyệt Douyin đáp lại ngay khi bấm và giữ nguyên màn đang mở ở cửa sổ chính. Bấm tải video thứ hai không còn làm mất video thứ nhất.
- Các nút khác trên thanh của Trình duyệt Douyin cho thấy app đang làm việc trong lúc chờ đọc trang.
- Chuyển nhiều bài vào Thùng rác hoặc xoá khỏi lịch sử thì các bài mờ đi ngay, và thanh chọn bài ghi đã làm được bao nhiêu.
- Bài không đọc được giờ hiện trong mục Lỗi với lý do và nút Thử lại.
- Khi Douyin tạm từ chối, một lần bấm Thử lại là đủ để app gỡ tạm dừng và tải lại các bài lỗi.
- Tải lại bài hoặc dán link không còn báo "Douyin đang tạm từ chối yêu cầu của app" chỉ vì trang Douyin vừa mở chưa sẵn sàng.
- Video đã tải rồi bị xoá file thì thanh của Trình duyệt Douyin lại hiện nút Tải video, thay vì vẫn ghi Đã tải.
- Đăng xuất và xuất phụ đề đều báo đang làm, thay vì đứng im.

- Download Again in Download History puts the post on the Downloads screen at once, marked "Getting the link…". You can already cancel it, pause it or move it to the front.
- Download Video on the Douyin Browser's bar answers as soon as you press it and leaves the main window on its screen. Asking for a second video no longer drops the first.
- The other buttons on the Douyin Browser's bar show that the app is working while it reads the page.
- When you move many posts to the Trash or remove them from the history, they dim at once and the selection bar counts how many are done.
- A post that could not be read now appears under Failed, with the reason and a Retry button.
- When Douyin has refused the app, one press of Try Again now lifts the pause and downloads the failed posts again.
- Downloading a post again or pasting a link no longer reports "Douyin is refusing the app's requests" just because the Douyin page had only opened.
- When a downloaded video's file is deleted, the Douyin Browser's bar offers Download Video again instead of still saying Downloaded.
- Signing out and exporting subtitles now say they are working instead of standing still.

## 0.3.40 (2026-12-28)

- Bộ biểu tượng mới, nét tròn, cùng cỡ và cùng độ đậm ở mọi màn hình, kể cả trên thanh của Trình duyệt Douyin.
- Cả app được căn lại: thanh công cụ, thẻ đầu trang, bộ lọc, danh sách và ảnh bìa thẳng cùng một lề ở mọi cỡ cửa sổ, trên Mac và Windows.
- Chữ không còn bị cắt ở ô dán link, dòng thông tin dưới ảnh bìa, lý do tải lỗi và thanh bên khi thu hẹp.
- Khung Chi tiết là một tấm nổi như thanh bên. Thanh cuộn và ô chọn giống nhau trên Mac và Windows.
- Kéo nhanh Lịch sử tải dạng danh sách không còn làm cả cửa sổ trượt lên.
- Nút Huỷ tải và nút Tải bài còn thiếu giữ nguyên màu khi rê chuột, nên chữ trên nút luôn rõ. Nút sẫm lại khi bấm.
- Lịch sử tải và danh sách dài mở nhanh hơn. Khung Chi tiết trượt nhẹ khi mở.
- Số lượng luôn viết theo ngôn ngữ của app, như 5.400 trong tiếng Việt.
- Khi trình phát hoặc một bảng đang mở, phím Tab ở lại bên trong; đóng lại thì về đúng chỗ cũ. Các nút nhỏ dễ bấm trúng hơn.
- Lịch sử tải và Bộ nhớ báo rõ khi đang đọc, hoặc khi macOS đang chờ bạn cho phép đọc thư mục tải, thay vì để trang trống.
- Thanh chọn bài luôn nằm sát đáy cửa sổ, kể cả khi danh sách chỉ có vài bài.

- New rounded icons, all of one size and weight on every screen, the Douyin Browser's bar included.
- The whole app is realigned: the toolbar, header cards, filters, lists and covers share the same margins at every window size, on Mac and Windows.
- Text is no longer cut short in the link field, under covers, in the reason a download failed, or in a narrow sidebar.
- Details is now a floating panel like the sidebar. Scroll bars and menus look the same on Mac and Windows.
- Scrolling the download history as a list no longer pushes the whole window up.
- Cancel Download and Download Missing keep their colour under the pointer, so their text stays readable. Buttons darken when pressed.
- The download history and long lists open faster. Details slides in as it opens.
- Counts always follow the app's language, like 5,400 in English.
- While the player or a dialog is open, Tab stays inside it, and closing it returns you to where you were. Small buttons are easier to hit.
- Download History and Storage now say when they are still reading, or when macOS is waiting for you to allow access to the download folder, instead of staying blank.
- The selection bar always sits at the foot of the window, even under a short list.

## 0.3.39 (2026-12-27)

- Video rất dài giờ phát đủ tiếng trong app. Trước đây có video chỉ phát hình, dù file tải về vẫn có tiếng.
- App có bộ biểu tượng mới, nét đều và rõ hơn ở mọi màn hình, kể cả trên thanh của Trình duyệt Douyin.
- Nhãn trên thẻ bài và trong lịch sử tải không còn bị cắt chữ hay xuống dòng, ở cả ba kiểu xem.
- Nhãn "Đã xoá" của bài không còn trên máy giờ rõ chữ, chỉ ảnh bìa mờ đi.
- Biểu tượng tim và bình luận trên thẻ bài thẳng hàng với con số bên cạnh.

- Very long videos now play with their sound in the app. Until now some showed only the picture, though the downloaded file had its sound.
- The app has a new set of icons, with even lines that are easier to read on every screen, the Douyin Browser's bar included.
- Labels on post cards and in the download history are no longer cut short or broken over two lines, in all three views.
- The "Deleted" label of a post no longer on this computer is easy to read; only its cover is dimmed.
- The like and comment icons on post cards line up with their numbers.

## 0.3.38 (2026-12-27)

- Lướt mục đề xuất trong Trình duyệt Douyin, thanh phía trên giờ có đủ nút Tải, Tải thêm, Xem trong app và chép link cho đúng video đang hiện, và đổi theo khi bạn lướt sang video khác.
- Album mở đè lên một trang khác trong Trình duyệt Douyin giờ hiện đúng nút Tải album.
- Trong Trình duyệt Douyin, video bị đứng khi phát lại từ đầu giờ tự chạy tiếp sau khoảng một giây.
- Mở Trình duyệt Douyin thì video đang phát trong app tạm dừng, và bấm phát trong app thì video trong Trình duyệt Douyin tạm dừng, nên hai bên không còn phát chồng tiếng.
- Video dài hơn một tiếng hiện thời lượng theo giờ, như 1:02:05, trên thẻ bài, trong danh sách, khung Chi tiết và file xuất ra.

- While you scroll the recommended feed in the Douyin Browser, the bar now has its buttons (Download, Download More, Watch in App, Copy Link) for the video on screen, and they follow as you move to the next one.
- An album opened over another page in the Douyin Browser now shows Download Album.
- In the Douyin Browser, a video that gets stuck as it starts over now goes on by itself after about a second.
- Opening the Douyin Browser pauses the video playing in the app, and playing one in the app pauses the Douyin Browser, so their sound no longer overlaps.
- Videos longer than an hour show their length in hours, like 1:02:05, on cards, in lists, in Details and in exported files.

## 0.3.37 (2026-12-27)

- Khi tạm dừng tải, app nói đúng việc sẽ xảy ra: bấm Tiếp tục là tải nốt phần còn lại, không tải lại từ đầu.
- Mở lại một kênh đã lưu rồi bấm phát thì video chạy sớm hơn: các bài đã có trong danh sách nhận ngay link mới, không phải xin lại.
- Trong danh sách bài, số lượt thích trên thẻ luôn hiện đủ, không còn mất chữ cuối khi thẻ hẹp.

- When downloads are paused, the app now says what really happens: Resume carries on from where each post stopped, not from the beginning.
- In a channel you open again, videos start sooner: posts already in the list get their new links at once instead of asking for them when you press play.
- In lists of posts, the like count on a card always shows whole, no longer losing its last letter on a narrow card.

## 0.3.36 (2026-12-26)

- Trong Lịch sử tải, chữ ở các ô lọc không còn bị cắt khi cửa sổ hẹp.
- Ảnh bìa không tải được thì hiện biểu tượng của bài thay cho khung trống.

- In Download History, the filter menus no longer lose letters in a narrow window.
- A cover that can't be loaded shows an icon of the post instead of an empty frame.

## 0.3.35 (2026-12-26)

- Danh sách chọn chất lượng tải ghi luôn dung lượng ước tính cạnh từng mức, ví dụ "1080P · ~85 MB".
- Video đang phát không còn dừng hẳn khi trình phát tự lên mức chất lượng cao hơn. Mức mới không phát được thì trình phát quay lại mức cũ, đúng chỗ đang xem.
- Trên Windows, hình của video đang phát không còn đứng lại vài giây trong khi tiếng vẫn chạy.
- Trên Mac, video mở nhanh hơn: trình phát không còn bỏ qua nhầm những link đang dùng tốt.

- The download quality list shows about how large each choice is, such as "1080P · ~85 MB".
- A playing video no longer stops for good when the player moves up to a higher quality. If the new quality doesn't play, the player goes back to the one before it, at the same spot.
- On Windows, the picture of a playing video no longer stands still for a few seconds while the sound goes on.
- On a Mac, videos open faster: the player no longer skips links that work.

## 0.3.34 (2026-12-26)

- Trong Trình duyệt Douyin, nút Lùi không còn bị kẹt ở những trang tự chuyển sang trang khác.
- Đổi ngôn ngữ xong, dòng tóm tắt lượt tải trước ở trang Tải xuống cũng đổi theo.

- In the Douyin Browser, Back no longer gets stuck on pages that forward you to another page.
- After you change the language, the summary of the last run on the Downloads page changes too.

## 0.3.33 (2026-12-26)

- Thông báo của app hiện cả khi trình phát đang toàn màn hình.
- Đóng trình phát trong lúc video đang được chuyển vào Thùng rác thì trình phát không tự mở lại nữa.
- Trong Trình duyệt Douyin, bấm một nút nằm trong link chỉ làm đúng việc của nút, không mở luôn link đó.
- Ở cửa sổ nhỏ, số liệu dưới thẻ, các cột của kiểu xem danh sách và bộ lọc không còn bị cắt.

- The app's notices also show while the player is in full screen.
- Closing the player while a video is being moved to the Trash no longer makes the player open again.
- In the Douyin Browser, clicking a button inside a link only does what the button does and no longer opens the link too.
- In a small window, the figures under a card, the columns of the list view and the filters are no longer cut off.

## 0.3.32 (2026-12-25)

- Trang bạn đang xem không còn bị đứng một lúc khi app tải nhạc gốc ở phía sau.
- Trong cửa sổ Trình duyệt Douyin, nút Lùi và Tới mờ đi khi không còn trang nào để lùi hay tới.

- The page you are watching no longer freezes for a while when the app downloads original music in the background.
- In the Douyin Browser window, Back and Forward are dimmed when there is no page to go back or forward to.

## 0.3.31 (2026-12-25)

- Tải xong video, album, âm thanh, nhạc gốc, ảnh bìa hay phụ đề, app hiện thông báo có nút mở thư mục và chọn sẵn đúng file vừa lưu. Cửa sổ Trình duyệt Douyin cũng có thông báo này.
- Mọi loại tải đều có thanh tiến độ, ở thẻ bài, bảng Chi tiết, trình phát và cửa sổ Trình duyệt Douyin.
- Trên Mac, nút tai nghe trong cửa sổ Trình duyệt Douyin giúp nhạc và video phát tiếp khi cửa sổ của app khác che kín nó.

- When a video, album, audio, original music, cover or subtitle file is saved, a message offers a button that opens its folder with that very file selected. The Douyin Browser window shows it too.
- Every kind of download shows its progress, on the post's card, in Details, in the player and in the Douyin Browser window.
- On a Mac, the headphones button in the Douyin Browser window keeps music and video playing while another app's window covers it.

## 0.3.30 (2026-12-24)

- Danh sách bài đã thích hay đã lưu rất dài được đọc tiếp từ chỗ đã dừng khi bạn mở danh sách khác hoặc tắt app giữa chừng, thay vì đọc lại từ đầu.
- Trình đọc màn hình đọc dòng trạng thái của danh sách ổn định hơn khi app đang kiểm tra bài mới.

- A very long list of liked or saved posts goes on from where it stopped when you open another list or quit the app part-way, instead of starting over.
- Screen readers follow a list's status line more steadily while the app checks for new posts.

## 0.3.29 (2026-12-24)

- Mỗi bài tải riêng được từng thứ: video, âm thanh, nhạc gốc, phụ đề, phụ đề dịch hay ảnh bìa, từ nút "Tải thêm" trên thanh công cụ, trong trình phát và trên thanh chọn nhiều bài.
- Phụ đề tải được mà không cần tải video, theo đúng ngôn ngữ của video chứ không chỉ tiếng Trung. Phụ đề, âm thanh hay ảnh bìa tải trước vẫn giữ đúng tên khi tải video sau.
- Các mục trong thanh bên thu gọn được, và app nhớ mục nào đang thu gọn.
- Cài đặt chia thành các thẻ, có mục lục bên trái để nhảy nhanh tới từng phần.
- Tải ổn định hơn: video dài không còn bị dừng ở phút thứ 15, tải tiếp sau khi tạm dừng chỉ nối vào đúng file cũ, và lần thử lại nào đã tải thêm được dữ liệu thì không bị tính là lỗi.
- Máy được giữ thức khi đang tải (tắt được trong Cài đặt), và có thể chọn cho máy ngủ hoặc thoát app khi đã tải xong hết.
- Trình phát có nút chọn chất lượng, kèm chế độ Tự động. Đổi chất lượng giữa chừng vẫn xem tiếp đúng chỗ, và thanh thời gian cho thấy phần video đã tải tới đâu.
- Bấm tiêu đề hoặc nút ⌄ trong trình phát để đọc trọn chú thích của bài, giữ nguyên xuống dòng. Nền quanh video giờ là một lớp tối mờ, đứng yên.
- Danh sách bài đã thích và bộ sưu tập của tài khoản được lưu lại: lần sau mở ra ngay, rồi app tự kiểm tra bài mới ở nền. Lần đọc đầu tiên báo rõ đang đọc tới đâu. Mặc định xếp theo thứ tự bạn đã thêm.
- Nhẹ và nhanh hơn nhiều: danh sách hàng nghìn bài cuộn mượt, app dùng ít bộ nhớ và CPU hơn hẳn, và mở app không còn phải tải trang web.
- Các menu chọn trên thanh lọc không còn tràn dài khi cửa sổ hẹp.

- Each post can download one thing at a time: video, audio, original music, subtitles, translated subtitles or cover, from Download More on the toolbar, in the player and on the multi-select bar.
- Subtitles download without the video, in the video's own language rather than only Chinese. Subtitles, audio or a cover downloaded first keep the right name when the video comes later.
- Items in the sidebar can fold, and the app remembers which ones are folded.
- Settings is split into sections, with an index on the left to jump to each one.
- Steadier downloads: long videos no longer stop at the 15-minute mark, resuming after a pause only continues the same file, and a retry that brought more data no longer counts as a failure.
- The computer stays awake while downloading (you can turn this off in Settings), and you can choose to sleep the computer or quit the app once everything is downloaded.
- The player has a quality menu with an Auto mode. Changing quality mid-video keeps your place, and the seek bar shows how much of the video has loaded.
- Click the title or the ⌄ in the player to read the post's whole caption, line breaks kept. The backdrop around the video is now a still, dim layer.
- Your account's liked posts and collections are kept: they open at once next time, and the app checks for new posts in the background. The first read shows how far it has got. They are sorted by the order you added them by default.
- Much lighter and faster: lists of thousands of posts scroll smoothly, the app uses far less memory and CPU, and starting the app no longer loads a web page.
- The pickers on the filter bar no longer stretch wide when the window is narrow.

## 0.3.28 (2026-12-20)

- Thanh bên gọn hơn, không còn gì thu gọn hay xổ ra: các nhóm luôn mở, và bấm "Kênh đã lưu" là mở trang các kênh.
- Thẻ kênh ghi tổng số bài và tổng lượt thích của kênh thay cho giờ liệt kê, và dòng tiến độ có thêm dung lượng đã tải. Kênh lưu từ trước có lượt thích sau lần làm mới kế tiếp.

- A simpler sidebar where nothing folds: the groups always show, and Saved Channels opens the page of channels.
- Channel cards show the channel's post and like counts instead of when it was listed, and the progress line adds the space on disk. Channels saved earlier get their likes at their next refresh.

## 0.3.27 (2026-12-19)

- Phụ đề giờ mặc định nằm trong dải tối dưới hình. Dải cao hơn, chứa cả phụ đề lẫn thanh điều khiển, nên phụ đề không còn nhảy lên đè hình; câu dài thì chữ tự nhỏ lại cho vừa.
- Menu nút CC có thêm "Dịch lại": dịch lại phụ đề đã có bằng dịch vụ đang chọn trong Cài đặt, ví dụ sau khi chuyển sang Gemini. Chỉ mất vài giây, không phải chép lời lại.
- Cửa sổ Trình duyệt Douyin có nút "Xem trong app": khi video trên trang Douyin hay đứng hình, bấm để xem bằng trình phát của app.
- Hai nút lùi, tới trên thanh công cụ của cửa sổ chính ghép thành một cụm như ở cửa sổ Trình duyệt, kèm nút về Trang chủ.
- Trợ giúp › Có gì mới có nút "Xem tất cả các bản" để đọc lại mọi lần cập nhật.
- Nút tải trên thanh công cụ không còn lệch nhẹ khỏi vòng tiến độ.

- Subtitles now sit in the dark strip below the picture by default. The strip is taller and holds both the subtitles and the controls, so subtitles no longer jump up over the picture; a long line gets smaller text to fit.
- The CC button's menu has Translate Again: it translates existing subtitles again with the service chosen in Settings, for example after switching to Gemini. It takes a few seconds and doesn't transcribe the video again.
- The Douyin Browser window has a Watch in App button: when a video on the Douyin page keeps stalling, press it to watch in the app's own player.
- Back and Forward in the main window's toolbar are joined into one piece, as in the Browser window, with a Home button beside them.
- Help › What's New has a Show All Versions button to read every update again.
- The toolbar's download button no longer sits slightly off its progress ring.

## 0.3.26 (2026-12-19)

- Tiêu đề trang và hộp thoại dùng font mới (Bricolage Grotesque), đi kèm app nên máy nào cũng hiện giống nhau; chữ còn lại vẫn dùng font của máy.
- Thanh bên gọn hơn: các dòng thấp hơn một chút, nhóm Thư viện luôn mở, và một đường kẻ mảnh ngăn các nhóm.
- Cửa sổ Trình duyệt Douyin có nút về trang chủ, và hai nút lùi, tới ghép thành một cụm: nút lùi tròn và to, nút tới nhỏ nép bên cạnh.

- Page and dialog titles use a new font (Bricolage Grotesque), bundled with the app so every computer shows it the same; all other text keeps your system's font.
- A tidier sidebar: slightly shorter rows, the Library group always open, and a thin line between the groups.
- The Douyin Browser window has a Home button, and Back and Forward are joined into one piece: a large round Back button with a smaller Forward button beside it.

## 0.3.25 (2026-12-19)

- Google Dịch ít khi bắt chờ hơn: app dùng luân phiên ba đường dịch miễn phí của Google, đường này bị tạm chặn thì chuyển ngay sang đường khác, và gửi ít yêu cầu hơn cho cùng một phụ đề.

- Google Translate makes you wait much less often: the app takes turns on three free Google translation routes, moves on at once when one is briefly blocked, and sends fewer requests for the same subtitles.

## 0.3.24 (2026-12-19)

- Thanh bên và Cài đặt hiện tên tài khoản Douyin đang đăng nhập, thay cho chữ "Đã đăng nhập". Trong Cài đặt, mỗi tài khoản là một dòng cùng kiểu với nút "Đăng xuất".

- The sidebar and Settings show the name of the signed-in Douyin account instead of just "Signed in". In Settings, each account has the same kind of row with a "Sign Out" button.

## 0.3.23 (2026-12-19)

- Thanh bên gọn hơn: ô dung lượng và Cài đặt luôn ở đáy, không bị đẩy khuất khi danh sách dài; số kênh đã lưu hiện rõ trong một ô nhỏ, kể cả khi danh sách đang mở; thẻ "Đang xem trên Douyin" nằm ngay dưới Trình duyệt Douyin; Thêm kênh nằm ngay sau nhóm cuối.
- Video đứng hình giữa chừng được xử lý tự động: trong trình phát của app, video chờ dữ liệu quá 8 giây thì chuyển sang link khác và phát tiếp đúng chỗ; trong cửa sổ Trình duyệt Douyin, video đứng yên vài giây thì được tua nhích để chạy lại.
- Thông báo nhanh (như "Bạn đang dùng bản mới nhất") to và rõ hơn, hiện ở giữa phía trên nội dung, có dấu màu cho thành công hay lỗi.

- A tidier sidebar: storage and Settings stay at the bottom instead of being pushed out of view by long lists; the number of saved channels shows clearly in a small capsule, also while the list is open; "Viewing on Douyin" sits right under Douyin Browser; Add Channel follows the last group.
- Videos that freeze midway recover by themselves: in the app's player, a video waiting for data for more than 8 seconds moves to another link and carries on from the same moment; in the Douyin browser window, a video standing still for a few seconds is nudged to play again.
- Short notices (such as "You're using the latest version") are larger and clearer, shown centred above the content, with a coloured mark for success or failure.

## 0.3.22 (2026-12-19)

- Phụ đề tạo bằng Whisper không còn những dòng rất dài che nửa khung hình: lời nói liền mạch được cắt thành dòng ngắn, mỗi dòng hiện đúng lúc câu đó được nói. Bản dịch cũng ngắn theo. Phụ đề đã tạo trước đây giữ nguyên; chọn video rồi bấm Tạo phụ đề để làm lại với dòng ngắn.

- Subtitles made with Whisper no longer have very long lines covering half the picture: continuous speech is cut into short lines, each shown when it is spoken. Translations are short too. Subtitles made earlier stay as they are; select the videos and click Create Subtitles to remake them with short lines.

## 0.3.21 (2026-12-19)

- Menu phụ đề (CC) có thêm Vị trí "Dải tối dưới hình": phụ đề nằm trong một dải tối riêng dưới video, video nhỏ lại một chút, nên phụ đề không bao giờ đè lên chữ có sẵn trong video. Dải chỉ hiện khi đang bật phụ đề.
- Khi Google Dịch tạm từ chối giữa lúc dịch phụ đề trong trình phát, app báo khi nào thử lại được thay vì quay mãi ở "Đang dịch".

- The subtitle (CC) menu's Position has "Dark Strip Below Video": subtitles sit in a dark strip of their own under the video, which shrinks a little, so they never cover text already in the video. The strip shows only while subtitles are on.
- When Google Translate starts refusing partway through translating subtitles in the player, the app says when to try again instead of spinning on "Translating".

## 0.3.20 (2026-12-19)

- Thanh bên mới dạng tấm nổi, dòng đang chọn nổi lên rõ hơn. Kéo mép phải của thanh bên để đổi độ rộng (bấm đúp để về như cũ); app nhớ độ rộng đã chọn. Ô dán link luôn nằm ở đầu khi cuộn.
- Tình trạng đăng nhập nằm ngay ở tiêu đề nhóm Douyin, nên không còn lẫn với trang khác; khi chưa đăng nhập, nhóm có dòng Đăng nhập Douyin ngay dưới trình duyệt.
- Trong trình phát, video chưa tải có nút "Tải + phụ đề": app tải video rồi tạo phụ đề theo ngôn ngữ trong Cài đặt, và phụ đề hiện ngay trong trình phát khi xong, không phải mở lại.
- Menu phụ đề (CC) có thêm Vị trí: Dưới / Trên, để phụ đề không đè lên chữ có sẵn trong video. App nhớ lựa chọn này.
- Bản dịch bằng Gemini hoặc OpenAI được giữ lại như bản dịch của Google, nên tạo lại phụ đề cho cùng video không phải dịch lại.
- Trang Bộ nhớ ghi "Bài nặng nhất" khi chỉ có một bài.

- A new sidebar: a floating panel where the selected row stands out more. Drag its right edge to change its width (double-click to reset); the app remembers the width. The link box stays at the top as you scroll.
- Whether you're signed in now shows in the Douyin group's title, so it can't be mistaken for another site; signed out, the group offers Sign In to Douyin right under its browser.
- In the player, a video you haven't downloaded has "Download + Subtitles": the app downloads it, makes subtitles in the languages set in Settings, and shows them in the player as soon as they're ready, without reopening it.
- The subtitles (CC) menu has Position: Bottom / Top, so subtitles don't cover text already in the video. The app remembers the choice.
- Translations made with Gemini or OpenAI are kept like Google's, so making subtitles again for the same video doesn't translate it again.
- The Storage page says "Largest Post" when there is only one.

## 0.3.19 (2026-12-19)

- Trình phát mới: video và ảnh chiếm trọn cửa sổ, bài dọc hoặc vuông có nền màu mờ theo khung hình. Các nút phát, tua, âm lượng, lặp, phần, trang album, phụ đề và toàn màn hình nằm trong một thanh nổi, tự ẩn khi đang xem. Toàn màn hình giữ nguyên khi chuyển sang bài khác.
- Trang Bộ nhớ mới: bấm thẻ dung lượng ở thanh bên để xem tổng dung lượng, phần ổ đĩa còn trống, các kênh xếp theo dung lượng và 20 bài nặng nhất. Có thể chuyển thư mục của một kênh, hoặc tất cả, vào Thùng rác sau một bước xác nhận ghi rõ số bài và dung lượng; Lịch sử vẫn giữ các bài đó để tải lại, và kênh đã lưu vẫn còn.
- Chất lượng video Douyin có thêm các mức 1080P, 720P và 540P bên cạnh Cao nhất: app lấy bản cao nhất tới mức đã chọn, bài không có mức đó thì lấy mức gần nhất. Mức Tiết kiệm cũ được chuyển thành 1080P.
- Khi trình phát đang mở, nút đóng của cửa sổ (nút đỏ trên Mac, nút X trên Windows) chỉ đóng trình phát và quay về danh sách, giống nút đóng của trình phát.
- Nút "Tải + phụ đề" trong cửa sổ duyệt cho chọn ngôn ngữ phụ đề muốn giữ; phụ đề gốc được ưu tiên hơn bản dịch máy.
- Bài đã xoá trong Lịch sử có nút Tải lại dùng được ngay, hiện trạng thái Chờ tải / Đang tải… trong lúc tải; các thao tác nhiều bài chuyển sang thanh chọn nổi giống trang kênh.
- Mục Tải xuống ở thanh bên hiện một nhãn xanh có mũi tên và số bài đã xong trong lúc đang tải; trong Tải gần đây, bài đã bị xoá khỏi máy ghi rõ "Đã xoá" thay vì chỉ làm xám ảnh. Nút "Xoá danh sách" làm trống mục Tải gần đây mà không động tới file hay Lịch sử tải.
- Video có nhiều phần phát được lần lượt từng phần đã tải, kèm phụ đề riêng của mỗi phần.
- Sửa lỗi: nút ▶ trong Lịch sử đôi khi mở nhầm bài khác; bấm đúp nút phát làm trình phát đóng ngay; dán link khi đang có chữ tìm kiếm cũ làm bài vừa dán bị ẩn; chọn Dán trong menu Sửa không mở link; nút "Tạo phụ đề" không hiện sau khi tải trong trình phát; nhãn "Lỗi phụ đề" cũ còn sau khi tải lại; bấm Phát khi video đã chạy hết không phát lại từ đầu.
- Trên Windows: bấm đúp vào nút trên thẻ không còn mở thêm trình phát của hệ thống, các nút trên thanh công cụ bấm được ổn định, trình phát toàn màn hình che cả thanh menu, và Dừng tạo phụ đề có tác dụng ngay.
- Trên Mac: thanh bên không còn cuộn xuống dưới các nút đỏ, vàng, xanh của cửa sổ.

- A new player: the video or photos fill the window, with a soft glow of the frame beside portrait and square posts. Play, seek, volume, loop, parts, album pages, subtitles and full screen sit in a floating strip that hides while you watch. Full screen stays on as you move between posts.
- A new Storage page: click the storage card in the sidebar to see the total, how full the disk is, channels by size and the 20 largest posts. Move one channel's folder, or all of them, to the Trash after a confirmation that gives the count and size; History keeps those posts so you can download them again, and saved channels stay.
- Douyin video quality now offers 1080P, 720P and 540P besides Highest: the app takes the best version up to the level chosen, or the nearest one when a post has none. The old Saver choice becomes 1080P.
- While the player is open, the window's close button (the red one on the Mac, X on Windows) closes just the player and takes you back to the list, like the player's own close button.
- "Download + Subtitles" in the browse window asks which subtitle languages to keep, and prefers the original tracks over machine translation.
- Deleted posts in History have a working Download Again button that shows Waiting / Downloading… while it runs; actions on several posts move to the same floating selection bar the channel pages use.
- While downloads run, Downloads in the sidebar shows a blue badge with an arrow and how many are done; in Recent downloads, a post deleted from your computer says "Deleted" instead of only greying its cover. "Clear List" empties Recent Downloads without touching the files or Download History.
- A video in several parts plays each downloaded part in turn, each with its own subtitles.
- Fixed: ▶ in History sometimes opened a different post; double-clicking play closed the player at once; pasting a link while an old search was typed hid the pasted post; Paste in the Edit menu didn't open a link; "Create Subtitles" didn't appear after downloading from the player; an old "Subtitles failed" label stayed after downloading again; pressing Play at the end of a video didn't start it again.
- On Windows: double-clicking a card's button no longer also opens the system player, toolbar buttons respond reliably, the full-screen player covers the menu bar, and Stop Creating Subtitles takes effect at once.
- On the Mac: the sidebar no longer scrolls under the window's red, yellow and green buttons.

## 0.3.18 (2026-12-18)

- Thêm dòng Trang chủ ở đầu thanh bên và trong menu Đi (⇧⌘H, trên Windows là Alt+Home), để quay về trang chủ từ bất kỳ đâu.
- Thanh bên sắp xếp rõ ràng hơn: kênh đã lưu nằm trong nhóm Douyin, dưới dòng Kênh. Bấm Kênh để xem mọi kênh dạng thẻ; mũi tên ở cuối dòng và ở mỗi tiêu đề nhóm thu gọn hoặc mở ra, app nhớ lựa chọn này.
- Bấm chuột phải vào một kênh đã lưu (thẻ kênh hoặc dòng kênh ở thanh bên) để mở menu: mở kênh, kiểm tra bài mới, tải các bài còn thiếu, hiện thư mục của kênh, sao chép link kênh, mở kênh trên trang gốc, hoặc bỏ kênh.
- Trên Windows, nút Mở giờ mở được video bằng trình phát mặc định, và các chữ trong app dùng đúng tên của Windows, như File Explorer.
- Sửa lỗi: sau khi chuyển một bài của kênh vào Thùng rác, thẻ bài đó biến mất khỏi lưới thay vì hiện lại là bài chưa tải.

- A Home row at the top of the sidebar and in the Go menu (⇧⌘H, Alt+Home on Windows) brings you back to the home screen from anywhere.
- A clearer sidebar: saved channels sit inside the Douyin group, under a Channels row. Click Channels to see them all as cards; the arrow at the end of that row and of each group title folds it away or opens it, and the app remembers your choice.
- Right-click a saved channel (its card or its row in the sidebar) for a menu: open it, check for new posts, download the missing ones, show its folder, copy its link, open it on its site, or remove it.
- On Windows, the Open button now plays the video in your default player, and the app uses Windows' own names: File Explorer, the Recycle Bin, "on this computer".
- Fixed: after moving a channel's post to the Trash, its card vanished from the grid instead of showing again as not downloaded.

## 0.3.17 (2026-12-18)

- Tải riêng âm thanh của video thành file .m4a, giữ nguyên chất lượng: bấm chuột phải vào bài chọn Tải âm thanh, hoặc chọn nhiều bài rồi bấm Tải âm thanh. Tải âm thanh không tính là đã tải video.
- Nhóm Douyin có thêm Bài đã lưu (★) và Xem sau của tài khoản; mỗi bài được tải vào thư mục kênh của tác giả, như Bài đã thích.
- Thanh menu đầy đủ hơn: menu Đi tới từng trang, Tải âm thanh, Mở thư mục tải, tạm dừng và tiếp tục tải, ba kiểu xem (⌘1–3), Có gì mới; mục nào lúc đó chưa dùng được thì mờ đi. Trên Windows menu sắp theo kiểu Windows.
- Kênh hàng nghìn bài mở và liệt kê mượt hơn hẳn, cửa sổ không còn đứng hình.
- Trình duyệt Douyin mở video nhanh hơn: bài mở từ app hay dán vào ô địa chỉ không còn tải lại cả trang; đóng cửa sổ rồi mở lại trong 10 phút thì hiện ngay; lúc chờ tải trang có nền tối thay cho màn trắng.
- Danh sách kênh hiện ngay khi mở app, kể cả khi macOS còn đang hỏi quyền đọc thư mục tải.
- Xem video chưa tải của kênh đã lưu không còn báo "Douyin không phát được": khi link cũ hết hạn, app tự lấy link mới.
- Thanh bên khi có nhiều kênh: chỉ danh sách kênh cuộn, từ 8 kênh có ô lọc kênh, các nhóm thu gọn được, nút Thêm kênh luôn nằm ngay dưới danh sách.
- Khung chi tiết có biểu tượng cho ngày đăng, lượt thích, bình luận và thời lượng.
- Liệt kê bài nhanh hơn: mỗi trang lấy 20 bài thay vì 18 và chờ giữa các trang 0,1–1 giây thay vì 1–2 giây; Douyin báo gọi quá nhanh thì app tự chờ rồi hỏi lại trước khi dừng.
- Mở lại kênh đã lưu thì bài hiện ngay, không phải chờ liệt kê lại từ đầu; app tự kiểm tra bài mới ở nền và thêm lên đầu.
- Đang xem toàn màn hình, bấm ↑ hoặc ↓ đổi sang video khác mà không thoát toàn màn hình.
- Thẻ bài đã tải xong trong Tải xuống có nút phát ở giữa ảnh bìa, như thẻ trong trang kênh.
- Phần đầu trang kênh: chữ nằm dưới thanh tiến độ, đường dẫn thư mục lưu hiện đủ và "Đổi…" xuống dòng riêng.
- Menu link đã dán gần đây có mục xoá danh sách.
- Thanh bên có nhóm Douyin riêng: Trình duyệt Douyin (tên mới của Duyệt Douyin) và các danh sách của tài khoản; Thư viện chỉ còn những gì đã có trên máy.

- Save only the sound of videos as .m4a files, at their original quality: right-click a post and choose Download Audio, or select several and click Download Audio. Saving the sound does not count as downloading the video.
- The Douyin group adds the account's Saved Posts (★) and Watch Later; each post goes into its author's channel folder, as Liked Posts do.
- A fuller menu bar: a Go menu to every page, Download Audio, Open Download Folder, pause and resume downloads, the three views (⌘1–3) and What's New; items that cannot act right now are greyed out. On Windows the menus follow Windows conventions.
- Channels of thousands of posts open and list far more smoothly, without freezing the window.
- The Douyin browser opens videos faster: a post opened from the app or pasted into the address field no longer reloads the whole page; closing the window and opening it again within 10 minutes shows it at once; while a page loads it shows a dark background instead of white.
- The channel list shows as soon as the app opens, even while macOS is still asking for access to the download folder.
- Watching a not yet downloaded video of a saved channel no longer says Douyin cannot play it: when its old link has expired, the app fetches a fresh one.
- The sidebar with many channels: only the channel list scrolls, a filter appears from 8 channels, groups fold, and Add Channel always sits right under the list.
- The details panel shows icons for the post date, likes, comments and duration.
- Faster listing: 20 posts a page instead of 18, and 0.1–1 seconds between pages instead of 1–2; when Douyin says the requests come too fast, the app waits and asks again before stopping.
- A saved channel opens at once with its posts instead of being listed again from the start; the app checks for new posts in the background and adds them on top.
- In full screen, ↑ or ↓ moves to another video without leaving full screen.
- A finished download's card in Downloads plays from a button in the middle of its cover, as channel cards do.
- Channel header: the words sit under each progress bar, the save folder shows in full, and "Change…" has its own line.
- The recent links menu can clear the list.
- The sidebar has its own Douyin group: the Douyin Browser (formerly Browse Douyin) and the account's lists; Library keeps only what is on this computer.

## 0.3.15 (2026-12-17)

- Tải nhanh hơn: trước khi tải một video, app thử cùng lúc mọi máy chủ Douyin đưa và tải từ máy chủ nhanh nhất, nhớ máy chủ nhanh trong 10 phút; máy chủ chậm lại giữa chừng thì sau 8 giây (trước là 15 giây) app chuyển sang máy chủ khác.
- Tải nhiều bài cùng lúc nhanh hơn khoảng 25%: mỗi file có kết nối riêng tới máy chủ thay vì chia chung một kết nối.

- Faster downloads: before a video downloads, the app tries every server Douyin offers at once and downloads from the fastest, remembering fast servers for 10 minutes; a server that slows down midway is left after 8 seconds (was 15).
- Several posts downloading at once go about 25% faster: each file gets its own connection to the server instead of sharing one.

## 0.3.14 (2026-12-17)

- Cửa sổ Duyệt Douyin bỏ lớp hình mờ Douyin vẽ hai bên video dọc; hai bên giờ là nền đen.
- Mỗi lần mở app, việc đầu tiên app làm là kiểm tra bản mới; có bản mới thì hỏi bạn có cập nhật không.
- Cửa sổ chính mở ở cỡ 1440×810, giữa màn hình.

- The Browse Douyin window drops the blurred copy Douyin paints on both sides of a portrait video; the sides are now plain black.
- Each time the app opens, the first thing it does is look for a new version, and asks you if there is one.
- The main window opens at 1440×810 in the middle of the screen.

## 0.3.13 (2026-12-17)

- Cửa sổ Duyệt Douyin mở ở cỡ 1440×900 giữa màn hình, và nhớ cỡ, vị trí bạn để lần trước.
- Các trang Tải xuống, Lịch sử tải và Bài đã thích dùng chung khung với trang kênh: khung đầu trang có màu riêng, hàng tab và bộ lọc giống nhau, nội dung trải hết chiều ngang.
- Bài đã thích mở theo thứ tự mới thích gần đây, chia nhóm theo tháng app thấy bài lần đầu.

- The Browse Douyin window opens at 1440×900 in the middle of the screen, and remembers the size and place you left it at.
- Downloads, Download History and Liked Posts share the channel page's frame: a tinted header, the same tabs and filters, and full-width content.
- Liked Posts open in the order you liked them, grouped by the month the app first saw each one.

## 0.3.12 (2026-12-17)

- Dịch phụ đề bằng Gemini hay OpenAI: AI tự sửa chữ nghe nhầm, không tự thêm "ạ, dạ, nhé"; dòng nào AI bỏ trống, để nguyên tiếng Trung hay tự viết thêm thì app dịch lại dòng đó bằng Google.

- Subtitle translation with Gemini or OpenAI: the AI quietly fixes misheard words, and a line the AI leaves empty, in Chinese or padded with its own text is translated again with Google.

## 0.3.11 (2026-12-17)

- Cửa sổ chính mở ở cỡ 1920×1080, giữa màn hình; màn hình nhỏ hơn thì cửa sổ vừa khít phần màn hình còn trống.

- The main window opens at 1920×1080 in the middle of the screen; on a smaller screen it fills the free part of the screen.

## 0.3.10 (2026-12-17)

- Cửa sổ Duyệt Douyin: hàng nút không còn có lúc bị trang Douyin che mất khi mở video; thanh trên tự xếp lại nếu chưa đúng chiều cao.

- Browse Douyin window: the button row no longer ends up hidden under the Douyin page when a video opens; the top bar lays itself out again if it is not the right height.

## 0.3.9 (2026-12-17)

- Trên Mac, khi macOS đang chờ bạn cho phép đọc thư mục tải (sau mỗi lần cập nhật), ô "Đã tải về máy" nói rõ và nhắc bấm Allow, thay vì để thanh bên trống không lý do.

- On a Mac, while macOS waits for permission to read the download folder (after each update), the Downloaded card says so and asks you to click Allow, instead of leaving the sidebar empty with no reason.

## 0.3.8 (2026-12-17)

- Cửa sổ Duyệt Douyin chỉ hiện hàng nút khi đang mở video hoặc kênh; ở các trang khác thanh trên gọn còn một hàng.
- Trên Windows, các nút Autoplay và Clear Screen trong trình phát của Douyin không còn chồng chữ lên nhau; chỉnh trang Douyin (nút Search, nhãn Clear Screen) giờ chạy cả trên Windows.
- Link đang dán dở trong ô địa chỉ không còn bị mất khi chuyển sang cửa sổ khác rồi quay lại.

- The Browse Douyin window shows its row of buttons only on a video or a channel; on other pages the top bar is a single row.
- On Windows, the Autoplay and Clear Screen toggles in Douyin's player no longer run into each other; the app's touches to the Douyin page (the Search button, the Clear Screen label) now apply on Windows too.
- A link being typed or pasted into the address field is no longer lost when switching to another window and back.

## 0.3.7 (2026-12-17)

- Lần đầu mở app, màn chào mừng hỏi luôn lưu video tải về ở thư mục nào, thay vì đợi tới lần tải đầu tiên.

- On first launch, the welcome screen asks where to save downloads, instead of waiting for the first download.

## 0.3.6 (2026-12-17)

- Cửa sổ Duyệt Douyin có ô địa chỉ: xem trang đang mở, bấm vào để chép link, hoặc dán một link Douyin rồi bấm Enter để mở. Link ngoài Douyin không mở.
- Thanh trên cửa sổ Duyệt Douyin chia hai hàng, ô địa chỉ ở trên, các nút ở dưới, nên không còn chen nhau ở cửa sổ hẹp.
- Nút Search của Douyin gọn lại, chữ không còn dính sát mép nút.

- The Browse Douyin window has an address field: see the page shown, click to copy its link, or paste a Douyin link and press Return to open it. Links off Douyin do not open.
- The bar at the top of Browse Douyin has two rows, the address above and the buttons below, so they no longer crowd a narrow window.
- Douyin's Search button is tidier: its label no longer runs to the button's edge.

## 0.3.5 (2026-12-17)

- Không còn báo "Không kiểm tra được bản mới" trong lúc một phiên bản mới vừa ra cho Mac mà bản Windows chưa xong: app coi như chưa có bản mới và kiểm tra lại sau.

- No more "Couldn't check for updates" while a new version is out for Mac but not yet for Windows: the app treats it as no update yet and looks again later.

## 0.3.4 (2026-12-17)

- Windows: bộ cài mang icon của app, và sau khi cài hay cập nhật thì lối tắt trên màn hình nền hiện đúng icon mới thay vì icon cũ Windows còn giữ.
- Nhật ký ghi máy chủ và tốc độ tải của từng file, để tìm ra khi một máy chủ Douyin tải chậm.

- Windows: the installer carries the app's icon, and after an install or update the desktop shortcut shows the new icon instead of the old one Windows kept.
- The log notes each file's server and download speed, to find a slow Douyin server.

## 0.3.3 (2026-12-17)

- Xem trước bài chưa tải: máy chủ Douyin nào sau 6 giây chưa phát được thì app tự chuyển sang máy chủ khác; hết đường thì báo rõ thay vì quay vòng mãi.
- Trình xem có nút Lặp lại (phím L) ở cột nút bên phải: bật lên thì video tự phát lại khi hết, và app nhớ lựa chọn cho các lần xem sau.

- Previewing a post not downloaded yet: when a Douyin server has not started playing after 6 seconds, the app moves to another server, and says so plainly when none plays instead of spinning on.
- The player has a Replay button (L) in its side column: when it is on, videos start again when they end, and the app remembers the choice.

## 0.3.2 (2026-12-17)

- Kênh có trên 500 bài: trước khi lấy danh sách, app hỏi lấy bài trong 30 ngày, 6 tháng, 1 năm hay tất cả, để danh sách hiện nhanh và Douyin ít đòi xác minh. Muốn xem thêm thì bấm "Lấy các bài cũ hơn".
- Khi cập nhật, thanh tiến độ hiện ngay cạnh nút, kèm phần trăm và dung lượng đã tải.

- Channels with more than 500 posts: before listing, the app asks whether to go back 30 days, 6 months, 1 year or all the way, so the list shows quickly and Douyin asks you to verify less. Fetch Older Posts brings in the rest.
- While updating, a progress bar sits beside the buttons, with the percentage and size downloaded.

## 0.3.1 (2026-12-17)

- Lịch sử tải có nút "Kiểm tra còn trên Douyin": chọn bài rồi bấm, app hỏi Douyin từng bài và đánh dấu những bài đã bị gỡ (tác giả xoá, để riêng tư hoặc bị chặn). Các bài đó có thẻ lọc riêng "Đã gỡ khỏi Douyin"; file trên máy vẫn giữ nguyên.
- Bài đã xoá khỏi máy ghi rõ "Đã xoá khỏi máy".

- Download History can Check on Douyin: select posts and the app asks Douyin about each one, marking those taken down (deleted by their author, made private or blocked). They get their own Gone from Douyin tab; the files on this computer are kept.
- Posts deleted from this computer now say so plainly.

## 0.3.0 (2026-12-17)

- Mục mới "Bài đã thích" ở thanh bên: xem và tải các bài bạn đã thả tim trên Douyin. Mỗi bài được lưu vào thư mục kênh của tác giả, như khi tải từ trang kênh.
- Tải nhạc của bài: bấm chuột phải vào bài, chọn "Tải nhạc". Khung chi tiết ghi tên bài hát và ca sĩ; file xuất bảng bài đăng có thêm hai cột này.
- Tự kiểm tra bài mới (Cài đặt > Chạy nền): mỗi 6 giờ, 12 giờ hoặc mỗi ngày, app xem lần lượt các kênh đã lưu rồi báo một lần có bao nhiêu bài mới. Mặc định tắt.
- Đóng cửa sổ có thể thu app xuống thanh menu (khay hệ thống trên Windows): việc tải và kiểm tra bài mới vẫn chạy; mở lại app từ biểu tượng đó.

- New Liked Posts in the sidebar: see and download the posts you liked on Douyin. Each post is saved in its author's channel folder, as when downloading from the channel.
- Download a post's music: right-click a post and choose Download Music. Details show the song and artist, and exported post tables gain those two columns.
- Check for new posts on a schedule (Settings > In the Background): every 6 hours, 12 hours or every day, the app looks at each saved channel and tells you once how many posts are new. Off by default.
- Closing the window can keep the app in the menu bar (the notification area on Windows): downloads and checks for new posts go on; open the app again from its icon.

## 0.2.9 (2026-12-17)

- Tạm dừng hay thoát app khi đang tải không còn làm mất phần đã tải: lần sau tải lại bài đó, app tải tiếp từ chỗ đang dở. Phần dở dang được giữ 7 ngày.
- Kênh đổi tên thì thư mục của kênh trên máy cũng đổi theo, không tách thành hai thư mục.
- Rê chuột vào một kênh ở thanh bên để xem đã tải bao nhiêu bài và chiếm bao nhiêu dung lượng.
- Thẻ Lỗi ở màn Tải xuống gom bài theo lý do, mỗi nhóm có lời giải thích và nút xử lý: Thử lại, Mở Douyin hoặc Chọn thư mục khác.
- Chất lượng "Cao nhất" bỏ qua bản H.266 mà nhiều trình phát chưa mở được.

- Pausing or quitting during a download no longer throws away what has arrived: download the post again and it carries on where it stopped. Unfinished parts are kept for 7 days.
- When a channel changes its name, its folder on disk is renamed too instead of splitting in two.
- Hover over a channel in the sidebar to see how many of its posts are downloaded and how much space they take.
- The Failed tab of Downloads groups posts by cause, each group with an explanation and the action that helps: Try Again, Open Douyin or Choose Another Folder.
- Best quality skips H.266 versions, which many players cannot open yet.

## 0.2.8 (2026-12-16)

- Giao diện mới: thanh công cụ gọn một hàng; ô "Mọi loại" nằm cạnh "Mọi lúc" và cách sắp xếp.
- Khi chọn bài, một thanh nổi ở cuối màn Kênh cho Bỏ chọn, Tạo phụ đề và Tải các bài đã chọn.
- Khung chi tiết bên phải (⌘I, hoặc nút ⓘ trên thanh công cụ): ảnh bìa, chú thích đầy đủ, ngày đăng, lượt thích, bình luận, trạng thái trên máy và các nút Mở, Hiện trong Finder, Tải bài này.
- Thông tin kênh nằm trong một thẻ bo góc; thanh bên có thẻ dung lượng cho biết đã tải bao nhiêu và ổ đĩa còn trống bao nhiêu.

- A new look: a single-row toolbar, with All Types beside the date and sort menus.
- Chosen posts get a floating bar at the foot of the channel screen with Deselect, Make Subtitles and Download.
- A details pane on the right (⌘I, or the ⓘ button in the toolbar): the cover, the whole caption, date, likes, comments, how the post stands on this computer, and Open, Show in Finder and Download This Post.
- The channel's header is a rounded card, and the sidebar's storage card shows what the downloads take and how much space is left.

## 0.2.7 (2026-12-16)

- Bấm "Tải video này" trong cửa sổ Duyệt Douyin, nút đổi ngay thành "Đang chờ tải…" trong lúc app đọc link, rồi tô dần theo phần trăm khi tải.

- Clicking Download This Video in the Browse Douyin window now shows Waiting to Download… at once while the app reads the link, then fills with the percentage as it downloads.

## 0.2.6 (2026-12-16)

- Bấm chuột phải vào một bài trong mục Tải gần đây để phát, mở trong Finder, tạo phụ đề, mở trên Douyin, chép link hay chuyển vào Thùng rác.
- Menu mặc định của trình duyệt (Tải lại, Tự điền) không còn hiện khi bấm chuột phải trong app; ô nhập chữ vẫn có Cắt, Chép, Dán.

- Right-click a post under Recent Downloads to play it, show it in Finder, make subtitles, open it on Douyin, copy its link or move it to the Trash.
- The web view's own menu (Reload, AutoFill) no longer appears on a right click in the app; text fields keep Cut, Copy and Paste.

## 0.2.5 (2026-12-16)

- Khi một video mở đè lên trang (ví dụ bấm một bài trong mục Âm nhạc), cửa sổ Duyệt Douyin ẩn nút Lùi, Tới và Tải lại trang; bấm X trên video để quay lại trang đó.

- While a video is open over a page (say, a song opened from the Music section), the Browse Douyin window hides Back, Forward and Reload Page; close the video with its X to return to that page.

## 0.2.4 (2026-12-16)

- Khi bạn bấm vào cửa sổ Duyệt Douyin hoặc mở một video trong đó, video đang phát trong app tự dừng để hai tiếng không chồng lên nhau.
- Cửa sổ Duyệt Douyin nhẹ hơn: app không còn liên tục hỏi màu của trang trong lúc bạn cuộn và xem.
- Nút Kiểm tra bản mới hiện "Đang kiểm tra…" trong lúc chờ trả lời.

- Clicking the Browse Douyin window or opening a video in it pauses the video playing in the app, so the two never play over each other.
- The Browse Douyin window is lighter: the app no longer keeps asking the page for its color while you scroll and watch.
- The Check for Updates button shows "Checking…" while it waits for an answer.

## 0.2.3 (2026-12-16)

- Cửa sổ Duyệt Douyin có nút Lùi, Tới và Tải lại trang ở đầu hàng nút.

- The Browse Douyin window has Back, Forward and Reload Page buttons at the start of its bar.

## 0.2.2 (2026-12-16)

- Sửa lỗi xem thử một số video dài không có tiếng: app không còn chọn bản chỉ có hình của Douyin, khi xem thử lẫn khi tải về, và trình phát tự chuyển sang link khác nếu link đang phát không có tiếng.

- Fixed some long videos playing without sound in the preview: the app no longer picks Douyin's picture-only versions, for previews or downloads, and the player moves to another link when the one playing has no sound.

## 0.2.1 (2026-12-16)

- Trong lúc lấy danh sách bài của kênh, lưới hiện các thẻ chờ thay vì để trống, và thanh tiến độ chạy ngay từ đầu.

- While a channel's posts are being listed, the grid shows placeholder cards instead of staying blank, and the progress bar moves from the start.

## 0.2.0 (2026-12-16)

- App tự kiểm tra bản mới mỗi ngày một lần. Khi có bản mới, bạn xem được có gì thay đổi rồi bấm một nút để cập nhật. Cũng có thể tự kiểm tra trong menu Douyin Downloader hoặc trong Cài đặt.
- Lần đầu mở app sẽ hỏi bạn chọn ngôn ngữ và có muốn nhận thông báo không.
- App báo cho bạn khi tải xong hoặc làm xong phụ đề trong lúc bạn đang dùng app khác. Bật hoặc tắt trong Cài đặt › Thông báo.
- Tên thư mục và tên file gọn hơn: mỗi kênh một thư mục, mỗi video một file có ngày và tiêu đề ngắn, mỗi album một thư mục riêng. Các bài đã tải trước đây được tự đổi sang cách đặt tên mới.
- Cửa sổ Duyệt Douyin có thêm các nút Tải kênh này, Lưu kênh, Chép link video và Chép link kênh.
- Khi máy chủ của Douyin phát video quá chậm, app tự chuyển sang máy chủ khác và tải tiếp phần còn lại, không tải lại từ đầu.
- Dòng dung lượng ở cuối thanh bên đổi tên thành "Đã tải về máy", và báo bằng màu cam khi ổ đĩa sắp đầy.
- Nút đồng hồ trong ô dán link mở danh sách link đã dán gần đây, ghi rõ tên kênh hoặc tiêu đề video.
- Mở kênh nhanh hơn khi Douyin chậm trả lời, và đầu trang ghi "Đang mở kênh…" trong lúc chờ.
- Sửa lỗi trang Cài đặt tự cuộn khi đổi dịch vụ dịch, và bỏ nút Huỷ tải bị trùng ở màn Tải xuống.

- The app checks for a new version once a day. When there is one, you can see what changed and update with one click. You can also check from the Douyin Downloader menu or in Settings.
- On first launch, the app asks for your language and whether you want notifications.
- The app tells you when downloads or subtitles finish while you are using another app. Turn this on or off in Settings › Notifications.
- Simpler folder and file names: one folder per channel, one file per video with its date and a short title, and one folder per album. Posts you downloaded before are renamed to match.
- The Browse Douyin window has new buttons: Download This Channel, Save Channel, Copy Video Link and Copy Channel Link.
- When a Douyin server sends a video too slowly, the app switches to another server and downloads only the rest.
- The storage line at the bottom of the sidebar is now called "Downloaded", and turns orange when the disk is nearly full.
- The clock button in the link box lists the links you pasted lately, with the channel name or video title.
- Channels open faster when Douyin is slow to answer, and the header says "Opening Channel…" while you wait.
- Fixed Settings jumping when you change the translation service, and removed the duplicate Cancel button on the Downloads screen.
