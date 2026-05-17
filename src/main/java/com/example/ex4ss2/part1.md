SOAP (Simple Object Access Protocol)

SOAP là một giao thức Web Service chuẩn hóa dùng XML để trao đổi dữ liệu giữa các hệ thống.

Đặc điểm chính:

dùng XML
có cấu trúc chặt chẽ
hỗ trợ WS-Security
hỗ trợ giao dịch phân tán
có hợp đồng dịch vụ WSDL
thường dùng trong hệ thống doanh nghiệp lớn
REST (Representational State Transfer)

REST là một phong cách kiến trúc Web Service hoạt động chủ yếu trên HTTP.

Đặc điểm chính:

lightweight
thường dùng JSON
stateless
hiệu suất cao
dễ phát triển
phù hợp microservices/mobile/web

Hệ thống core banking có yêu cầu:

tính toàn vẹn dữ liệu cực cao
giao dịch tài chính nghiêm ngặt
bảo mật mạnh
distributed transaction
tuân thủ chuẩn tài chính quốc tế

SOAP đáp ứng rất tốt các yêu cầu này.

Ưu điểm của SOAP
a. Bảo mật mạnh (WS-Security)

SOAP hỗ trợ:

XML Encryption
XML Signature
WS-Security
SAML
message-level security

Điều này rất quan trọng trong ngân hàng.

Ví dụ:

ký số giao dịch
chống giả mạo dữ liệu
mã hóa nội dung message

REST thường phải tự xây dựng thêm cơ chế bảo mật.

b. Hỗ trợ ACID & Distributed Transaction

SOAP hỗ trợ:

WS-AtomicTransaction
WS-ReliableMessaging

Giúp:

rollback transaction
đảm bảo dữ liệu nhất quán
giao dịch liên ngân hàng an toàn

Đây là yếu tố cực kỳ quan trọng cho core banking.

c. Hợp đồng dịch vụ chặt chẽ (WSDL)

SOAP có WSDL:

mô tả đầy đủ API
kiểu dữ liệu rõ ràng
validate request/response

Rất phù hợp môi trường enterprise.

d. Độ tin cậy cao

SOAP hỗ trợ:

retry
reliable messaging
chuẩn enterprise mature

Ngân hàng cần độ ổn định hơn tốc độ phát triển.

Nhược điểm của SOAP
a. Hiệu suất thấp hơn REST

SOAP dùng XML:

payload lớn
parse chậm
tiêu tốn bandwidth

Ví dụ SOAP request thường lớn hơn JSON nhiều lần.

b. Phức tạp

SOAP yêu cầu:

WSDL
XSD
XML schema
cấu hình phức tạp

Thời gian phát triển lâu hơn.

c. Khó tích hợp frontend/mobile hiện đại

Ứng dụng mobile/web hiện đại thường ưu tiên:

JSON
REST
lightweight APIs

SOAP không tối ưu cho frontend.

Kết luận cho Legacy System
Đề xuất: SOAP

SOAP phù hợp vì:

bảo mật enterprise mạnh
hỗ trợ distributed transaction
độ tin cậy cao
chuẩn hóa tốt
phù hợp giao dịch tài chính nghiêm ngặt


Microservices yêu cầu:

scalability
tốc độ phát triển nhanh
hiệu suất cao
dễ deploy
tương thích mobile/web

REST đáp ứng rất tốt.

Ưu điểm của REST
a. Hiệu suất cao

REST thường dùng JSON:

nhẹ hơn XML
parse nhanh
giảm bandwidth

Điều này cực kỳ quan trọng với:

mobile apps
web frontend
high traffic systems
b. Stateless

REST stateless:

server không lưu session
dễ scale horizontally
phù hợp cloud-native architecture

Microservices rất cần điều này.

c. Dễ phát triển

REST đơn giản hơn SOAP:

dùng HTTP chuẩn
dễ debug
dễ test bằng Postman
learning curve thấp

Giúp team phát triển nhanh.

d. Tích hợp frontend/mobile cực tốt

Frontend hiện đại dùng:

JSON
Axios
Fetch API
Retrofit

REST là tiêu chuẩn phổ biến nhất hiện nay.

e. Phù hợp CI/CD & DevOps

REST APIs:

dễ containerize
dễ deploy
dễ versioning
dễ monitoring

Rất phù hợp Kubernetes và microservices.

Nhược điểm của REST
a. Không có chuẩn bảo mật mạnh như SOAP

REST thường dùng:

JWT
OAuth2
HTTPS

Tuy mạnh nhưng không enterprise-standardized như WS-Security.

b. Không hỗ trợ distributed transaction mạnh

REST không mạnh về:

transaction coordination
rollback cross-service

Microservices thường phải dùng:

Saga Pattern
Eventual Consistency
c. Thiếu contract strict như SOAP

REST linh hoạt nhưng:

dễ inconsistency
khó enforce schema tuyệt đối
Kết luận cho Microservices
Đề xuất: REST

REST phù hợp vì:

hiệu suất cao
lightweight
dễ mở rộng
dễ tích hợp mobile/web
phát triển nhanh
phù hợp cloud & microservices


| Tiêu chí                | SOAP             | REST              |
| ----------------------- | ---------------- | ----------------- |
| Kiểu dữ liệu            | XML              | JSON/XML          |
| Hiệu suất               | Thấp hơn         | Cao               |
| Payload                 | Nặng             | Nhẹ               |
| Bảo mật                 | WS-Security mạnh | OAuth2/JWT        |
| Distributed Transaction | Rất tốt          | Hạn chế           |
| Độ phức tạp             | Cao              | Thấp              |
| Stateless               | Không bắt buộc   | Có                |
| Khả năng mở rộng        | Trung bình       | Rất tốt           |
| Mobile/Web              | Không tối ưu     | Tối ưu            |
| Enterprise Integration  | Rất mạnh         | Tốt               |
| Tốc độ phát triển       | Chậm hơn         | Nhanh             |
| Chuẩn hợp đồng          | WSDL chặt chẽ    | OpenAPI linh hoạt |




