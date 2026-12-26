# Bài thử trước khi bàn giao

Chọn dòng có liên quan. Dùng dữ liệu mẫu có cấu trúc thật, tránh đưa tài liệu cá nhân vào ảnh công khai.

| Thử | Quan sát để quyết định |
| --- | --- |
| Mở app lần đầu rồi mở lần thứ 20 | Người mới tìm được việc chính. Người quen không phải đọc lại hướng dẫn hay chờ hoạt cảnh |
| Bỏ lần lượt đường viền, huy hiệu, bóng và mô tả | Nếu mất phân cấp, điều chỉnh khoảng cách, cỡ chữ hoặc tương phản trước khi thêm trang trí |
| Đặt cửa sổ lên nền trắng, đen, ảnh và văn bản dày | Chữ, focus, lựa chọn và con trỏ rõ. Thanh kính không nhấp nháy khi nội dung cuộn |
| Đổi chiều giữa lúc mở, kéo, thả rồi nhấn Escape | Không lóe trang sai, nhảy vị trí, kẹt lớp che hay kích hoạt hai lần |
| Chỉ dùng bàn phím, sau đó VoiceOver | Đọc đúng nhãn và trạng thái. Tab đi đúng thứ tự. Đóng trả focus cho đối tượng vừa thao tác |
| Bật giảm chuyển động, giảm độ trong và tăng tương phản | Vẫn thấy quan hệ giữa các vùng và hoàn thành tác vụ |
| Nhập tiếng Việt, tên rất dài, không kết quả, tải chậm | Dấu không bị cắt, khung đứng yên, người dùng sửa được truy vấn |
| Đổi Space, phóng to, chia đôi, đổi tỉ lệ màn hình | Điểm neo, vùng bấm, ảnh thu nhỏ và thao tác kéo khớp sau thay đổi |
| Sao chép liên tục hai nguồn, đổi tab trong lúc tải | Không ghép ảnh cũ vào tên mới. Ảnh thực có thể nhận ra ở kích thước thẻ |
| Thoát hẳn, mở lại khi mất mạng, thử ghim và hoàn tác | Khôi phục đúng những gì sản phẩm cam kết lưu. Dọn đúng những gì đã hết hạn |
| Từ chối quyền, cấp lại rồi đổi bản cài | Lệnh hợp lệ vẫn chạy, chỉ dẫn khôi phục đúng, không liên tục hỏi lại |

## Khi người dùng nói còn giật hoặc vẫn như cũ

1. Kiểm tra đường dẫn app đang chạy, số build và bản trong bộ cài. Ghi lại một chuỗi thao tác lặp được.
2. Tách các mốc nhận thao tác, đổi trạng thái, hiển thị khung hình đầu, nhận dữ liệu và lưu. Với animation, xem ở tốc độ thường và từng khung hình. 60 Hz có khoảng 16,7 ms mỗi khung, 120 Hz có khoảng 8,3 ms cho toàn bộ công việc.
3. Dùng Instruments khi cần xác định chi phí dựng lại bố cục, giải mã, đọc đĩa hoặc trộn nhiều lớp trong suốt. So sánh cùng dữ liệu và cùng kích thước trước và sau. Đừng suy ra tốc độ khung hình từ thời gian chạy unit test.
4. Lặp lại chính tình huống lỗi trên bản đã đóng gói nếu môi trường cho phép. Với ảnh, nhìn vào vùng nội dung. Với thao tác dán, kiểm tra dữ liệu ở nơi nhận. Với quyền, kiểm tra cả luồng từ chối.
5. Bàn giao ngắn gọn bằng kết quả quan sát được, đường dẫn bản thử và giới hạn. Giữ dữ liệu thử và bản sao lưu bên ngoài thư mục phát hành.
