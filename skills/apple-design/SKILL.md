---
name: apple-design
description: "Design, implement, refine and verify polished app interfaces for macOS, iOS, iPadOS or the web. Use for UI/UX, native controls, Liquid Glass, gestures, transitions, animation, visual hierarchy, keyboard workflows and accessibility. Includes lessons from CopyPaste and WMOS. Skip for isolated backend changes."
---

# Apple Design 2.0

Dùng ngôn ngữ của người dùng. Khi đã có đề bài, bắt tay vào việc. Mục tiêu là một sản phẩm có cá tính riêng, phản hồi rõ ràng và thao tác quen thuộc với người dùng nền tảng đó.

## Trước khi vẽ

1. Xác định ai dùng, việc họ lặp lại nhiều nhất, dữ liệu họ dựa vào để quyết định và cách họ thoát hoặc hoàn tác. Nếu đang sửa app, chạy lại tình huống đã báo và ghi nhận những hành vi phải giữ nguyên.
2. Đọc ảnh mẫu theo thứ tự mắt nhìn và tay thao tác. Phân biệt phần thuộc ứng dụng, phần của hệ điều hành và nội dung minh họa. Lấy mốc từ kích thước cửa sổ, tỉ lệ màn hình, đường cơ sở chữ, khoảng hở và điểm neo. Không sao chép dữ liệu riêng từ ảnh vào mã hoặc mẫu công khai.
3. Giữ stack, điều khiển và ngôn ngữ thiết kế đang dùng nếu đáp ứng được yêu cầu. Ưu tiên AppKit cho cửa sổ, focus và thao tác chuột đặc thù macOS, SwiftUI cho bố cục khai báo và điều khiển hệ thống. Dùng cơ chế tương đương của nền tảng đích cho web và mobile.
4. Làm một luồng hoàn chỉnh với nội dung đại diện. Kiểm tra trạng thái trống, đang tải, có dữ liệu, lỗi và quay lại. Khi đã được yêu cầu triển khai, tiếp tục đến bản chạy được.

## Tạo bản sắc bằng nội dung

- Khi bỏ tên app, người dùng vẫn nên biết mình đang làm gì. Trình mở ứng dụng ưu tiên biểu tượng, vị trí và bàn phím. Công cụ tài liệu ưu tiên trang bìa, tên và nguồn. Chọn bố cục theo nhiệm vụ của app mới.
- Dành chỗ cho thứ giúp ra quyết định. Thử tên dài có dấu, dữ liệu gần giống nhau và ảnh tỉ lệ khác nhau ngay từ đầu. Tên ngắn, động từ cụ thể, phân cấp bằng khoảng cách và cỡ chữ trước khi thêm khung.
- Với mỗi huy hiệu, gradient, lớp kính, biểu tượng, thẻ lồng, tiêu đề chào mừng hoặc thanh thống kê, chỉ giữ nếu nó giải thích trạng thái, nhóm nội dung hoặc dẫn tới một hành động cần thiết. Tránh đồng loạt bo viên thuốc, tô nhiều màu nhấn, lặp câu mô tả và thêm nút chưa hoạt động.
- Một hành động thường dùng có đường vào rõ. Đặt hành động của từng đối tượng cạnh đối tượng đó. Giữ phím tắt hữu ích. Loại lệnh trùng tác dụng khi có yêu cầu, giữ tùy chọn ảnh hưởng quyền riêng tư và dữ liệu. Giữ hành vi cũ ngoài phạm vi.
- Dùng một màu nhấn có ý nghĩa. Phân biệt hover, nhấn, focus bàn phím, lựa chọn, vô hiệu hóa và mất tiêu điểm. Con trỏ, vùng bấm và nhãn trợ năng phải khớp với hành vi.

## Vật liệu và chuyển động

Đọc [vật liệu và tương tác](references/glass-and-interaction.md) khi xử lý kính, chữ, tìm kiếm hoặc hiệu năng. Đọc [tình huống thực tế](references/product-cases.md) khi triển khai chuyển cảnh, thao tác kéo, bảng nổi, xem trước hoặc quyền.

- Giữ kính ở lớp nổi hoặc điều hướng. Chữ và ảnh giữ độ rõ. Điều chỉnh riêng lớp nền. Dùng vật liệu hệ thống khi có, cung cấp nền đặc tương phản khi giảm độ trong. Giữ thiết kế cửa sổ cài đặt phù hợp hệ thống.
- Trước mỗi chuyển động, xác định điểm bắt đầu, đích, thao tác ngắt và trạng thái sau hủy. Bỏ chuyển động nếu chỉ làm chậm công việc lặp lại. Gõ, tìm kiếm và đổi lựa chọn bằng phím phải phản hồi ngay.
- Nhấn phản hồi ngay tại điểm chạm. Kéo bám tay 1:1. Khi thả, truyền vận tốc vào chuyển động về đích. Khi đảo chiều, lấy trạng thái đang nhìn thấy làm gốc. Mở và đóng cùng đường đi, đóng thường ngắn hơn. Giảm chuyển động bằng đổi trạng thái trực tiếp hoặc mờ chéo nhẹ.
- Với phản hồi nhỏ, thử 100–150 ms. Với bảng xuất hiện, thử 150–250 ms. Đây là điểm khởi đầu để đo trên thiết bị. Ưu tiên chuyển động hệ thống có sẵn. Tra [nguyên lý và công thức](references/foundations.md) khi cần tính vận tốc, quán tính hoặc lò xo. Các ví dụ web cần được chuyển sang API đúng nền tảng.

## Kết thúc công việc

Chạy [bài thử thực tế](references/review.md) phù hợp phạm vi. So sánh trạng thái nhìn thấy trên bản chạy với yêu cầu. Tự sửa sai lệch rồi kiểm tra lại. Báo phần đã thử trực tiếp, phần chỉ có kiểm thử tự động và giới hạn còn tồn tại. Xin phép riêng trước khi gửi dữ liệu ra ngoài hoặc đăng sản phẩm nếu người dùng chưa yêu cầu.
