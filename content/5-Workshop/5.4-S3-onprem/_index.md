---
title: "Storage and authentication"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

# Application and AWS service integrations

This section explains how Cloud Library components work together: **React/Vite** renders the interface, **Node.js/Express** handles APIs, **Cognito** authenticates users, **DynamoDB** stores business states, **S3** stores files, and **CloudFront/API Gateway/Lambda** serve the AWS-hosted frontend and backend.

The `final` branch documents a public CloudFront website, an `npm start` shared-backend mode and successful **Google Gemini** assistant checks. Borrowing, author and librarian workflows should still be demonstrated with appropriate accounts and fresh validation.

1. [5.4.1. Frontend, backend and website deployment](5.4.1-prepare/)
2. [5.4.2. Amazon S3 and file management](5.4.2-create-interface-enpoint/)
3. [5.4.3. Amazon Cognito and authorization](5.4.3-test-endpoint/)
4. [5.4.4. Library workflows and the Gemini assistant](5.4.4-dns-simulation/)

**Source links:** [Full app on final](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app) · [README](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/README.md).
