---
title: "Kiểm tra tích hợp ứng dụng"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4.4 </b> "
---

# Các quy trình nghiệp vụ và trợ lý Gemini

## 1. Đọc sách, yêu thích và tiến độ đọc

Độc giả tra cứu sách, mở chi tiết, đọc PDF hoặc văn bản theo chương ngay trên Cloud Library. Hệ thống hỗ trợ yêu thích, lịch sử và tiến độ đọc theo tài khoản. Với dữ liệu đã ghi nhận trước đó, danh sách yêu thích và vị trí đọc được giữ sau khi tải lại hoặc đăng nhập lại.

Luồng kiểm tra: **đăng nhập → mở sách → thêm yêu thích → đọc và chuyển chương → tải lại/đăng nhập lại → xác nhận trạng thái còn lưu**.

![Danh sách sách yêu thích đã lưu trong tài khoản độc giả.](/images/5-Workshop/minh-chung-final/A10-1-favorites.png)

*Danh sách sách yêu thích đã lưu trong tài khoản độc giả.*

## 2. Mượn, trả và gia hạn

Độc giả gửi yêu cầu mượn; thủ thư xử lý bàn giao, xác nhận nhận trả và cập nhật số bản có thể mượn. Yêu cầu gia hạn, đặt trước và hàng chờ được kiểm tra theo quy định thư viện. Những thay đổi trạng thái cần đồng bộ ở backend/DynamoDB, không chỉ thay đổi nhãn trên giao diện.

Luồng kiểm tra: **gửi yêu cầu → thủ thư xử lý → xem danh sách sách đang mượn → trả sách → đối chiếu tồn kho/trạng thái**.

![Giao diện sách đang mượn và tổng quan trạng thái mượn của độc giả.](/images/5-Workshop/minh-chung-final/A10-2-current-loans.png)

*Giao diện sách đang mượn và tổng quan trạng thái mượn của độc giả.*

![Giao diện theo dõi và yêu cầu gia hạn sách của độc giả.](/images/5-Workshop/minh-chung-final/A10-3-loan-request.png)

*Giao diện theo dõi và yêu cầu gia hạn sách của độc giả.*

![Danh sách phiếu mượn của độc giả với trạng thái đang mượn và đã trả.](/images/5-Workshop/minh-chung-final/A10-5-loan-records.png)

*Danh sách phiếu mượn của độc giả với trạng thái đang mượn và đã trả.*

![Tổng quan quản lý mượn trả dành cho thủ thư.](/images/5-Workshop/minh-chung-final/A12-1-librarian-dashboard.png)

*Tổng quan quản lý mượn trả dành cho thủ thư.*

![Thủ thư theo dõi phiếu đang mượn với tùy chọn nhận trả sách.](/images/5-Workshop/minh-chung-final/A12-2-librarian-loan.png)

*Thủ thư theo dõi phiếu đang mượn với tùy chọn nhận trả sách.*

## 3. Đăng ký tác giả, bản thảo và xét duyệt

Tác giả gửi hồ sơ đăng ký; sau khi được duyệt có thể tạo bản thảo, viết chương, tải PDF/bìa và gửi tác phẩm xét duyệt. Quản trị viên xử lý trạng thái duyệt và việc xuất bản; chỉ nội dung được phép công khai mới xuất hiện trong danh mục đọc. Dự án đã ghi nhận thử nghiệm một tác phẩm hai chương và quá trình cập nhật ảnh bìa.

Luồng kiểm tra: **đăng ký tác giả → duyệt → tạo/lưu bản thảo → gửi duyệt → xuất bản → mở đọc trong danh mục**.

![Khu vực tác giả với danh sách bản thảo và các thao tác biên tập.](/images/5-Workshop/minh-chung-final/A11-1-author-workspace.png)

*Khu vực tác giả với danh sách bản thảo và các thao tác biên tập.*

