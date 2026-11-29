---
title: "Inspect S3 access"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.4.2 </b> "
---

# Amazon S3 and library content storage

## 1. Separating metadata from files

Book titles, authors, approval states and loan records are managed in DynamoDB. Covers, chapters, PDFs and author uploads are managed as **Amazon S3** objects, referenced by business records.

The project organizes content objects under logical groups such as **`assets/`** and **`chapters/`**. The backend decides which files a user can read or upload. Local-only `localhost` URLs must not be persisted as shared file addresses.

![Content S3 bucket with assets, chapters, seed and uploads folders.](/images/5-Workshop/minh-chung-final/A07-1-s3-folders.png)

*Content S3 bucket with assets, chapters, seed and uploads folders.*

## 2. File upload and reading flow

```text
User selects a file in the frontend
             ↓
Backend checks session, role and file type
             ↓
Backend provides controlled file access details
             ↓
Browser uploads to / downloads from S3
             ↓
Backend confirms the file and saves metadata in DynamoDB
```

Unapproved manuscripts should not become public automatically. Expiring presigned URLs can be issued after authorization checks, but an active URL must be handled as sensitive access information.

## 3. Access controls

- **Block Public Access:** keep content buckets private; do not expose an entire bucket just to display covers.
- **IAM/resource policies:** limit backend actions and target resources.
- **CORS:** allow only required origins and methods; CORS is **not** authorization.
- **File lifecycle:** review unused files carefully and avoid deleting objects referenced by existing content.

## 4. System checks

1. Open **S3 → Buckets → the Cloud Library content bucket → Objects**.
2. Confirm the current `assets/` or `chapters/` organization.
3. Open a book cover or PDF in the app and test both rendering and access requirements.
4. With an approved author account, upload an allowed file and verify its review state before publishing.
5. If file access fails, inspect API responses, S3 permissions, URL expiration and CORS instead of disabling protections.

**Source links:** [S3 storage adapter](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/storage.mjs) · [Upload API](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/uploads.mjs) · [Author upload form](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AuthorDraftForm.jsx) · [AWS deployment documentation](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_DEPLOYMENT.md).

![JSON chapter-content objects stored in Amazon S3.](/images/5-Workshop/minh-chung-final/A07-2-s3-chapters.png)

*JSON chapter-content objects stored in Amazon S3.*

