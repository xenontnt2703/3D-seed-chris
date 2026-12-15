# Christmas Seed 3D – Auto Music V23

Phiên bản tùy chỉnh từ project 3D Seed gốc.

## Chạy project

1. Giải nén thư mục `Christmas-Seed-3D`.
2. Mở thư mục bằng VS Code.
3. Chạy `index.html` bằng Live Server.
4. Cho phép trình duyệt sử dụng camera.
5. Có thể nhấn phím `0` đến `5` để thử từng trạng thái mà không cần camera.

## Điều khiển

- 0 ngón: hạt màu hồng tụ thành quả cầu.
- 1 ngón: câu chúc 1.
- 2 ngón: câu chúc 2.
- 3 ngón: câu chúc 3.
- 4 ngón: câu chúc 4.
- 5 ngón: ảnh bung rộng khắp màn hình, dừng một nhịp rồi hội tụ thành cây thông Noel.

## Hiệu ứng câu chúc

Tổng cộng 8.100 hạt. Khi hiển thị chữ, khoảng 46% hạt tạo nét chữ ở giữa màn hình, 54% còn lại được phân bố khắp khung hình thành lớp bụi sao nhỏ. Bảng màu ưu tiên hồng neon, hồng cánh sen và hồng phấn. Hạt thường được tăng kích thước lên 4.1, lõi sáng và quầng sáng rõ hơn; lớp bụi nền cũng sáng hơn để không bị chìm trên nền đen.

Có thể sửa trực tiếp bốn câu chúc trong bảng điều khiển.

## Hiệu ứng hạt

- Hạt bụi sao màu hồng có kích thước lớn hơn, lõi sáng rõ và quầng sáng rộng hơn.
- Hạt phụ trong cây thông dùng hồng neon sáng hơn, làm nổi viền tán cây mà không lấn ảnh seed.

## Thay ảnh trên cây thông

Tại mục `Ảnh ghép thành cây thông`, chọn nhiều ảnh JPG, PNG hoặc WEBP. Ảnh sẽ được tự động cắt vuông thành các seed ảnh. Nút `Khôi phục 10 ảnh mẫu` sẽ tải lại ảnh có sẵn trong project.

## V5 – ảnh seed rõ hơn

- Ảnh nguồn được xử lý sáng hơn, tăng nhẹ bão hòa và tương phản.
- Ảnh seed hiển thị lớn hơn khi bung và vẫn giữ kích thước đủ rõ sau khi hội tụ.
- Ảnh được phân bố trên bề mặt ngoài tán cây; hạt hồng phụ lấp đầy phần bên trong.

## Lưu ý

- Three.js và MediaPipe được tải từ CDN nên cần Internet.
- Camera hoạt động trên `localhost` hoặc HTTPS; nên chạy bằng Live Server thay vì mở file trực tiếp.


## Hiệu ứng hologram ảnh (V7)

- Ảnh được chuyển thành các thẻ vuông có viền neon cyan/hồng, scanline và lớp màu hologram nhẹ.
- 240 thẻ ảnh được xáo đều từ đỉnh xuống chân cây, tránh tình trạng ảnh dồn thành từng dải ngang.
- Các thẻ ảnh được ưu tiên hiển thị phía trước lớp bụi hồng; bụi hồng lấp đầy phần lõi cây.
- Đã bỏ thanh quét chạy ngang cây để khung hình gọn hơn; giữ viền neon, scanline mảnh bên trong từng ảnh và hiệu ứng nhấp sáng nhẹ khi cây đã hội tụ.
- Khi bung ảnh, thẻ ảnh phóng lớn hơn rồi thu về kích thước ổn định để dễ nhìn nội dung.


## V8 – cây thông tròn 360°

- Ảnh seed được đặt trên bề mặt nón tròn bằng tọa độ X/Z có bán kính gần bằng nhau, phủ đủ 360° quanh trục cây.
- Hạt hồng lấp phần lõi theo thể tích tròn, không còn làm cây bị bẹt về phía trước.
- Ảnh dùng depth test/depth write để lớp ảnh phía trước che hợp lý lớp phía sau; khi cây xoay, ảnh ở mặt sau lần lượt xuất hiện.
- Dây đèn và quả châu dùng cùng bán kính Z với thân cây để đồng bộ hình khối.
- Sau khi hội tụ, cây xoay chậm và đều để người xem thấy đủ các mặt.


## V9 – collage ảnh bung lớn và dày hơn

