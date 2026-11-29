---
title: "Các bước chuẩn bị"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

# Chuẩn bị môi trường và chạy mã nguồn nhánh final

## 1. Yêu cầu

Sử dụng Windows 11 với PowerShell và VS Code (hoặc môi trường tương đương). Cài **Git**, **Node.js từ 22.12 trở lên**, npm và Internet. Không cần Docker, Java hay DynamoDB Local để chạy chế độ chia sẻ `npm start` của bản `final`.

Kiểm tra công cụ:

```powershell
git --version
node --version
npm --version
```

## 2. Tải đúng mã nguồn từ GitHub

```powershell
git clone --branch final --single-branch https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem.git
cd CloudLibraryManagementSystem/app
npm ci
```

Lệnh `--branch final` lấy đúng phiên bản Workshop. Các lệnh npm phải chạy trong thư mục **`app`**, nơi có `package.json`.

## 3. Chạy nhanh, sử dụng backend AWS dùng chung

```powershell
npm start
```

Mở **http://127.0.0.1:5173/** hoặc địa chỉ terminal thông báo. Launcher sẽ chuẩn bị frontend nếu cần và chuyển tiếp các yêu cầu `/api/v1` đến backend AWS. Chế độ này **không cần** file `.env`, AWS CLI, User IAM hay chạy `npm run api` riêng. Người dùng đăng nhập bằng tài khoản Cloud Library, không phải tài khoản AWS Console.

Ứng dụng dùng dữ liệu AWS chung. Khi demo, chỉ sử dụng tài khoản và dữ liệu thử nghiệm đã được phép; thao tác tạo, sửa, xóa có thể ảnh hưởng người dùng khác. Dừng ứng dụng bằng `Ctrl + C`.

![Khởi động giao diện cục bộ bằng npm start, sử dụng backend AWS dùng chung.](/images/5-Workshop/minh-chung-final/A04-npm-start.png)

*Khởi động giao diện cục bộ bằng npm start, sử dụng backend AWS dùng chung.*

## 4. Chạy phục vụ phát triển backend

Nếu cần chỉnh sửa API hoặc chạy backend tại máy, cần có AWS CLI, quyền truy cập tài nguyên dự án và cấu hình riêng trong `app/.env`.

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
aws login --profile cloud-library-new --region ap-southeast-1
aws sts get-caller-identity --profile cloud-library-new --region ap-southeast-1
npm run dev
```

Các biến `APP_MODE=aws`, `AWS_PROFILE`, `DYNAMODB_TABLE`, `CONTENT_BUCKET`, `COGNITO_USER_POOL_ID` và cấu hình liên quan phải khớp tài nguyên thực tế đã được cấp quyền. **Không giữ `DYNAMODB_ENDPOINT` trỏ DynamoDB Local khi dùng AWS thật**. Không nhập khóa API Gemini, mật khẩu hoặc access key vào frontend hay GitHub.

Khi tách thành hai terminal để kiểm tra:

```powershell
# Terminal 1
npm run api
```

```powershell
# Terminal 2
npm run dev:frontend
```

## 5. Mở bản website công khai

Website ghi trong README của nhánh `final`: **[https://d1l9tu0i42lvdu.cloudfront.net/](https://d1l9tu0i42lvdu.cloudfront.net/)**. Trang này sử dụng hạ tầng AWS; không cần chạy Hugo hoặc `npm start` để người dùng bên ngoài truy cập.

**Liên kết mã nguồn:** [README nhánh final](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/README.md) · [package.json và scripts](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/package.json) · [Script npm start](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/start-share.mjs) · [Cấu hình máy chia sẻ](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/share.config.json) · [Hướng dẫn chạy chia sẻ](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/ONE_COMMAND_SHARE.md).

![Giao diện website Cloud Library được phân phối qua Amazon CloudFront.](/images/5-Workshop/minh-chung-final/A03-cloudfront-website.png)

*Giao diện website Cloud Library được phân phối qua Amazon CloudFront.*

