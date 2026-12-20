# VIỆT NAM — Living Heritage (bản đã cập nhật)

Website tĩnh giới thiệu du lịch và di sản Việt Nam bằng tiếng Việt, tiếng Anh và tiếng Trung phồn thể.

## Chạy trực tiếp
1. Giải nén thư mục ZIP.
2. Mở `index.html` bằng Chrome, Edge hoặc Firefox.
3. Cần kết nối Internet để tải ảnh Wikimedia Commons, Google Fonts, Leaflet/OpenStreetMap và video YouTube.

## Đưa lên GitHub Pages
1. Đăng nhập GitHub và tạo repository mới, ví dụ `vietnam-heritage`.
2. Upload **toàn bộ nội dung trong thư mục này** (không chỉ file ZIP) lên nhánh `main`; giữ nguyên thư mục `assets`.
3. Mở **Settings → Pages**.
4. Ở **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/(root)`, rồi nhấn **Save**.
6. Chờ GitHub triển khai; địa chỉ thường có dạng `https://TEN-TAI-KHOAN.github.io/vietnam-heritage/`.

## Nội dung đã kiểm tra và cập nhật
- 9 di sản thế giới UNESCO tại Việt Nam: 6 văn hóa, 2 thiên nhiên, 1 hỗn hợp (theo UNESCO World Heritage Centre, hồ sơ quốc gia Việt Nam).
- 54 dân tộc được công nhận (Cổng thông tin Chính phủ Việt Nam).
- 17 thực hành/biểu đạt di sản văn hóa phi vật thể trên hồ sơ quốc gia UNESCO (UNESCO country profile).
- Bản đồ đánh dấu đủ 9 tài sản di sản thế giới; hai hồ sơ xuyên biên giới được đánh dấu tại phía Việt Nam.
- Video nhúng là phim quảng bá du lịch năm 2025 của Cục Du lịch Quốc gia Việt Nam: https://www.youtube.com/watch?v=8vLKiBxfBB0.
- Hình ảnh các điểm đến và món ăn được thay bằng ảnh có chủ thể khớp với chú thích; thông tin tác giả và giấy phép ảnh được ghi ở cuối trang.
- Poster bìa là hình minh họa ý tưởng tạo bằng AI, không phải ảnh tư liệu. Ảnh địa danh trong các mục khác là ảnh chụp thực tế có nguồn ghi nhận.

## Nguồn thông tin chính
- UNESCO World Heritage Centre: https://whc.unesco.org/en/statesparties/VN
- Viet Nam Government Portal — Ethnic groups: https://vietnam.gov.vn/ethnic-groups-in-viet-nam
- UNESCO — Viet Nam: https://www.unesco.org/en/countries/vn
- VOV — Video to promote Vietnamese tourism (07 Mar 2025): https://english.vov.vn/en/travel/video-to-promote-vietnamese-tourism-debuts-on-youtube-post1159499.vov

## Tệp đi kèm
- `Vietnam_Heritage_Presentation.pptx`: PowerPoint đã cập nhật nội dung số liệu và thông tin di sản.
- `assets/ai-vietnam-poster.png`: poster ý tưởng AI dùng cho mục poster và bìa PowerPoint.

## Lưu ý
Website là sản phẩm giới thiệu/giáo dục, không phải cổng đặt dịch vụ. Giờ mở cửa, giá vé, quy định nhập cảnh và tình trạng điểm tham quan có thể thay đổi; cần kiểm tra với cơ quan/đơn vị chính thức trước chuyến đi.


## Nội dung bổ sung trong bản hoàn chỉnh
- Thư mục `racing-game/`: game đua xe ven biển chạy trực tiếp trong website.
- `assets/vietnam-cinematic.mp4`: video MP4 do người dùng cung cấp, được nhúng vào mục Travel Film.
- `assets/presentation/`: ảnh xem trước 8 slide PowerPoint ở cuối website.
- Mục ẩm thực đã mở rộng theo nội dung slide: phở, bún chả, bún bò Huế, cao lầu, hủ tiếu, bánh xèo và bánh mì.

## Đưa lên GitHub Pages
Upload toàn bộ nội dung bên trong thư mục `Vietnam_Heritage_Updated` lên repository, giữ nguyên các thư mục `assets/` và `racing-game/`. Không chỉ upload riêng `index.html`.


## Language selector
Use the language selector in the top navigation to switch the website between Vietnamese, English, and Traditional Chinese. The selected language is remembered in the same browser on the next visit.


## Latest content and display fixes
- The map section keeps its original heading and now displays the supplied Hanoi 5 days / 4 nights itinerary artwork, followed by the supplied Character Design reference sheet.
- The game overlay now honors the `hidden` state, so the replay/results panel does not cover the active game. It appears only after the race ends.


## Interactive Vietnam destination map
The map section now includes a pannable and zoomable OpenStreetMap with clickable markers for major destinations across Vietnam. Each marker opens a short description and a link to view the destination in Google Maps. The original Hanoi itinerary artwork and Character Design image remain below the map.


## Universal map and food image fixes
- Replaced the external Leaflet tile map with a self-contained illustrated Vietnam map. Destination pins and detail cards work without loading third-party map tiles.
- Updated pho and banh mi photographs to stable original Wikimedia Commons file URLs.
- The map links out to Google Maps for full navigation. The website itself remains a static site and can be opened on other devices after publishing to a public host such as GitHub Pages.

## Publish for access from another computer
Do not open `index.html` only from your local computer if you want a shareable public URL. Upload the complete contents of this ZIP to a GitHub repository, enable **Settings → Pages → Deploy from a branch → main / root**, then share the generated `https://<username>.github.io/<repository>/` address. Keep the `assets/` and `racing-game/` folders beside `index.html`.


## Food photography
The phở and bánh mì gallery cards now use locally bundled generated food photographs, so those two images do not depend on external image hosts.


## Full GitHub Pages deployment checklist
This is a static website. For every section to load, upload the *contents* of this folder to the repository root (not the enclosing folder), preserving exact names and case:
- `index.html`
- `assets/` (includes the two food images, Hanoi tour image, character design image, MP4 video, and slide thumbnails)
- `racing-game/index.html`
- `Vietnam_Heritage_Presentation.pptx`

In GitHub Pages, publish from branch `main`, folder `/(root)`. Relative URLs (`./assets/...`, `./racing-game/...`) are used so the project site works under `/dulichvietnam/` as well as on localhost. After committing, wait for the Pages deployment to finish, then hard-refresh the page (Ctrl+F5). Do not upload only `index.html` or only the ZIP file.
