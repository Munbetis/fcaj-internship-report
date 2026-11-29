---
title: "Blog 4: Tìm hiểu AWS Amplify: Cách mình nhìn lại kiến trúc và những lưu ý khi dùng thực tế"
date: 2026-11-28
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Tìm hiểu AWS Amplify: Cách mình nhìn lại kiến trúc và những lưu ý khi dùng thực tế

**Bài viết chia sẻ cùng Quang Vỹ.**  
[Bài đăng trên Facebook](https://www.facebook.com/share/p/19rQ7f2TDL/)

Hồi mới bắt đầu tìm cách đưa một trang web React/Vite lên AWS, cảm giác đầu tiên của mình là khá ngợp. Để web chạy được đúng chuẩn, thường sẽ phải tự tay dựng hàng loạt thứ rời rạc: tạo S3 để chứa file, nối CloudFront làm CDN, xin chứng chỉ SSL trên ACM, rồi cấu hình thêm đường ống CI/CD để mỗi lần sửa code không phải build tay rồi upload lại.

Đó là lý do mình tìm hiểu AWS Amplify — và sau khi tự vẽ lại kiến trúc cũng như tìm hiểu cách nó vận hành bên dưới, mọi thứ trở nên rõ ràng hơn rất nhiều. Bài viết này tổng hợp lại những gì mình đúc kết được về Amplify, kèm vài điểm rất dễ hiểu nhầm khi mới tiếp cận.

*Lưu ý về phạm vi:* Bài viết trình bày kết quả tìm hiểu AWS Amplify. Trong dự án Cloud Library, nhóm sử dụng AWS CLI và AWS CloudFormation cho công việc triển khai, không triển khai hệ thống bằng AWS Amplify.

## 1. AWS Amplify thực chất là gì?

Hiểu đơn giản, AWS Amplify không phải là một hạ tầng mới tách biệt khỏi AWS. Nó là một lớp bọc điều phối nằm phía trên các dịch vụ lõi quen thuộc như S3, CloudFront, Cognito, DynamoDB hay Lambda.

Thay vì phải mở từng dịch vụ lên cấu hình thủ công và nối quyền IAM với nhau, Amplify gom quy trình đó lại thành một nơi thống nhất để lập trình viên Frontend/Mobile có thể đưa sản phẩm lên chạy nhanh nhất.

Nếu có đọc qua tài liệu của AWS, bạn sẽ thấy nhắc đến Gen 1 và Gen 2. Điểm khác biệt cốt lõi chỉ nằm ở cách làm việc:

- Gen 1 (trước 2023): Chủ yếu thao tác qua câu lệnh hỏi đáp trên Amplify CLI hoặc giao diện Amplify Studio, bên dưới sinh ra template CloudFormation.

- Gen 2 (từ 2023 – nay): Chuyển sang hướng Code-first trên nền AWS CDK. Toàn bộ phần Backend (Auth, Data, Storage, Functions) được khai báo thẳng bằng TypeScript, đồng thời mỗi người trong team có một môi trường Cloud Sandbox riêng để test mà không đụng dữ liệu của nhau.

## 2. Kiến trúc hoạt động của AWS Amplify


![Sơ đồ mô tả kiến trúc AWS Amplify trong nội dung nghiên cứu, không phải kiến trúc triển khai thực tế của Cloud Library](/images/3-Blogs/Blogs4/blog4_image1.jpeg)

*Sơ đồ mô tả kiến trúc AWS Amplify trong nội dung nghiên cứu, không phải kiến trúc triển khai thực tế của Cloud Library.*


Nhìn vào sơ đồ trên, cách Amplify vận hành được tách thành 2 luồng khá rõ ràng:

- Lập trình viên viết code trên VS Code rồi git push lên GitHub.

- GitHub gửi tín hiệu (Webhook) sang AWS Amplify.

- Amplify tự động kéo code mới, chạy lệnh cài thư viện (npm ci), đóng gói (npm run build) và phát hành lên môi trường chạy thật kèm sẵn HTTPS. Điểm mình thấy rất yên tâm là cơ chế Atomic Deploy: nếu bản build mới bị lỗi giữa chừng, trang web đang chạy của bản cũ vẫn giữ nguyên, không bị sập.

Khi người dùng truy cập trang web, yêu cầu sẽ đi qua 2 phần chính:

- **Amplify Hosting:** Chịu trách nhiệm phân phối giao diện web (hỗ trợ cả SPA như React/Vue lẫn SSR như Next.js/Nuxt) qua mạng CDN toàn cầu.

- **Amplify Backend:** Gom 4 nhóm tính năng cơ bản nhất của một ứng dụng:

- **Authentication:** Đăng ký, đăng nhập, phân quyền và cấp JWT Token (chạy trên Amazon Cognito).

- **Storage:** Lưu trữ ảnh, file PDF, tài liệu (chạy trên Amazon S3).

- **Database:** Lưu trữ dữ liệu ứng dụng có khả năng tự mở rộng (chạy trên Amazon DynamoDB).

- **Function:** Chạy các hàm xử lý logic phía server theo sự kiện (chạy trên AWS Lambda).

## 3. Những điểm dễ hiểu nhầm & Lưu ý khi dùng thực tế

Đây là mấy điểm lúc mới tìm hiểu mình từng bị nhầm, ghi lại để ai mới dùng đỡ mất thời gian gỡ lỗi:

- Dùng Amplify Hosting không bắt buộc phải dùng Amplify Backend: Hai phần này hoàn toàn độc lập. Bạn có thể chỉ dùng Amplify Hosting để deploy giao diện (giống Vercel/Netlify), còn phần Backend thì nối sang các dịch vụ AWS đã tạo sẵn bên ngoài (như Cognito, API Gateway, Lambda, DynamoDB, S3 riêng lẻ) hoặc thậm chí backend ngoài AWS.

- Lỗi 404 khi F5 trên ứng dụng SPA (React/Vue): Khi deploy xong, trang chủ mở bình thường nhưng vào trang con (ví dụ /books/123) rồi bấm tải lại trang rất dễ dính lỗi 404. Nguyên nhân là server tìm file vật lý không thấy; cách xử lý là vào mục Hosting → Rewrites and redirects trên Amplify Console, thêm rule 200 (Rewrite) trỏ về /index.html.

- **Cẩn thận với biến môi trường ở Frontend:** Trên Amplify Console có mục Environment variables rất tiện để gắn link API hay ID của Cognito. Tuy nhiên, mọi biến bắt đầu bằng VITE_ (hoặc NEXT_PUBLIC_) đều sẽ được đóng gói thẳng xuống trình duyệt người dùng. Tuyệt đối không đặt AWS Access Key hay Secret Key vào đây.

- Khi nào không nên dùng Amplify? Nếu hệ thống cần tùy biến sâu về mạng nội bộ (VPC phức tạp), chạy Microservices trên Kubernetes (EKS) hoặc cần tinh chỉnh chi tiết từng chính sách cache trên CloudFront/WAF, việc tự lắp ghép từng dịch vụ AWS riêng lẻ sẽ chủ động hơn nhiều.

## 4. Tổng kết

AWS Amplify không thay thế việc hiểu các dịch vụ lõi của AWS, nhưng nó giúp rút ngắn đáng kể thời gian từ lúc viết code đến khi có một sản phẩm chạy thật trên Cloud. Khi đã nắm rõ luồng git push → Amplify Hosting và cách nó kết nối với Backend bên dưới, bạn vừa triển khai nhanh hơn, vừa dễ dàng mở rộng hoặc tách nhỏ hạ tầng về sau khi dự án lớn lên.

## Tài liệu tham khảo

Welcome to AWS Amplify Hosting - AWS Amplify Hosting

#AWS #AWSAmplify #AmazonWebServices #CloudComputing #Serverless #WebDevelopment #AWSStudyGroupVN #FCAJ
