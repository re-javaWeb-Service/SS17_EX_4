# Phần 2 – Báo cáo thực thi: Đề xuất chiến lược xác thực cho Blockchain Explorer

---

## Báo cáo phân tích và đề xuất phương pháp xác thực

**Dự án:** Blockchain Explorer  
**Vai trò:** Kiến trúc sư hệ thống  
**Ngày:** 19/06/2026  

---

### 1. Bối cảnh vấn đề

Hệ thống Blockchain Explorer đang được phát triển nhằm phục vụ hàng triệu người dùng toàn cầu, cho phép tra cứu giao dịch, theo dõi địa chỉ ví và thiết lập cảnh báo tùy chỉnh. Hệ thống được xây dựng trên kiến trúc microservices, hỗ trợ đa nền tảng (web và mobile). Trước yêu cầu nghiệp vụ đó, đội ngũ kỹ thuật cần lựa chọn giữa hai phương pháp xác thực: **Session-based Authentication** và **JSON Web Token (JWT)**.

### 2. Phân tích Session-based Authentication

**Ưu điểm:**

- **Thu hồi quyền truy cập tức thì:** Khi phát hiện tài khoản bị xâm phạm, quản trị viên chỉ cần xóa session trên server là người dùng bị đăng xuất ngay lập tức. Đây là lợi thế quan trọng trong hệ thống liên quan đến tài chính như Blockchain Explorer.
- **Triển khai đơn giản:** Spring Boot (framework đang sử dụng trong dự án) hỗ trợ sẵn Session-based Authentication thông qua Spring Security, giúp rút ngắn thời gian phát triển ban đầu và giảm rủi ro lỗi cấu hình.

**Nhược điểm:**

- **Hạn chế khả năng mở rộng:** Mỗi phiên đăng nhập đều được lưu trên server. Khi số lượng người dùng lên đến hàng triệu, server cần một session store tập trung (như Redis) để đồng bộ giữa các instance, tạo ra bottleneck và single point of failure – đi ngược lại yêu cầu scalability cao của hệ thống.
- **Không tương thích tốt với microservices và mobile:** Cookie – cơ chế truyền tải session – không được hỗ trợ tự nhiên trên ứng dụng mobile native. Đồng thời, trong kiến trúc microservices, mỗi service đều phải truy vấn session store trung tâm để xác thực, làm tăng độ trễ và tạo sự phụ thuộc chặt chẽ giữa các dịch vụ.

### 3. Phân tích JSON Web Token (JWT)

**Ưu điểm:**

- **Khả năng mở rộng vượt trội:** JWT hoạt động theo cơ chế stateless – server không lưu trữ bất kỳ phiên nào. Mỗi token chứa đầy đủ thông tin xác thực và được client tự quản lý. Nhờ đó, hệ thống có thể mở rộng theo chiều ngang (thêm server) mà không cần đồng bộ session, đáp ứng hoàn hảo yêu cầu phục vụ hàng triệu người dùng đồng thời.
- **Tích hợp microservices và đa nền tảng hiệu quả:** JWT được truyền qua HTTP Authorization Header, hoạt động nhất quán trên web, mobile và mọi API client. Trong kiến trúc phân tán, mỗi microservice tự xác minh token bằng secret key mà không phụ thuộc vào bất kỳ service nào khác, đảm bảo tính độc lập và giảm thiểu latency.

**Nhược điểm:**

- **Khó thu hồi token trước hạn:** Khi JWT đã được cấp, nó có hiệu lực cho đến khi hết thời gian sống (expiration). Việc vô hiệu hóa token ngay lập tức đòi hỏi cơ chế bổ sung như token blacklist, phần nào làm giảm tính stateless.
- **Phức tạp hơn trong triển khai:** Đội ngũ phát triển cần xử lý nhiều khía cạnh: tạo và xác minh chữ ký số, quản lý secret key an toàn, triển khai cơ chế refresh token, và xử lý token hết hạn phía client. Nếu triển khai không đúng cách, hệ thống có thể gặp lỗ hổng bảo mật nghiêm trọng.

### 4. Đề xuất giải pháp

Dựa trên phân tích trên, **JWT là phương pháp xác thực phù hợp nhất** cho Blockchain Explorer. JWT đáp ứng trọn vẹn cả ba quy tắc nghiệp vụ cốt lõi: scalability cao nhờ cơ chế stateless, hoạt động xuyên suốt trên đa nền tảng, và tích hợp tự nhiên với kiến trúc microservices. Để khắc phục nhược điểm về thu hồi token, giải pháp đề xuất là sử dụng **Access Token có thời hạn ngắn (15 phút)** kết hợp **Refresh Token (7 ngày)** được lưu trong cơ sở dữ liệu và có thể thu hồi khi cần. Cơ chế này vừa duy trì tính stateless cho phần lớn request, vừa đảm bảo khả năng kiểm soát bảo mật khi cần thiết.

**Kết luận:** Mặc dù Session-based Authentication có ưu thế về đơn giản và thu hồi quyền, nhưng các hạn chế về scalability và tính tương thích với kiến trúc phân tán khiến nó không phù hợp với quy mô và tầm nhìn của Blockchain Explorer. JWT, kết hợp với chiến lược refresh token hợp lý, là lựa chọn chiến lược tối ưu cho hệ thống này.