- Khi chuyển sang 5 ngón, 240 thẻ ảnh được xếp thành collage dạng lưới có jitter nhẹ, phủ gần toàn khung hình; thứ tự ảnh được xáo để các ảnh trộn đều thay vì nằm theo từng hàng của một file.
- Ảnh trong giai đoạn bung được phóng lớn theo chiều cao màn hình (tối đa 58 px), các ô gần nhau để dễ nhìn nội dung; hạt hồng phụ lùi ra phía sau collage.
- Giai đoạn bung và giữ ảnh được kéo dài nhẹ.
- Khi hội tụ, ảnh thu nhỏ về đúng `PHOTO_TILE_SIZE` hiện tại. Tọa độ cây thông, phân bố 360°, kích thước ảnh cuối và chuyển động xoay của cây được giữ nguyên như phiên bản V8.


## V10 – giữ màu ảnh gốc

- Bỏ bộ lọc tăng sáng, tăng bão hòa và tăng tương phản khỏi pixel ảnh.
- Bỏ lớp phủ màu cyan/hồng, scanline và nhiễu ngang trên nội dung ảnh.
- Hiệu ứng hologram chỉ còn ở khung neon và các góc HUD bên ngoài ảnh, không nhuộm màu chủ thể.
- Thiết lập đầu ra renderer theo sRGB và texture ảnh theo sRGB để giữ tông màu gần với file JPG/PNG/WEBP gốc.
- Ảnh không còn nhấp nháy độ trong suốt; độ sáng được giữ ổn định khi cây xoay.


## V11 – Christmas Photobooth

### Cử chỉ mới

- Xòe đồng thời hai bàn tay (mỗi bàn tay nhận diện ít nhất 4 ngón) để mở Photobooth Noel. Giữ cử chỉ khoảng 0,65 giây.
- Nếu cây thông chưa được tạo, project tự chạy trạng thái 5 ngón, chờ cây hội tụ rồi mới mở photobooth.
- Nhấn nút `✕` hoặc `Esc` để thoát; cây thông và các chế độ 0–5 vẫn được giữ nguyên.
- Có thể nhấn phím `B` để thử mở photobooth bằng bàn phím.

### Chụp ảnh

- Photobooth dùng ảnh chụp từ canvas Three.js hiện tại làm phông nền cây thông.
- MediaPipe Selfie Segmentation tách người khỏi nền camera rồi ghép người lên nền cây thông; nếu thư viện segmentation không tải được, chế độ dự phòng hiển thị camera trực tiếp trên nền cây.
- Nhấn `CHỤP BỘ 4 ẢNH`: mỗi tấm có đếm ngược 3 giây, tạo dáng 4 lần.
- Bốn ảnh được ghép thành một tấm collage 2×2 phong cách thiệp Noel, có tiêu đề, viền đỏ rượu vang, giấy kem, lá thông và tuyết trang trí.
- Nhấn `LƯU ẢNH PNG` để xuất ảnh; `CHỤP LẠI` để chụp bộ mới.

### Yêu cầu

- Cần Internet để tải Three.js, MediaPipe Hands và MediaPipe Selfie Segmentation.
- Nên chạy qua VS Code Live Server và cấp quyền camera.


## V12 – HD camera và nền Noel từ seed ảnh

- Tăng canvas Photobooth từ 640×480 lên 1280×960; thử lần lượt webcam 1280×960, 1280×720 rồi 640×480 tùy thiết bị hỗ trợ. Trạng thái hiển thị độ phân giải thực tế.
- Dùng cấu hình Selfie Segmentation phù hợp khung 4:3; tăng nhịp cập nhật composite khi phần cứng xử lý kịp. Nếu webcam trả 16:9, ảnh và mask được crop cùng tỷ lệ thay vì kéo méo.
- Nền cây thông được trang trí thêm bằng các seed ảnh có sẵn: ảnh mini dạng khung polaroid ở rìa, dây thông, quả mọng, bokeh hồng/vàng/cyan và tuyết. Vùng giữa vẫn để thoáng cho người chụp.
- Ảnh photostrip xuất PNG 2× (2400×3000) để nét hơn khi lưu/in.
- Giữ nguyên thao tác hai tay xòe, 4 lần đếm ngược, lưu PNG và toàn bộ chế độ cây thông 0–5 ngón.


## V13 – làm mượt tách nền photobooth

- Không blur ảnh camera; chỉ xử lý riêng segmentation mask để gương mặt, tóc và quần áo giữ chi tiết gốc.
- Mask được upscale ở độ phân giải trung gian 640×480, lọc confidence nền thấp, temporal smoothing rất nhẹ giữa frame và feather cạnh 2.2px trước khi ghép.
- Reset lịch sử mask khi vào/thoát photobooth để không kéo bóng từ phiên trước.
- Ưu tiên webcam 1920×1080, sau đó tự hạ về 1280×960, 1280×720 hoặc 640×480 tùy camera hỗ trợ.
- Nếu camera không hỗ trợ Full HD, tính năng vẫn hoạt động ở độ phân giải cao nhất được webcam cấp.