![Tác giả xem trước nội dung tác phẩm theo chương.](/images/5-Workshop/minh-chung-final/A11-2-author-preview.png)

*Tác giả xem trước nội dung tác phẩm theo chương.*

![Biểu mẫu chỉnh sửa thông tin bản thảo.](/images/5-Workshop/minh-chung-final/A11-3-draft-editor.png)

*Biểu mẫu chỉnh sửa thông tin bản thảo.*

![Thông tin ảnh bìa và tùy chọn hiển thị của tác phẩm.](/images/5-Workshop/minh-chung-final/A11-4-cover-settings.png)

*Thông tin ảnh bìa và tùy chọn hiển thị của tác phẩm.*

![Biểu mẫu soạn thảo và quản lý nội dung chương sách.](/images/5-Workshop/minh-chung-final/A11-5-chapter-editor.png)

*Biểu mẫu soạn thảo và quản lý nội dung chương sách.*

![Các thao tác lưu bản thảo và xem trước nội dung.](/images/5-Workshop/minh-chung-final/A11-6-save-draft.png)

*Các thao tác lưu bản thảo và xem trước nội dung.*

![Khu vực quản trị viên xét duyệt tác phẩm.](/images/5-Workshop/minh-chung-final/A13-admin-reviews.png)

*Khu vực quản trị viên xét duyệt tác phẩm.*

## 4. Trợ lý AI tích hợp Google Gemini

Bản `final` sử dụng Gemini qua backend để trả lời các câu hỏi liên quan đến sách và quy định thư viện. Khóa Gemini nằm trong cấu hình phía máy chủ, kết hợp AWS Secrets Manager và quyền IAM phù hợp; frontend không được truy cập trực tiếp khóa bí mật.

Tài liệu ngày **28/11/2026** ghi nhận hai câu hỏi được xử lý trên website CloudFront: hỏi sách còn sẵn và hỏi giới hạn/thời hạn mượn. Trợ lý trả lời **3 phiếu, 14 ngày** kèm nguồn quy định, đồng thời hội thoại vẫn được lưu sau khi tải lại. Đây là minh chứng cho các ca đã thử, không phải đánh giá toàn bộ độ chính xác của mô hình.

Để trình diễn, có thể hỏi một câu về sách và một câu về quy định, sau đó kiểm tra dữ liệu có nguồn và thử mở lại cuộc hội thoại. Khi trợ lý không có nguồn đáng tin cậy, cần kiểm tra cách trả lời thay vì giả định mô hình luôn đúng.

![Trợ lý Gemini trả lời câu hỏi thư viện trong giao diện Cloud Library.](/images/5-Workshop/minh-chung-final/A14-gemini-chat.png)

*Trợ lý Gemini trả lời câu hỏi thư viện trong giao diện Cloud Library.*

## 5. Các chức năng bổ trợ

Ứng dụng có chức năng **nghe nội dung bằng giọng đọc của trình duyệt**. Nhắc hạn qua **Amazon SES và EventBridge Scheduler** là tính năng có cấu hình trong dự án, còn trạng thái gửi email thật phụ thuộc quyền và cấu hình triển khai; không đánh đồng với chức năng giọng đọc. Những tích hợp Bedrock/Knowledge Bases trong template không thay thế nhà cung cấp Gemini đã ghi nhận ở bản này.

**Mã nguồn:** [Màn hình đọc sách](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/ReaderPage.jsx) · [Màn hình mượn sách](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/LoansPage.jsx) · [Khu tác giả](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AuthorWorkspacePage.jsx) · [Giao diện trợ lý](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AssistantPage.jsx) · [Adapter Gemini](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/gemini.mjs) · [Ghi nhận kiểm tra Gemini](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AI_REPAIR_20261128.md).

![Thông báo hạn trả sách hiển thị trong ứng dụng Cloud Library.](/images/5-Workshop/minh-chung-final/A10-4-due-notifications.png)

*Thông báo hạn trả sách hiển thị trong ứng dụng Cloud Library.*

