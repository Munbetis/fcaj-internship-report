---
title: "Dữ liệu sách với DynamoDB"
date : 2024-01-01 
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

# Cơ sở dữ liệu và nguồn sách

Dữ liệu của Cloud Library được chia thành **dữ liệu nghiệp vụ** và **nội dung tệp**. Amazon DynamoDB lưu những bản ghi có khóa và trạng thái, gồm sách, tài khoản ứng dụng, yêu thích, phiếu mượn, yêu cầu và bản thảo. Amazon S3 quản lý các tệp như ảnh bìa, PDF và nội dung chương. Các bản sách đọc trực tuyến sử dụng nguồn **Standard Ebooks**, không chuyển người đọc sang Gutendex/Gutenberg.

Quy trình quan trọng là **lưu metadata và trạng thái trong DynamoDB, quản lý tệp riêng trên S3, rồi để backend kiểm tra quyền trước khi cung cấp dữ liệu cho frontend**.

1. [5.3.1. Tổ chức và truy vấn DynamoDB](5.3.1-create-gwe/)
2. [5.3.2. Chuẩn bị nguồn Standard Ebooks](5.3.2-test-gwe/)

**Mã nguồn:** [repository.mjs](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/repository.mjs) · [standard-ebooks.mjs](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/standard-ebooks.mjs) · [Tài liệu API và DynamoDB](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/API_DYNAMODB.md).
