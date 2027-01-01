# Fx Auto OTA Releases

Kho lưu trữ bản cài đặt công khai (OTA) cho **Fx Auto** (`com.fxauto.app`), trước đây là CarLauncher.

## Phiên bản hiện tại: `v1.0.30` (`versionCode: 10030`)

- **Tải APK trực tiếp**: [`dist/FxAuto-1.0.30.apk`](https://raw.githubusercontent.com/chuoinho/car-launcher-releases/main/dist/FxAuto-1.0.30.apk)
- **OTA Manifest**: [`dist/version.json`](https://raw.githubusercontent.com/chuoinho/car-launcher-releases/main/dist/version.json)
- **SHA-256 (APK)**: `69bbf51862df692a725353e5f07118f40e87c3ff52f74a3434b83c8973e000bf`
- **Chứng chỉ ký APK (SHA-256)**: `AD:A8:1F:91:3F:11:3A:56:E7:B3:4B:4F:7B:DB:45:33:FF:CA:68:47:24:5D:86:CD:E9:C9:78:68:66:6B:63:5B`

CarLauncher cũ (`com.car.launcher`, 1.0.23 trở về trước) là ứng dụng khác nên không cập nhật đè được: cài Fx Auto từ liên kết trên.

### Gói hiểu câu nói (tùy chọn)

[`dist/voice-model-1.zip`](https://raw.githubusercontent.com/chuoinho/car-launcher-releases/main/dist/voice-model-1.zip) do ứng dụng tự tải khi bạn bấm trong Cài đặt. Giữ nguyên tệp này khi đăng bản mới: app kiểm tra đúng cỡ và SHA-256. Nguồn và giấy phép: [`NOTICE`](dist/voice-model-1.NOTICE.txt).

### Thay đổi trong v1.0.30
- YouTube: trong ô ngang nhỏ, ứng dụng hiện dạng máy tính bảng, nên vuốt xuống thoát được toàn màn hình. YouTube dùng trên điện thoại vẫn như bình thường.
- Mới: Tự mở video YouTube toàn màn hình trên xe, mỗi video mới một lần. Mặc định bật, tắt ở trang Màn hình xe.
- Mất Wi-Fi của xe khi không bật VPN: app không còn báo nhầm là do VPN, và tự nối lại.

### Thay đổi trong v1.0.29
- Nối cáp ổn định hơn: rút cáp cắm lại nhanh không còn bị app làm đứt kết nối. Vừa khởi động lại điện thoại mà cắm vào xe ở nơi có Wi-Fi, app chuẩn bị xong mới chiếu, để rời Wi-Fi vẫn dùng được ứng dụng; riêng lần cắm đó có thể lên hình chậm hơn vài giây.
- Nối không dây bớt thời gian chờ, và nối lại ngay khi xe từ chối thay vì đợi 10 giây.
- Mới: Giữ ứng dụng khi bị gián đoạn. Mất kết nối ngắn hoặc dùng chế độ an toàn xong, ứng dụng trở lại đúng chỗ, không tải lại. Mặc định tắt, bật ở trang Màn hình xe.
- Chế độ an toàn: bật tắt khi đang nối cáp thì app báo trên xe rồi tự nối lại. Khi nối không dây, app tự trở lại sau khi bạn rời ứng dụng ngân hàng đã đánh dấu.
- Màn hình xe có thêm nút âm lượng và nút Đổi cách hiển thị cho từng ứng dụng. YouTube không còn kẹt trong khung dọc có hai dải đen.
- Nhạc tự phát lại sau cuộc gọi hoặc ra lệnh giọng nói. Cuộc gọi qua ứng dụng hiện trên xe nếu ứng dụng dùng kiểu thông báo cuộc gọi của Android.
- Bàn di trên điện thoại: chụm hai ngón để thu nhỏ bản đồ.

### Thay đổi trong v1.0.28
- Giao diện điện thoại làm lại: ít chữ, nhiều hình, trang chính cho biết ngay máy đã sẵn sàng lên xe chưa và cần bấm gì.
- Cắm cáp khi đang ở chế độ an toàn: app tự tắt chế độ này trước khi chiếu. Nếu xe không nhận điện thoại vì vậy, app ghi nhớ xe và không tự bật lại chế độ an toàn sau chuyến đi.
- Phát hiện khi đã nối mà xe không nhận hình, kèm hướng dẫn nối lại từng bước và trang tự kiểm tra.
- Nút Thử ngay kiểm tra cả hình lẫn chạm ngay trên điện thoại, không cần ra xe.

### Thay đổi trong v1.0.27
- Khi ứng dụng không mở được trên xe, app chỉ rõ cần bật gì trong Tùy chọn nhà phát triển và tự chạy lại sau khi bật.
- Xiaomi, OPPO: hướng dẫn bật công tắc cho phép chạm từ xe, tự xin lại quyền còn thiếu.
- Xe nhận điện thoại nhưng chưa trả lời: chờ tới 2 phút, tự đặt lại USB, báo khi cần rút cáp cắm lại.
- Không còn hỏi Tin cậy khi nối xe. Giữ sẵn hai chứng chỉ để dự phòng.

### Thay đổi trong v1.0.23
- **Sửa triệt để lỗi YouTube bị kẹt giao diện 1 cột khi mở Toàn màn hình hoặc màn hình lớn (`InProcessLauncher`, `CarDisplayServerImpl`, `CarDisplayServerSlotTest`)**:
  - Phân loại mức độ ưu tiên tiến trình (`ProcessState`: `NOT_RUNNING`, `IDLE_BACKGROUND`, `ACTIVE`) theo ngưỡng `IMPORTANCE_PERCEPTIBLE`; nhận diện tiến trình nền nhàn rỗi (`IMPORTANCE_CACHED`, `IMPORTANCE_SERVICE`, `IMPORTANCE_TOP_SLEEPING`, `IMPORTANCE_CANT_SAVE_STATE`) sinh ra từ màn hình điện thoại (`sw < 600dp`).
  - Chủ động reset tiến trình nền nhàn rỗi của `*.android.youtube` trước khi gắn/launch vào `VirtualDisplay` (trên cả `launchSlot` và `launchUriSlot`), đồng thời truyền `assumeCold` để bỏ qua race condition khi mồi cửa sổ tablet (`900×600dp`) cho khe phụ hẹp trước khi kéo Fullscreen thành Grid 2–3 cột.
  - Vẫn bảo toàn các phiên YouTube đang chạy tích cực trên khe xe hoặc đang phát nhạc nền / PiP (`importance <= IMPORTANCE_PERCEPTIBLE`) để không ngắt ngang âm thanh của người dùng.

### Thay đổi trong v1.0.22
- **Pipeline cảm ứng khe nhúng (`SlotTouchQueue`, `SlotTouchInput`, `SlotTouchTransform`, `CarDisplayServerImpl`, `Hidden`)**: bổ sung hàng đợi gửi FIFO trên luồng daemon tách khỏi Main Thread, gộp `ACTION_MOVE` giảm trễ Binder, loại bỏ `ACTION_DOWN` rơi vào viền đen letterbox/pillarbox, tự hủy gesture khi lệch kích thước surface tạm thời tránh kẹt cảm ứng và thu hẹp điều kiện tắt `CAP_INJECT`.
- **Quản lý màn hình & độ ổn định `:carapps` (`PhoneScreenPower`, `PhonePanel`, `PanelPowerRecovery`, `CarVirtualDevice`)**: tách logic tắt màn hình điện thoại an toàn kèm tự động phục hồi panel điều khiển khi rời xe/ngắt kết nối, đồng thời đồng bộ 20 ngôn ngữ cho module `:carapps`.
- **Gia cố vận hành & sửa 8 nhóm lỗi người dùng thực tế**: siết kiểm tra quyền cốt lõi trước khi chạy (`PhoneHomeTab`), sửa regex Unicode bắt cảnh báo camera tốc độ Vietmap (`SpeedAlertParser`), tối ưu thẻ thời tiết `FlowRow`, hardening `PhoneMute`, `PhoneLocationFeed`, `PhoneStatusBridge`, `CertificateStore` và kiểm chứng 6 kích thước màn hình DHU (`480p`, `720p`, `wide`, `1080p`, `ultrawide`, `portrait`).

### Thay đổi trong v1.0.21
- **Thanh Dock & Trạng thái kết nối (`CarShell`, `PhoneStatus`)**: tinh gọn thanh Dock (`DockMetrics`), gỡ `RailWidgets` thừa và bổ sung cảnh báo trực quan khi điện thoại mất kết nối Internet (`phone_status_no_internet` đồng bộ 20 ngôn ngữ).
- **Cảm ứng khe nhúng & Đầu xe (`SlotTouchInput`, `TouchGesture`, `TouchMapper`, `CarDisplayServerImpl`, `InProcessLauncher`)**: nâng cấp pipeline chạm và ánh xạ tọa độ/chuyển động trong khe (`SlotTouchTransform`), bổ sung unit test `SlotTouchInputTest`, `TouchGestureTest`, `SlotInputRoutingTest`, `SlotTouchTransformRuntimeTest`.
- **Giọng nói & Chia khe (`OfflineVoiceEngine`, `CarVoiceController`, `VoiceCommandParser`, `CarHomeTwoSlot`)**: cải tiến nhận diện giọng nói và xử lý lệnh, dọn code thừa và đồng bộ test.

### Thay đổi trong v1.0.19
- **Tùy chọn bố cục 2 / 3 thẻ & chống chia 3 oan trên màn hình nhỏ (`HomeGeometry`, `PhoneSettingsTab`)**:
  - Thêm mục **Bố cục thẻ màn xe** (`Tự động` / `2 thẻ` / `3 thẻ`, đồng bộ backup & 20 ngôn ngữ).
  - Nâng ngưỡng `Tự động` lên `widthDp >= 1400 && heightDp >= 540 && ratio >= 2.0` để các màn hình nhỏ hoặc đầu xe báo DPI thấp (`1280×480`, `1184×480dp`) giữ nguyên 2 thẻ to rõ.
- **Sửa lỗi lệch cảm ứng sau khi resize khe (`CarDisplayServerImpl`)**: đặt lại `SlotTouchTransform` về `1:1` ngay sau `virtualDisplay.resize(...)` và để `DisplayListener.onDisplayChanged` cập nhật lại sau khi `DisplayManagerService` hoàn tất resize, tránh cache nhầm kích thước cũ.

### Thay đổi trong v1.0.18
- **Hiển thị ứng dụng điện thoại ngay cả khi điện thoại đang khóa màn hình (`CarDisplayClient`)**: sửa lỗi khi người dùng lên xe mà điện thoại đang khóa màn hình (`keyguard locked`), `CarDisplayClient` truyền `null` thay vì `Surface` vào `attachSlot` và chặn `setSurface`, khiến màn hình xe chỉ hiện vỏ `CarLauncher` mà không hiện ứng dụng điện thoại. Vẫn giữ cơ chế không bật `SCREEN_DIM_WAKE_LOCK` trên màn khóa điện thoại khi chạy fallback `ownPowerGroup == false`.

### Thay đổi trong v1.0.17
- **Đa ngôn ngữ toàn diện (20 ngôn ngữ)**: hỗ trợ đầy đủ **Tiếng Việt, English, العربية, Čeština, Dansk, Deutsch, Español, Suomi, Français, Magyar, Italiano, Norsk bokmål, Nederlands, Polski, Português, Română, Русский, Svenska, Українська, 中文** trên toàn bộ giao diện điện thoại, màn hình xe, App Drawer, OTA, Voice, Thời tiết, Bong bóng tốc độ, Readiness Checks và Cài đặt (`413` chuỗi launcher + `838` chuỗi nền tảng).
- **Nút chọn Ngôn ngữ & Fallback tự động**: bổ sung mục **Ngôn ngữ / Language** trong tab Cài đặt (dùng `LocaleManager` Android 13+), mặc định theo **ngôn ngữ máy** và tự động chuyển về **Tiếng Anh (`English`)** nếu ngôn ngữ máy chưa nằm trong 20 ngôn ngữ hỗ trợ.
- **Loại bỏ hardcode ngôn ngữ**: chuyển toàn bộ chuỗi giao diện Kotlin sang `R.string.cl_*`, giữ nguyên regex bắt thông báo cảnh báo tốc độ Vietmap để hoạt động ổn định bất kể ngôn ngữ hiển thị.

### Thay đổi trong v1.0.16
- **Sửa triệt để cảm ứng app nhúng (`:carapps` & `CarSlotSurface`)**: đơn giản hóa đường truyền cảm ứng qua `oneway` Binder trực tiếp (bỏ hàng đợi `TouchQueue`), đồng bộ kích thước `1:1` với `VirtualDisplay`, tách launch app khỏi `slotOps` và tự làm mới `SlotTouchTransform` qua `DisplayListener` để hết chậm và lệch khi mới mở app.
- **Ngắt kết nối chủ động & dừng retry thừa**: sửa lỗi tự thử kết nối lại 5 lần khi ngắt xe / tắt Bluetooth / tắt Wi-Fi, đồng thời thêm nút **Ngắt kết nối / Dừng thử lại** ngay trên Trang chủ.

### Thay đổi trong v1.0.15
- **Kiến trúc v2 sạch và ổn định trên Android Auto**:
  - Tối ưu APK với R8/single-DEX (giảm từ ~92 MB xuống ~17.3 MB).
  - Ổn định giao diện 2-slot `SurfaceView`/`TextureView`, swap zero-IPC, sửa lỗi input/voice/share.
  - Xây lại CarApps display server cho Android 14–17, loại bỏ `AppFreezer`/`KeepAside`, sửa main-thread IO và `LocalAdb`/mDNS.
  - Gia cố `ProjectionService`/`ShellWifi`/`HeadUnitNetwork` + port 5 bản vá upstream AARE, tự phục hồi USB/Bluetooth.
  - Tối ưu pipeline Video/Audio/Focus và loại bỏ code thừa.

### Thay đổi trong v1.0.14
- **Tối ưu `:carapps` & nạp App tức thì**: bổ sung lazy icon cache, bỏ chờ ping 5s & bỏ restart `tcpip:5555`.
- **Chủ đề & Hiển thị**: hỗ trợ Sáng/Tối/Tự động theo hệ thống cho màn xe (không sửa hệ thống điện thoại), hỗ trợ thông báo chuẩn & backfill khi kết nối, sửa cảm ứng khe phụ và tự chỉnh layout 2/3 cột YouTube khi đổi Chia đôi <-> Toàn màn hình.

### Thay đổi trong v1.0.13
- Sửa trùng tên xe, chuẩn hóa tiếng Việt & UI điện thoại (Preview ngang, Dock, Cài đặt trực quan) và DHU (3 cột ultrawide `1920×720`, `SlotMiniBar` không cắt nút thu gọn, `InfoPanel` kèm đồng hồ & nút bật nhanh).

### Thay đổi trong v1.0.12
- Refactor toàn diện Waves 1–6 (Android 13+ SDK 33+, tách controller/UI/domain, bổ sung unit test) và thêm menu chọn kích thước màn hình trong `dhu.bat`.

### Thay đổi trong v1.0.11
- **Sửa triệt để lỗi `<-> Đổi chỗ` (`CarDisplayServerImpl` & `CarRuntime`)**:
  - Thêm khoảng trễ `130ms` (`SWAP_REBIND_GAP_MS`) sau khi detach cả hai surface rồi resize trước khi gắn lại vào `VirtualDisplay` đích, loại bỏ xung đột `BufferQueueProducer` khiến khung hình bị đen hoặc treo sau nhiều lần đảo khe.
  - Thêm khóa nguyên tử `swapInFlight` + chống dội `650ms` và fallback dọn sạch slot nếu một trong hai khe chưa gắn xong.
- **Sửa nút `C Tải lại` không có tác dụng (`reloadSlot`)**: force-stop toàn bộ task đang kẹt trong khe, detach/reattach lại surface (`bounceSlotSurface`) và mở lại với `FLAG_ACTIVITY_CLEAR_TASK`.
- **Sửa nút `<- Lùi` treo màn đen khi thoát root Activity (`backInSlot`)**: đồng bộ thứ tự bấm Back trên `slotOps`, sau `420ms` kiểm tra `getTopPackageSlot` — nếu khe trống hoàn toàn thì tự trả khe về giao diện chọn app (`EmptySlotPicker`) thay vì kẹt màn hình đen.
- **Khắc phục app tự reload khi đổi tỉ lệ / mở YouTube Dark Mode (`SlotBlackWatchdog`)**: không restart watchdog theo `surfaceVersion`, hạ ngưỡng pure-black xuống `luma <= 2` và kiểm tra `getTopPackageSlot` trước khi cho phép relaunch.
- **Ổn định bố cục `SlotMiniBar` & Drawer (`CarHomeTwoSlot`, `ScalableAppDrawer`)**: giữ cố định vị trí `Đổi chỗ` (làm mờ khi Fullscreen) và `70/30` (bấm khi Fullscreen sẽ thoát về split), tách `X Đóng` sau divider tránh bấm nhầm khi gõ đúp `Toàn màn`, ẩn nút focus rotary `[OpenInNew]` ở chế độ cảm ứng, thu gọn chip vừa khít cả ở chế độ `50/50` và mở rộng vùng bấm pill kéo mở lại (`104×30dp`).

### Thay đổi trong v1.0.10
- **Gỡ bỏ hoàn toàn cầu chì Safe Mode (`StartupGuard`)**: tắt vĩnh viễn cảnh báo và màn hình khóa khe trên cả điện thoại lẫn màn xe (`isSafeMode()` luôn trả `false` và tự xóa cờ cũ nếu từng bị kích hoạt).
- **Sửa lỗi lệch cảm ứng trên xe (`TouchMapper` & `:carapps`)**:
  - Nhận diện màn có margin báo tọa độ theo full codec frame (ví dụ `1024×600` trong `1280×720`, hoặc `1920×720` trong `1920×1080`) để map 1:1 thay vì vừa thu nhỏ vừa cộng dồn margin hai lần; tự chuyển chế độ tại runtime nếu phát hiện đầu xe gửi gốc `(0, 0)` hoặc scale toàn panel.
  - Sửa lỗi màn `1080p` chỉ mở luồng `720p` không margin bị hiểu nhầm thành visible-pixels gây lệch chạm 1.5x, và khử mô tả ADC ảo `4095×4095`.
  - Đồng bộ chính xác kích thước `TextureView` buffer 1:1 (bỏ ngưỡng trễ 16px) và thêm `SlotTouchTransform` để ánh xạ lại tọa độ khi app bị letterbox / xoay dọc trong `VirtualDisplay`.
- **Mở đúng app đã chọn trong khe (`Hidden.movePackageTasksToDisplay` + `launchSlot`)**: tự động di chuyển task của ứng dụng đang mở trên màn điện thoại (`display 0`) sang đúng `VirtualDisplay` đích khi chọn app trong launcher để không bị hiển thị nhầm app cũ.

### Thay đổi trong v1.0.9
- **Thanh Dock tự co giãn thông minh (`Adaptive Rail`)**: tự động thu nhỏ kích thước nút & khoảng đệm trên màn hình thấp/hẹp (`800×480`, `1024×600`, `1280×500`, `720p@220-240dpi`, dọc `480×853dp`) để **luôn hiển thị nút `Back` và `Gọi rảnh tay`**; thêm cử chỉ **vuốt 3 ngón** chỉnh nhanh âm lượng xe (`CarVolumeHud`) hoặc về Trang chủ.
- **Thanh điều khiển `SlotMiniBar` tự ẩn sau 4 giây & Bố cục 3 cột Ultrawide**: thay cụm nút nổi cố định bằng thanh mini trên đỉnh từng khe tự thu gọn thành vạch mảnh (`0%` che khuất YouTube/Maps), tích hợp **Lùi, Đổi app, Tải lại, Đổi chỗ, Tỷ lệ đang bật (`70/30` | `50/50`), Toàn màn hình, Đóng hẳn app**; mở đồng thời **Khe chính + Khe phụ + Cột Thông tin** trên màn Ultrawide (`1920×720+`).
- **Kho ứng dụng & Quản lý tiến trình trên xe**: hỗ trợ **tìm kiếm tiếng Việt không dấu** (`foldVietnameseSearch`), bảng **`Đang chạy / Đóng tất cả`**, phân biệt app trùng tên, ưu tiên gợi ý app Dẫn đường & Nhạc/Video và thiết kế lại tab **App trên xe** 3 trạng thái trên điện thoại (đồng bộ sao lưu `pinned_car_apps`).
- **Đồng bộ Ban đêm `VirtualDisplay` & Hoàn thiện vận hành**: đồng bộ `uimode night` vào khung ứng dụng nhúng theo đèn xe (tự khôi phục khi rời xe), không vô hiệu hóa `VirtualDevice` khi gặp app `FLAG_SECURE`, khóa focus hộp thoại Rotary/Touchpad, khôi phục âm thanh `PhoneMute`, bong bóng tốc độ kéo thả tự xóa biển cũ và đồng bộ ngôn ngữ `CarLauncher`.
