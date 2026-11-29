---
title: "Cleanup"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

# AWS operations and resource cleanup

## 1. Shared environment versus temporary resources

Cloud Library uses AWS resources containing real accounts and books. The DynamoDB table, content S3 bucket, Cognito User Pool, Lambda/API and CloudFront website may remain in use after the workshop. **Do not delete the shared CloudFormation stack or production data to complete a cleanup exercise.**

Running the `final` application with `npm start` does not automatically create an AWS stack. Stop the local launcher with **`Ctrl + C`**. There is no reason to delete DynamoDB or S3 just to stop the local interface.

## 2. Checks before infrastructure changes

1. Confirm the **AWS Account**, `ap-southeast-1` Region and authorized identity.
2. Identify the active stack and compare it with the project's private deployment configuration.
3. Identify resources holding existing data, including `CloudLibraryWorkspace`, the content bucket and Cognito User Pool.
4. Inspect the **CloudFormation Change Set** and stop if unexpected `Replacement` or `Deletion` is proposed.
5. Maintain `existingResources` and `requireExistingStack` settings when updating code while preserving accounts and books.
6. Back up configuration and prepare a recovery plan before changing Cognito settings, S3 CORS or access policies.

Records in different User Pools or tables are **not merged automatically**. Updating `.env` alone also does not change the backend Lambda configuration.

## 3. Authorized cleanup of temporary lab resources

Only remove resources created exclusively for a lab, after verifying they are unused and obtaining authorization from the AWS account owner. Review artifact buckets, builds, logs, retention policies and billable resources. Do not delete a stack merely because it is named `cloud-library` without understanding its data retention settings.

Resources with a **Retain** policy may survive stack deletion, while other resources may be removed. Review the exact impact before executing any cleanup.

## 4. Cost monitoring after the workshop

In **Billing & Cost Management**, review CloudFront, Lambda, API Gateway, DynamoDB, S3 and CloudWatch usage. Check optional SES, Scheduler and Gemini usage where applicable. Budgets are alerts, not automatic shutdown switches, so monitor spending or implement separately approved controls.

## 5. Conclusion

This workshop documents a multi-role library application with AWS serverless hosting, DynamoDB business records, S3 files, Cognito authentication and a Gemini assistant. The `final` branch is the source-code reference, while infrastructure updates and cleanup must prioritize **protecting existing users and data**.

**Code and documentation:** [Preserve existing data](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/DEPLOY_KEEP_EXISTING_DATA.md) · [AWS deployment guide](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_DEPLOYMENT.md) · [Deploy script](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/deploy-aws.mjs) · [Final branch](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final).
