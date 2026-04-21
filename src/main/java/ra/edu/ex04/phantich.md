## Phần 1 – Phân tích: Default Properties trong Spring Boot

## Spring Boot quản lý cấu hình mặc định như thế nào?

Spring Boot cung cấp sẵn một tập hợp các cấu hình mặc định (Default Properties) cho ứng dụng, ví dụ như:
- server.port = 8080
- context-path = /

Các cấu hình này được định nghĩa bên trong framework và tự động áp dụng khi chạy ứng dụng.

Spring Boot sử dụng cơ chế External Configuration, cho phép ghi đè các giá trị mặc định thông qua:
- application.properties
- application.yml
- biến môi trường
- tham số dòng lệnh

## Có thể tìm danh sách cấu hình ở đâu?

Danh sách đầy đủ các cấu hình có thể tìm tại:
- Tài liệu chính thức của Spring Boot (Common Application Properties)
- File metadata do Spring Boot cung cấp (spring-configuration-metadata.json)

## Kết luận

Spring Boot có sẵn cấu hình mặc định và cho phép ghi đè linh hoạt mà không cần sửa code Java.