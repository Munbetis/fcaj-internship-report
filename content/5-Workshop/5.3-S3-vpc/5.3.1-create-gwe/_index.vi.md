---
title: "Kiểm tra bảng DynamoDB"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

# Tổ chức và truy vấn dữ liệu bằng Amazon DynamoDB

## 1. Bảng dữ liệu của hệ thống

Tại **AWS Console → DynamoDB → Tables**, Cloud Library sử dụng bảng **`CloudLibraryWorkspace`**, Region **`ap-southeast-1` (Singapore)**. Bảng dùng khóa chính kết hợp gồm `PK` (Partition Key) và `SK` (Sort Key), đều ở dạng chuỗi. Một bảng chứa nhiều loại Item để phục vụ các chức năng khác nhau, theo hướng *single-table design*.

| Thuộc tính | Giá trị đã quan sát | Ý nghĩa |
| --- | --- | --- |
| `PK` | `LIBRARY` | Phân vùng dữ liệu thư viện |
| `SK` | `books#aws-foundations` | Khóa bản ghi sách |
| `SK` | `books#data-design` | Một bản ghi sách khác |
| `SK` | `accessLogs#...` | Nhóm bản ghi nhật ký truy cập |

Các dòng `books#...` được quan sát trên AWS Console, trong khi những Item khác như `REQUEST`, `UPLOAD` và `LIBRARY` thể hiện nhiều nhóm dữ liệu dùng chung bảng.

![Bảng DynamoDB CloudLibraryWorkspace: PK/SK dạng String, On-demand và trạng thái Active.](/images/5-Workshop/minh-chung-final/A05-1-dynamodb-settings.png)

*Bảng DynamoDB CloudLibraryWorkspace: PK/SK dạng String, On-demand và trạng thái Active.*

## 2. Tìm dữ liệu sách bằng Query

1. Mở **DynamoDB → Explore items**.
2. Chọn bảng `CloudLibraryWorkspace`.
3. Chuyển sang chế độ **Query** thay cho Scan toàn bảng.
4. Nhập **Partition key `PK` = `LIBRARY`**.
5. Chọn điều kiện **Sort key `SK` begins with `books#`** rồi chạy truy vấn.
6. Đối chiếu các Item sách với danh mục trên website; chọn một Item để xem thuộc tính thật được lưu.

Ví dụ về biểu thức truy vấn ứng dụng sử dụng:

```text
PK = "LIBRARY"
begins_with(SK, "books#")
```

Khi thử lọc `SK contains "book"` trước đó, Console đã trả về **16 Item trong tổng 328 Item được quét**. Kết quả đó minh họa dữ liệu sách tồn tại, nhưng Query theo `PK` và tiền tố `SK` là hướng truy xuất phù hợp hơn cho mẫu khóa này. Số lượng bản ghi có thể thay đổi khi dự án cập nhật.

![Truy vấn các bản ghi sách theo PK=LIBRARY và SK bắt đầu bằng books#: 16 bản ghi.](/images/5-Workshop/minh-chung-final/A05-2-dynamodb-books.png)

*Truy vấn các bản ghi sách theo PK=LIBRARY và SK bắt đầu bằng books#: 16 bản ghi.*

**Kết quả chụp ngày 29/11/2026:** Query trả về 16 bản ghi sách, bao gồm bản ghi có trạng thái `archived=true`. Vì vậy không đồng nhất số bản ghi `books#` với số đầu sách đang hiển thị công khai. Bảng `CloudLibraryWorkspace` có PITR ở trạng thái **Off** tại thời điểm ghi nhận.

## 3. Dữ liệu và thao tác nghiệp vụ

Backend quản lý việc đọc/ghi dữ liệu, các thay đổi trạng thái phiếu, bản thảo, thông tin người dùng và danh sách yêu thích. Các thao tác nhiều bước cần kiểm tra điều kiện và tính nhất quán trước khi ghi; không để frontend tự quyết định quyền hay số bản sách còn lại.

Phần quản lý dữ liệu được cài đặt trong `app/server/repository.mjs` và được lớp nghiệp vụ ở `app/server/library.mjs` gọi. Mã và tài liệu API trên nhánh `final` là cơ sở để đối chiếu Access Patterns, không dựa vào các ví dụ khóa giả định của một database khác.

**Mã nguồn:** [DynamoDB repository](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/repository.mjs) · [Nghiệp vụ thư viện](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/library.mjs) · [Tài liệu DynamoDB](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/API_DYNAMODB.md).
