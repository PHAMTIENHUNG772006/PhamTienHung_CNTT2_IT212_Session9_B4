Prompt
Bạn là một Senior Solution Architect và System Analyst.

## Mục tiêu
Xây dựng tài liệu Non-Functional Requirements (NFR) cho hệ thống Guai-api.

## Ngữ cảnh
Hệ thống sử dụng Spring Boot, MySQL, JWT Authentication và chuẩn bị phục vụ lượng truy cập lớn.

## Yêu cầu
Phân tích và đề xuất chỉ tiêu kỹ thuật cho:
1. Response Time của các API tra cứu sản phẩm.
2. Hiệu suất MySQL, bao gồm chiến lược Indexing.
3. Hiệu năng và bảo mật của luồng cấp phát/xác thực JWT.

## Ràng buộc
- Đưa ra các chỉ số đo lường cụ thể.
- Nội dung phù hợp với hệ thống thực tế.
- Trình bày dưới dạng bảng Markdown.

| ID     | NFR                    | Mô tả                                   | Chỉ tiêu kỹ thuật                                                                                                                 |
| ------ | ---------------------- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| NFR-01 | Response Time          | Thời gian phản hồi API tra cứu sản phẩm | ≤ **2 giây** cho 95% request, ≤ **5 giây** ở tải cao                                                                              |
| NFR-02 | Database Performance   | Tối ưu truy vấn MySQL                   | Tạo **Index** cho các cột tìm kiếm, JOIN và khóa ngoại (ví dụ: `product_id`, `category_id`, `user_id`) để giảm thời gian truy vấn |
| NFR-03 | JWT Security & Latency | Cấp phát và xác thực JWT                | Thời gian xác thực JWT ≤ **100 ms**, sử dụng HTTPS, JWT có thời gian hết hạn phù hợp và từ chối token hết hạn hoặc không hợp lệ   |



