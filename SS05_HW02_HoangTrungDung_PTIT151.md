# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)
## Prompt sau khi tối ưu
Bối cảnh: Tôi đang xây dựng Notification Service cho hệ thống thương mại điện tử. Khi có chương trình khuyến mãi, hệ thống cần gửi Email và SMS cho khoảng 1.000.000 người dùng.

Nếu API gửi thông báo thực hiện đồng bộ (Synchronous) ngay khi người dùng thao tác thì thời gian phản hồi sẽ rất lâu, dễ gây Timeout, nghẽn Thread và giảm hiệu năng toàn hệ thống.

## Yêu cầu:
Đừng viết code ngay.

Hãy phân tích và thực hiện theo đúng trình tự sau:

Bước 1. Phân tích bài toán

Xác định các vấn đề của kiến trúc đồng bộ.
Chỉ ra các bottleneck có thể xảy ra:
Timeout
Thread Blocking
Database Overload
SMTP Gateway giới hạn tốc độ
SMS Provider Rate Limit
Bước 2. Multiple Options Đề xuất ít nhất 3 phương án kiến trúc bất đồng bộ khác nhau.

Ví dụ: Phương án 1:

Spring Boot @Async + ThreadPoolTaskExecutor
Phương án 2:

Message Queue (RabbitMQ)
Phương án 3:

Apache Kafka + Consumer Group
(Nếu có phương án tốt hơn có thể bổ sung.)

Bước 3. Trade-offs Lập bảng so sánh giữa các phương án theo các tiêu chí:

Độ phức tạp triển khai
Hiệu năng
Khả năng mở rộng
Độ tin cậy
Retry khi gửi lỗi
Chịu tải lớn
Thứ tự xử lý
Chi phí vận hành
Trường hợp sử dụng phù hợp
Giải thích rõ ưu điểm, nhược điểm và đánh đổi (Trade-offs) của từng giải pháp.

Bước 4. What-if Scenario (Phân tích giả định)

Phân tích các tình huống sau:

What if 1: Nếu số lượng người nhận tăng từ 1 triệu lên 10 triệu thì điều gì xảy ra?

What if 2: Nếu SMTP Server bị chậm hoặc ngừng hoạt động trong 10 phút thì hệ thống nên xử lý như thế nào?

What if 3: Nếu Kafka hoặc RabbitMQ bị đầy Queue thì giải pháp nào giúp hệ thống không mất dữ liệu?

What if 4: Nếu cần gửi Email và SMS theo mức độ ưu tiên (VIP trước) thì nên thiết kế ra sao?

What if 5: Nếu cần Retry tối đa 3 lần rồi đưa sang Dead Letter Queue thì nên triển khai như thế nào?

Bước 5. Dựa trên các phân tích trên, hãy lựa chọn kiến trúc phù hợp nhất cho hệ thống gửi thông báo đến 1 triệu người dùng và giải thích lý do.

Cuối cùng mới sinh mã nguồn Java Spring Boot minh họa cho kiến trúc được đề xuất, bao gồm:

REST Controller
Notification Service
Producer
Consumer
Cấu hình Message Queue
Retry
Dead Letter Queue
Exception Handling
Yêu cầu kỹ thuật:

Java 17
Spring Boot 3.x
Thiết kế theo SOLID
Có chú thích rõ ràng
Chỉ sử dụng các Best Practices
Bảng so sánh giải pháp kiến trúc (AI sinh)

+----------------------+----------------------+------------------------+----------------------------+ | Tiêu chí | @Async | RabbitMQ | Apache Kafka | +----------------------+----------------------+------------------------+----------------------------+ | Độ phức tạp | Thấp | Trung bình | Cao | | Hiệu năng | Trung bình | Cao | Rất cao | | Khả năng mở rộng | Thấp | Cao | Rất cao | | Chịu tải | Vài chục nghìn job | Hàng triệu message | Hàng chục triệu message | | Retry | Khó | Dễ | Dễ | | Dead Letter Queue | Không có sẵn | Có | Có | | Thứ tự xử lý | Không đảm bảo | Có thể đảm bảo | Theo Partition | | Độ tin cậy | Trung bình | Cao | Rất cao | | Chi phí triển khai | Thấp | Trung bình | Cao | | Trường hợp sử dụng | Ứng dụng nhỏ | Hệ thống doanh nghiệp | Hệ thống rất lớn | +----------------------+----------------------+------------------------+----------------------------+
