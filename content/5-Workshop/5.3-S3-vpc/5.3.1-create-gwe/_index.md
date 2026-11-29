---
title: "Inspect the DynamoDB table"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

# Organizing and querying data with Amazon DynamoDB

## 1. Application table

Cloud Library uses **`CloudLibraryWorkspace`** in **`ap-southeast-1` (Singapore)**, available under **AWS Console → DynamoDB → Tables**. The composite primary key consists of string attributes `PK` (Partition Key) and `SK` (Sort Key). Multiple item types live in one table following a *single-table design* approach.

| Attribute | Observed value | Meaning |
| --- | --- | --- |
| `PK` | `LIBRARY` | Library data partition |
| `SK` | `books#aws-foundations` | Book record key |
| `SK` | `books#data-design` | Another book record |
| `SK` | `accessLogs#...` | Access log records |

The `books#...` items were observed in the AWS Console. Other `REQUEST`, `UPLOAD` and `LIBRARY` items show that the same table stores multiple data domains.

![DynamoDB CloudLibraryWorkspace settings: String PK/SK, on-demand and Active status.](/images/5-Workshop/minh-chung-final/A05-1-dynamodb-settings.png)

*DynamoDB CloudLibraryWorkspace settings: String PK/SK, on-demand and Active status.*

## 2. Query book records

1. Go to **DynamoDB → Explore items**.
2. Select `CloudLibraryWorkspace`.
3. Choose **Query** instead of scanning the whole table.
4. Set **Partition key `PK` = `LIBRARY`**.
5. Use **Sort key `SK` begins with `books#`**, then run the query.
6. Compare returned book items with the website catalog and open an item to inspect its real attributes.

Equivalent query key condition:

```text
PK = "LIBRARY"
begins_with(SK, "books#")
```

An earlier Console scan with `SK contains "book"` returned **16 items after scanning 328 records**. This confirms the presence of book records, but a key-based Query is a more appropriate access pattern here. Counts can change as the library evolves.

![Query of 16 book records with PK=LIBRARY and SK prefixed by books#.](/images/5-Workshop/minh-chung-final/A05-2-dynamodb-books.png)

*Query of 16 book records with PK=LIBRARY and SK prefixed by books#.*

**Screenshot captured on 29 November 2026:** The Query returned 16 book Items, including records where `archived=true`. This should not be equated with the number of publicly visible catalog titles. The `CloudLibraryWorkspace` table had **PITR Off** at capture time.

## 3. Business data and operations

The backend performs reads and writes for loans, manuscript approvals, users and favorites. Multi-step state transitions should validate conditions and consistency before persistence. A browser must not be trusted to decide authorization or available copy counts by itself.

The data layer is implemented in `app/server/repository.mjs` and used by the business logic in `app/server/library.mjs`. The `final` branch's code and API documentation are the reference for actual access patterns.

**Source links:** [DynamoDB repository](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/repository.mjs) · [Library business logic](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/library.mjs) · [DynamoDB documentation](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/API_DYNAMODB.md).
