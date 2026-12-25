# Phiếu kết quả kiểm
 
Họ tên: Nguyễn Phước Lê Vinh 

Lớp: CNTT2

Trình duyệt và phiên bản ...
 
| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo (Nu Html Checker 26.12.22 chạy trên máy, không phải bản web) |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi; 11 cảnh báo khi bật mức cảnh báo cao nhất, đều nhắc đặt màu chữ và màu nền đi cùng nhau (CSS Validator bản jar, không phải bản web) |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng, thẻ rộng 342 px); 2 cột mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng `#ffffff`. `.footer-col h2` có 1 lớp, 1 thẻ (0-1-1), còn mỗi bộ chọn trong `h1, h2, h3` có 0 lớp, 1 thẻ (0-0-1). Số lớp cao hơn nên thắng, dù viết ở đâu |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa `#1f5f8b`. `h2` và `h2` trong `h1, h2, h3` cùng 0 lớp, 1 thẻ (0-0-1). Bằng nhau thì quy tắc viết sau thắng |
 