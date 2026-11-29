---
title: "Truy vấn dữ liệu sách"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

# Nguồn Standard Ebooks và dữ liệu đọc trực tuyến

## 1. Danh mục có sẵn trong mã nguồn

Nhánh `final` sử dụng **Standard Ebooks** cho các ấn bản tiếng Anh có nội dung đọc theo chương. Bộ nội dung gồm **12 sách và 447 phần/chương** (bao gồm các trang phụ của ấn bản), với metadata, nội dung chữ và ảnh bìa đi kèm.

Một số đầu sách: *Pride and Prejudice*, *Emma*, *Dracula*, *Frankenstein*, *Jane Eyre*, *The Adventures of Sherlock Holmes*, *The Picture of Dorian Gray* và *The Time Machine*. Đây là danh mục chọn lọc đi kèm ứng dụng, không phải toàn bộ kho Standard Ebooks.

## 2. Cách dữ liệu đi vào ứng dụng

```text
Standard Ebooks → script nhập nguồn → dữ liệu ấn bản/manifest
                                 ↓
                       app/server/standard-ebooks.mjs
                                 ↓
                    API / DynamoDB / nội dung chương
                                 ↓
                      Danh mục và trình đọc React
```

Script nhập dữ liệu lưu tại `app/scripts/import-standard-ebooks.py`, tệp manifest tại `app/server/data/standard-ebooks/manifest.json` và tài liệu đối chiếu tại `app/docs/STANDARD_EBOOKS_VERIFICATION.md`.

Khi ứng dụng cần lấy thông tin sách, backend sử dụng các bản ghi đã đồng bộ; người đọc mở chương **ngay trên giao diện Cloud Library**, không bị chuyển sang website nguồn. Đăng nhập có thể được yêu cầu đối với nội dung toàn văn theo cấu hình ứng dụng.

## 3. Kiểm tra từ giao diện

1. Mở [Cloud Library](https://d1l9tu0i42lvdu.cloudfront.net/) và truy cập danh mục sách.
2. Tìm một đầu sách tiếng Anh đã được liệt kê, chẳng hạn *Dracula*.
3. Mở thông tin sách và thử chức năng đọc; đăng nhập bằng tài khoản hợp lệ nếu hệ thống yêu cầu.
4. Chuyển chương và kiểm tra tiêu đề, nội dung, ảnh bìa; đối chiếu với dữ liệu trong `manifest.json` khi cần.
5. Thử tải lại trang để kiểm tra trạng thái đọc được lưu theo tài khoản, nếu chức năng đã được bật.

Không cần chạy lại script nhập nguồn chỉ để xem 12 sách có sẵn. Việc nhập lại có thể thay đổi nội dung hoặc metadata, do đó chỉ thực hiện khi cần và sau khi sao lưu/đối chiếu.

**Mã nguồn:** [Bộ dữ liệu Standard Ebooks](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/server/data/standard-ebooks) · [Script nhập nguồn](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/import-standard-ebooks.py) · [Service sách](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/standard-ebooks.mjs) · [Hướng dẫn nguồn sách](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/STANDARD_EBOOKS.md).

![Danh mục chung của Cloud Library, gồm sách Standard Ebooks và tác phẩm do tác giả đăng.](/images/5-Workshop/minh-chung-final/A06-1-catalog.png)

*Danh mục chung của Cloud Library, gồm sách Standard Ebooks và tác phẩm do tác giả đăng.*

![Giao diện đọc sách trực tuyến theo chương trên Cloud Library.](/images/5-Workshop/minh-chung-final/A06-2-online-reader.png)

*Giao diện đọc sách trực tuyến theo chương trên Cloud Library.*

