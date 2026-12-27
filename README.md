# Apple Design · Bộ kỹ năng UI/UX

Apple Design tập hợp 17 mô-đun về thiết kế giao diện, trải nghiệm người dùng và lập trình tương tác cho macOS, iOS, iPadOS và web. Bạn có thể dùng bộ tài liệu này khi phác thảo luồng thao tác, xây dựng một thành phần giao diện hoặc đánh giá sản phẩm đang chạy.

## Bộ kỹ năng gồm những gì?

| Công việc | Nội dung | Mô-đun trong [thư mục skills](skills) |
| --- | --- | --- |
| Thiết kế giao diện | Phân cấp thông tin, kiểu chữ, khoảng cách, màu, độ tương phản và Liquid Glass | apple-design, emil-design-eng |
| Chọn thành phần và dựng mẫu | Chọn thư viện, dựng thử luồng chính, thiết kế phản hồi và thông báo | pick-ui-library, prototype, ask-sonner |
| Thiết kế chuyển động | Chọn nhịp, đường cong, hiệu ứng chuyển cảnh và phối hợp nhiều thành phần | animation-vocabulary, choreograph, animate |
| Rà soát chuyển động | Tìm chỗ cần phản hồi, sửa chuyển động giật, bỏ hiệu ứng thừa và kiểm tra hiệu năng | find-animation-opportunities, review-animations, improve-animations, remove-animations, animation-performance |
| Triển khai trên thiết bị | Điều khiển gốc, cử chỉ, Swift và chuyển động trong Expo | mobile-native, write-swift, animate-expo |
| Kiểm thử giao diện | Thử nội dung dài, kích thước bất thường và thao tác dễ làm vỡ bố cục | break-ui |

## Cách sử dụng

**Khi thiết kế hoặc đánh giá sản phẩm**, bắt đầu với [Apple Design 2.0](skills/apple-design/SKILL.md). Chọn một thao tác người dùng thực hiện thường xuyên, vẽ các trạng thái trước và sau thao tác đó, rồi dùng [bài kiểm tra](skills/apple-design/references/review.md) để đánh giá bản chạy thử.

**Khi làm việc với trợ lý AI**, đưa tài liệu chính và mô-đun liên quan vào ngữ cảnh dự án. Với công cụ hỗ trợ định dạng `SKILL.md`, sao chép thư mục kỹ năng cần dùng vào nơi công cụ đọc kỹ năng. Ví dụ, Codex dùng `~/.codex/skills/`. Giữ nguyên thư mục `references` đi kèm.

## Ví dụ áp dụng

Trong một trình tìm tài liệu, hai tệp có thể trùng tên. Hãy thử hiển thị ảnh xem trước cùng đường dẫn rút gọn. Khi người dùng di chuyển nhanh bằng phím mũi tên, kiểm tra xem ảnh tải chậm có xuất hiện nhầm trên tệp mới hay làm thay đổi mục đang chọn không. Thử lại khi bật Giảm chuyển động.

Các tình huống trong bộ tài liệu được đúc kết từ [CopyPaste](https://github.com/Dongthanhdat3/CopyPasteApp) và [WMOS](https://github.com/Dongthanhdat3/WMOSApp).

## Chọn tài liệu

| Khi cần | Đọc |
| --- | --- |
| Bắt đầu một ứng dụng hoặc sửa màn hình hiện có | [Apple Design 2.0](skills/apple-design/SKILL.md) |
| Xử lý nền kính, độ tương phản và chữ | [Vật liệu và tương tác](skills/apple-design/references/glass-and-interaction.md) |
| Chọn animation, xử lý gián đoạn và dữ liệu bất đồng bộ | [Tình huống CP và WMOS](skills/apple-design/references/product-cases.md) |
| Kiểm tra sản phẩm trước khi bàn giao | [Bài thử thực tế](skills/apple-design/references/review.md) |
| Tra cứu công thức và kỹ thuật | [Hướng dẫn gốc](skills/apple-design/references/foundations.md) |

Thư mục [skills](skills) giữ đủ 17 mô-đun của bộ Emil Kowalski, kèm giấy phép MIT ở từng thư mục. Các tài liệu cốt lõi nằm ngay trong apple-design để có thể dùng độc lập. Phần mở rộng 2.0 do Dongthanhdat3 tổng hợp từ quá trình phát triển CP và WMOS. Đây là bộ hướng dẫn cộng đồng độc lập.
