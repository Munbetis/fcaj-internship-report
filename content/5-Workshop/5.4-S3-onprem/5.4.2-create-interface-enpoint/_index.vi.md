---
title: "Kiểm tra quyền truy cập S3"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.4.2 </b> "
---

# Amazon S3 và lưu trữ nội dung thư viện

## 1. Tách metadata khỏi file

Đầu sách, tác giả, trạng thái xét duyệt và thông tin mượn trả được quản lý trong DynamoDB. File ảnh bìa, chương sách, PDF và tài liệu tác giả tải lên được quản lý bằng **Amazon S3**, với tham chiếu đến Object từ dữ liệu nghiệp vụ.

Trong dự án, bucket nội dung đã được sử dụng để tổ chức các nhóm Object như **`assets/`** và **`chapters/`**. Mã backend chịu trách nhiệm xác định tệp nào được phép đọc hoặc tải lên. Không dùng đường dẫn `localhost` làm địa chỉ lưu trữ tệp chia sẻ giữa nhiều máy.

![Bucket S3 lưu nội dung với các nhóm assets, chapters, seed và uploads.](/images/5-Workshop/minh-chung-final/A07-1-s3-folders.png)

*Bucket S3 lưu nội dung với các nhóm assets, chapters, seed và uploads.*

## 2. Luồng tải file và đọc tài liệu

```text
Người dùng chọn tệp trên giao diện
           ↓
Backend kiểm tra phiên, vai trò và loại tệp
           ↓
Tạo thông tin truy cập tệp được kiểm soát
           ↓
Browser tải tệp lên S3 / đọc tệp từ S3
           ↓
Backend xác nhận tệp và lưu metadata trong DynamoDB
```

Những tài liệu chưa được duyệt không nên tự động công khai. Presigned URL có thời hạn có thể được sử dụng sau khi backend kiểm tra quyền, nhưng URL còn hiệu lực phải được coi là thông tin cần bảo vệ.

## 3. Cấu hình truy cập

- **Block Public Access:** giữ bucket nội dung ở chế độ riêng tư, không mở toàn bộ chỉ để hiển thị ảnh.
- **IAM/Resource policy:** giới hạn tài nguyên và thao tác đọc/ghi mà backend được phép thực hiện.
- **CORS:** cho phép đúng origin/method cần thiết cho trình duyệt; CORS **không** thay thế kiểm tra quyền.
- **Dọn tệp:** tệp không còn dùng phải được rà soát theo quy định dữ liệu, tránh xóa nhầm tài liệu đang tham chiếu.

## 4. Kiểm tra trên hệ thống

1. Mở **S3 → Buckets → bucket nội dung của Cloud Library → Objects**.
2. Kiểm tra có cấu trúc `assets/` hoặc `chapters/` phù hợp với dữ liệu hiện tại.
3. Trong ứng dụng, mở sách có ảnh bìa hoặc PDF; kiểm tra khả năng hiển thị và quyền truy cập.
4. Dùng tài khoản tác giả thử tải một file được phép lên, rồi kiểm tra trạng thái xét duyệt trước khi công khai.
5. Nếu gặp lỗi đọc file, kiểm tra kết quả API, quyền S3, thời hạn URL và CORS, không tắt bảo mật để xử lý tạm.

**Mã nguồn:** [S3 storage adapter](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/storage.mjs) · [Upload API](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/uploads.mjs) · [Giao diện bản thảo](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AuthorDraftForm.jsx) · [Triển khai AWS](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_DEPLOYMENT.md).

![Các đối tượng dữ liệu chương sách định dạng JSON được lưu tại Amazon S3.](/images/5-Workshop/minh-chung-final/A07-2-s3-chapters.png)

*Các đối tượng dữ liệu chương sách định dạng JSON được lưu tại Amazon S3.*

