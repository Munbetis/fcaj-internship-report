---
title: "Book data with DynamoDB"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

# Database and book content

Cloud Library separates **business records** from **file content**. Amazon DynamoDB stores keyed records and states for books, application users, favorites, loans, requests and manuscripts. Amazon S3 stores files such as covers, PDFs and chapters. Online reading includes curated **Standard Ebooks** editions without redirecting users to Gutendex or Gutenberg.

The core pattern is to **keep metadata and workflow states in DynamoDB, files in S3 and have the backend validate access before exposing information to the frontend**.

1. [5.3.1. Organizing and querying DynamoDB](5.3.1-create-gwe/)
2. [5.3.2. Preparing Standard Ebooks content](5.3.2-test-gwe/)

**Source links:** [repository.mjs](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/repository.mjs) · [standard-ebooks.mjs](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/standard-ebooks.mjs) · [API and DynamoDB documentation](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/API_DYNAMODB.md).
