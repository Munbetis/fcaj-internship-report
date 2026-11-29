---
title: "Kiểm tra Amazon Cognito"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.4.3 </b> "
---

# Amazon Cognito và phân quyền theo vai trò

## 1. Xác thực người dùng

Cloud Library sử dụng **Amazon Cognito User Pool** để thực hiện đăng ký, xác minh email, đăng nhập và quản lý phiên. User Pool của môi trường dự án được ghi nhận với tên **`CloudLibrary-Team`**, website dùng App Client **`cloud-library-team-web`**, tại Region **Singapore**.

```text
Đăng ký → nhận mã email → xác minh email → đăng nhập
                                            ↓
                                  Phiên / token hợp lệ
                                            ↓
                           Backend kiểm tra quyền nghiệp vụ
                                            ↓
                              Truy cập chức năng được phép
```

Đăng nhập được xác nhận bởi Cognito, nhưng **vai trò và quyền thực hiện thao tác** cần được backend kiểm tra với trạng thái tài khoản và chính sách của hệ thống.

![Tổng quan Amazon Cognito User Pool CloudLibrary-Team.](/images/5-Workshop/minh-chung-final/A08-1-cognito-pool.png)

*Tổng quan Amazon Cognito User Pool CloudLibrary-Team.*

## 2. Bốn nhóm người dùng

| Vai trò | Chức năng chính |
| --- | --- |
| Độc giả | Tra cứu, đọc sách, yêu thích, gửi và theo dõi phiếu mượn |
| Tác giả | Nộp hồ sơ tác giả, quản lý bản thảo và gửi xét duyệt |
| Thủ thư | Xác nhận bàn giao, nhận trả, gia hạn và quản lý bản sách |
| Quản trị viên | Duyệt tác giả/tác phẩm, quản lý sách, tài khoản và quy định |

Một tài khoản **Cognito của Cloud Library không phải IAM User** và không được dùng để đăng nhập AWS Console. Vai trò trên giao diện không thể thay thế việc backend xác minh quyền.

![Bốn nhóm quyền reader, author, librarian và admin trong Amazon Cognito.](/images/5-Workshop/minh-chung-final/A08-2-cognito-groups.png)

*Bốn nhóm quyền reader, author, librarian và admin trong Amazon Cognito.*

## 3. Quy trình kiểm tra

1. Vào **Amazon Cognito → User pools**, mở `CloudLibrary-Team` và xem ứng dụng trong **App clients**.
2. Kiểm tra phương thức đăng ký, xác minh email và các nhóm người dùng nếu đã được cấu hình.
3. Mở website Cloud Library; thử đăng ký bằng email thử nghiệm được phép sử dụng.
4. Hoàn thành xác minh email và đăng nhập.
5. Đối chiếu chức năng hiển thị với vai trò, rồi thử một thao tác yêu cầu phân quyền để kiểm tra kết quả trả về từ backend.
6. Thử đăng xuất và đăng nhập lại; kiểm tra phiên và dữ liệu yêu thích được gắn với đúng tài khoản.

Không ghi hình OTP, mật khẩu, JWT, Session Cookie hoặc thông tin định danh cá nhân của người khác. Không chỉnh quyền IAM để sửa một lỗi phân quyền nghiệp vụ khi chưa xác định nguyên nhân.

**Mã nguồn:** [Cognito/auth backend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/auth.mjs) · [Trang xác thực](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AuthPage.jsx) · [Xử lý xác minh/khôi phục](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AccountRecovery.jsx) · [Kiểm tra quyền nghiệp vụ](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/library.mjs).

![Giao diện đăng nhập tài khoản Cloud Library.](/images/5-Workshop/minh-chung-final/A09-1-login.png)

*Giao diện đăng nhập tài khoản Cloud Library.*

![Giao diện đăng ký tài khoản độc giả Cloud Library.](/images/5-Workshop/minh-chung-final/A09-2-register.png)

*Giao diện đăng ký tài khoản độc giả Cloud Library.*

