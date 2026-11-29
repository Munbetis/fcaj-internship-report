---
title: "Blog 3: Amazon S3 for Document and Book Cover Storage in Cloud Library"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Amazon S3 for Document and Book Cover Storage in Cloud Library

**Prepared with Quang Vỹ.**  
[View the Facebook post](https://www.facebook.com/share/p/1CTBjdrLNu/)

While building **Cloud Library Management System**, our team needed to manage not only book metadata and user accounts but also documents and images used for online reading. A book may include a cover image, PDF files, chapters, or documents uploaded by an author. These files have different storage requirements from ordinary database records.

This led me to study **Amazon Simple Storage Service (Amazon S3)**, AWS's object storage service, and its potential role in a digital library.

## 1. Overview of Amazon S3

Amazon S3 stores and retrieves objects such as images, PDFs, videos, and backups. Unlike a database designed for structured application records, it is focused on storing files as objects.

The core terms are:

### Bucket

A Bucket is a container for objects. You create the Bucket before uploading files.

### Object

An Object is an individual stored item, such as a PDF or book cover, together with its associated metadata.

### Object Key

The Object Key identifies a stored object within a Bucket. For example, a library could use names such as:

- `books/covers/book001.jpg`
- `books/pdfs/book001.pdf`
- `authors/submissions/book002.pdf`

These are **illustrative names**, not a confirmed listing of the project's actual object keys.

### Storage Class

S3 offers multiple storage classes for different access and cost needs. The appropriate class depends on how frequently the files will be retrieved.

![Amazon S3 bucket list](/images/3-Blogs/Blogs3/blog3_image1.png)

*Amazon S3 bucket list from the project environment.*

## 2. File Storage Needs in Cloud Library

Cloud Library combines library management with online reading. Its information can be divided into two categories:

- **Book metadata and business records:** IDs, titles, authors, genres, descriptions, and operational data. These are suitable for DynamoDB.
- **File data:** Covers, PDF documents, and user-uploaded materials. These are suitable for consideration as S3 objects.

Separating these categories helps assign clear responsibilities to the database and object storage components.

## 3. Combining S3 with DynamoDB

A useful architectural approach is to store business records in DynamoDB while placing file content in S3. When adding a book, the flow can be:

1. Upload the book cover or PDF to the appropriate storage location.
2. Record the Object Key or a reference to the uploaded file.
3. Save the book metadata in DynamoDB.
4. When displaying the book, retrieve its metadata and use the stored file reference to load the required content.

This avoids storing complete PDF or image binaries directly in DynamoDB. During the project I checked book records in DynamoDB and observed their display in the library interface. I then researched how S3 fits the file-storage side; the precise storage implementation should be checked against the application's configuration and code.

![Objects stored under the chapters/ prefix](/images/3-Blogs/Blogs3/blog3_image2.png)

*Chapter objects visible in the S3 console.*

## 4. Managing PDFs and Book Covers

### Book covers

Cover images are commonly displayed in a catalog or on a book detail page. If stored on S3, the application can load the corresponding object. For content intended for public access, CloudFront can be considered as a way to deliver images while controlling S3 access.

### PDF files

PDFs may have stricter access requirements. Some documents should be available only to users who have signed in or otherwise obtained permission. Therefore, storing a PDF is not sufficient; its read permissions also need to be designed.

### Author submissions

Cloud Library allows authors to submit work for approval. A document pending review should not automatically become public. One possible design is to store these files separately and permit access only to authorized reviewers and system components.

## 5. Protecting Data on Amazon S3

### Block Public Access

S3 Block Public Access helps prevent unintended public exposure of objects. This is especially important for content that is not intended for unrestricted access.

### IAM Policies and Bucket Policies

These policies define who may upload, read, or remove objects, and within what scope.

### Presigned URLs

A Presigned URL can grant time-limited access to a specific object without exposing an entire Bucket publicly. For example, after the backend checks a reader's entitlement, it could issue a URL with a limited validity period.

A Presigned URL must still be handled carefully: anyone holding the valid link can exercise the access that the URL grants.

### Encryption

Amazon S3 automatically applies server-side encryption to newly stored objects. AWS also provides other encryption options for different requirements.

These features show why successful file upload is only the beginning of secure storage design.

## 6. Cost and Data Organization

S3 costs may depend on the amount stored, request volumes, storage classes, and data transfer. As a library grows, covers and PDFs may accumulate, making storage planning important.

Key practices include using consistent object names, distinguishing public from restricted files, validating uploads, avoiding unnecessary public permissions, choosing suitable storage classes, tracking usage, and considering lifecycle rules for objects that are no longer needed.

## 7. Conclusion

Amazon S3 is a suitable service to explore for files in a library application. Studying it helped me distinguish object storage from DynamoDB's business-record storage and appreciate how security, access control, and cost shape a file-storage design.

I plan to explore S3 integration further for document uploads, book covers, and protected PDF reading.

## References

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/)
- [Working with Objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/uploading-downloading-objects.html)
- [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Sharing Objects with Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)

#AWS #AWSStudyGroup #FCAJ #AmazonS3 #CloudComputing #CloudLibrary
