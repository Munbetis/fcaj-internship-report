---
title: "Dọn dẹp tài nguyên"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

# Vận hành và dọn dẹp tài nguyên AWS

## 1. Phân biệt môi trường dùng chung với tài nguyên tạm

Cloud Library đang sử dụng tài nguyên AWS có dữ liệu người dùng và sách. Bảng DynamoDB, S3 nội dung, Cognito User Pool, Lambda/API và website CloudFront có thể còn phục vụ hệ thống sau khi kết thúc Workshop. Không xóa CloudFormation stack hoặc tài nguyên dùng chung để hoàn thành mục dọn dẹp.

Nếu chỉ chạy bản `final` bằng `npm start`, chương trình trên máy không tự tạo một stack AWS mới. Để dừng chế độ này, nhấn `Ctrl + C` tại terminal. Không cần xóa DynamoDB hay S3.

## 2. Kiểm tra trước khi cập nhật hạ tầng

1. Xác nhận AWS Account, Region `ap-southeast-1` và quyền đăng nhập.
2. Xác định stack đang dùng, đối chiếu với file cấu hình riêng của dự án.
3. Kiểm tra các tài nguyên đã có dữ liệu: bảng `CloudLibraryWorkspace`, bucket nội dung và Cognito User Pool.
4. Xem trước CloudFormation Change Set và dừng nếu có `Replacement` hoặc `Deletion` ngoài kế hoạch.
5. Giữ cơ chế `existingResources` và `requireExistingStack` khi mục tiêu là cập nhật code nhưng giữ tài khoản/sách cũ.
6. Sao lưu cấu hình và có kế hoạch khôi phục trước khi chỉnh quyền Cognito, S3 CORS hoặc chính sách truy cập.

Dữ liệu trong tài nguyên cũ không tự hợp nhất khi tạo bảng hoặc User Pool mới. Tránh coi việc đổi file `.env` là đủ để thay đổi nơi Lambda đọc dữ liệu.

## 3. Minh chứng thao tác Delete đối với bốn dịch vụ phụ trách

Trong phạm vi Cloud Library, phần này trình bày vị trí thao tác xóa đối với Amazon SES, Amazon S3, Amazon DynamoDB và Amazon Cognito. Ảnh do nhóm chụp trực tiếp trên AWS Console chỉ minh họa việc chọn tài nguyên và xác định nút `Delete`. Nhóm không bấm `Delete`, không xác nhận xóa và không xóa tài nguyên đang phục vụ ứng dụng. Các bước mô tả dưới đây là quy trình tham khảo khi được phép dọn dẹp tài nguyên thử nghiệm, không phải kết quả đã thực hiện.

### 3.1. Amazon SES

Trong AWS Console, mở Amazon SES tại đúng Region và chọn `Configuration` > `Verified identities`. Chỉ chọn email hoặc domain đã xác thực mà người quản lý cho phép dọn dẹp. Khi thực sự cần xóa identity thử nghiệm, người quản trị chọn identity, bấm nút `Delete` rồi kiểm tra và xác nhận trong hộp thoại của AWS. Đối với Cloud Library, chỉ ghi nhận vị trí thao tác, không bấm `Delete` và không xóa identity đang sử dụng để gửi email. Bộ ảnh cung cấp cho phần này không có ảnh SES nên không bổ sung ảnh minh chứng giả định.

### 3.2. Amazon S3

Tại Amazon S3, mở `General purpose buckets` và xác định bucket cần dọn dẹp. Khi xóa một bucket thử nghiệm đã được cấp phép, cần kiểm tra dữ liệu và chính sách lưu giữ, làm trống bucket theo quy trình phù hợp, sau đó chọn bucket và bấm nút `Delete` để chuyển sang bước xác nhận. Hình dưới đây chỉ chụp bucket đã được chọn cùng vị trí nút `Delete`; không thực hiện thao tác `Empty`, `Delete` hoặc xác nhận xóa. Các bucket lưu tài liệu và nội dung Cloud Library được giữ nguyên.

![Giao diện chọn S3 bucket và vị trí nút Delete](/images/5-Workshop/cleanup/01-s3-delete-button.png)

