---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Thời gian:** 09/11/2026 – 14/11/2026. **Trạng thái:** Theo nhật ký thực tập.

### Mục tiêu tuần 8

- Chuyển trọng tâm từ cơ sở dữ liệu thử nghiệm sang tài nguyên AWS.
- Tạo bảng DynamoDB và thiết lập S3 cho dữ liệu nội dung của Cloud Library.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành dự kiến / thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu Amazon CloudWatch, Metrics và Logs. Rà soát cấu trúc cơ sở dữ liệu, chuẩn bị chuyển dữ liệu Cloud Library từ môi trường cục bộ lên AWS. | 09/11/2026 | 09/11/2026 | [Cloud Library](../../2-proposal/) |
| 3 | Lên công ty thực tập ngày 10/11. Trao đổi với nhóm về tiến độ Cloud Library, rà soát các hạng mục Database cần hoàn thiện và tiếp tục chuẩn bị báo cáo Workshop. | 10/11/2026 | 10/11/2026 | [Cloud Library](../../2-proposal/) |
| 4 | Thiết lập bảng CloudLibraryWorkspace trên Amazon DynamoDB; xác định Partition Key, Sort Key và tổ chức các nhóm dữ liệu để tích hợp với ứng dụng. | 11/11/2026 | 11/11/2026 | [Cloud Library](../../2-proposal/) |
| 5 | Tìm hiểu thao tác quản lý dữ liệu trên DynamoDB Console. Kiểm tra dữ liệu sách, yêu cầu và thông tin tải lên; phối hợp với Backend để đồng bộ dữ liệu. | 12/11/2026 | 12/11/2026 | [Cloud Library](../../2-proposal/) |
| 6 | Thiết lập Amazon S3 phục vụ Cloud Library, tổ chức lưu trữ ảnh bìa và nội dung chương sách trong assets/ và chapters/. Tìm hiểu quyền truy cập và cấu hình CORS. | 13/11/2026 | 13/11/2026 | [Cloud Library](../../2-proposal/) |
| 7 | Tổng hợp nội dung về DynamoDB và S3, chuẩn bị hình ảnh minh họa. Tiếp tục cập nhật các mục nhật ký, đề xuất dự án và nội dung Workshop song ngữ. | 14/11/2026 | 14/11/2026 | [Cloud Library](../../2-proposal/) |

### Kết quả ghi nhận tuần 8

Tạo bảng CloudLibraryWorkspace với PK/SK trên DynamoDB; thiết lập S3 và tìm hiểu CORS, tổ chức dữ liệu trong assets/ và chapters/.
