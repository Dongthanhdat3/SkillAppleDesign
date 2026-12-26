# Từ thao tác đến chi tiết giao diện

Áp dụng theo nhu cầu của từng sản phẩm. Các kích thước và thời gian bên dưới thuộc ví dụ cụ thể.

## 1. WMOS và cảm giác mở một không gian

**Mở bảng.** Chọn màn hình theo nơi gọi. Tính sẵn khung tìm kiếm và vùng nội dung trước khung hình đầu tiên. WMOS đặt ô tìm kiếm và lưới trên hai mặt kính cách nhau 11 pt. Khoảng hở phải nhìn xuyên được. Giữ nguyên nét chữ và độ đậm biểu tượng khi điều chỉnh độ trong của kính. Lớp trang trí không nhận sự kiện chuột. Kiểm tra cả trường hợp hình nền là cửa sổ văn bản trắng.

**Chuyển trang.** Chuẩn bị trang bên cạnh ở đúng một chiều rộng khung nhìn về phía cần đến trước khi gắn vào cây hiển thị. Cả hai trang dùng chung độ dịch chuyển. Điều này ngăn trang mới lóe ở tâm rồi mới trượt sang cạnh. Giữ ô tìm kiếm, nhãn phân loại và nền ổn định. Khi tải xong biểu tượng, cập nhật đúng lớp bằng mã định danh. Không tạo lại toàn bộ lưới khi đang vuốt.

**Ngắt và đảo chiều.** Khi người dùng chạm lại giữa lúc lò xo còn chạy, lấy vị trí và vận tốc hiện tại. Nếu khoảng cách tới đích gần bằng không, chốt vị trí thay vì chia vận tốc cho khoảng cách đó. Chỉ một chuyển cảnh sở hữu quyền chốt trang. Bỏ qua callback từ chuyển cảnh đã hủy. Thử thả chậm ở giữa trang, vuốt ngắn nhanh, kéo quá mép và đảo chiều ba lần liên tiếp.

**Giữ và kéo.** Tách bấm mở, nhấn giữ, kéo sắp xếp và cuộn. Hủy bộ đếm nhấn giữ khi đã chuyển sang kéo. Giữ điểm nắm tương đối. Khi biểu tượng phản hồi, vùng nhận thả và đường cơ sở của nhãn đứng yên. Chỉ ghi lại thứ tự sau khi thả hợp lệ. Escape trả đồ về chỗ cũ. Khi mở thư mục từ lưới, neo chuyển cảnh vào chính ô đó và trả focus khi đóng.

**Menu.** Gỡ cài đặt thuộc về ứng dụng đã chọn. Cho xem đường dẫn, phạm vi và dung lượng trước khi quyết định. Tách dung lượng tệp, dung lượng trên đĩa và dữ liệu liên quan. Nếu người dùng hủy xác thực, giữ nguyên lựa chọn và báo rõ phần chưa thực hiện. Khi thử thao tác xóa, dùng bộ dữ liệu giả định riêng.

## 2. CP và tốc độ của một công cụ dùng liên tục

**Gọi bằng phím.** Ghi nhận ứng dụng đích trước khi bảng nổi nhận focus. Phím mở lặp lại trong lúc chuyển cảnh phải đảo được trạng thái. Kiểm tra sau ngủ máy, đổi màn hình, chuyển Space và khi ứng dụng đích chạy toàn màn hình. Không chặn thao tác bằng chuỗi hiệu ứng xuất hiện lần lượt.

**Di chuyển trong dải thẻ.** Bấm chuột giữ mục ở dưới con trỏ. Đi bằng phím đưa vùng chọn vào tầm nhìn. Bảo toàn thứ tự khi chọn nhiều và khi có mục mới đến. Dùng ô nhập thật để xử lý tiếng Việt. Khi bộ gõ còn đang ghép dấu, không giành Return để mở hoặc dán. Escape đóng lớp trên cùng trước.

**Thumbnail là nội dung.** Giữ cố định khung ảnh, tên và dòng nguồn trong lúc chờ. Một ảnh có nhãn Ảnh. Nhiều tệp giữ số lượng và khả năng dán cả nhóm. Tách loại hiển thị khỏi định dạng dữ liệu để đổi nhãn không làm mất PNG, URL hay thứ tự tệp.

| Trường hợp | Cách xử lý | Bằng chứng đạt |
| --- | --- | --- |
| PDF, Word, bảng tính | Quick Look hoặc trình dựng trang đầu theo định dạng, giới hạn kích thước giải mã | Thấy chữ hoặc ô dữ liệu ở kích thước thẻ |
| Link tài liệu riêng | Đối chiếu đúng URL, cửa sổ và quyền trước và sau khi lấy vùng tài liệu | Hai tệp cùng tên vẫn không trao đổi ảnh |
| Bìa bài trình chiếu | Ưu tiên ảnh trang đầu. Chỉ thay ảnh nhỏ bằng khung lớn khi cùng nội dung | Bìa giữ đúng tỉ lệ và không lẫn slide đang sửa |
| Trang giấy có thanh bên | Xác định mép giấy, loại vùng chuyển trang, thanh địa chỉ và công cụ | Thấy nội dung chính ở cả cửa sổ hẹp và rộng |
| Link chưa xác minh | Dùng tên và nguồn có thật, giải thích cách thử lại | Không hiển thị trang đăng nhập hay ảnh của tab khác |

**Lưu và khôi phục.** Giải mã ở ngoài luồng giao diện. Tách ảnh tạm trong RAM và ảnh lưu trên máy. Khi trả kết quả, kiểm tra lại ID, phiên bản và khóa nội dung. Bỏ kết quả muộn nếu thẻ đã đổi. Đặt giới hạn theo byte và thời hạn. Với ảnh đã ghim hoặc còn hoàn tác được, đợi tới khi không còn tham chiếu mới xóa. Đừng hứa dán lại được cả tệp khi chỉ lưu ảnh đại diện.

**Quyền.** Giải thích mục đích ngay khi cần. Gom các lựa chọn thiết lập ban đầu khi phù hợp, để người dùng từ chối từng mục. Tôn trọng hộp thoại của hệ điều hành. Xác minh bằng kết quả API thực tế sau khi người dùng cấp lại. Một công tắc đang bật hoặc cờ lưu từ lần chạy trước chưa đủ để kết luận thành công. Chỉ lưu phần ảnh cần thiết. Không ghi URL riêng, tên tài liệu hay nội dung clipboard vào nhật ký.

## 3. Chuyển bài học sang ứng dụng khác

Với trình đọc PDF, dùng cùng nguyên tắc của CP cho bìa tài liệu và cùng nguyên tắc của WMOS cho thao tác chuyển trang. Với ứng dụng ghi chú, giữ vùng viết ổn định khi mở danh sách, trả con trỏ về vị trí cũ và ưu tiên lưu bản thảo. Cả hai có thể dùng thanh công cụ hệ thống đơn giản. Chỉ thêm kính nếu có lớp nội dung cần được nhìn xuyên qua.
