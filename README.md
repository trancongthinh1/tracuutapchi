# Tra cứu tạp chí khoa học

*dragonthinh*

Trang web tra cứu nhanh hơn 59.000 tạp chí khoa học đang hoạt động. Mỗi tạp chí có nhà xuất bản, quốc gia, H-index, số trích dẫn trung bình 2 năm, phí đăng bài (APC), DOAJ, hướng nghiên cứu, các tạp chí cùng nhà xuất bản / cùng ngành, đánh giá nhanh, và nút mở thẳng Master Journal List (SCIE), Scimago, Scopus, MIAR để kiểm tra.

## Các file

| File | Nội dung |
|---|---|
| `index.html` | Trang web |
| `journals.json` | Dữ liệu 59.219 tạp chí (nguồn OpenAlex, 20/12/2026) |
| `README.md` | Hướng dẫn này |

Hai file `index.html` và `journals.json` phải nằm **cùng một thư mục**.

## Đưa lên GitHub Pages (miễn phí)

1. Đăng nhập [github.com](https://github.com), bấm **+** ở góc trên bên phải → **New repository**.
2. Đặt tên, ví dụ `tra-cuu-tap-chi`, chọn **Public**, bấm **Create repository**.
3. Trong trang repository vừa tạo, bấm **uploading an existing file**, kéo thả 3 file vào, rồi bấm **Commit changes**.
4. Vào **Settings** → **Pages** (menu bên trái).
5. Ở mục **Branch**, chọn `main` và thư mục `/ (root)`, bấm **Save**.
6. Chờ 1–2 phút rồi tải lại trang Settings → Pages. Địa chỉ trang web sẽ hiện ở đầu, có dạng:
   `https://<tên-tài-khoản>.github.io/tra-cuu-tap-chi/`

Ai có link này cũng dùng được, không cần tài khoản gì.

## Lưu ý

- **Không mở trực tiếp bằng cách bấm đúp vào file `index.html`.** Mở kiểu đó trình duyệt không cho đọc `journals.json`. Hãy dùng link GitHub Pages.
- **Nút 🤖 Claude tra web** (tra SCIE, IF, hạng Q) chỉ chạy khi mở trang trong Claude. Trên GitHub Pages nút này tự ẩn. Để kiểm tra SCIE, bấm nút **Kiểm tra** ở tab **Chỉ mục** để mở Master Journal List.
- **Nạp thêm dữ liệu:** tab **Nạp dữ liệu** nhận file CSV của Scimago (hạng Q, SJR), Scopus (CiteScore), Web of Science / JCR (SCIE, IF), DOAJ. Dữ liệu nạp vào chỉ lưu trên trình duyệt của người nạp.
- **Cập nhật dữ liệu:** muốn có số liệu mới, thay file `journals.json` bằng bản mới.
- **Chỉ để tham khảo:** đây là số liệu tham khảo. Trước khi nộp bài, luôn kiểm tra lại trên trang chính thức của tạp chí.

## Nguồn dữ liệu

- [OpenAlex](https://openalex.org): dữ liệu mở, giấy phép CC0.
- Hạng Q của 33 tạp chí mẫu: [SCImago Journal Rank](https://www.scimagojr.com) 2025.
