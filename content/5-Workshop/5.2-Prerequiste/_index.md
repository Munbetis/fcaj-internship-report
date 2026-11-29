---
title: "Prerequisites"
date : 2024-01-01 
weight : 2 
chapter : false
pre : " <b> 5.2. </b> "
---

# Environment preparation and running the final branch

## 1. Prerequisites

Use Windows 11 with PowerShell and VS Code, or an equivalent development environment. Install **Git**, **Node.js 22.12+**, npm and have Internet access. The `final` branch's `npm start` shared mode does not require Docker, Java or DynamoDB Local.

Verify the tools:

```powershell
git --version
node --version
npm --version
```

## 2. Clone the correct branch

```powershell
git clone --branch final --single-branch https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem.git
cd CloudLibraryManagementSystem/app
npm ci
```

The `--branch final` option selects the Workshop's actual source version. Run npm commands from the **`app`** directory containing `package.json`.

## 3. Quick start using the shared AWS backend

```powershell
npm start
```

Open **http://127.0.0.1:5173/** or the address printed by the launcher. It prepares the frontend if necessary and proxies `/api/v1` requests to the AWS backend. This mode needs **no** `.env` file, AWS CLI, IAM user or separate `npm run api` process. Sign in with a Cloud Library application account, not AWS Console credentials.

The backend uses shared AWS data. Use approved demo accounts and test records only, since create/update/delete actions may affect other users. Stop the service with `Ctrl + C`.

![Starting the local frontend with npm start against the shared AWS backend.](/images/5-Workshop/minh-chung-final/A04-npm-start.png)

*Starting the local frontend with npm start against the shared AWS backend.*

## 4. Full backend development mode

To change the API or run the backend locally, install AWS CLI and obtain appropriate AWS permissions and private configuration in `app/.env`.

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
aws login --profile cloud-library-new --region ap-southeast-1
aws sts get-caller-identity --profile cloud-library-new --region ap-southeast-1
npm run dev
```

Set `APP_MODE=aws`, `AWS_PROFILE`, `DYNAMODB_TABLE`, `CONTENT_BUCKET`, `COGNITO_USER_POOL_ID` and related values to match approved existing resources. **Remove any DynamoDB Local `DYNAMODB_ENDPOINT` when using real AWS**. Never commit Gemini keys, passwords or AWS credentials, or expose them in frontend variables.

Alternatively, run API and frontend separately:

```powershell
# Terminal 1
npm run api
```

```powershell
# Terminal 2
npm run dev:frontend
```

## 5. Public website

The `final` README lists **[https://d1l9tu0i42lvdu.cloudfront.net/](https://d1l9tu0i42lvdu.cloudfront.net/)** as the published website. External visitors do not need Hugo or `npm start` to access the AWS-hosted version.

**Source links:** [Final README](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/README.md) · [package.json](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/package.json) · [npm start launcher](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/start-share.mjs) · [Shared-mode config](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/share.config.json) · [Shared-mode guide](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/ONE_COMMAND_SHARE.md).

![Cloud Library website delivered through Amazon CloudFront.](/images/5-Workshop/minh-chung-final/A03-cloudfront-website.png)

*Cloud Library website delivered through Amazon CloudFront.*

