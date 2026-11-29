---
title: "Inspect Amazon Cognito"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.4.3 </b> "
---

# Amazon Cognito and role-based authorization

## 1. User authentication

Cloud Library uses an **Amazon Cognito User Pool** for registration, email confirmation, sign-in and sessions. The project environment records the User Pool **`CloudLibrary-Team`** and website App Client **`cloud-library-team-web`** in the **Singapore** Region.

```text
Sign up → email code → confirm email → sign in
                                        ↓
                               Valid session / tokens
                                        ↓
                          Backend validates business role
                                        ↓
                              Access approved features
```

Cognito handles identity verification, but **business roles and permissions** must still be evaluated by the backend against account state and application policies.

![Amazon Cognito CloudLibrary-Team User Pool overview.](/images/5-Workshop/minh-chung-final/A08-1-cognito-pool.png)

*Amazon Cognito CloudLibrary-Team User Pool overview.*

## 2. Four application roles

| Role | Main features |
| --- | --- |
| Reader | Catalog, reading, favorites and loan requests |
| Author | Author registration, manuscript drafts and submissions |
| Librarian | Handover, returns, renewals and copy management |
| Administrator | Review authors/books, manage accounts, books and policies |

A **Cognito application account is not an AWS IAM user** and does not grant AWS Console access. UI role displays do not replace backend authorization checks.

![The reader, author, librarian and admin groups in Amazon Cognito.](/images/5-Workshop/minh-chung-final/A08-2-cognito-groups.png)

*The reader, author, librarian and admin groups in Amazon Cognito.*

## 3. Validation workflow

1. Open **Amazon Cognito → User pools**, select `CloudLibrary-Team` and review **App clients**.
2. Inspect sign-up, email confirmation and configured user groups where available.
3. Open Cloud Library and register with an approved test email.
4. Complete email confirmation and sign in.
5. Compare available screens with the account role, then test an authorized business action and its backend response.
6. Sign out and sign in again to verify the session and account-specific favorites.

Do not record OTPs, passwords, JWTs, session cookies or other people's personal identifiers. Diagnose business authorization separately from IAM permissions.

**Source links:** [Cognito/auth backend](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/auth.mjs) · [Authentication screen](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AuthPage.jsx) · [Confirmation and recovery](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AccountRecovery.jsx) · [Backend authorization](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/library.mjs).

![Cloud Library account sign-in screen.](/images/5-Workshop/minh-chung-final/A09-1-login.png)

*Cloud Library account sign-in screen.*

![Cloud Library reader registration screen.](/images/5-Workshop/minh-chung-final/A09-2-register.png)

*Cloud Library reader registration screen.*

