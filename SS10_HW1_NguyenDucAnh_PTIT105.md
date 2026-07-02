# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (Dạng Phân tích)

## 1. Lựa chọn phương án
**Đáp án:** Phương án tối ưu nhất là **Phương án B** (Khởi tạo workspace trong Antigravity, index toàn bộ thư mục Guai-api. Sử dụng prompt yêu cầu tổng hợp logic nghiệp vụ).

## 2. Phân tích lý do chọn Phương án B
Phương án B phát huy tối đa sức mạnh của các công cụ AI thế hệ mới (Agentic AI) trong việc xử lý codebase lớn vì các lý do sau:
- **Xử lý ngữ cảnh toàn cục (Global Context):** Antigravity có khả năng đọc và index toàn bộ thư mục. Nó hiểu được mối liên hệ chặt chẽ giữa các tầng kiến trúc (Controller gọi Service, Service gọi Repository, Filter chặn request đầu vào). Từ đó, AI có thể tự theo vết (trace) toàn bộ luồng Checkout Flow một cách chính xác.
- **Tự động hóa hoàn chỉnh & Đúng định dạng (Format):** Việc cung cấp prompt chi tiết đóng vai trò (Act as a System Analyst) và chỉ định rõ cấu trúc đầu ra (Pre-conditions, Main flow, Exceptions) giúp AI xuất ra thẳng một bản đặc tả SRS hoàn chỉnh. Điều này tiết kiệm rất nhiều thời gian biên tập.
- **Giảm thiểu sai sót do con người (Human Error):** Giao phó việc xâu chuỗi logic cho AI giúp tránh được tình trạng hiểu sai hoặc bỏ sót các nhánh rẽ (edge cases) khi tự tổng hợp thủ công.

## 3. Phân tích lỗ hổng logic và rủi ro của 2 phương án còn lại

### Phương án A (Dùng Github Copilot bôi đen từng đoạn và tự tổng hợp)
- **Thất thoát ngữ cảnh (Context Loss):** Copilot Chat trong tình huống này chỉ có góc nhìn "cục bộ" (local context) đối với đoạn code được bôi đen. Nó không thể biết được Filter trước đó đã xử lý những gì, hay Service bên dưới sẽ throw ra những Exception nào.
- **Rủi ro phân mảnh (Fragmentation):** Việc thu thập các lời giải thích rời rạc từ từng file rồi tự "lắp ghép" lại thành một tài liệu tổng thể rất dễ gây đứt gãy logic, đặc biệt trong các luồng giao dịch phức tạp (transactional flows).
- **Tính thủ công cao (Low Efficiency):** Đi ngược lại mục đích sử dụng AI để tăng năng suất, phương án này tốn quá nhiều công sức copy, paste và tự xâu chuỗi thông tin.

### Phương án C (Copy thủ công 5 file code vào web ChatGPT/Gemini)
- **Vượt quá giới hạn Token (Context Window Limit):** Các file code Java thực tế (đặc biệt là Controller và Service của chức năng Checkout) thường chứa hàng ngàn dòng code. Việc dán toàn bộ cùng lúc dễ dàng vượt ngưỡng xử lý của mô hình, khiến AI bị "tràn bộ nhớ", quên mất thông tin ở đầu hoặc phân tích hời hợt.
- **Mất liên kết cấu trúc dự án (Structure Loss):** Khi copy paste text thuần túy, AI không thấy được cấu trúc thư mục, các annotation cấu hình, hay sự liên kết Dependency Injection thực tế của framework, dẫn đến việc có thể nội suy sai luồng hoạt động.
- **Rủi ro bảo mật (Data Leakage):** Việc sao chép trực tiếp mã nguồn doanh nghiệp (đặc biệt là các phần quan trọng như thanh toán) lên các công cụ public chat (trừ khi dùng bản Enterprise) vi phạm nghiêm trọng các chính sách bảo mật thông tin.
