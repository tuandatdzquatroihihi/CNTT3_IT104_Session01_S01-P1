# 1. Bảng phân tích ba địa chỉ
| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
| :---: | :---: | :---: | :---: |
| A | Chỉ máy có tệp ở đúng đường dẫn đó | Hiện trang web: "Đăng ký phòng tự học" | Giao thức file:/// chỉ yêu cầu trình duyệt đọc trực tiếp từ ổ cứng trên chính máy đang mở, không qua mạng -> tới máy chủ|
| B | Bất kỳ ai có kết nối mạng | Hiện trang web: "Đăng ký phòng tự học" | Giao thức https:// gửi yêu cầu qua mạng tới máy chủ kytucxa.example -> máy chủ tìm thấy đúng đường dẫn /phong-tu-hoc/index.html và trả về nội dung trang |
| C | Bất kỳ ai có kết nối mạng | Hiện trang thông báo lỗi "ERR_FILE_NOT_FOUND" | Kết nối tới máy chủ kytucxa.example thành công nhưng tên tệp bị gõ thiếu chữ "e" (indx.html thay vì index.html) -> máy chủ không tìm thấy tài nguyên -> Thông báo lỗi "ERR_FILE_NOT_FOUND" |
# 2. Tách địa chỉ thành 3 phần: https://kytucxa.example/phong-tu-hoc/index.html
- Giao thức "https://": Xác định cách thức giao tiếp và truyền tải dữ liệu với máy chủ
- Tên miền "kytucxa.example": Trình duyệt gửi tên miền tới hệ thống phân giải tên miền -> tìm ra địa chỉ IP của máy chủ đang lưu trữ trang web
- Đường dẫn tài nguyên "/phong-tu-hoc/index.html": Sau khi kết nối được với máy chủ -> Trình duyệt gửi phần đường dẫn để chỉ chính xác thư mục -> tệp mà địa chỉ muốn máy chủ trả về
# 3. Thông báo lỗi
`ERR_FILE_NOT_FOUND`
# 4. Địa chỉ dán lên bảng tin:
- Địa chỉ B: https://kytucxa.example/phong-tu-hoc/index.html
- Giải thích: Đây là địa chỉ duy nhất trỏ chính xác tới tệp trang web đã được đưa lên máy chủ trực tuyến giúp mọi sinh viên trong ký túc xá đều có thể truy cập từ thiết bị cá nhân thông qua internet
