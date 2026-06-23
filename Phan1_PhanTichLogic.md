# Phần 1 – Phân tích logic: Session-based Authentication vs JWT trong Blockchain Explorer

---

## 1. Giới thiệu bối cảnh

Hệ thống **Blockchain Explorer** phục vụ hàng triệu người dùng toàn cầu với các yêu cầu nghiệp vụ cốt lõi:

| Yêu cầu nghiệp vụ | Mô tả |
|---|---|
| **Scalability** | Xử lý hàng triệu người dùng truy cập đồng thời mà không suy giảm hiệu suất |
| **Cross-platform** | Hoạt động trên web, mobile và nhiều thiết bị khác nhau |
| **Microservices** | Xác thực trơn tru giữa nhiều dịch vụ phân tán trong kiến trúc microservices |

Dưới đây là phân tích chi tiết ưu – nhược điểm của hai phương pháp xác thực trong ngữ cảnh cụ thể của Blockchain Explorer.

---

## 2. Phân tích Session-based Authentication

### 2.1 Cơ chế hoạt động

Session-based Authentication lưu trữ trạng thái phiên đăng nhập của người dùng **tại phía server**. Khi người dùng đăng nhập thành công, server tạo một Session ID, lưu vào bộ nhớ (hoặc cơ sở dữ liệu), và gửi Session ID đó về client thông qua cookie.

```
Client → POST /login (credentials) → Server
Server → Tạo session trong bộ nhớ/DB → Trả cookie chứa Session ID → Client
Client → Gửi cookie theo mỗi request → Server tra cứu session → Xác thực
```

### 2.2 Ưu điểm

| # | Ưu điểm | Phân tích trong ngữ cảnh Blockchain Explorer |
|---|---|---|
| 1 | **Dễ thu hồi quyền truy cập (Revocation)** | Khi phát hiện tài khoản bị xâm phạm, admin có thể xóa session ngay lập tức trên server → người dùng bị đăng xuất tức thì. Điều này rất quan trọng khi hệ thống quản lý thông tin tài chính nhạy cảm như theo dõi ví và cảnh báo giao dịch. |
| 2 | **Đơn giản trong triển khai ban đầu** | Các framework như Spring Boot (đang được sử dụng trong dự án) có hỗ trợ Session-based Authentication sẵn có thông qua Spring Security, giảm thời gian phát triển ban đầu. |
| 3 | **Bảo mật cookie tốt** | Cookie có thể được cấu hình với các cờ `HttpOnly`, `Secure`, `SameSite` để chống tấn công XSS và CSRF ở mức trình duyệt. |

### 2.3 Nhược điểm

| # | Nhược điểm | Phân tích trong ngữ cảnh Blockchain Explorer |
|---|---|---|
| 1 | **Hạn chế nghiêm trọng về Scalability** | Mỗi session cần được lưu trữ trên server. Với hàng triệu người dùng đồng thời, bộ nhớ server bị tiêu tốn rất lớn. Khi mở rộng theo chiều ngang (thêm server), cần giải pháp **sticky session** hoặc **session store tập trung** (Redis, Memcached), tạo thêm điểm chịu lỗi (single point of failure) và tăng độ trễ. |
| 2 | **Không phù hợp cho kiến trúc microservices** | Trong kiến trúc phân tán, mỗi microservice cần truy vấn session store trung tâm để xác thực → tăng latency, tạo sự phụ thuộc chặt chẽ (tight coupling) giữa các service, đi ngược lại nguyên tắc thiết kế microservices. |
| 3 | **Khó hoạt động cross-platform** | Cookie không được hỗ trợ tốt trên mobile native apps và các API client. Ứng dụng mobile cần cơ chế quản lý session phức tạp hơn, gây khó khăn khi Blockchain Explorer cần phục vụ cả web và mobile. |
| 4 | **Hiệu suất giảm khi scale** | Mỗi request đều cần truy vấn session store → I/O overhead tăng tuyến tính theo số lượng người dùng. |

---

## 3. Phân tích JSON Web Token (JWT)

### 3.1 Cơ chế hoạt động

JWT là phương pháp xác thực **stateless** – toàn bộ thông tin xác thực được mã hóa trong token và lưu trữ **tại phía client**. Server không cần lưu trữ trạng thái phiên.

```
Client → POST /login (credentials) → Server
Server → Xác thực → Tạo JWT (Header.Payload.Signature) → Trả token → Client
Client → Gửi JWT trong Header "Authorization: Bearer <token>" → Server xác minh chữ ký → Xác thực
```

### 3.2 Ưu điểm

| # | Ưu điểm | Phân tích trong ngữ cảnh Blockchain Explorer |
|---|---|---|
| 1 | **Scalability vượt trội (Stateless)** | Server không lưu trữ session → không có bottleneck về bộ nhớ. Có thể thêm bao nhiêu server tùy ý mà không cần session synchronization. Với hàng triệu người dùng Blockchain Explorer, đây là lợi thế quyết định. |
| 2 | **Phù hợp hoàn hảo cho Microservices** | Mỗi microservice tự xác minh JWT bằng secret key hoặc public key mà không cần truy vấn service nào khác → giảm latency, giảm coupling, tăng tính độc lập của từng service. |
| 3 | **Cross-platform tự nhiên** | JWT được gửi qua HTTP Header, hoạt động đồng nhất trên web, mobile, desktop, API client. Người dùng Blockchain Explorer trên mọi nền tảng đều có trải nghiệm xác thực nhất quán. |
| 4 | **Hiệu suất cao** | Xác minh JWT chỉ cần tính toán chữ ký (CPU operation) mà không cần truy vấn database/cache → latency cực thấp, phù hợp với yêu cầu real-time của việc theo dõi giao dịch blockchain. |
| 5 | **Chứa thông tin người dùng (Claims)** | JWT payload có thể chứa role, permissions, user ID → các service downstream không cần query lại user info, giảm số lượng database call. |

