# Tra cứu tạp chí khoa học

*dragonthinh*

Trang web tra cứu nhanh 71.807 tạp chí khoa học, có hạng Q và SJR chính thức của Scimago 2025. Mỗi tạp chí có nhà xuất bản, quốc gia, H-index, số trích dẫn trung bình 2 năm, phí đăng bài (APC), DOAJ, hướng nghiên cứu, các tạp chí cùng nhà xuất bản / cùng ngành, đánh giá nhanh, và nút mở thẳng Master Journal List (SCIE), Scimago, Scopus, MIAR để kiểm tra.

## Các file

| File | Nội dung |
|---|---|
| `index.html` | Trang web |
| `journals.json.gz` | Dữ liệu 71.807 tạp chí, đã nén (OpenAlex 20/12/2026 + SCImago 2025 + DOAJ 19/11/2026) |
| `nen.webp` | Hình nền |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `favicon-32.png`, `manifest.webmanifest` | Icon cá heo hồng khi thêm trang ra màn hình chính điện thoại |
| `README.md` | Hướng dẫn này |

Hai file `index.html` và `journals.json.gz` phải nằm **cùng một thư mục**. Không cần giải nén file `.gz`, trang tự giải nén khi mở.

## Đưa lên GitHub Pages (miễn phí)

1. Đăng nhập [github.com](https://github.com), bấm **+** ở góc trên bên phải → **New repository**.
2. Đặt tên, ví dụ `tra-cuu-tap-chi`, chọn **Public**, bấm **Create repository**.
3. Trong trang repository vừa tạo, bấm **uploading an existing file**, kéo thả tất cả các file vào, rồi bấm **Commit changes**.
4. Vào **Settings** → **Pages** (menu bên trái).
5. Ở mục **Branch**, chọn `main` và thư mục `/ (root)`, bấm **Save**.
6. Chờ 1–2 phút rồi tải lại trang Settings → Pages. Địa chỉ trang web sẽ hiện ở đầu, có dạng:
   `https://<tên-tài-khoản>.github.io/tra-cuu-tap-chi/`

Ai có link này cũng dùng được, không cần tài khoản gì.

## Đưa ra màn hình chính iPhone (icon cá heo hồng)

1. Mở link GitHub Pages bằng **Safari** trên iPhone.
2. Bấm nút **Chia sẻ** (ô vuông có mũi tên đi lên) ở thanh dưới.
3. Kéo xuống, chọn **Thêm vào MH chính**, rồi bấm **Thêm**.

Màn hình chính sẽ có icon cá heo hồng tên **Tra tạp chí**. Mở từ icon, trang chạy toàn màn hình như một ứng dụng.

Trên Android (Chrome): bấm menu **⋮** → **Thêm vào màn hình chính**.

## Lưu ý

- **Không mở trực tiếp bằng cách bấm đúp vào file `index.html`.** Mở kiểu đó trình duyệt không cho đọc `journals.json.gz`. Hãy dùng link GitHub Pages.
- **Kiểm tra SCIE / IF / hạng Q:** mỗi tạp chí có sẵn 3 nút ở đầu trang: **Kiểm tra SCIE/IF · MJL** (trang chính thức của Clarivate), **MIAR** (liệt kê tất cả danh mục chỉ mục) và **Scimago (Q)**. Bấm là mở đúng tạp chí đó, miễn phí, không cần đăng nhập.
- **Hạng Q:** hạng chính thức lấy từ Scimago 2025 (Q1, Q2…). Tạp chí không có trong Scimago thì hiện hạng ước tính (~Q1, ~Q2…).
- **Cách ước tính hạng Q:** xếp các tạp chí cùng ngành theo số trích dẫn trung bình 2 năm (OpenAlex) rồi chia 4 nhóm. Đây là số ước tính, không phải hạng Q chính thức của Scimago/JCR.
- **Đánh giá nhanh:** khi chưa có dữ liệu chỉ mục, điểm được ước tính theo H-index và số trích dẫn trung bình 2 năm (OpenAlex).
- **Nạp thêm dữ liệu:** tab **Nạp dữ liệu** nhận file CSV của Scimago (hạng Q, SJR), Scopus (CiteScore), Web of Science / JCR (SCIE, IF), DOAJ. Dữ liệu nạp vào chỉ lưu trên trình duyệt của người nạp.
- **Cập nhật dữ liệu:** muốn có số liệu mới, thay file `journals.json.gz` bằng bản mới.
- **Chỉ để tham khảo:** đây là số liệu tham khảo. Trước khi nộp bài, luôn kiểm tra lại trên trang chính thức của tạp chí.

## Nguồn dữ liệu

- [OpenAlex](https://openalex.org): nhà xuất bản, H-index, trích dẫn, phí APC, chủ đề (giấy phép CC0).
- [SCImago Journal Rank](https://www.scimagojr.com) 2025: hạng Q, SJR, chuyên ngành, dữ liệu Scopus.
- [DOAJ](https://doaj.org): ban biên tập, hướng dẫn tác giả, phí APC, thời gian xử lý của tạp chí truy cập mở.
- IF và danh mục SCIE/SSCI thuộc bản quyền Clarivate nên không có trong dữ liệu: xem qua nút Master Journal List.