### Tinh chỉnh nếu cần

Trong `index.html`, có thể thay `blur(2.2px)` thành `blur(1.6px)` nếu muốn cạnh sắc hơn hoặc `blur(2.8px)` nếu muốn mềm hơn. `temporalWeight = 0.14` được giữ thấp để tránh bóng mờ khi người chụp đổi dáng nhanh.


## V14 – Natural Matte (giảm viền xanh quanh chủ thể)

- Thay feather rộng bằng matte tightening: confidence được ổn định rất nhẹ theo thời gian, sau đó co biên bằng min-filter hình chữ thập để loại lớp nền cũ quanh tóc/vai.
- Feather cạnh giảm còn 1.15px sau khi co mask; không làm mờ ảnh camera.
- Thêm khử màu nền ở pixel bán trong suốt: màu cạnh được kéo nhẹ về màu foreground chắc chắn gần đó, giúp giảm viền xanh/trắng từ phông phòng.
- Thêm bóng tiếp xúc tối rất nhẹ sau chủ thể để ghép lên nền Noel tự nhiên hơn, không tạo glow/outline sáng.
- Không thay đổi camera, cây thông, cử chỉ hai tay, bố cục photobooth, 4 lần chụp hoặc chất lượng PNG xuất ra.

### Ghi chú chất lượng

Matting từ webcam vẫn phụ thuộc model segmentation, độ sáng và độ tương phản tóc/áo với hậu cảnh. Nếu dùng nền xanh lá/xanh dương trơn với ánh sáng đều, mép tóc sẽ sạch hơn đáng kể; thuật toán không thể phục hồi hoàn hảo các sợi tóc đã bị model phân loại nhầm.


## V15 – AI Portrait Matte (thay pipeline tách nền cũ)

- Không dùng Selfie Segmentation của MediaPipe để cắt chủ thể trong ảnh cuối nữa. Live preview hiển thị camera trong khung Noel, tránh viền cutout kém tự nhiên.
- Khi chụp, ảnh camera được đưa qua `@imgly/background-removal` (model ISNet FP16 / ONNX Runtime Web) để tạo foreground PNG có alpha; sau đó ghép chủ thể lên ảnh nền cây thông và các seed Noel.
- Ảnh được xử lý tuần tự từng tấm trong bộ 4 ảnh. Tốc độ phụ thuộc CPU/GPU, webcam và trình duyệt.
- Lần đầu dùng cần tải model/ONNX assets từ CDN; model có thể tải hàng chục MB. Trình duyệt sẽ cache cho lần sau. Nếu CDN/model không tải được, project chuyển sang ảnh camera nằm trong khung Noel, không dùng mask MediaPipe cũ để tránh viền xanh.
- `@imgly/background-removal` được phân phối theo giấy phép AGPL-3.0; cần xem xét giấy phép nếu công khai hoặc phân phối project.


## V17 – camera live đồng bộ

- Khắc phục lỗi khung trắng: helper crop lấy đúng `videoWidth`/`videoHeight` cho luồng webcam, thay vì đọc `width`/`height` không tồn tại trên HTMLVideoElement.
- Khung camera tăng từ 34% lên 44% chiều ngang, vẫn chừa phần phải cho cây thông.
- Live preview, fallback và ảnh chụp dùng chung geometry khung.
- Cập nhật canvas từ video trước inference nhận diện tay để giảm trễ.
- Chờ frame webcam hợp lệ trước khi hiển thị live và trước khi bắt đầu chụp.


## V19 – căn camera đúng vào khung

- Sửa lỗi gốc trong `drawCameraCrop`: trước đây viền/đệm camera được vẽ tại vị trí `x, y`, nhưng ảnh webcam lại luôn được vẽ tại `(0, 0)`.
- Thêm tọa độ đích `destX, destY` cho hàm crop; live preview và fallback đều truyền đúng `x, y` của khung.
- Mirror được thực hiện sau khi dịch vào hệ tọa độ của khung, vì vậy ảnh lật gương vẫn nằm đúng trong viền.
- Ảnh chụp cuối vẫn dùng cùng tỷ lệ crop 4:3 và cùng vị trí khung với preview.
- Không thay đổi kích thước khung, cây thông, nền Noel hoặc các cử chỉ điều khiển.


## V19 – khung camera phong cách Noel