### 3.3 Nhược điểm

| # | Nhược điểm | Phân tích trong ngữ cảnh Blockchain Explorer |
|---|---|---|
| 1 | **Khó thu hồi token (Revocation)** | Một khi JWT đã được phát hành, nó có hiệu lực cho đến khi hết hạn. Nếu tài khoản bị xâm phạm, không thể vô hiệu hóa token ngay lập tức (trừ khi dùng blacklist, nhưng điều này làm mất tính stateless). **Giải pháp:** Sử dụng Access Token có thời hạn ngắn (15 phút) kết hợp Refresh Token. |
| 2 | **Kích thước token lớn hơn Session ID** | JWT chứa payload và chữ ký nên có kích thước lớn hơn một Session ID đơn giản → tăng bandwidth mỗi request. Tuy nhiên, với hạ tầng mạng hiện đại, mức tăng này không đáng kể. |
| 3 | **Độ phức tạp triển khai cao hơn** | Cần xử lý: tạo/xác minh token, quản lý secret key, triển khai cơ chế refresh token, xử lý token expiration ở client. Đội ngũ phát triển cần hiểu rõ về JWT để tránh các lỗ hổng bảo mật. |
| 4 | **Rủi ro bảo mật nếu triển khai sai** | Lưu trữ JWT trong `localStorage` có thể bị tấn công XSS. Cần tuân thủ best practices: lưu trong `HttpOnly cookie` hoặc bộ nhớ ứng dụng. |

---

## 4. So sánh tổng hợp theo quy tắc nghiệp vụ

| Tiêu chí nghiệp vụ | Session-based | JWT | Đánh giá |
|---|---|---|---|
| **Scalability (triệu người dùng)** | ❌ Yếu – cần session store tập trung, bottleneck khi scale | ✅ Mạnh – stateless, scale ngang dễ dàng | **JWT vượt trội** |
| **Cross-platform (web + mobile)** | ❌ Hạn chế – cookie không phù hợp mobile native | ✅ Tốt – HTTP Header hoạt động mọi nền tảng | **JWT vượt trội** |
| **Microservices** | ❌ Yếu – tight coupling qua session store | ✅ Mạnh – mỗi service tự xác minh độc lập | **JWT vượt trội** |
| **Hiệu suất** | ⚠️ Trung bình – mỗi request cần I/O | ✅ Cao – chỉ cần CPU verification | **JWT vượt trội** |
| **Thu hồi quyền** | ✅ Tốt – xóa session tức thì | ⚠️ Cần giải pháp bổ sung (short-lived token + refresh) | **Session tốt hơn** |
| **Độ phức tạp triển khai** | ✅ Đơn giản hơn | ⚠️ Phức tạp hơn | **Session đơn giản hơn** |

---

## 5. Đề xuất giải pháp

### 🎯 Đề xuất: Sử dụng JWT (JSON Web Token) với cơ chế Refresh Token

**Lý do chính:**

1. **Đáp ứng cả 3 quy tắc nghiệp vụ cốt lõi:** JWT giải quyết triệt để các yêu cầu về scalability, cross-platform, và microservices – ba trụ cột quan trọng nhất của Blockchain Explorer.

2. **Phù hợp bản chất hệ thống:** Blockchain Explorer là hệ thống **read-heavy** (người dùng chủ yếu xem giao dịch, tra cứu địa chỉ ví), stateless authentication của JWT phù hợp hoàn hảo với pattern này.

3. **Khắc phục nhược điểm bằng kiến trúc hợp lý:**

```
┌─────────────────────────────────────────────────┐
│              Kiến trúc JWT đề xuất              │
├─────────────────────────────────────────────────┤
│                                                 │
│  Access Token (ngắn hạn: 15 phút)               │
│  → Dùng cho mọi API request                    │
│  → Stateless verification tại mỗi service       │
│                                                 │
│  Refresh Token (dài hạn: 7 ngày)                │
│  → Lưu trong DB, có thể thu hồi                │
│  → Dùng để cấp Access Token mới                │
│                                                 │
│  Token Blacklist (Redis – chỉ cho trường hợp   │
│  khẩn cấp như tài khoản bị xâm phạm)           │
│                                                 │
└─────────────────────────────────────────────────┘
```

4. **Tương thích với Spring Boot:** Dự án hiện tại sử dụng Spring Boot, có thể tích hợp JWT thông qua **Spring Security + jjwt library** một cách hiệu quả.

### Kết luận

Trong ngữ cảnh cụ thể của Blockchain Explorer với yêu cầu phục vụ hàng triệu người dùng trên nhiều nền tảng và kiến trúc microservices, **JWT là lựa chọn chiến lược tối ưu**. Mặc dù có độ phức tạp triển khai cao hơn, các nhược điểm của JWT đều có giải pháp khắc phục rõ ràng (short-lived token, refresh token, token blacklist), trong khi các nhược điểm của Session-based Authentication lại là những hạn chế mang tính kiến trúc, rất khó vượt qua khi hệ thống mở rộng.
