# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (Dạng Phân tích)

## 1. Đáp Án Chọn
**Phương án B**: Khởi tạo workspace trong Antigravity (version 1.23+), index toàn bộ thư mục `Guai-api`. Sử dụng prompt đóng vai trò System Analyst để đọc toàn bộ luồng xử lý và tổng hợp thành bản đặc tả Use Case (SRS format).

## 2. Lý Do Lựa Chọn Phương Án B (Sức Mạnh Của Indexing & Tracing)
Phương án này phát huy tối đa sức mạnh của các công cụ AI chuyên dụng cho phân tích mã nguồn lớn nhờ khả năng đọc hiểu cấu trúc toàn cục (global context) của dự án:
* **Khả năng lập chỉ mục (Indexing) toàn diện:** Bằng cách index toàn bộ thư mục `Guai-api`, công cụ xây dựng một đồ thị liên kết giữa tất cả các thành phần. AI không chỉ nhìn thấy mã nguồn mà còn hiểu được kiến trúc tổng thể và mối quan hệ giữa các file.
* **Tự động truy vết luồng thực thi (Call-graph Tracing):** Khi được cung cấp điểm bắt đầu là endpoint `/api/v1/checkout`, AI có khả năng tự động lần theo luồng gọi hàm từ Controller, xuống Service, tương tác với Repository, và đặc biệt là nhận diện được các thành phần đánh chặn (interceptor) như JWT Security Filter áp dụng lên endpoint đó.
* **Tối ưu hóa thời gian và định dạng:** Prompt yêu cầu rõ ràng vai trò (System Analyst) và cấu trúc đầu ra (`Pre-conditions`, `Main flow`, `Exceptions`). AI tự động tổng hợp logic kỹ thuật thành ngôn ngữ nghiệp vụ, giảm thiểu hoàn toàn công đoạn "dịch" và lắp ghép thủ công.

## 3. Phân Tích Lỗ Hổng & Rủi Ro Của Các Phương Án Còn Lại

### Phương Án A: Mở lần lượt từng file và hỏi Copilot Chat
* **Thất thoát ngữ cảnh (Context Loss) nghiêm trọng:** Copilot Chat (khi dùng theo cách bôi đen từng đoạn) chỉ hiểu ngữ cảnh cục bộ (local context) của chính đoạn code được chọn. Nó không tự động liên kết được biến hoặc logic này với cấu trúc của file Repository hay Security Filter nằm ở file khác nếu không được chỉ định tường minh.
* **Thiếu sót logic ngầm (Implicit Logic):** JWT Security Filter thường hoạt động ngầm (under the hood) trước khi request chạm tới Controller. Nếu chỉ đọc file Controller và Service, người phân tích sẽ bỏ sót hoàn toàn luồng xác thực (Authentication/Authorization) trong phần `Pre-conditions` của tài liệu.
* **Gánh nặng tổng hợp thủ công:** Bắt người dùng phải tự thu thập các mảnh giải thích rời rạc từ AI rồi tự viết lại thành tài liệu SRS, rất dễ xảy ra sai sót, bỏ sót chi tiết hoặc mâu thuẫn logic giữa các tầng kiến trúc.

### Phương Án C: Copy thủ công 5 file vào Web UI (ChatGPT/Gemini)
* **Rủi ro lựa chọn thiếu file (Human Error):** Con số "5 file" dựa trên nhận định chủ quan của con người. Trong các dự án lớn, logic thường phụ thuộc vào các file cấu hình, các interface, base class, hoặc các utility class khác. Nếu copy thiếu một file định nghĩa DTO (Data Transfer Object) hoặc Entity, AI sẽ bị "mù" một phần thông tin và dễ dẫn đến hiện tượng ảo tưởng (hallucination).
* **Giới hạn về Context Window & Sự mạch lạc:** Dù các mô hình hiện tại có cửa sổ ngữ cảnh lớn, việc ném code thô (raw code) không qua indexing sẽ khiến AI khó xác định chính xác mối quan hệ phân cấp và luồng dữ liệu chạy thực tế giữa các class.
* **Không thể tương tác động (No dynamic exploration):** Nếu trong quá trình phân tích, AI phát hiện ra một lời gọi hàm tới một module bên ngoài hoặc một package khác mà con người chưa copy vào, nó không thể tự đi tìm file đó để đọc thêm như công cụ ở Phương án B, dẫn đến tài liệu SRS bị cụt logic ở các đoạn tích hợp hệ thống.