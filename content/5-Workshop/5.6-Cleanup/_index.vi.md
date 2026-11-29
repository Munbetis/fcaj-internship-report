---
title: "Dọn dẹp tài nguyên"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

# Vận hành và dọn dẹp tài nguyên AWS

## 1. Phân biệt môi trường dùng chung với tài nguyên tạm

Cloud Library đang sử dụng tài nguyên AWS có dữ liệu người dùng và sách. Bảng DynamoDB, S3 nội dung, Cognito User Pool, Lambda/API và website CloudFront có thể còn phục vụ hệ thống sau khi kết thúc Workshop. **Không xóa CloudFormation stack hoặc tài nguyên dùng chung để hoàn thành mục dọn dẹp.**

Nếu chỉ chạy bản `final` bằng `npm start`, chương trình trên máy không tự tạo một stack AWS mới. Để dừng chế độ này, nhấn **`Ctrl + C`** tại terminal. Không cần xóa DynamoDB hay S3.

## 2. Kiểm tra trước khi cập nhật hạ tầng

1. Xác nhận **AWS Account**, Region `ap-southeast-1` và quyền đăng nhập.
2. Xác định stack đang dùng, đối chiếu với file cấu hình riêng của dự án.
3. Kiểm tra các tài nguyên đã có dữ liệu: bảng `CloudLibraryWorkspace`, bucket nội dung và Cognito User Pool.
4. Xem trước **CloudFormation Change Set** và dừng nếu có `Replacement` hoặc `Deletion` ngoài kế hoạch.
5. Giữ cơ chế `existingResources` và `requireExistingStack` khi mục tiêu là cập nhật code nhưng giữ tài khoản/sách cũ.
6. Sao lưu cấu hình và có kế hoạch khôi phục trước khi chỉnh quyền Cognito, S3 CORS hoặc chính sách truy cập.

Dữ liệu trong tài nguyên cũ **không tự hợp nhất** khi tạo bảng hoặc User Pool mới. Tránh coi việc đổi file `.env` là đủ để thay đổi nơi Lambda đọc dữ liệu.

## 3. Dọn tài nguyên thử nghiệm khi được phép

Chỉ dọn những tài nguyên được tạo riêng cho một bài lab, sau khi xác định không còn sử dụng và được người quản lý tài khoản chấp thuận. Kiểm tra bucket artifact, bản build, log, chính sách retention và các tài nguyên phát sinh chi phí. Không xóa stack chỉ vì có tên `cloud-library` nếu chưa hiểu chính sách giữ dữ liệu của stack đó.

Các tài nguyên gắn chính sách **Retain** có thể vẫn tồn tại sau khi xóa stack; ngược lại, một số tài nguyên khác có thể bị xóa. Vì vậy cần xem kỹ danh sách và tác động thực tế trước khi thực thi.

## 4. Theo dõi chi phí sau Workshop

Trên **Billing & Cost Management**, kiểm tra mức sử dụng CloudFront, Lambda, API Gateway, DynamoDB, S3 và CloudWatch. Xem thêm các cấu hình tùy chọn như SES, Scheduler hoặc Gemini và điều chỉnh theo nhu cầu thật. Budget chỉ tạo cảnh báo nên phải theo dõi thủ công hoặc triển khai biện pháp tự động được phê duyệt riêng.

## 5. Tổng kết

Workshop mô tả một hệ thống thư viện đa vai trò sử dụng kiến trúc AWS serverless, quản lý dữ liệu bằng DynamoDB, lưu file bằng S3, xác thực với Cognito và cung cấp trợ lý Gemini. Nhánh `final` là tài liệu và mã nguồn đối chiếu; mọi thao tác cập nhật hoặc dọn hạ tầng cần ưu tiên **giữ an toàn cho người dùng và dữ liệu đang có**.

**Mã nguồn và tài liệu:** [Giữ dữ liệu hiện có](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/DEPLOY_KEEP_EXISTING_DATA.md) · [Triển khai AWS](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_DEPLOYMENT.md) · [Script deploy](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/deploy-aws.mjs) · [Repository nhánh final](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final).
