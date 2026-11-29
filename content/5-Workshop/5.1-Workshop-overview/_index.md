---
title: "Overview"
date : 2024-01-01 
weight : 1 
chapter : false
pre : " <b> 5.1. </b> "
---

# Project overview and system architecture

## 1. Context and objectives

Cloud Library combines physical book circulation with a digital reading library. Readers can search books, read chapters or PDFs directly on the site, save favorites and track borrowing. Authors can submit manuscripts, librarians process loans and renewals, and administrators manage accounts, books, policies and approval workflows.

The four primary roles are **Reader, Author, Librarian and Administrator**. Authentication state, authorization and business data must be validated by the backend, not just hidden in the user interface.

## 2. AWS architecture

![Cloud Library AWS and Google Gemini architecture.](/images/5-Workshop/minh-chung-final/A01-architecture.png)

*Cloud Library Management System architecture diagram.*

**Request flow:** A browser accesses the CloudFront HTTPS domain. CloudFront serves the frontend stored in S3 and forwards API requests to API Gateway. Lambda runs the Express backend, validates identity and permissions where required and reads or writes DynamoDB and S3 data. Cognito supports registration, email confirmation and sign-in. The assistant accepts questions through the backend and calls Gemini under the configured server-side credentials.

The `npm start` mode does not create another backend; it serves the frontend at `127.0.0.1:5173` and proxies API calls to the shared AWS backend.

## 3. Technology stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Frontend | React, Vite, JavaScript, CSS | Catalog, reader and role-based screens |
| API | Node.js, Express; Lambda and API Gateway | Requests, authorization and business rules |
| Identity | Amazon Cognito | User Pool, email confirmation, login |
| Database | Amazon DynamoDB | Books, profiles, loans, favorites, manuscripts |
| Files | Amazon S3 | Covers, PDFs, chapters and author uploads |
| Delivery | Amazon CloudFront | HTTPS site and API proxy routing |
| AI assistant | Google Gemini, Secrets Manager | Q&A and protected server-side API key |
| Operations | CloudWatch, IAM, AWS CLI, CloudFormation/SAM | Logs, permissions and deployment |
| Book content | Standard Ebooks | 12 English editions with chapters |

Amazon SES and EventBridge Scheduler are included as reminder integrations, but **integration code** is not proof that real reminder emails have passed end-to-end testing. The optional Amazon Bedrock components in the deployment template are not the AI provider verified in the `final` assistant release.

## 4. Documented results

The `final` branch documents a published CloudFront website and successful Gemini responses about book availability and library policies on **28 November 2026**. Previous development tests recorded registration, email confirmation, borrowing and returns, reading, favorites and publishing. These flows still require fresh verification during the final demonstration.

**Source links:** [Project README](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/README.md) · [Frontend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/src) · [Backend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/server) · [AWS workshop documentation](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_WORKSHOP.md).

![Cloud Library Management System GitHub repository, final branch.](/images/5-Workshop/minh-chung-final/A02-github-final.png)

*Cloud Library Management System GitHub repository, final branch.*

