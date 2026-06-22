# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

## Prompt sau khi tối ưu

> Hãy đóng vai trò là một Solution Architect cấp cao và Senior Java Developer có kinh nghiệm thiết kế hệ thống phân tán quy mô lớn.
>
> Bối cảnh:
>
> Tôi đang xây dựng một Notification Service trên Spring Boot để gửi Email và SMS cho khoảng 1 triệu người dùng khi có chương trình khuyến mãi.
>
> Yêu cầu:
>
> - API chính phải phản hồi nhanh cho người dùng.
> - Không được gửi email hoặc SMS đồng bộ trong request.
> - Hệ thống phải có khả năng mở rộng (Scalable).
> - Hệ thống cần xử lý được tải lớn và tránh Timeout.
> - Ưu tiên độ tin cậy và khả năng phục hồi khi có lỗi.
>
> Đừng viết code ngay.
>
> Hãy thực hiện theo các bước sau:
>
> ### Bước 1 - Multiple Options
>
> Đề xuất ít nhất 3 phương án kiến trúc bất đồng bộ khác nhau, ví dụ:
>
> - Spring Boot @Async + ThreadPoolTaskExecutor
> - RabbitMQ + Consumer Workers
> - Apache Kafka + Consumer Groups
> - AWS SQS hoặc Message Queue tương đương
>
> Với mỗi phương án, hãy mô tả:
>
> - Luồng xử lý
> - Thành phần hệ thống
> - Cách mở rộng khi số lượng người dùng tăng
>
> ---
>
> ### Bước 2 - Trade-offs Analysis
>
> Tạo bảng so sánh các phương án theo các tiêu chí:
>
> - Độ phức tạp triển khai
> - Hiệu năng
> - Khả năng mở rộng
> - Độ tin cậy
> - Chi phí vận hành
> - Khả năng Retry
> - Khả năng xử lý lỗi
> - Mức độ phù hợp với hệ thống 1 triệu người dùng
>
> ---
>
> ### Bước 3 - What-if Scenario Analysis
>
> Phân tích các tình huống giả định:
>
> 1. Nếu có 1 triệu email được gửi trong vòng 5 phút.
> 2. Nếu SMTP Server bị lỗi trong 30 phút.
> 3. Nếu Consumer bị crash giữa chừng.
> 4. Nếu lượng người dùng tăng từ 1 triệu lên 10 triệu.
> 5. Nếu có nhiều chiến dịch khuyến mãi chạy cùng lúc.
>
> Với mỗi tình huống:
>
> - Phân tích rủi ro.
> - Đánh giá khả năng chịu tải.
> - Đề xuất giải pháp khắc phục.
>
> ---
>
> ### Bước 4 - Recommendation
>
> Chọn phương án tốt nhất cho hệ thống Notification Service quy mô lớn và giải thích lý do.
>
> ---
>
> ### Bước 5 - Implementation
>
> Sau khi hoàn thành toàn bộ phân tích ở trên, hãy sinh:
>
> - Sơ đồ kiến trúc dạng văn bản (ASCII Diagram).
> - Mã nguồn Spring Boot mẫu cho phương án được đề xuất.
> - Ví dụ Producer và Consumer.
> - Cơ chế Retry, Dead Letter Queue (DLQ) và Monitoring.

---

# Bảng so sánh giải pháp kiến trúc do AI sinh ra

```text
+----------------------+-----------+-----------+-----------+
| Tiêu chí             | @Async    | RabbitMQ  | Kafka     |
+----------------------+-----------+-----------+-----------+
| Dễ triển khai        | Cao       | Trung bình| Thấp      |
| Hiệu năng            | Trung bình| Cao       | Rất cao   |
| Khả năng mở rộng     | Thấp      | Cao       | Rất cao   |
| Retry                | Hạn chế   | Tốt       | Tốt       |
| Chịu tải lớn         | Kém       | Tốt       | Rất tốt   |
| Độ tin cậy           | Trung bình| Cao       | Rất cao   |
| Theo dõi message     | Hạn chế   | Tốt       | Rất tốt   |
| Chi phí vận hành     | Thấp      | Trung bình| Cao       |
| Phù hợp 1M user      | Không     | Có        | Rất phù hợp|
+----------------------+-----------+-----------+-----------+
```

---

# Kiến trúc được khuyến nghị

```text
                 +-------------------+
                 | Promotion Service |
                 +---------+---------+
                           |
                           v
                 +-------------------+
                 | Notification API  |
                 +---------+---------+
                           |
                           v
                 +-------------------+
                 | Kafka Topic       |
                 | promotion-events  |
                 +---------+---------+
                           |
        +------------------+------------------+
        |                                     |
        v                                     v

+---------------+                  +---------------+
| Email Worker  |                  | SMS Worker    |
+-------+-------+                  +-------+-------+
        |                                  |
        v                                  v

+---------------+                  +---------------+
| SMTP Provider |                  | SMS Provider  |
+---------------+                  +---------------+

        |
        v

+--------------------+
| Dead Letter Queue  |
+--------------------+

        |
        v

+--------------------+
| Monitoring & Alert |
+--------------------+
```

## Kết luận

Giải pháp **Kafka + Consumer Groups + Retry + Dead Letter Queue (DLQ)** là lựa chọn tối ưu nhất cho hệ thống gửi Email/SMS tới **1 triệu người dùng**, vì đáp ứng tốt yêu cầu:

- Xử lý bất đồng bộ hoàn toàn.
- Mở rộng ngang dễ dàng.
- Chịu tải lớn.
- Hỗ trợ Retry và phục hồi lỗi.
- Đảm bảo không làm nghẽn API chính.
- Có thể mở rộng lên hàng chục triệu người dùng trong tương lai.
