---
title: "Blog 1: Tìm hiểu Amazon DynamoDB và ứng dụng vào dự án Cloud Library Management System"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Tìm hiểu Amazon DynamoDB và ứng dụng vào dự án Cloud Library Management System

**Bài viết chia sẻ cùng Quang Vỹ.**  
[Bài đăng trên Facebook](https://www.facebook.com/share/p/19uBdTjbJs/)

Xin chào mọi người,

Mình hiện đang tham gia chương trình thực tập First Cloud AI Journey (FCAJ). Trong quá trình tìm hiểu các dịch vụ AWS và thực hiện dự án nhóm Cloud Library Management System, mình được phân công phụ trách phần cơ sở dữ liệu.

Ban đầu, mình chủ yếu làm việc với các kiến thức về cơ sở dữ liệu quan hệ đã học ở trường. Khi bắt đầu tìm hiểu Amazon DynamoDB, mình nhận thấy cách thiết kế và truy xuất dữ liệu của NoSQL có khá nhiều điểm khác biệt. Vì vậy, mình muốn chia sẻ một số kiến thức và kinh nghiệm đã tìm hiểu trong quá trình thực hiện dự án.

## 1. Tổng quan về Amazon DynamoDB

Amazon DynamoDB là dịch vụ cơ sở dữ liệu NoSQL được AWS quản lý hoàn toàn. Dịch vụ này hỗ trợ lưu trữ và truy xuất dữ liệu với độ trễ thấp, đồng thời có khả năng mở rộng theo nhu cầu sử dụng.

Một điểm thuận tiện của DynamoDB là người dùng không cần tự quản lý máy chủ cơ sở dữ liệu. AWS đảm nhận các công việc liên quan đến hạ tầng, giúp nhà phát triển tập trung hơn vào việc thiết kế dữ liệu và xây dựng chức năng ứng dụng.

DynamoDB tổ chức dữ liệu thông qua ba thành phần cơ bản:

- **Table:** Nơi lưu trữ tập hợp dữ liệu.

- **Item:** Một bản ghi trong bảng.

- **Attribute:** Các thuộc tính của bản ghi.

Mỗi Item được xác định bằng Primary Key. Tùy theo thiết kế, khóa chính có thể chỉ gồm Partition Key hoặc kết hợp Partition Key với Sort Key.

Khác với cách thiết kế cơ sở dữ liệu quan hệ, khi sử dụng DynamoDB, mình cần quan tâm nhiều hơn đến cách ứng dụng sẽ truy xuất dữ liệu. Đây cũng là điểm mình mất khá nhiều thời gian tìm hiểu lúc bắt đầu.

## 2. Giới thiệu về dự án Cloud Library Management System

Cloud Library Management System là dự án nhóm xây dựng hệ thống quản lý thư viện, hướng đến việc hỗ trợ người dùng tìm kiếm sách, đọc sách trực tuyến và quản lý những thông tin liên quan đến thư viện.

Hệ thống được phát triển với nhiều nhóm chức năng như quản lý sách, tài khoản người dùng, danh sách yêu thích và quy trình gửi sách của tác giả.

Trong dự án, nhóm mình tìm hiểu và sử dụng một số dịch vụ AWS, trong đó Amazon Cognito hỗ trợ xác thực người dùng, còn Amazon DynamoDB được sử dụng để lưu trữ các dữ liệu nghiệp vụ của ứng dụng.

Phần mình phụ trách tập trung vào việc tổ chức dữ liệu và thử nghiệm những thao tác liên quan đến cơ sở dữ liệu.


![Giao diện danh mục sách của Cloud Library](/images/3-Blogs/Blogs1/blog1_image1.png)

*Giao diện danh mục sách của Cloud Library.*


## 3. Ứng dụng DynamoDB vào hệ thống

Khi bắt đầu thiết kế database, mình cần xác định những loại dữ liệu hệ thống sẽ quản lý và cách các chức năng truy cập đến chúng.

Đối với thông tin sách, dữ liệu có thể bao gồm mã sách, tên sách, tác giả, thể loại và các thuộc tính mô tả. Trong đó, bookId được sử dụng để định danh từng cuốn sách.

Với dữ liệu người dùng, mình cần phân biệt giữa thông tin phục vụ xác thực và thông tin phục vụ chức năng của hệ thống.

Amazon Cognito đảm nhận quá trình đăng ký, xác minh email và đăng nhập. DynamoDB lưu những dữ liệu nghiệp vụ cần thiết, chẳng hạn thông tin liên quan đến danh sách sách yêu thích.

Trong quá trình thực hành, mình đã thử nghiệm chức năng thêm sách vào danh sách yêu thích và kiểm tra dữ liệu sau khi đăng xuất, đăng nhập lại. Kết quả cho thấy thông tin yêu thích vẫn được lưu và có thể truy xuất khi người dùng đăng nhập trở lại.

Qua bước thử nghiệm này, mình hiểu rõ hơn cách ứng dụng liên kết dữ liệu với tài khoản người dùng và duy trì trạng thái dữ liệu giữa các phiên đăng nhập.


![Các bản ghi sách trong Amazon DynamoDB](/images/3-Blogs/Blogs1/blog1_image2.png)

*Các bản ghi sách trong Amazon DynamoDB.*


Ngoài ra, dự án còn có những nghiệp vụ liên quan đến tác giả gửi sách xét duyệt và quản lý quá trình mượn trả. Đây là những phần cần tiếp tục nghiên cứu cách tổ chức dữ liệu phù hợp khi tích hợp các chức năng của hệ thống.

## 4. Những điểm cần chú ý khi thiết kế dữ liệu

Trong quá trình tìm hiểu DynamoDB, mình nhận thấy một số khái niệm quan trọng cần chú ý.

### Thứ nhất là thiết kế Primary Key

Việc lựa chọn Partition Key và Sort Key ảnh hưởng trực tiếp đến cách dữ liệu được tổ chức và truy xuất. Vì vậy, cần xác định trước những yêu cầu truy vấn phổ biến của ứng dụng.

### Thứ hai là lựa chọn thao tác truy xuất dữ liệu

DynamoDB hỗ trợ các thao tác như GetItem, Query và Scan.

- GetItem phù hợp khi cần lấy một Item dựa trên đầy đủ khóa chính.

- Query được sử dụng khi cần truy xuất dữ liệu theo điều kiện khóa.

- Scan đọc dữ liệu trong bảng hoặc chỉ mục và có thể tiêu thụ nhiều tài nguyên nếu sử dụng không phù hợp.

Ví dụ, khi hệ thống cần lấy thông tin một cuốn sách theo bookId, việc truy xuất theo khóa chính sẽ phù hợp hơn so với đọc toàn bộ bảng rồi lọc kết quả.

### Thứ ba là xác định Access Patterns.

Trước khi thiết kế bảng, mình cần đặt ra những câu hỏi như:

- Người dùng sẽ tìm sách theo thông tin nào?

- Hệ thống cần lấy danh sách yêu thích theo người dùng hay theo sách?

- Những dữ liệu nào cần được truy xuất thường xuyên?

- Có cần sử dụng thêm chỉ mục để hỗ trợ các truy vấn khác không?

Việc trả lời những câu hỏi này giúp mình hiểu rằng thiết kế database trên DynamoDB cần xuất phát từ nhu cầu của ứng dụng, thay vì chỉ tập trung vào cấu trúc lưu trữ.

## 5. Những khó khăn và kinh nghiệm rút ra

Khó khăn ban đầu của mình là chưa quen với cách tổ chức dữ liệu của DynamoDB. Khi đã học cơ sở dữ liệu quan hệ, mình thường suy nghĩ theo hướng tạo các bảng riêng và liên kết dữ liệu thông qua khóa ngoại.

Tuy nhiên, khi tìm hiểu DynamoDB, mình phải thay đổi cách tiếp cận và chú ý hơn đến những thao tác truy xuất mà ứng dụng cần thực hiện.

Bên cạnh đó, việc kết hợp dữ liệu từ DynamoDB với quá trình xác thực bằng Cognito cũng yêu cầu mình hiểu rõ vai trò của từng dịch vụ.

Thông qua các bước thực hành, mình rút ra một số kinh nghiệm:

- Cần xác định yêu cầu chức năng trước khi thiết kế database.

- Không nên lựa chọn khóa chính một cách tùy ý.

- Nên thử nghiệm với dữ liệu nhỏ trước khi mở rộng.

- Cần kiểm tra việc lưu và truy xuất dữ liệu sau các thao tác của người dùng.

- Nên chú ý đến quyền truy cập, hiệu năng và chi phí ngay từ giai đoạn thiết kế.

Mặc dù những phần mình đã thực hiện mới là một phần của hệ thống Cloud Library, quá trình này giúp mình hiểu rõ hơn cách đưa kiến thức về cơ sở dữ liệu vào một dự án có nhiều chức năng.

## 6. Kết luận

Qua quá trình tìm hiểu và sử dụng Amazon DynamoDB, mình nhận thấy đây là một dịch vụ phù hợp với nhiều ứng dụng cần quản lý dữ liệu NoSQL và mở rộng theo nhu cầu.

Điều mình học được không chỉ là cách tạo bảng hay thực hiện các thao tác CRUD, mà còn là cách suy nghĩ về cấu trúc dữ liệu dựa trên nhu cầu truy xuất thực tế.

Trong thời gian tới, mình sẽ tiếp tục tìm hiểu thêm về thiết kế Access Patterns, Global Secondary Index và cách tối ưu truy vấn để áp dụng tốt hơn vào Cloud Library Management System.

Mình hy vọng bài viết có thể hữu ích cho những bạn mới bắt đầu tìm hiểu DynamoDB. Nếu mọi người đã từng sử dụng dịch vụ này trong dự án thực tế, mình rất mong được tham khảo thêm những kinh nghiệm về cách thiết kế và tối ưu cơ sở dữ liệu.

## Tài liệu tham khảo

Amazon DynamoDB Developer Guide: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/

Amazon Cognito Developer Guide:
https://docs.aws.amazon.com/cognito/latest/developerguide/

#AWS #AWSStudyGroup #FCAJ #AmazonDynamoDB #NoSQL
