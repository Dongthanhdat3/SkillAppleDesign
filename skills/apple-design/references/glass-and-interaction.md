# Thiết kế giao diện theo ngữ cảnh của Apple

Dùng tài liệu này khi thiết kế hoặc đánh giá ứng dụng macOS, iOS, iPadOS và giao diện web theo phong cách Apple. Bắt đầu bằng thao tác chính, thiết bị, hình tham chiếu và công nghệ đang có. Giữ nguyên nội dung, bố cục do người dùng sắp xếp và hành vi ngoài phạm vi được yêu cầu.

## Bề mặt và độ tương phản

- Phân biệt lớp điều khiển với lớp nội dung. Đặt kính ở vùng điều hướng hoặc bảng nổi. Giữ chữ, hình thu nhỏ và dữ liệu trên thẻ ở độ rõ đầy đủ. Nếu cho chỉnh độ trong, chỉ thay lớp nền được chọn. Giữ cửa sổ cài đặt theo thiết kế hệ thống.
- Trên hệ điều hành có hỗ trợ, ưu tiên điều khiển hệ thống, NSGlassEffectView hoặc glassEffect. Dùng GlassEffectContainer cho các phần tử SwiftUI có quan hệ không gian. Chọn vật liệu thường khi có nhiều chữ. Nếu dùng kính trong trên nền thay đổi, kiểm tra cả vùng sáng nhất, thêm lớp màu thích ứng khi cần. Chỉ điều khiển có thể tương tác mới phản hồi nhấn.
- Tách ô tìm kiếm và bảng nội dung khi ảnh mẫu có khoảng hở thật. Dùng hai hình liên tục riêng. Kiểm tra góc trong và góc ngoài, mép sáng mảnh, khoảng cách quang học và bóng ở kích thước thực. Giữ độ mờ nền ổn định trong lúc vuốt.
- Trên web, bắt đầu với màu nền đặc đủ tương phản, thêm backdrop-filter bằng @supports trên một vùng nhỏ. Dùng CSS system colors, system-ui và trạng thái focus-visible. Kiểm tra forced-colors, prefers-reduced-motion, prefers-reduced-transparency và trường hợp trình duyệt thiếu hiệu ứng. Nêu rõ đây là mô phỏng.
- Thử trên nền trắng, đen, ảnh nhiều chi tiết, văn bản dày và khi tăng tương phản, giảm độ trong suốt. Kiểm tra cả trạng thái được chọn, không khả dụng, bị mất tiêu điểm và con trỏ soạn thảo.

## Chữ, biểu tượng và tìm kiếm

- Chọn kiểu chữ hệ thống theo vai trò, căn vào lưới điểm ảnh ở tỉ lệ màn hình thực. Kết thúc chuyển động tại kích thước gốc. Tránh quầng sáng quanh chữ và tránh phóng to lớp chữ đã được chuyển thành ảnh.
- Thử chuỗi dài, dấu tiếng Việt như “Trình duyệt”, “Chuyển đổi”, chữ đậm và tên bị cắt. Phóng biểu tượng từ tâm riêng, chừa khoảng trống tới dấu cao nhất của nhãn. Giữ nhãn và vùng nhận thả cố định.
- Dùng một hình chủ đạo dễ nhận cho biểu tượng ứng dụng. Kiểm tra hình bóng ở cỡ nhỏ, lề quang học, nền sáng, tối và biến thể màu. Khi dùng Icon Composer, tách lớp rõ ràng và để hệ thống xử lý mặt nạ cùng ánh sáng. Ưu tiên SF Symbols cho thao tác trên nền tảng hỗ trợ. Tạo biểu tượng riêng có giấy phép phù hợp trên web. Có tên trợ năng cho mọi nút chỉ có hình.
- Dùng trình nhập liệu thật cho dấu nháy, bộ gõ tiếng Việt, lựa chọn văn bản, dán và điều hướng bàn phím. Chỉ thêm ánh hắt rất nhẹ nếu mẫu cần. Kiểm tra ký tự đầu, xóa hết, Escape từng cấp, Return và khôi phục tiêu điểm.

## Chuyển động và hiệu năng

- Theo ngón tay trực tiếp trong lúc kéo. Khóa trục khi ý định rõ, dùng vận tốc gần lúc thả cùng khoảng cách để chọn đích. Có lực cản ở hai đầu dải, xử lý hủy, đảo chiều và quán tính sau khi thả. Khi bị ngắt, tiếp tục từ vị trí đang hiển thị. Tách cuộn chuột theo nấc khỏi cử chỉ trackpad chính xác.
- Để lớp nội dung di chuyển riêng, tái dùng trang kế cận. Giữ nguyên hình học cho vùng chạm và dữ liệu đến khi thả thành công. Hỗ trợ hủy, hoàn tác và thao tác tương đương bằng bàn phím. Chuyển động giảm thiểu vẫn cần phản hồi trạng thái rõ.
- Đo chi phí dựng khung hình, tải ảnh, bố cục và luồng chính. Tránh chụp toàn cửa sổ, đọc ổ đĩa, giải mã ảnh lớn, thay đổi blur hoặc dựng lại cả danh sách ở mỗi sự kiện. Với thẻ xem trước, hiện tiêu đề cục bộ trước, tải chậm theo vùng thấy được, giới hạn đồng thời, chi phí bộ nhớ và hủy kết quả cũ. Tôn trọng quyền riêng tư với liên kết.
- Kiểm tra bật/tắt liên tiếp, hồ sơ lớn, thay đổi kích thước, nhiều màn hình, toàn màn hình, ngủ/thức và mất tiêu điểm. Báo riêng kết quả kiểm thử mã, kiểm tra ảnh, chạy trên thiết bị và số đo thực. Chỉ đưa con số hiệu năng nếu đã đo.

## Nguồn đối chiếu khi cần

[Apple HIG về vật liệu](https://developer.apple.com/design/human-interface-guidelines/materials), [biểu tượng ứng dụng](https://developer.apple.com/design/human-interface-guidelines/app-icons), [Liquid Glass trong SwiftUI](https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views) và [AppKit](https://developer.apple.com/documentation/appkit/nsglasseffectview).
