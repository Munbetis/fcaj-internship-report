---
title: "Bản đề xuất"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Cloud Library Management System

## Đề xuất hệ thống quản lý thư viện và đọc sách trực tuyến ứng dụng AWS

### 1. Tóm tắt điều hành

**Cloud Library Management System** là dự án nhóm được đề xuất và phát triển trong chương trình thực tập First Cloud AI Journey (FCAJ). Hệ thống hướng đến việc kết hợp quản lý sách vật lý với thư viện số, cho phép độc giả tìm kiếm và đọc sách trên website, đồng thời cung cấp công cụ nghiệp vụ cho tác giả, thủ thư và quản trị viên.

Đề tài được nhóm thảo luận từ đầu tháng 10/2026. Trong phạm vi phân công, tôi phụ trách chính **thiết kế và quản lý dữ liệu**, bao gồm xác định yêu cầu, chuẩn bị và kiểm tra dữ liệu sách, thử nghiệm dữ liệu cục bộ và tổ chức dữ liệu nghiệp vụ trên Amazon DynamoDB. Tôi đồng thời tham gia tích hợp các dịch vụ lưu trữ và xác thực AWS (Amazon S3, Amazon Cognito), phối hợp tích hợp mã nguồn, kiểm thử, xử lý lỗi và cập nhật bản triển khai Cloud Library. Các thành viên khác đảm nhận những phần chuyên trách về frontend, backend, kiểm thử, triển khai và trợ lý AI; các hoạt động tích hợp là kết quả phối hợp của nhóm.

Giải pháp sử dụng **React/Vite** cho giao diện; **Node.js** cho xử lý nghiệp vụ; **Amazon Cognito** cho đăng ký, xác thực email và đăng nhập; **Amazon DynamoDB** cho dữ liệu nghiệp vụ; và **Amazon S3** cho tệp nội dung số. Nhóm tìm hiểu và sử dụng AWS CLI cùng CloudFormation trong phương án triển khai. Ở bản `final` (29/11/2026), website đã có địa chỉ CloudFront công khai và stack `cloud-library` được ghi nhận ở trạng thái `UPDATE_COMPLETE`. API được triển khai qua API Gateway và Lambda; khóa của trợ lý Google Gemini được quản lý phía máy chủ bằng AWS Secrets Manager. Đây là kết quả tích hợp chung của nhóm, không phải phần việc Database cá nhân.

