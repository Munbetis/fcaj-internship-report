---
title: "Kiểm tra S3 Bucket"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.4.1 </b> "
---

# Frontend, backend và triển khai website Cloud Library

## 1. Frontend React/Vite

Giao diện được xây dựng bằng React/Vite, gồm danh mục và chi tiết sách, trình đọc theo chương/PDF, trang đăng ký/đăng nhập, hồ sơ, yêu thích, phiếu mượn, khu vực tác giả, thủ thư, quản trị và trợ lý thư viện.

Mã nguồn nằm trong `app/src/`; các màn hình nghiệp vụ được tổ chức trong `app/src/pages/`, lớp gọi API trong `app/src/api/` và các hook trong `app/src/hooks/`.

Chế độ chạy nhanh của bản `final`:

```powershell
cd CloudLibraryManagementSystem/app
npm ci
npm start
```

Mở **http://127.0.0.1:5173/**. Trong chế độ này, giao diện chạy ở máy người dùng nhưng API và dữ liệu tiếp tục nằm trên AWS. Vì thế, việc mở máy chủ localhost không phải một lần triển khai AWS mới.

## 2. Backend và xử lý nghiệp vụ

Backend Express trong `app/server/` xử lý xác thực, tra cứu sách, lưu dữ liệu đọc, mượn trả, duyệt bản thảo, upload và trợ lý. Các thành phần tiêu biểu:

| File | Vai trò |
| --- | --- |
| `server/app.mjs`, `server/rest.mjs` | Khởi tạo ứng dụng và định tuyến API |
| `server/library.mjs` | Quy tắc nghiệp vụ và vai trò người dùng |
| `server/repository.mjs` | Truy cập dữ liệu DynamoDB |
| `server/storage.mjs`, `server/uploads.mjs` | Đọc/ghi tệp và các luồng upload S3 |
| `server/auth.mjs` | Xác thực Cognito và phiên |
| `server/gemini.mjs`, `server/ai.mjs` | Tích hợp trợ lý Gemini |

Trong môi trường AWS, các yêu cầu đi qua **CloudFront → API Gateway → Lambda**, thay vì gọi trực tiếp backend Express trên máy phát triển.

## 3. Cập nhật website bằng AWS CLI và CloudFormation

Mã nguồn nhánh `final` có `app/scripts/deploy-aws.mjs` và `app/infra/` để quản lý hạ tầng. **Đây là thao tác dành cho người có quyền triển khai, không phải bước bắt buộc để trải nghiệm ứng dụng.**

Với dự án đang có tài khoản và dữ liệu thật, cần giữ nguyên stack, bảng DynamoDB, bucket S3 và Cognito User Pool. Dùng cấu hình riêng `infra/deploy.local.json` đã được kiểm tra; không chép đè bằng `deploy.example.json` hay tạo stack mới chỉ để làm Workshop.

```powershell
# Trong thư mục app, sau khi đăng nhập đúng AWS profile
aws sts get-caller-identity --profile cloud-library-new --region ap-southeast-1
npm run aws:deploy
```

Lệnh `aws:deploy` ở chế độ mặc định chuẩn bị **change set xem trước**. Chỉ khi xác nhận đúng AWS Account, stack, các resource giữ dữ liệu và thay đổi không gây mất dữ liệu mới cân nhắc thực thi:

```powershell
npm run aws:deploy -- --apply
```

Khi cập nhật thành công, kiểm tra **CloudFormation → Stacks → Outputs**, website HTTPS qua CloudFront, API health, dữ liệu cũ và đăng nhập lại. Không ghi nhận `npm start` hoặc `git push` là đã tự động deploy hạ tầng.

**Mã nguồn:** [Frontend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/src) · [Trang giao diện](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/src/pages) · [Backend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/server) · [Script triển khai](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/deploy-aws.mjs) · [Tài liệu giữ dữ liệu](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/DEPLOY_KEEP_EXISTING_DATA.md).
