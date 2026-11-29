---
title: "Kiểm thử và bảo mật"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.5 </b> "
---

# Kiểm thử, triển khai, bảo mật và chi phí

## 1. Kiểm thử chức năng trên bản final

Các bài kiểm tra cần đi từ **giao diện → API → dữ liệu được lưu**. Với môi trường AWS dùng chung, chỉ dùng tài khoản thử nghiệm được cấp phép và tránh tạo phiếu mượn, upload hoặc chỉnh sửa nội dung thật khi chưa cần thiết.

| Kịch bản | Cách xác nhận | Thông tin đã được ghi nhận |
| --- | --- | --- |
| Truy cập website | Mở HTTPS CloudFront, xem danh mục | URL công khai có trong README nhánh `final` |
| Đăng ký, xác minh email và đăng nhập | Dùng tài khoản thử, kiểm tra phiên | Đã có ghi nhận ở giai đoạn tích hợp |
| Dữ liệu sách | Đối chiếu danh mục với DynamoDB | Bản ghi `PK=LIBRARY`, `SK` có tiền tố `books#` |
| Đọc Standard Ebooks | Mở và chuyển chương, kiểm tra nội dung | Bộ 12 ấn bản tiếng Anh đã được chuẩn bị |
| Yêu thích, tiến độ | Lưu rồi tải lại/đăng nhập lại | Đã có ghi nhận lưu qua phiên |
| Mượn/trả, duyệt bản thảo | Theo dõi trạng thái đúng vai trò | Đã được thử trong môi trường phát triển |
| S3 ảnh/PDF | Mở file và kiểm tra giới hạn truy cập | Đã có ghi nhận hoạt động; nên kiểm tra lại trên HTTPS |
| Trợ lý Gemini | Hỏi về sách/quy định, tải lại cuộc trò chuyện | Tài liệu 28/11 ghi nhận 2 câu hỏi hoạt động |
| Email nhắc hạn SES | Kiểm tra lịch và thư gửi thật | Chưa có bằng chứng nghiệm thu đầu-cuối trong tài liệu đọc được |

Có thể kiểm tra API health của bản công khai tại địa chỉ tương ứng dưới cùng domain, ví dụ `https://d1l9tu0i42lvdu.cloudfront.net/api/v1/health`, nhưng nội dung phản hồi và trạng thái thực tế phải được kiểm tra ngay trong buổi demo.

## 2. Chạy các bài kiểm tra trong source

Chạy tại thư mục `app` sau khi đã chuẩn bị môi trường phù hợp:

```powershell
npm run build:share
npm run test:share
npm run build:lambda
npm run infra:prepare
```

Các lệnh trên lần lượt build giao diện chia sẻ, kiểm tra proxy/launcher, đóng gói Lambda và sinh template triển khai. Khi có môi trường test tách biệt, có thể chạy thêm:

```powershell
npm run check
npm run test:e2e
```

`npm run check` bao gồm lint, build và kiểm thử, còn E2E yêu cầu cấu hình trình duyệt và dịch vụ phụ thuộc. Kết quả chạy ở local hoặc phản hồi mô phỏng **không thay thế** việc kiểm tra thực tế trên AWS.

## 3. CI/CD và triển khai an toàn

Quy trình quản lý phiên bản và triển khai được tổ chức như sau:

```text
Thay đổi mã nguồn → GitHub nhánh final → Kiểm tra build/test
                 → AWS CLI/CloudFormation change set
                 → Rà soát tài nguyên đang dùng
                 → Apply có kiểm soát → Kiểm tra CloudFront/API
```

Repository có file `app/.github/workflows/check.yml` dùng để định nghĩa các bước kiểm tra. Tuy nhiên, GitHub Actions chỉ tự phát hiện workflow khi nó nằm trong **`.github/workflows/` ở gốc repository**. Vì vậy, không khẳng định nhánh `final` hiện tự động chạy CI/CD khi push nếu chưa kiểm tra lịch sử Actions và vị trí file.

Trong phần triển khai, script `npm run aws:deploy` tạo change set xem trước; bước `-- --apply` thay đổi tài nguyên AWS thật và chỉ thực hiện khi đã kiểm tra quyền, tài khoản, stack và cấu hình **`existingResources`/`requireExistingStack`** phù hợp. Đặc biệt, không thay thế bảng sách hay Cognito User Pool cũ trong khi hệ thống đang có người dùng.

