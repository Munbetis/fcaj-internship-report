---
title: "Inspect S3 bucket"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.4.1 </b> "
---

# Frontend, backend and Cloud Library website deployment

## 1. React/Vite frontend

The React/Vite interface includes the catalog and book details, chapter/PDF reader, registration and login, profiles, favorites, loan requests, author tools, librarian tools, administration and library assistant.

Source files are in `app/src/`, with workflow screens in `app/src/pages/`, API clients in `app/src/api/` and reusable hooks in `app/src/hooks/`.

Quick start from the `final` branch:

```powershell
cd CloudLibraryManagementSystem/app
npm ci
npm start
```

Open **http://127.0.0.1:5173/**. In this mode, the frontend is served locally but the API and data remain on AWS. Starting localhost is therefore not a new cloud deployment.

## 2. Backend and business logic

The Express backend in `app/server/` handles identity, books, reading progress, borrowing and returns, manuscript review, uploads and AI assistance. Important modules include:

| File | Responsibility |
| --- | --- |
| `server/app.mjs`, `server/rest.mjs` | App setup and API routes |
| `server/library.mjs` | Business rules and user roles |
| `server/repository.mjs` | DynamoDB persistence |
| `server/storage.mjs`, `server/uploads.mjs` | S3 file access and upload workflows |
| `server/auth.mjs` | Cognito and session authentication |
| `server/gemini.mjs`, `server/ai.mjs` | Gemini-based assistant |

In the AWS deployment, requests travel through **CloudFront → API Gateway → Lambda** rather than directly to a developer's local Express process.

## 3. Updating the AWS site using CLI and CloudFormation

The `final` source includes `app/scripts/deploy-aws.mjs` and `app/infra/` for infrastructure deployment. **This is an authorized operator action, not a required step for ordinary users.**

The existing application has real accounts and data. Keep the existing stack, DynamoDB table, S3 bucket and Cognito User Pool. Use the already reviewed private `infra/deploy.local.json` configuration; never overwrite it with `deploy.example.json` or create a replacement stack only for this workshop.

```powershell
# From app, with an authorized AWS profile
aws sts get-caller-identity --profile cloud-library-new --region ap-southeast-1
npm run aws:deploy
```

The default `aws:deploy` command prepares a **preview change set**. Apply only after reviewing the account, stack, data-retaining resources and destructive changes:

```powershell
npm run aws:deploy -- --apply
```

After an authorized update, inspect **CloudFormation → Stacks → Outputs**, the HTTPS CloudFront site, API health, existing data and account login. Neither `npm start` nor a normal `git push` should be described as automatic infrastructure deployment.

**Source links:** [Frontend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/src) · [Screens](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/src/pages) · [Backend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/server) · [Deploy script](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/deploy-aws.mjs) · [Preserving existing data](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/DEPLOY_KEEP_EXISTING_DATA.md).