- Bỏ nhãn chữ “LIVE CAMERA” ở góc trên trái khỏi live preview và ảnh fallback/chụp cuối.
- Thay viền đơn giản bằng khung giấy kem, viền đỏ rượu vang và đường chỉ vàng champagne.
- Thêm dây lá thông, quả châu treo, nơ đỏ, nhánh holly và bông tuyết nhỏ ở phần viền.
- Không thay đổi tọa độ, kích thước hoặc phép crop camera; toàn bộ trang trí được vẽ bên ngoài vùng hình webcam để tránh lỗi lệch khung.


## V19 – khung camera Noel

- Bỏ nhãn “LIVE CAMERA” ở góc trên trái khỏi live preview và ảnh chụp fallback.
- Viền camera được trang trí bằng nền giấy kem, viền đỏ rượu vang, đường chỉ vàng champagne, dây lá thông, quả châu, nơ đỏ, nhánh holly và bông tuyết nhỏ.
- Phần trang trí chỉ nằm ở dải viền ngoài; không thay đổi tọa độ, kích thước hay phép crop vùng video nên không làm lệch khung camera.
- Live preview, fallback và ảnh chụp cuối đều dùng cùng hàm vẽ khung Noel.


## V20 – sửa camera bị biến mất sau khi trang trí khung

- Nguyên nhân V19: hàm `drawChristmasCameraFrame()` tô một hình chữ nhật giấy kem đặc lên toàn bộ khung sau khi video đã được vẽ, vì vậy nội dung webcam bị che khuất.
- V20 đổi phần nền khung thành một vòng viền rỗng bằng even-odd fill: chỉ tô phần giấy bên ngoài, giữ nguyên vùng giữa cho video.
- Tăng chiều cao dải giấy phía trên để dây lá thông, nơ và quả châu nằm gọn trong viền, không đè lên hình camera.
- Không thay đổi hàm crop, kích thước khung hoặc tọa độ webcam. Camera live preview và ảnh chụp tiếp tục dùng cùng geometry.


## V21 – nhạc nền Zing MP3

- Thêm mini player nổi ở góc dưới bên trái, có thể mở/thu nhỏ.
- Nhúng bài hát bằng trình phát chính thức của Zing MP3 với mã bài `S56JVdxxSrWM`; không tải/trích xuất file nhạc về project.
- Player chỉ được tải khi người dùng bấm nút `NHẠC NỀN GIÁNG SINH`, tránh tự phát ngoài ý muốn. Có thể cần bấm Play bên trong player do chính sách autoplay của trình duyệt.
- Có liên kết dự phòng để mở bài hát trên trang Zing MP3 nếu iframe không được tải hoặc bị chặn.
- Khi mở Photobooth, bảng mini player được ẩn để không che camera; iframe vẫn được giữ trong trang.


## V22 – phát nhạc từ file MP3 trong máy

- Đã bỏ trình phát nhúng Zing MP3; project phát nhạc trực tiếp bằng thẻ audio HTML5.
- Đặt file `DEM-GIANG-SINH-MUA-HA-ANH-TRAI-SAY-HI-buitruonglinh-BigDaddy-Phuc-Du-Do-Nam-Son.mp3` **cùng cấp với `index.html`** (ngay bên trong thư mục `Christmas-Seed-3D-V22`).
- Mở project bằng VS Code Live Server. Bấm nút `NHẠC NỀN GIÁNG SINH`; player sẽ thử phát nhạc. Có thể dùng thanh điều khiển để Play/Pause và chỉnh âm lượng.
- File MP3 không được nhúng trong ZIP này vì file nhạc chưa được tải lên cuộc trò chuyện; project đã cấu hình sẵn để nhận đúng tên file trên.


## V23 – tự phát nhạc khi mở trang

- Thẻ audio được cấu hình `autoplay`, `loop` và `preload="auto"`; JavaScript cũng gọi `play()` ngay khi trang khởi tạo/tải xong. Nhạc sẽ tự chạy ngay nếu trình duyệt cho phép autoplay có tiếng.
- Chrome, Edge, Safari và một số trình duyệt có thể chặn autoplay có tiếng nếu người dùng chưa tương tác với trang. Khi bị chặn, nút nhạc đổi thành `CHẠM ĐỂ BẬT NHẠC`; lần click/chạm/nhấn phím đầu tiên ở bất kỳ đâu trên trang sẽ tự bật nhạc, không cần mở bảng nhạc.
- Nhạc chạy lặp (`loop`) và âm lượng mặc định 62%. Có thể chỉnh trong thanh audio khi mở bảng nhạc.
- File MP3 vẫn phải nằm cạnh `index.html` và đúng tên: `DEM-GIANG-SINH-MUA-HA-ANH-TRAI-SAY-HI-buitruonglinh-BigDaddy-Phuc-Du-Do-Nam-Son.mp3`.
