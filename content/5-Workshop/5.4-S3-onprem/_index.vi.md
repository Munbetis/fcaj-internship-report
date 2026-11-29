---
title: "Lưu trữ và xác thực"
date : 2024-01-01 
weight : 4 
chapter : false
pre : " <b> 5.4. </b> "
---

# Ứng dụng và tích hợp các dịch vụ AWS

Phần này trình bày quá trình các thành phần Cloud Library phối hợp với nhau để tạo thành ứng dụng hoạt động: **React/Vite** hiển thị giao diện, **Node.js/Express** xử lý API, **Cognito** xác thực tài khoản, **DynamoDB** lưu trạng thái nghiệp vụ, **S3** quản lý tệp, và **CloudFront/API Gateway/Lambda** cung cấp website cùng backend trên AWS.

Trên nhánh `final`, website công khai đã được ghi nhận qua CloudFront, chế độ `npm start` kết nối vào backend AWS dùng chung và trợ lý đã được kiểm tra với **Google Gemini**. Các luồng mượn trả, tác giả và thủ thư vẫn cần được kiểm tra bằng tài khoản phù hợp khi trình diễn.

1. [5.4.1. Frontend, backend và triển khai website](5.4.1-prepare/)
2. [5.4.2. Amazon S3 và quản lý tệp](5.4.2-create-interface-enpoint/)
3. [5.4.3. Amazon Cognito và kiểm tra quyền](5.4.3-test-endpoint/)
4. [5.4.4. Các quy trình thư viện và trợ lý Gemini](5.4.4-dns-simulation/)

**Mã nguồn:** [Toàn bộ app trên nhánh final](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app) · [README](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/README.md).