![Stack cloud-library trong CloudFormation có trạng thái UPDATE_COMPLETE.](/images/5-Workshop/minh-chung-final/A15-1-stack-status.png)

*Stack cloud-library trong CloudFormation có trạng thái UPDATE_COMPLETE.*

![Đầu ra của CloudFormation stack, bao gồm địa chỉ API và các tài nguyên ứng dụng.](/images/5-Workshop/minh-chung-final/A15-2-stack-outputs.png)

*Đầu ra của CloudFormation stack, bao gồm địa chỉ API và các tài nguyên ứng dụng.*

## 4. Quan sát hoạt động và bảo mật

CloudWatch được dùng để kiểm tra log và metric của API Gateway, Lambda và những tác vụ liên quan theo cấu hình thực tế. Khi có lỗi, theo dõi request, HTTP status, thời gian phản hồi và mã lỗi backend, đồng thời che token hoặc thông tin người dùng khi chia sẻ minh chứng.

Bảo mật tập trung ở **Cognito cho người dùng ứng dụng**, **IAM cho các thành phần AWS**, **DynamoDB và S3 cho dữ liệu**, và **Secrets Manager cho khóa Gemini**. Backend phải kiểm tra phiên, vai trò và quyền đối với sách, bản thảo, phiếu mượn cũng như file riêng tư. Không commit `.env`, file cấu hình deploy riêng, access key, mật khẩu hay API key lên GitHub.

![Nhóm nhật ký Lambda API trong Amazon CloudWatch.](/images/5-Workshop/minh-chung-final/A16-1-cloudwatch-groups.png)

*Nhóm nhật ký Lambda API trong Amazon CloudWatch.*

![Các sự kiện thực thi Lambda API được ghi lại trong CloudWatch Logs.](/images/5-Workshop/minh-chung-final/A16-2-cloudwatch-events.png)

*Các sự kiện thực thi Lambda API được ghi lại trong CloudWatch Logs.*

## 5. Dự toán và kiểm soát chi phí

Chi phí cần theo dõi gồm CloudFront, S3 storage và requests, DynamoDB, Lambda, API Gateway, Cognito, CloudWatch và chi phí sử dụng Gemini; email SES/EventBridge chỉ tính theo trạng thái sử dụng thật. Dự toán phải dựa trên giả định số người dùng, lượt đọc, số lượng file, số lần gọi API và AI, thay vì khẳng định một con số không có dữ liệu.

Môi trường dự án từng ghi nhận **AWS Budget 50 USD** với các mốc cảnh báo **10 / 25 / 40 USD**. Budget cảnh báo, không tự động vô hiệu hóa toàn bộ dịch vụ khi vượt ngưỡng. Có thể dùng [AWS Pricing Calculator](https://calculator.aws/) và [AWS Billing & Cost Management](https://console.aws.amazon.com/billing/home) để đối chiếu dự toán với mức sử dụng thực tế.

![AWS Budget 50 USD: chi phí ghi nhận 0,21 USD và dự báo 0,89 USD tại ngày 29/11/2026.](/images/5-Workshop/minh-chung-final/A17-budget-50.png)

*AWS Budget 50 USD: chi phí ghi nhận 0,21 USD và dự báo 0,89 USD tại ngày 29/11/2026.*

**Ảnh ngân sách ngày 29/11/2026:** Budget `CloudLibrary-Total-50USD` có hạn mức 50 USD, chi phí ghi nhận 0,21 USD và dự báo 0,89 USD. Giao diện cho thấy 0/1 email nhận cảnh báo đã được xác minh; cần xác minh địa chỉ nếu muốn nhận thông báo. Budget không tự dừng dịch vụ khi vượt ngưỡng.

## 6. Kết luận kiểm thử

Bản `final` có mã nguồn chạy frontend theo chế độ chia sẻ, cấu hình AWS serverless và tài liệu xác nhận các tương tác Gemini trên CloudFront. Kết quả demo cuối cùng vẫn cần đối chiếu từng chức năng cùng bằng chứng tại thời điểm ghi hình. Các tính năng tùy chọn chưa được kiểm tra end-to-end sẽ được nêu đúng trạng thái, không ghi là đã vận hành hoàn chỉnh.

**Mã nguồn:** [Các bài test](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/test) · [Các lệnh npm](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/package.json) · [Workflow trong app](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/.github/workflows/check.yml) · [Script deploy](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/deploy-aws.mjs) · [Tài liệu Workshop kỹ thuật](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_WORKSHOP.md).
