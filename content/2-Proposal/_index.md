---
title: "Proposal"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Cloud Library Management System

## Proposal: An AWS-Based Library Management and Online Reading Platform

### 1. Executive Summary

**Cloud Library Management System** is a group project developed during the First Cloud AI Journey (FCAJ) internship. It aims to combine physical-book management with an online reading platform. Readers can discover and read books, while authors, librarians and administrators can perform appropriate library workflows.

The group began discussing the topic in early October 2026. My primary responsibility was **data design and management**, including defining data requirements, preparing and verifying book records, experimenting with local storage, and organizing business records in Amazon DynamoDB. I also contributed to integrating AWS storage and authentication services (Amazon S3 and Amazon Cognito), merging source code, testing, troubleshooting, and updating the Cloud Library deployment. Other members led specialized frontend, backend, testing, deployment and AI work; system integration was a collaborative team effort.

The proposed application uses **React/Vite**, **Node.js**, **Amazon Cognito**, **Amazon DynamoDB**, and **Amazon S3**. The team also studies AWS CLI and CloudFormation for infrastructure deployment. As of 29 November 2026, the `final` release documents a public CloudFront website and the `cloud-library` CloudFormation stack is shown as `UPDATE_COMPLETE`. The team deployed its API through API Gateway and Lambda; Google Gemini uses a server-side key managed with AWS Secrets Manager. These are group integration outcomes, separate from my database-specific responsibility.