Hình 5.6.1. Danh sách S3 bucket và nút Delete (ảnh minh chứng thao tác, không xóa tài nguyên).

### 3.3. Amazon DynamoDB

Tại Amazon DynamoDB, mở `Tables` ở Region `ap-southeast-1`, tìm bảng cần quản lý. Trong quy trình xóa thật, chỉ tích chọn đúng một bảng thử nghiệm đã được cho phép xóa, bấm nút `Delete` và đọc kỹ hộp thoại xác nhận trước khi quyết định. Ảnh bên dưới chụp giao diện có ba bảng đang được đánh dấu, bao gồm `CloudLibraryWorkspace`; đây chỉ là ảnh minh họa vị trí nút `Delete`, tuyệt đối không thực hiện xóa đồng loạt. Bảng `CloudLibraryWorkspace` vẫn được giữ để bảo vệ dữ liệu sách và nghiệp vụ.

![Giao diện danh sách DynamoDB tables và vị trí nút Delete](/images/5-Workshop/cleanup/02-dynamodb-delete-button.png)

Hình 5.6.2. Danh sách bảng DynamoDB và nút Delete (chỉ chụp màn hình, không xóa bảng).

### 3.4. Amazon Cognito

Tại Amazon Cognito, mở `User pools` và chọn đúng User Pool cần xem. Trong trường hợp xóa một User Pool thử nghiệm đã được phê duyệt, người quản trị chọn pool, bấm nút `Delete` và làm theo quy trình xác nhận trên AWS Console. Ảnh dưới đây cho thấy `CloudLibrary-Team` được chọn và vị trí nút `Delete`, nhưng nhóm chỉ chụp màn hình, không bấm nút, không tắt tính năng bảo vệ xóa và không xóa User Pool. Việc giữ nguyên Cognito bảo đảm tài khoản của hệ thống không bị ảnh hưởng.

![Giao diện danh sách Cognito user pools và vị trí nút Delete](/images/5-Workshop/cleanup/03-cognito-delete-button.png)

Hình 5.6.3. Danh sách Cognito User Pool và nút Delete (chỉ chụp màn hình, không xóa pool).

## 4. Dọn tài nguyên thử nghiệm khi được phép

Chỉ dọn những tài nguyên được tạo riêng cho một bài lab, sau khi xác định không còn sử dụng và được người quản lý tài khoản chấp thuận. Kiểm tra bucket artifact, bản build, log, chính sách retention và các tài nguyên phát sinh chi phí. Không xóa stack chỉ vì có tên `cloud-library` nếu chưa hiểu chính sách giữ dữ liệu của stack đó.

Các tài nguyên gắn chính sách Retain có thể vẫn tồn tại sau khi xóa stack; ngược lại, một số tài nguyên khác có thể bị xóa. Vì vậy cần xem kỹ danh sách và tác động thực tế trước khi thực thi.

## 5. Theo dõi chi phí sau Workshop

Trên Billing & Cost Management, kiểm tra mức sử dụng CloudFront, Lambda, API Gateway, DynamoDB, S3 và CloudWatch. Xem thêm các cấu hình tùy chọn như SES, Scheduler hoặc Gemini và điều chỉnh theo nhu cầu thật. Budget chỉ tạo cảnh báo nên phải theo dõi thủ công hoặc triển khai biện pháp tự động được phê duyệt riêng.

## 6. Tổng kết

Workshop mô tả một hệ thống thư viện đa vai trò sử dụng kiến trúc AWS serverless, quản lý dữ liệu bằng DynamoDB, lưu file bằng S3, xác thực với Cognito và cung cấp trợ lý Gemini. Nhánh `final` là tài liệu và mã nguồn đối chiếu; mọi thao tác cập nhật hoặc dọn hạ tầng cần ưu tiên giữ an toàn cho người dùng và dữ liệu đang có.

Mã nguồn và tài liệu: [Giữ dữ liệu hiện có](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/DEPLOY_KEEP_EXISTING_DATA.md) · [Triển khai AWS](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_DEPLOYMENT.md) · [Script deploy](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/deploy-aws.mjs) · [Repository nhánh final](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final).