**Kho mã nguồn nhóm:** [Cloud Library Management System, nhánh `final`](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final) · **Website:** [Cloud Library trên CloudFront](https://d1l9tu0i42lvdu.cloudfront.net/). Phần minh chứng Database của tôi được đối chiếu với dữ liệu và mã nguồn trên nhánh `final`.

### 2. Tuyên bố vấn đề

#### Vấn đề hiện tại

Khi thông tin đầu sách, bản sách vật lý và giao dịch mượn trả được quản lý ở nhiều nơi, việc kiểm tra tình trạng còn sách, giải quyết yêu cầu của độc giả và đối chiếu dữ liệu có thể tốn thời gian. Nhu cầu đọc từ xa, lưu sách yêu thích và tiếp nhận tác phẩm do người dùng gửi lên cũng đòi hỏi hệ thống lưu trữ nhiều loại dữ liệu khác nhau.

Bên cạnh đó, độc giả, tác giả, thủ thư và quản trị viên không có cùng quyền truy cập. Nếu không tách bạch chức năng xác thực, phân quyền, dữ liệu nghiệp vụ và lưu trữ tệp, quá trình phát triển sẽ khó kiểm thử và bảo trì.

#### Giải pháp

Nhóm đề xuất website Cloud Library với bốn vai trò tài khoản chính: **Reader, Author, Librarian, Admin**; khách chưa đăng nhập có thể xem nội dung công khai theo chính sách hệ thống. Các phân hệ đề xuất gồm:

- Tra cứu sách, lọc thể loại, xem chi tiết sách và thông tin tác giả.
- Đọc tài liệu trực tuyến theo chương hoặc PDF, lưu sách yêu thích và tiến độ đọc.
- Gửi yêu cầu mượn, nhận trả, đặt trước và gia hạn sách vật lý; kiểm tra bản sách khả dụng.
- Đăng ký tác giả, quản lý bản thảo, gửi xét duyệt và công bố tác phẩm sau khi được phê duyệt.
- Quản lý danh mục, thông tin người dùng, chính sách thư viện và báo cáo nghiệp vụ.
- Nghiên cứu tự động hóa thông báo nhắc hạn và chức năng trợ lý hỗ trợ tra cứu.

Thông tin nghiệp vụ được lưu trong DynamoDB; ảnh bìa, PDF và nội dung chương sử dụng kho lưu trữ S3 phù hợp. Cognito xác thực danh tính; máy chủ ứng dụng phải kiểm tra quyền đối với từng thao tác nghiệp vụ.

#### Lợi ích và hoàn vốn đầu tư (ROI)

Giải pháp hướng tới giảm thao tác đối chiếu thủ công, cải thiện khả năng tra cứu, tổ chức dữ liệu có hệ thống và rèn luyện kỹ năng tích hợp dịch vụ đám mây của nhóm. Đây là đề tài thực hành, **chưa có số liệu định lượng về tiết kiệm thời gian hoặc doanh thu** để tính ROI. Việc đánh giá chi phí và lợi ích sẽ dựa trên số liệu vận hành, phạm vi kiểm thử và khối lượng truy cập thực tế.

### 3. Kiến trúc giải pháp

#### Sơ đồ kiến trúc hệ thống

![Kiến trúc hệ thống Cloud Library: AWS và Google Gemini](/images/5-Workshop/minh-chung-final/A01-architecture.png)

*Sơ đồ kiến trúc Cloud Library Management System dùng cho bản `final`.*

Sơ đồ thể hiện kiến trúc triển khai theo nhánh `final` với CloudFront, S3 frontend, API Gateway, Lambda, Cognito, DynamoDB, S3 nội dung, CloudWatch, cùng Google Gemini và Secrets Manager. Dịch vụ SES/EventBridge thuộc luồng nhắc hạn có điều kiện và chưa được xác nhận gửi email tự động thành công. Luồng cơ bản gồm người dùng thao tác trên giao diện React, xác thực tài khoản qua Cognito và gọi API xử lý nghiệp vụ. Backend sử dụng DynamoDB để đọc/ghi dữ liệu, kết hợp S3 khi cần lưu hoặc truy xuất tệp. CloudFormation và AWS CLI hỗ trợ triển khai hạ tầng trong phạm vi nhóm.

#### Dịch vụ AWS sử dụng

| Dịch vụ | Vai trò đối với Cloud Library | Mức độ ghi nhận |
| --- | --- | --- |
| **Amazon DynamoDB** | Lưu dữ liệu sách, trạng thái thư viện, yêu cầu, thông tin người dùng và nghiệp vụ | Đã tạo bảng `CloudLibraryWorkspace` và kiểm tra các Item |
| **Amazon S3** | Lưu ảnh bìa, PDF, tài liệu tải lên và nội dung chương | Đã thiết lập và nghiên cứu các nhóm `assets/`, `chapters/` |
| **Amazon Cognito** | Quản lý User Pool, đăng ký, xác minh email, đăng nhập | Đã kiểm tra luồng tài khoản và User Pool |
| **AWS IAM** | Quản lý danh tính và quyền truy cập tài nguyên AWS của nhóm | Đã thực hành, tiếp tục rà soát Least Privilege |
| **Amazon SES / EventBridge Scheduler** | Phương án nhắc hạn trả sách bằng email | Đã nghiên cứu; kết quả gửi tự động cần kiểm tra riêng |
| **AWS Lambda / API Gateway / CloudFront** | Chạy backend, tiếp nhận API và phân phối website HTTPS | Stack `cloud-library` ở trạng thái `UPDATE_COMPLETE`; website CloudFront có đường dẫn công khai |
| **AWS Secrets Manager / Google Gemini** | Lưu khóa phía máy chủ và trả lời câu hỏi của độc giả | Tài liệu ngày 28/11 ghi nhận thử nghiệm câu hỏi trên website CloudFront |
| **Amazon CloudWatch** | Ghi log và theo dõi Lambda API | Đã ghi nhận Log group và Log events trong AWS Console |
| **AWS CLI / CloudFormation** | Hỗ trợ thao tác và triển khai tài nguyên theo cấu hình | Stack `cloud-library` đã được cập nhật; đối chiếu trong AWS Console |

#### Thiết kế thành phần

- **Giao diện:** React/Vite hiển thị danh mục, khu vực đọc sách, yêu thích, quản lý và tác giả.
- **Xác thực:** Cognito User Pool nhận yêu cầu đăng ký, xác minh email và đăng nhập.
- **Backend:** Node.js xử lý các yêu cầu sách, quản lý tài khoản, mượn trả, bản thảo và phân quyền.
- **Database:** DynamoDB lưu dữ liệu có cấu trúc phục vụ truy vấn nghiệp vụ.
- **Storage:** S3 lưu Object và được truy xuất theo chính sách truy cập phù hợp.
- **Nguồn nội dung:** Standard Ebooks được nhóm lựa chọn làm nguồn ấn bản công cộng phục vụ danh mục sách tiếng Anh, bên cạnh các tác phẩm do tác giả gửi.

#### Thiết kế cơ sở dữ liệu với Amazon DynamoDB

Trong giai đoạn đầu, tôi chuẩn bị dữ liệu mẫu bằng JSON và Node.js, sau đó thử nghiệm thao tác CRUD với DynamoDB Local. Đến ngày **11/11/2026**, nhóm thiết lập bảng **`CloudLibraryWorkspace`** tại Region `ap-southeast-1`, sử dụng khóa chuỗi **`PK`** (Partition Key) và **`SK`** (Sort Key).

Ngày **29/11/2026**, truy vấn tại AWS Console với `PK = LIBRARY` và điều kiện `SK` bắt đầu bằng `books#` đã trả về **16 Item sách** (gồm cả sách lưu trữ/ẩn), trong đó có các đầu sách từ Standard Ebooks. Bảng có trạng thái Active, Capacity mode On-demand và tổng số Item ước tính hiển thị là 834. **PITR của bảng `CloudLibraryWorkspace` đang Off** tại thời điểm chụp, nên không mô tả bảng này đã bật phục hồi theo thời điểm. Dữ liệu sách thuộc nhóm khóa `PK = LIBRARY`, với `SK` có tiền tố `books#`, ví dụ `books#aws-foundations`. Cách tổ chức này cho phép lưu những nhóm Item khác nhau trong cùng một bảng và truy vấn theo cặp khóa phù hợp. Cần tiếp tục rà soát Access Patterns, phân biệt Query với Scan, và kiểm tra tính nhất quán khi có cập nhật mượn trả hoặc thay đổi trạng thái bản thảo.

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

| Giai đoạn | Nội dung | Mốc tham chiếu từ nhật ký |
| --- | --- | --- |
| Khởi tạo đề tài | Phân tích vai trò, chức năng, nguồn sách và chia nhiệm vụ | 05–10/10/2026 |
| Thiết kế dữ liệu | Chuẩn bị dữ liệu JSON, script nhập sách, mô hình tài khoản và nghiệp vụ | 12–17/10/2026 |
| Thử nghiệm cục bộ | DynamoDB Local, các thao tác CRUD và trao đổi cấu trúc API | 19–24/10/2026 |
| Tích hợp tài khoản | Tìm hiểu Cognito, kiểm tra đăng ký, xác minh email, đăng nhập và yêu thích | 26–31/10/2026 |
| Tài nguyên AWS | Thiết lập DynamoDB, S3, quyền truy cập và tổ chức tài liệu | 09–21/11/2026 |
| Tích hợp, báo cáo | Kiểm tra ứng dụng, rà soát dữ liệu, biên soạn blog và Workshop | 23–28/11/2026 |
| Kiểm thử cuối kỳ | Rà soát các luồng nghiệp vụ, ghi nhận lỗi và bàn giao | Dự kiến 30/11–12/12/2026 |

#### Yêu cầu kỹ thuật

Môi trường phát triển sử dụng Node.js, npm, React/Vite và các tệp cấu hình phù hợp. Việc kết nối DynamoDB và S3 cần thông tin Region, tên tài nguyên và quyền IAM đúng phạm vi. Các giá trị xác thực và khóa bí mật phải nằm trong cấu hình được bảo vệ, không đưa lên kho mã nguồn công khai.

Đối với các tệp do tác giả gửi, hệ thống cần kiểm tra quyền người tải lên, kiểu tệp và trạng thái xét duyệt; tệp chưa được duyệt không nên tự động công bố. Backend cần xác minh danh tính khi xử lý hành động có quyền và kiểm tra trạng thái sách trước khi cập nhật giao dịch.

### 5. Lộ trình & Mốc triển khai

#### Lộ trình dự án

Lộ trình được xây dựng dựa trên tiến trình ghi trong sổ nhật ký thực tập. Các công việc giai đoạn tháng 9–11/2026 thể hiện hoạt động học tập, thiết kế và tích hợp đã được ghi nhận; công việc tháng 12/2026 hiện là kế hoạch, chưa phải kết quả xác nhận.

| Thời gian | Trọng tâm | Minh chứng phù hợp |
| --- | --- | --- |
| 21/09–03/10 | Nền tảng AWS, IAM, MFA, AWS Credits | Worklog tuần 1–2, hình chụp bài lab |
| 05/10–24/10 | Cloud Library, thiết kế dữ liệu, DynamoDB Local | Worklog tuần 3–5, GitHub, cấu trúc dữ liệu |
| 26/10–07/11 | Tích hợp, xác thực, nghiên cứu S3 và các dịch vụ hỗ trợ | Worklog tuần 6–7 |
| 09/11–21/11 | DynamoDB trên AWS, S3, Cognito, kiểm thử chức năng | Worklog tuần 8–9, ảnh AWS Console |
| 23/11–28/11 | Tích hợp tổng thể, blog, Workshop song ngữ | Worklog tuần 10, nội dung website |
| 30/11–12/12 | Kiểm thử bổ sung, bàn giao và báo cáo | Kế hoạch ở Worklog tuần 11–12 |

### 6. Ước tính ngân sách

#### Chi phí hạ tầng

Nhóm thực tập nhận hướng dẫn đăng ký **AWS Credits trị giá 200 USD**. Khoản này là giới hạn nguồn tín dụng được ghi trong nhật ký, **không phải số tiền dự án đã chi**. Để lập dự toán chính xác, cần nhập loại dịch vụ, cấu hình, số yêu cầu, dung lượng lưu trữ và lượng dữ liệu truyền qua mạng vào [AWS Pricing Calculator](https://calculator.aws/).

Theo ảnh AWS Budgets ngày **29/11/2026**, nhóm đã tạo ngân sách **`CloudLibrary-Total-50USD`** với hạn mức **50 USD**, giai đoạn **22/11–22/12/2026**. Giao diện ghi nhận **0,21 USD** chi phí tính theo ngân sách và mức dự báo **0,89 USD** tại thời điểm chụp. Đây là số liệu theo AWS Budget trong kỳ, không phải tổng chi phí đã quyết toán của toàn bộ dự án. Thông báo email của Budget hiển thị **0/1 địa chỉ đã xác minh**, cần xác minh người nhận để nhận cảnh báo.

#### Kết quả dự toán từ AWS Pricing Calculator

Nhóm lập dự toán với quy mô demo và số lượng yêu cầu **giả định theo tháng**. Ảnh Calculator ghi nhận sáu dịch vụ đã được tính thành công:

| Dịch vụ | Giả định sử dụng chính | Chi phí dự toán (USD/tháng) |
| --- | --- | ---: |
| Amazon CloudFront | 10 GB dữ liệu truyền ra, 100.000 yêu cầu HTTPS | 1,32 |
| AWS Lambda | 100.000 yêu cầu, 30.000 GB-giây | 0,42 |
| Amazon S3 | 10 GB lưu trữ, yêu cầu PUT/GET theo giả định | 0,26 |
| Amazon API Gateway | 100.000 yêu cầu HTTP API | 0,13 |
| Amazon SES | 1.000 email gửi | 0,10 |
| Amazon DynamoDB | 1 GB dữ liệu, đọc/ghi theo giả định | 0,02 |
| **Tổng cho sáu dịch vụ** | | **2,25** |

![Ảnh AWS Pricing Calculator: sáu dịch vụ và chi phí ước tính của Cloud Library, đã ẩn cột tài khoản.](/images/5-Workshop/minh-chung-final/A18-pricing-calculator-cloud-library.png)

*Minh chứng AWS Pricing Calculator ngày 29/11/2026. Cột số tài khoản AWS đã được ẩn trước khi đăng công khai.*

**Giới hạn của dự toán:** 2,25 USD/tháng chỉ là **chi phí ước tính theo cấu hình nhập vào Calculator**, không phải hóa đơn AWS và không đồng nghĩa tổng chi phí vận hành toàn hệ thống. Dòng Amazon Cognito trong ảnh còn ở trạng thái **`Configure`** nên chưa được tính thành công. CloudWatch, EventBridge Scheduler, AWS Secrets Manager và chi phí sử dụng Google Gemini cũng chưa được cộng vào tổng này. Chi phí thực tế có thể khác do lượng dùng, ưu đãi, Free Tier và AWS Credits. Mức Budget 50 USD là hạn mức theo dõi/cảnh báo, **không tự động chặn phát sinh phí**.

#### Các biện pháp kiểm soát chi phí

Thiết lập ngân sách/cảnh báo phù hợp; tránh tạo trùng tài nguyên; sử dụng cấu hình đáp ứng quy mô demo; hạn chế Scan không cần thiết trong DynamoDB; kiểm soát dung lượng S3, và dọn các tài nguyên thực nghiệm không còn sử dụng sau khi ghi hình. **Không xóa bảng hoặc bucket dùng chung của nhóm** khi thực hiện workshop hay kết thúc bài lab.

### 7. Đánh giá rủi ro

#### Ma trận rủi ro

| Rủi ro | Ảnh hưởng | Biện pháp dự kiến |
| --- | --- | --- |
| Cấp quyền IAM quá rộng hoặc lộ thông tin xác thực | Truy cập trái phép, thay đổi tài nguyên | Dùng quyền tối thiểu, MFA và cấu hình bí mật riêng |
| Thiết kế khóa/truy vấn DynamoDB không phù hợp | Đọc nhiều dữ liệu, khó mở rộng | Xác định Access Patterns và thử Query theo PK/SK |
| Tệp S3 được công bố ngoài ý muốn | Lộ nội dung/tài liệu tác giả | Giữ Block Public Access, kiểm tra chính sách và quyền truy cập |
| Mất đồng bộ giữa tệp và thông tin sách | Ảnh bìa hoặc chương đọc bị lỗi | Kiểm tra tham chiếu Object Key và luồng tải lên |
| Lỗi trạng thái mượn trả, bản thảo | Sai tồn kho hoặc sai dữ liệu công bố | Kiểm thử chuyển trạng thái, cập nhật nhất quán |
| Dùng vượt AWS Credits | Phát sinh phí ngoài dự kiến | Theo dõi Billing/Budgets và dọn tài nguyên thử nghiệm |

#### Chiến lược giảm thiểu

Nhóm ưu tiên mô hình dữ liệu rõ ràng, phân quyền tại backend, kiểm tra dữ liệu sau mỗi thao tác và lưu vết các vấn đề trên GitHub hoặc tài liệu kiểm thử. Nội dung số được kiểm tra định dạng và quyền truy cập. Các môi trường/khâu triển khai cần được đối chiếu theo bằng chứng chạy thực tế.

#### Kế hoạch dự phòng

Khi gặp lỗi hạ tầng hoặc cấu hình AWS, nhóm có thể dùng môi trường cục bộ để cô lập vấn đề và kiểm tra logic trước khi cập nhật trở lại. Chỉ sử dụng dữ liệu mẫu không nhạy cảm khi minh họa hoặc ghi video. Các chức năng chưa được kiểm thử đầy đủ được ghi rõ là cần hoàn thiện.

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

Sản phẩm kỳ vọng có dữ liệu sách và tài khoản được tổ chức nhất quán; luồng đọc sách, lưu yêu thích và quản lý nghiệp vụ hoạt động với vai trò phù hợp; dữ liệu file và metadata được phân tách đúng mục đích. Phần triển khai AWS được tài liệu hóa đủ để nhóm có thể rà soát, tái hiện và bàn giao.

#### Kịch bản demo dự kiến

1. Mở danh mục Cloud Library và xem thông tin sách.
2. Kiểm tra bản ghi tương ứng trong bảng `CloudLibraryWorkspace` (`PK = LIBRARY`, `SK` có tiền tố `books#`).
3. Đối chiếu ảnh bìa/tài liệu tại S3 và thử đọc sách trực tuyến.
4. Đăng nhập qua Cognito rồi lưu và kiểm tra sách yêu thích sau khi đăng nhập lại.
5. Nếu tài khoản và dữ liệu phù hợp, minh họa thêm một luồng quản lý bản thảo hoặc mượn trả.

Các bước thực hành chi tiết và vị trí bổ sung **video demo** nằm ở [mục 5. Workshop](../5-workshop/).

#### Giá trị dài hạn

Cloud Library có thể tiếp tục phát triển tính năng báo cáo, nhắc hạn, kiểm soát bản quyền nội dung và khả năng mở rộng. Trợ lý AI do thành viên khác phụ trách đã có minh chứng Gemini trả lời câu hỏi trên website ngày 28/11/2026; chất lượng và độ chính xác tổng quát vẫn cần được đánh giá riêng. Tại thời điểm viết đề xuất, nhóm chưa có số liệu kiểm thử tải hoặc đánh giá bảo mật toàn diện để công bố kết quả vận hành ở quy mô lớn.

**Cập nhật hiện trạng (29/11/2026):** Đã có website CloudFront, stack CloudFormation, dữ liệu DynamoDB, S3, Cognito, và ảnh kiểm tra giao diện nghiệp vụ. Việc gửi email SES thực tế, kiểm thử tải và đánh giá bảo mật chuyên sâu vẫn cần được nghiệm thu riêng.

**Sản phẩm bàn giao:** mã nguồn dự án, mô tả kiến trúc, mô hình dữ liệu, giao diện thử nghiệm, tài liệu kiểm thử và hướng dẫn thực hành theo Workshop.
