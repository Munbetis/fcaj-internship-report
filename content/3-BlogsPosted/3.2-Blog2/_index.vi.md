---
title: "Blog 2: Tìm hiểu Amazon Cognito và ứng dụng xác thực người dùng trong dự án Cloud Library Management System"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Tìm hiểu Amazon Cognito và ứng dụng xác thực người dùng trong dự án Cloud Library Management System

**Bài viết chia sẻ cùng Quang Vỹ.**  
[Bài đăng trên Facebook](https://www.facebook.com/share/p/1F4Kb9ockL/)

Trong quá trình phát triển hệ thống Cloud Library Management System, việc xác thực và quản lý tài khoản người dùng là một trong những chức năng cần thiết. Hệ thống có nhiều nhóm người dùng như độc giả, tác giả, thủ thư và quản trị viên, vì vậy cần có cơ chế xác thực phù hợp để đảm bảo an toàn thông tin và hỗ trợ quản lý quyền truy cập.

Để giải quyết yêu cầu này, nhóm mình lựa chọn Amazon Cognito, một dịch vụ xác thực và quản lý danh tính người dùng do AWS cung cấp.

Bài viết sẽ tập trung giới thiệu Amazon Cognito, các thành phần cơ bản như User Pool và App Client, đồng thời trình bày cách mình ứng dụng dịch vụ này vào chức năng đăng ký, xác minh email và đăng nhập trong dự án Cloud Library Management System.

## 1. Tổng quan về Amazon Cognito

Amazon Cognito là dịch vụ của AWS hỗ trợ quản lý danh tính và xác thực người dùng cho các ứng dụng web và di động.

Thay vì phải tự xây dựng toàn bộ hệ thống xác thực từ đầu, nhà phát triển có thể sử dụng Cognito để triển khai những chức năng như đăng ký tài khoản, đăng nhập, xác minh thông tin liên hệ và khôi phục mật khẩu.

Hai thành phần thường được nhắc đến trong Amazon Cognito là:

- **User Pools:** Quản lý tài khoản người dùng và thực hiện xác thực.

- **Identity Pools:** Hỗ trợ cấp thông tin xác thực AWS tạm thời để ứng dụng truy cập tài nguyên AWS theo quyền được cấu hình.

Trong phạm vi dự án Cloud Library, mình tập trung tìm hiểu và sử dụng Cognito User Pools.

## 2. User Pool và App Client

Khi cấu hình Amazon Cognito, hai thành phần mình cần tìm hiểu đầu tiên là User Pool và App Client.

User Pool là nơi quản lý tài khoản của những người sử dụng ứng dụng. Tùy theo cấu hình, người dùng có thể đăng ký bằng email, xác minh tài khoản và đăng nhập bằng phương thức xác thực được cho phép.

App Client là cấu hình dành cho ứng dụng kết nối với User Pool. App Client xác định những phương thức xác thực và thiết lập liên quan mà ứng dụng có thể sử dụng.

Trong Cloud Library, mình đã tạo User Pool và App Client tại AWS Region Asia Pacific (Singapore), sau đó sử dụng cấu hình này để thử nghiệm chức năng tài khoản của hệ thống.


![Amazon Cognito User Pool của Cloud Library](/images/3-Blogs/Blogs2/blog2_image4.png)

*Amazon Cognito User Pool của Cloud Library.*


Qua bước này, mình hiểu rõ hơn cách ứng dụng kết nối với dịch vụ xác thực được quản lý trên AWS.

## 3. Ứng dụng Amazon Cognito vào Cloud Library

Cloud Library Management System là hệ thống thư viện trực tuyến với nhiều nhóm người dùng, bao gồm độc giả, tác giả, thủ thư và quản trị viên.

Mỗi nhóm người dùng có những chức năng riêng. Vì vậy, ngoài việc quản lý thông tin tài khoản, hệ thống còn cần có cơ chế xác thực để xác định người đang truy cập.

Trong quá trình phát triển, mình đã thực hành và kiểm tra những chức năng cơ bản sau.

### Đăng ký tài khoản

Người dùng nhập các thông tin cần thiết trên giao diện đăng ký của Cloud Library. Ứng dụng gửi yêu cầu đăng ký đến Amazon Cognito để tạo tài khoản trong User Pool.


![Giao diện tạo tài khoản độc giả](/images/3-Blogs/Blogs2/blog2_image1.png)

*Giao diện tạo tài khoản độc giả.*


### Xác minh email

Sau khi đăng ký, người dùng cần hoàn thành bước xác minh email theo cấu hình của hệ thống.

Mình đã thử nghiệm giao diện nhập mã xác nhận và quá trình xác minh tài khoản trước khi đăng nhập.


![Giao diện xác minh email](/images/3-Blogs/Blogs2/blog2_image2.png)

*Giao diện xác minh email.*


### Đăng nhập

Sau khi tài khoản được xác nhận, người dùng có thể đăng nhập vào Cloud Library.

Khi thông tin đăng nhập hợp lệ, Cognito hỗ trợ xác thực và trả về các token tương ứng với luồng xác thực được cấu hình.

Ứng dụng có thể sử dụng kết quả xác thực để xác định phiên đăng nhập và bảo vệ những chức năng yêu cầu người dùng đăng nhập.

### Kết hợp với dữ liệu ứng dụng

Trong Cloud Library, Amazon Cognito đảm nhận chức năng xác thực, còn Amazon DynamoDB được sử dụng để lưu trữ dữ liệu nghiệp vụ.

Ví dụ, khi người dùng thêm một cuốn sách vào danh sách yêu thích, hệ thống cần liên kết thao tác đó với đúng tài khoản.

Trong quá trình thử nghiệm, mình đã kiểm tra việc lưu danh sách yêu thích và xác nhận dữ liệu vẫn tồn tại sau khi đăng xuất rồi đăng nhập lại.

Qua đó, mình hiểu rõ hơn vai trò riêng của dịch vụ xác thực và cơ sở dữ liệu trong cùng một ứng dụng.

## 4. Phân biệt xác thực và phân quyền

Một điểm mình nhận thấy cần phân biệt rõ khi xây dựng hệ thống có nhiều loại tài khoản là Authentication và Authorization.

Authentication là quá trình xác minh người dùng là ai, chẳng hạn thông qua email và mật khẩu.

Authorization là quá trình xác định người dùng đã được xác thực có quyền thực hiện những thao tác nào trong hệ thống.

Ví dụ, trong Cloud Library:

- Độc giả có thể xem và lưu sách yêu thích.

- Tác giả có thể gửi sách để xét duyệt.

- Thủ thư có các chức năng quản lý nghiệp vụ thư viện.

- Quản trị viên có các chức năng quản trị hệ thống.

Amazon Cognito hỗ trợ phần xác thực và cung cấp thông tin danh tính. Tuy nhiên, các quy tắc phân quyền nghiệp vụ vẫn cần được ứng dụng và backend kiểm tra phù hợp, không thể chỉ dựa vào việc ẩn hoặc hiển thị chức năng trên giao diện.

Đây cũng là nội dung mình cần tiếp tục tìm hiểu khi hệ thống có nhiều nhóm người dùng với quyền truy cập khác nhau.

## 5. Những khó khăn và kinh nghiệm rút ra

Khi mới tiếp cận Cognito, mình cần thời gian để phân biệt các thành phần như User Pool, App Client và những bước trong quy trình xác minh tài khoản.

Bên cạnh đó, việc kết nối giao diện đăng ký, đăng nhập với AWS cũng yêu cầu kiểm tra kỹ các thông số cấu hình và cách ứng dụng xử lý kết quả trả về.

Thông qua quá trình thực hành, mình rút ra một số điểm cần chú ý:

- Cần xác định rõ phương thức đăng ký và đăng nhập ngay từ đầu.

- Nên kiểm tra đầy đủ quy trình đăng ký, xác minh email, đăng nhập và đăng xuất.

- Không nên lưu mật khẩu người dùng trong bảng dữ liệu nghiệp vụ.

- Cần phân biệt xác thực tài khoản với kiểm tra quyền truy cập.

- Không đưa thông tin nhạy cảm như mật khẩu, token hoặc App Client Secret lên mã nguồn công khai.

- Khi xây dựng các chức năng yêu cầu đăng nhập, backend cần kiểm tra tính hợp lệ của token và quyền thực hiện thao tác.

Một bài học quan trọng đối với mình là các chức năng liên quan đến tài khoản cần được kiểm thử theo cả quy trình, thay vì chỉ kiểm tra riêng việc đăng nhập thành công.

## 6. Kết luận

Qua quá trình tìm hiểu và thực hành với Amazon Cognito, mình nhận thấy việc sử dụng một dịch vụ xác thực được quản lý giúp giảm bớt những công việc phải tự xây dựng và vận hành.

Đối với dự án Cloud Library Management System, Cognito là một thành phần quan trọng trong quá trình phát triển các chức năng tài khoản người dùng.

Bên cạnh việc biết cách cấu hình User Pool và App Client, mình cũng hiểu thêm về sự khác biệt giữa xác thực, phân quyền và quản lý dữ liệu nghiệp vụ.

Trong thời gian tới, mình muốn tiếp tục tìm hiểu sâu hơn về cơ chế token, kiểm tra quyền truy cập và cách bảo vệ API khi tích hợp Amazon Cognito vào các ứng dụng thực tế.

Mình hy vọng bài viết có thể giúp những bạn mới tiếp cận Amazon Cognito có thêm góc nhìn về cách ứng dụng dịch vụ này vào một dự án web.

## Tài liệu tham khảo

Amazon Cognito Developer Guide:
https://docs.aws.amazon.com/cognito/latest/developerguide/

Amazon Cognito User Pools:
https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html

Amazon Cognito App Clients:
https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html

#AWS #AWSStudyGroup #FCAJ #AmazonCognito #CloudComputing #CloudLibrary
