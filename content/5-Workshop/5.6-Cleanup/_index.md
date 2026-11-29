---
title: "Cleanup"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

# AWS operations and resource cleanup

## 1. Shared environment versus temporary resources

Cloud Library uses AWS resources containing real accounts and books. The DynamoDB table, content S3 bucket, Cognito User Pool, Lambda/API and CloudFront website may remain in use after the workshop. Do not delete the shared CloudFormation stack or production data to complete a cleanup exercise.

Running the `final` application with `npm start` does not automatically create an AWS stack. Stop the local launcher with `Ctrl + C`. There is no reason to delete DynamoDB or S3 just to stop the local interface.

## 2. Checks before infrastructure changes

1. Confirm the AWS Account, `ap-southeast-1` Region and authorized identity.
2. Identify the active stack and compare it with the project's private deployment configuration.
3. Identify resources holding existing data, including `CloudLibraryWorkspace`, the content bucket and Cognito User Pool.
4. Inspect the CloudFormation Change Set and stop if unexpected `Replacement` or `Deletion` is proposed.
5. Maintain `existingResources` and `requireExistingStack` settings when updating code while preserving accounts and books.
6. Back up configuration and prepare a recovery plan before changing Cognito settings, S3 CORS or access policies.

Records in different User Pools or tables are not merged automatically. Updating `.env` alone also does not change the backend Lambda configuration.

## 3. Delete-button evidence for the four assigned services

For Cloud Library, this section documents where to initiate resource deletion in Amazon SES, Amazon S3, Amazon DynamoDB, and Amazon Cognito. Screenshots were captured directly from AWS Console to show resource selection and the `Delete` button. The team did not click `Delete`, confirm any deletion, or remove resources used by the application. The steps below describe what an authorized administrator would do when cleaning up disposable test resources; they are not claims that deletion was performed.

### 3.1. Amazon SES

In AWS Console, open Amazon SES in the correct Region and navigate to `Configuration` > `Verified identities`. Select only a verified email address or domain that the account owner has authorized for cleanup. To remove a disposable test identity, an administrator would select the identity, click `Delete`, and review the AWS confirmation dialog. For Cloud Library, the procedure is described only; `Delete` was not clicked and no active sending identity was removed. No SES screenshot was supplied in the evidence document, so no substitute evidence is included.

### 3.2. Amazon S3

In Amazon S3, open `General purpose buckets` and identify the appropriate bucket. For a deletion that has actually been authorized, an administrator must first review its data and retention requirements and empty the bucket through the approved process. The administrator can then select the bucket and click `Delete` to reach the confirmation step. The screenshot below records the selected bucket and location of the `Delete` button only. Neither `Empty` nor `Delete` was clicked and no Cloud Library storage was removed.

![S3 bucket list showing the Delete button](/images/5-Workshop/cleanup/01-s3-delete-button.png)

Figure 5.6.1. Amazon S3 bucket list and Delete button (screenshot only; nothing was deleted).

### 3.3. Amazon DynamoDB

In Amazon DynamoDB, open `Tables` in `ap-southeast-1` and locate the relevant table. When deleting an authorized disposable table, an administrator should select only the one intended table, click `Delete`, and carefully review the confirmation dialog. The screenshot supplied for this report shows three tables selected, including `CloudLibraryWorkspace`. It illustrates the location of the `Delete` button only and must not be interpreted as an instruction to delete all selected tables. `CloudLibraryWorkspace` remains in place to protect library records.

![DynamoDB table list showing the Delete button](/images/5-Workshop/cleanup/02-dynamodb-delete-button.png)

Figure 5.6.2. DynamoDB table list and Delete button (screenshot only; no tables were deleted).

### 3.4. Amazon Cognito

In Amazon Cognito, open `User pools` and locate the intended User Pool. To delete a disposable test pool after approval, an administrator would select the pool, click `Delete`, and review the AWS confirmation requirements. The screenshot below shows `CloudLibrary-Team` selected and the `Delete` button. The team captured the screen only: `Delete` was not clicked, deletion protection was not disabled, and the active User Pool remains intact so existing users can continue signing in.

![Cognito User Pool list showing the Delete button](/images/5-Workshop/cleanup/03-cognito-delete-button.png)

Figure 5.6.3. Amazon Cognito User Pool list and Delete button (screenshot only; no pool was deleted).

## 4. Authorized cleanup of temporary lab resources

Only remove resources created exclusively for a lab, after verifying they are unused and obtaining authorization from the AWS account owner. Review artifact buckets, builds, logs, retention policies and billable resources. Do not delete a stack merely because it is named `cloud-library` without understanding its data retention settings.

Resources with a Retain policy may survive stack deletion, while other resources may be removed. Review the exact impact before executing any cleanup.

## 5. Cost monitoring after the workshop

In Billing & Cost Management, review CloudFront, Lambda, API Gateway, DynamoDB, S3 and CloudWatch usage. Check optional SES, Scheduler and Gemini usage where applicable. Budgets are alerts, not automatic shutdown switches, so monitor spending or implement separately approved controls.

## 6. Conclusion

This workshop documents a multi-role library application with AWS serverless hosting, DynamoDB business records, S3 files, Cognito authentication and a Gemini assistant. The `final` branch is the source-code reference, while infrastructure updates and cleanup must prioritize protecting existing users and data.

Code and documentation: [Preserve existing data](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/DEPLOY_KEEP_EXISTING_DATA.md) · [AWS deployment guide](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AWS_DEPLOYMENT.md) · [Deploy script](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/deploy-aws.mjs) · [Final branch](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final).