**Team source code:** [Cloud Library Management System, `final` branch](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final) · **Website:** [Cloud Library on CloudFront](https://d1l9tu0i42lvdu.cloudfront.net/). Database evidence is cross-checked against the `final` source and AWS data.

### 2. Problem Statement

#### Current Problems

Managing book titles, physical copies and loans in disconnected or manual systems can make it difficult to verify availability, process reader requests and keep records consistent. Online reading, favorites and author submissions also introduce different storage and access needs.

Reader, Author, Librarian and Administrator accounts have different responsibilities. Authentication, authorization, business data and digital file storage should be separated so the system remains understandable, testable and maintainable.

#### The Solution

Cloud Library proposes a web platform with four principal account roles: **Reader, Author, Librarian and Administrator**. Guests may browse public information. The proposed functions include:

- Book discovery, category filtering, detail pages and author information.
- Online reading in chapters or PDF, favorites and reading progress.
- Physical-book loans, returns, reservations and renewals.
- Author registration, draft submission, review and approved publication.
- Catalog management, accounts, library policies and operational reporting.
- Research into automated due-date reminders and a library information assistant.

DynamoDB stores business records; S3 stores appropriately managed cover images, PDFs and chapter documents; Cognito authenticates users; backend logic enforces role permissions and business rules.

#### Benefits and Return on Investment (ROI)

The expected benefits are simpler record reconciliation, better book discovery, structured data management and practical cloud engineering experience. **No measured revenue or time-saving data are available to calculate ROI.** Operating costs and benefits would require verified usage and testing evidence.

### 3. Solution Architecture

#### System Architecture Diagram

![Cloud Library architecture across AWS and Google Gemini](/images/5-Workshop/minh-chung-final/A01-architecture.png)

*Cloud Library Management System architecture for the `final` branch.*

The diagram depicts the `final` deployment using CloudFront, frontend S3, API Gateway, Lambda, Cognito, DynamoDB, content S3, CloudWatch, Google Gemini and Secrets Manager. SES/EventBridge remains a conditional reminder-email integration without confirmed successful end-to-end delivery. Users interact with a React interface, authenticate using Cognito and submit business requests to the backend. The backend reads/writes DynamoDB records and accesses S3 objects as authorized. AWS CLI and CloudFormation support infrastructure deployment work.

#### AWS Services Used

| Service | Cloud Library role | Evidence status |
| --- | --- | --- |
| **Amazon DynamoDB** | Books, library settings, requests, accounts and business data | CloudLibraryWorkspace table and Items inspected |
| **Amazon S3** | Covers, PDFs, uploads and chapter content | Configured; assets/ and chapters/ reviewed |
| **Amazon Cognito** | User Pool, sign-up, verification and sign-in | Account workflows and User Pool checked |
| **AWS IAM** | AWS resource access controls | Practiced; least-privilege settings require review |
| **Amazon SES / EventBridge Scheduler** | Potential due-date email reminders | Researched; end-to-end automated delivery needs separate verification |
| **AWS Lambda / API Gateway / CloudFront** | Backend execution, API access and HTTPS website delivery | `cloud-library` stack shown as `UPDATE_COMPLETE`; public CloudFront URL documented |
| **AWS Secrets Manager / Google Gemini** | Protect server-side AI credentials and answer reader questions | 28 Nov notes document successful live assistant interactions |
| **Amazon CloudWatch** | Lambda API logs and monitoring | AWS Console log group and events captured |
| **AWS CLI / CloudFormation** | Resource management and infrastructure-as-code deployment | `cloud-library` stack update recorded in AWS Console |

#### Component Design

- **Frontend:** React/Vite pages for discovery, online reading, favorites, author and administrative areas.
- **Identity:** Cognito User Pool for registration, email confirmation and sign-in.
- **Backend:** Node.js for validation, role checks and library operations.
- **Database:** DynamoDB records supporting business access patterns.
- **Object storage:** S3 objects accessed under suitable access policies.
- **Book content:** Standard Ebooks editions and approved author-submitted materials.

#### Database Design with Amazon DynamoDB

I prepared initial JSON book data and Node.js import scripts, then practiced CRUD with DynamoDB Local. On **11 November 2026**, the team created **`CloudLibraryWorkspace`** in `ap-southeast-1` with string keys **`PK`** and **`SK`**.

On **29 November 2026**, a Query in AWS Console with `PK = LIBRARY` and `SK` beginning with `books#` returned **16 book Items**, including archived entries and Standard Ebooks editions. The `CloudLibraryWorkspace` table showed Active status, on-demand capacity, and an estimated 834 total Items. Its **point-in-time recovery (PITR) was Off** when captured; this table should not be described as having PITR enabled. Book Items use `PK = LIBRARY` and sort keys prefixed by `books#`, for example `books#aws-foundations`. This single-table approach can store several entity families in one table. Query patterns and consistency across loan/manuscript transitions require continued verification.

### 4. Technical Implementation

#### Implementation Phases

| Phase | Work | Diary reference |
| --- | --- | --- |
| Project kickoff | Roles, requirements, books and responsibilities | 05–10 Oct 2026 |
| Data design | JSON records, import scripts, accounts and business entities | 12–17 Oct |
| Local experiments | DynamoDB Local CRUD and backend API discussion | 19–24 Oct |
| User authentication | Cognito sign-up, email verification, sign-in and favorites | 26–31 Oct |
| AWS resources | DynamoDB, S3, permissions and asset organization | 09–21 Nov |
| Integration and writing | Application testing, blogs and bilingual workshop | 23–28 Nov |
| Final testing | Workflows, open issues and handover | Planned for 30 Nov–12 Dec |

#### Technical Requirements

Development uses Node.js, npm, React/Vite and protected environment configuration. Connecting DynamoDB and S3 requires correct AWS Region, resource names and IAM access. Credentials and secrets must never be committed to public repositories.

Author uploads need file/type validation and role checks before publication. Backend logic must verify identity and authorization for protected operations and ensure valid book state transitions.

### 5. Timeline & Milestones

#### Project Timeline

The timeline follows the supplied internship diary. September–November activities describe recorded work; **December items are plans, not completed results**.

| Period | Focus | Evidence |
| --- | --- | --- |
| 21 Sep–03 Oct | AWS basics, IAM, MFA and credits | Worklog weeks 1–2 |
| 05–24 Oct | Cloud Library concept, database design, local experiments | Weeks 3–5, GitHub |
| 26 Oct–07 Nov | Integration services, Cognito and S3 planning | Weeks 6–7 |
| 09–21 Nov | AWS DynamoDB/S3, authentication and data checks | Weeks 8–9, Console screenshots |
| 23–28 Nov | Team integration, technical blogs and bilingual workshop | Week 10 |
| 30 Nov–12 Dec | Further testing, documentation and handover | Planned weeks 11–12 |

### 6. Budget Estimation

#### Infrastructure Costs

The internship diary records steps to apply for **USD 200 in AWS Credits**. This is a credit target, **not the project's verified spending**. The team prepared a demonstration-scale estimate using the [AWS Pricing Calculator](https://calculator.aws/) with explicit **hypothetical monthly usage** assumptions.

#### AWS Pricing Calculator Estimate

| Service | Main usage assumption | Estimated cost (USD/month) |
| --- | --- | ---: |
| Amazon CloudFront | 10 GB data transfer out, 100,000 HTTPS requests | 1.32 |
| AWS Lambda | 100,000 requests, 30,000 GB-seconds | 0.42 |
| Amazon S3 | 10 GB stored and estimated PUT/GET requests | 0.26 |
| Amazon API Gateway | 100,000 HTTP API requests | 0.13 |
| Amazon SES | 1,000 emails sent | 0.10 |
| Amazon DynamoDB | 1 GB stored and estimated read/write requests | 0.02 |
| **Total for six configured services** | | **2.25** |

![AWS Pricing Calculator usage estimate for Cloud Library with account details removed.](/images/5-Workshop/minh-chung-final/A18-pricing-calculator-cloud-library.png)

*AWS Pricing Calculator evidence captured on 29 November 2026; the AWS account column was removed for public sharing.*

**Scope and limitations:** USD 2.25/month is a **scenario-based estimate**, not the actual AWS bill or the complete operating cost of the system. Amazon Cognito still shows **`Configure`** in the screenshot and was not included in the completed estimate. CloudWatch, EventBridge Scheduler, AWS Secrets Manager, and Google Gemini usage costs are also outside this total. Actual costs may vary with consumption, pricing benefits, Free Tier and AWS Credits. A USD 50 AWS Budget is an alerting/monitoring threshold, **not an automatic spending stop**.

#### Cost Control Measures

The AWS Budgets screenshot captured on **29 November 2026** shows the budget **`CloudLibrary-Total-50USD`**, capped at **USD 50** for **22 November–22 December 2026**. It recorded **USD 0.21** against the budget and forecast **USD 0.89** at that point. These are budget-view figures, not a final settled AWS bill. The configured notification recipient showed **0/1 email addresses verified**, so delivery of budget-alert emails requires verification. AWS Budgets does not automatically suspend services when the threshold is reached.

Monitor Billing/Budgets, avoid duplicate resources, use a demo-sized configuration, prefer key-based DynamoDB access over unnecessary scans, manage S3 storage and clean up unused test resources. Never delete shared production/team data as part of a workshop cleanup.

### 7. Risk Assessment

#### Risk Matrix

| Risk | Impact | Planned mitigation |
| --- | --- | --- |
| Overly permissive IAM / exposed secrets | Unauthorized resource changes | MFA, protected configuration and least privilege |
| Poor DynamoDB key design | Inefficient queries | Define access patterns and test Query by PK/SK |
| Public exposure of S3 uploads | Accidental document disclosure | Block Public Access and validated permission rules |
| Broken object-to-record references | Missing covers or chapters | Verify S3 keys and database metadata together |
| Invalid loan or manuscript transitions | Inconsistent business records | Enforce authorization and state checks |
| Excess AWS usage | Unexpected charges | Budgets, monitoring and test-resource cleanup |

#### Mitigation Strategies

The team should maintain explicit data access patterns, server-side role checks, file validation and reproducible tests. Deployment claims must be supported by evidence from the actual environment.

#### Contingency Plans

If cloud configuration fails, the team can isolate business logic locally and investigate before updating AWS resources. Demonstrations should use non-sensitive sample data, and unverified features should be described as remaining work.

### 8. Expected Outcomes

#### Technical Improvements

The intended outcome is a coherent book/account data model, verified reading and favorites operations, access-controlled author and library workflows, and a clear separation between database records and digital objects. Documentation should make data work understandable to future developers.

#### Proposed Demo Scenarios

1. Browse the Cloud Library catalog and inspect a book.
2. Find its record in `CloudLibraryWorkspace` using `PK = LIBRARY` and the `books#` sort-key prefix.
3. Inspect related S3 assets and load an online reading page.
4. Authenticate with Cognito, save a favorite and verify it after signing in again.
5. If test data is available, demonstrate a manuscript review or borrowing workflow.

Detailed instructions and a reserved **video demonstration** section are available in [Section 5: Workshop](../5-workshop/).

#### Long-term Value

Potential improvements include expanded reporting, reminders, content licensing management and better scalability. The AI component is assigned to another team member. Project documentation reports two successful live Google Gemini question-and-answer interactions on 28 November 2026, but overall accuracy and reliability still require independent evaluation. No comprehensive load test or security audit has yet been established for a large-scale production claim.

**Status update (29 November 2026):** A CloudFront website, CloudFormation stack, DynamoDB records, S3 objects, Cognito roles and user-interface screenshots are available as evidence. Actual SES email delivery, load tests and comprehensive security validation are still separate verification tasks.

**Expected deliverables:** project source code, architecture description, database design, interface evidence, test notes and workshop documentation.
