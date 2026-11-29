---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop: Xây dựng và triển khai Cloud Library Management System trên AWS

**Cloud Library Management System** là ứng dụng quản lý thư viện và đọc sách trực tuyến, hỗ trợ độc giả, tác giả, thủ thư và quản trị viên trên cùng một hệ thống. Workshop trình bày toàn bộ quy trình từ tổ chức mã nguồn, xây dựng giao diện và API, tích hợp các dịch vụ AWS, triển khai website đến kiểm thử và vận hành.

Bản mã nguồn sử dụng cho Workshop là **nhánh `final`** của dự án. Ứng dụng React/Vite và backend Node.js/Express kết hợp Amazon Cognito, DynamoDB, S3, API Gateway, Lambda, CloudFront và các công cụ triển khai AWS. Trợ lý thư viện sử dụng **Google Gemini** thông qua backend, với API key được quản lý ở phía máy chủ.

- **Mã nguồn chính:** [Cloud Library Management System, nhánh final](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final)
- **Hướng dẫn chạy dự án:** [README.md của nhánh final](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/README.md)
- **Website được công bố:** [Cloud Library trên Amazon CloudFront](https://d1l9tu0i42lvdu.cloudfront.net/)

**Đóng góp cá nhân:** Tôi phụ trách thiết kế và quản lý dữ liệu, đồng thời tham gia tích hợp các dịch vụ AWS phục vụ lưu trữ và xác thực; phối hợp tích hợp mã nguồn, kiểm thử, xử lý lỗi và cập nhật bản triển khai. Workshop trình bày hệ thống chung của nhóm, không quy toàn bộ phần frontend, backend, AI hay triển khai cho một cá nhân.

Phiên bản `final` có chế độ `npm start` để mở giao diện trên máy và kết nối đến backend AWS dùng chung. Những thay đổi trên ứng dụng có thể ảnh hưởng dữ liệu thật, vì vậy Workshop phân biệt thao tác **trải nghiệm**, **phát triển** và **triển khai hạ tầng**. Các dịch vụ tùy chọn như email nhắc hạn chỉ được coi là hoàn tất khi có kiểm tra thực tế tương ứng.

**Minh chứng cập nhật ngày 29/11/2026:** Các hình chụp trong các trang con được lấy từ Cloud Library và AWS Console của nhóm. Thông tin tài khoản được che khi cần; trạng thái hiển thị tại thời điểm chụp không thay thế kiểm thử vận hành liên tục.

## Video demo dự án

Video giới thiệu các chức năng của Cloud Library Management System và hoạt động của hệ thống trên AWS.

<div style="width:100%;max-width:960px;margin:16px auto 22px;">
  <iframe src="https://drive.google.com/file/d/17DuRGNf56qKrVUPLyCdFL8xBnC2mhYUh/preview" title="Video demo Cloud Library Management System" style="display:block;width:100%;aspect-ratio:16 / 9;border:0;border-radius:8px;background:#111;" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
  <p style="margin:10px 0 0;"><a href="https://drive.google.com/file/d/17DuRGNf56qKrVUPLyCdFL8xBnC2mhYUh/view?usp=sharing" target="_blank" rel="noopener noreferrer">Xem video demo trực tiếp trên Google Drive</a></p>
</div>

## Nội dung Workshop

1. [5.1. Tổng quan hệ thống và kiến trúc](5.1-Workshop-overview/)
2. [5.2. Chuẩn bị môi trường và chạy mã nguồn](5.2-Prerequiste/)
3. [5.3. Cơ sở dữ liệu và nguồn sách](5.3-S3-vpc/)
4. [5.4. Ứng dụng và tích hợp dịch vụ AWS](5.4-S3-onprem/)
5. [5.5. Kiểm thử, triển khai, bảo mật và chi phí](5.5-Policy/)
6. [5.6. Vận hành và dọn dẹp tài nguyên](5.6-Cleanup/)
