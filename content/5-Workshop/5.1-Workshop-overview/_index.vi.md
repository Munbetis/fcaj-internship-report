---
title: "Giới thiệu"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

# Tổng quan dự án và kiến trúc hệ thống

## 1. Bối cảnh và mục tiêu

Cloud Library kết hợp quản lý sách vật lý với thư viện số. Người dùng có thể tra cứu, đọc sách theo chương hoặc PDF ngay trên website, đánh dấu yêu thích và theo dõi việc mượn sách. Tác giả có khu vực gửi bản thảo; thủ thư xử lý mượn, trả và gia hạn; quản trị viên quản lý tài khoản, sách, quy định và quy trình xét duyệt.

Bốn nhóm người dùng chính là **Độc giả, Tác giả, Thủ thư và Quản trị viên**. Trạng thái phiên đăng nhập, quyền truy cập và dữ liệu nghiệp vụ cần được kiểm tra tại backend, không chỉ dựa vào việc ẩn nút trên giao diện.

## 2. Kiến trúc triển khai trên AWS

![Sơ đồ kiến trúc AWS và Google Gemini của Cloud Library.](/images/5-Workshop/minh-chung-final/A01-architecture.png)

*Sơ đồ kiến trúc tổng thể Cloud Library Management System.*

**Luồng hoạt động:** Trình duyệt mở website HTTPS từ CloudFront; CloudFront phân phối frontend được lưu trong S3 và chuyển những yêu cầu API đến API Gateway. Lambda chạy backend Express, xác minh phiên hoặc token khi cần, kiểm tra quyền nghiệp vụ và truy cập DynamoDB/S3. Cognito phục vụ đăng ký, xác minh email và đăng nhập. Trợ lý AI nhận câu hỏi thông qua backend, gọi Gemini theo cấu hình và trả kết quả về ứng dụng.

Cách chạy bằng `npm start` trên máy không tạo một backend mới: chương trình phục vụ giao diện ở `127.0.0.1:5173` và chuyển tiếp API đến backend AWS hiện có.

## 3. Công nghệ và vai trò

| Thành phần | Công nghệ thực tế | Nhiệm vụ |
| --- | --- | --- |
| Giao diện | React, Vite, JavaScript, CSS | Danh mục, trình đọc, các màn hình nghiệp vụ |
| API | Node.js, Express; Lambda và API Gateway | Điều phối các yêu cầu, kiểm tra quyền và nghiệp vụ |
| Danh tính | Amazon Cognito | User Pool, xác minh email, đăng nhập |
| Dữ liệu | Amazon DynamoDB | Sách, hồ sơ, mượn trả, yêu thích, bản thảo |
| Tệp | Amazon S3 | Ảnh bìa, PDF, chương sách, file tác giả |
| Phân phối | Amazon CloudFront | Website HTTPS và chuyển tiếp API |
| Trợ lý | Google Gemini, Secrets Manager | Trả lời câu hỏi, bảo vệ API key phía server |
| Theo dõi và triển khai | CloudWatch, IAM, AWS CLI, CloudFormation/SAM | Ghi log, cấp quyền, cập nhật ứng dụng |
| Nguồn sách | Standard Ebooks | 12 ấn bản tiếng Anh có nội dung theo chương |

Hệ thống có cấu hình Amazon SES và EventBridge Scheduler cho thông báo nhắc hạn, nhưng không đồng nhất **có mã tích hợp** với **đã gửi email thật thành công**. Amazon Bedrock và các khả năng nâng cao khác trong template cũng không phải nhà cung cấp AI đang dùng cho bản trợ lý đã kiểm tra.

## 4. Kết quả được ghi nhận

Theo tài liệu của nhánh `final`, website được công bố qua CloudFront và trợ lý Gemini đã trả lời các câu hỏi về sách, quy định vào ngày **28/11/2026**. Việc đăng ký, xác minh email, mượn trả, đọc sách, yêu thích và xuất bản có ghi nhận thử nghiệm trước đó. Khi làm demo chính thức, cần kiểm tra lại từng luồng trên website hiện tại, không suy từ tài liệu rằng mọi chức năng luôn hoạt động.

**Liên kết mã nguồn:** [README dự án](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/README.md) · [Frontend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/src) · [Backend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/server) · [Mô tả kiến trúc workshop](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_WORKSHOP.md).

![Kho mã nguồn Cloud Library Management System trên GitHub, nhánh final.](/images/5-Workshop/minh-chung-final/A02-github-final.png)

*Kho mã nguồn Cloud Library Management System trên GitHub, nhánh final.*

