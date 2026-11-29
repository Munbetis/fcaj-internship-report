---
title: "Testing and security"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

# Testing, deployment, security and cost

## 1. Functional tests for the final branch

Tests should trace each flow through **frontend → API → persisted data**. Because AWS resources are shared, use only approved test accounts and avoid changing real loans, uploads or published content without authorization.

| Scenario | Validation | Documented status |
| --- | --- | --- |
| Public website | Open HTTPS CloudFront site and catalog | Public URL documented in `final` README |
| Registration and login | Confirm email and authenticated session | Previously tested during integration |
| Book records | Compare catalog with DynamoDB | `PK=LIBRARY`, `SK` prefix `books#` observed |
| Standard Ebooks reading | Open chapters and check text | 12 English editions prepared |
| Favorites/progress | Save, refresh and log back in | Persistence observed in previous tests |
| Loans and manuscript approval | Verify role-specific state changes | Development environment checks documented |
| S3 covers/PDFs | View files and test access restrictions | Earlier checks; re-verify on HTTPS |
| Gemini assistant | Ask about books/policies and reopen chat | Two successful questions documented on 28 Nov |
| SES reminders | Confirm schedule and real message delivery | No end-to-end production proof identified in the reviewed documents |

The public site may expose a health endpoint such as `https://d1l9tu0i42lvdu.cloudfront.net/api/v1/health`. Check the actual response and availability during the demo rather than assuming a successful result.

## 2. Source-level tests

Run these from `app` in a suitable environment:

```powershell
npm run build:share
npm run test:share
npm run build:lambda
npm run infra:prepare
```

These commands build the shared frontend, test its launcher/proxy, bundle Lambda and generate the infrastructure template. In a properly isolated test environment, additional checks include:

```powershell
npm run check
npm run test:e2e
```

`npm run check` combines lint, build and tests; E2E requires browser and service dependencies. Local and mocked test results **do not replace** checking the live AWS deployment.

## 3. CI/CD and safe deployments

The source-to-deployment workflow is:

```text
Code change → GitHub final branch → Build/test review
            → AWS CLI/CloudFormation change set
            → Inspect existing resources
            → Authorized apply → Verify CloudFront/API
```

The repository contains `app/.github/workflows/check.yml`, but GitHub Actions only discovers workflows located at **repository-root `.github/workflows/`**. Therefore, do not claim that every push on `final` automatically triggers CI/CD without checking workflow placement and actual Actions history.

For infrastructure updates, `npm run aws:deploy` prepares a preview change set. The `-- --apply` option changes real AWS resources and must only be used after verifying the account, stack, permissions and suitable **`existingResources`/`requireExistingStack`** settings. Never replace the existing books table or Cognito User Pool while live users depend on them.

![CloudFormation cloud-library stack with UPDATE_COMPLETE status.](/images/5-Workshop/minh-chung-final/A15-1-stack-status.png)

*CloudFormation cloud-library stack with UPDATE_COMPLETE status.*

![CloudFormation stack outputs for API and application resources.](/images/5-Workshop/minh-chung-final/A15-2-stack-outputs.png)

*CloudFormation stack outputs for API and application resources.*

## 4. Monitoring and security

CloudWatch supports logs and metrics for API Gateway, Lambda and related jobs according to deployment configuration. During incidents, inspect request IDs, HTTP status, latency and backend error details while redacting any tokens or personal user data from shared evidence.

Security responsibilities are split between **Cognito for app users**, **IAM for AWS components**, **DynamoDB and S3 for data**, and **Secrets Manager for the Gemini key**. The backend must validate identity, role and ownership for books, manuscripts, loans and private files. Never commit `.env`, private deployment configs, access keys, passwords or AI API keys.

![Lambda API log group in Amazon CloudWatch.](/images/5-Workshop/minh-chung-final/A16-1-cloudwatch-groups.png)

*Lambda API log group in Amazon CloudWatch.*

![Lambda API execution events recorded by CloudWatch Logs.](/images/5-Workshop/minh-chung-final/A16-2-cloudwatch-events.png)

*Lambda API execution events recorded by CloudWatch Logs.*

## 5. Estimating and controlling cost

The team used the [AWS Pricing Calculator](https://calculator.aws/) to build a **demo-scale scenario estimate**, assuming 100,000 API/Lambda requests, 10 GB of S3 storage, 10 GB of CloudFront data transfer, and 1,000 SES emails per month. These values are **hypothetical**, not measured usage.

| Configured service | Estimate (USD/month) |
| --- | ---: |
| Amazon CloudFront | 1.32 |
| AWS Lambda | 0.42 |
| Amazon S3 | 0.26 |
| Amazon API Gateway | 0.13 |
| Amazon SES | 0.10 |
| Amazon DynamoDB | 0.02 |
| **Total (six services)** | **2.25** |

![Cloud Library AWS Pricing Calculator estimate with AWS account information removed.](/images/5-Workshop/minh-chung-final/A18-pricing-calculator-cloud-library.png)

*AWS Pricing Calculator evidence: estimated USD 2.25/month for the stated assumptions. The AWS account column has been removed for public sharing.*

**Not included:** Amazon Cognito remains in **`Configure`** state in the image. CloudWatch, EventBridge Scheduler, Secrets Manager and Google Gemini usage are also not included in USD 2.25. This amount is **not** the actual cloud bill or a claim that the complete system costs only USD 2.25/month.

The project documented an **AWS Budget of USD 50** with alerts at **USD 10 / 25 / 40**. Budget alerts **do not automatically shut down AWS resources**. Calculator estimates should be compared with [AWS Billing & Cost Management](https://console.aws.amazon.com/billing/home) as actual consumption and AWS Credits/Free Tier may differ.

![USD 50 AWS Budget: USD 0.21 recorded and USD 0.89 forecast on 29 Nov 2026.](/images/5-Workshop/minh-chung-final/A17-budget-50.png)

*USD 50 AWS Budget: USD 0.21 recorded and USD 0.89 forecast on 29 Nov 2026.*

**Budget evidence dated 29 November 2026:** The `CloudLibrary-Total-50USD` budget has a USD 50 ceiling, USD 0.21 recorded spend and a USD 0.89 forecast. The recipient status shows 0/1 verified email addresses; recipient verification is still needed for email alerts. AWS Budgets does not automatically stop services when a limit is reached.

## 6. Testing summary

The `final` version contains a shared-frontend mode, AWS serverless deployment code and documentation of successful Gemini interactions on CloudFront. Final demonstration results must still be verified against the actual running system. Optional services without end-to-end evidence should remain explicitly unverified.

**Source links:** [Tests](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/test) · [npm scripts](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/package.json) · [Nested workflow file](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/.github/workflows/check.yml) · [Deployment script](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/deploy-aws.mjs) · [Technical workshop guide](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_WORKSHOP.md).
