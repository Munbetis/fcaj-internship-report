---
title: "Check app integration"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4.4 </b> "
---

# Library workflows and the Gemini assistant

## 1. Reading, favorites and progress

Readers search books, view details, and read PDFs or text chapters directly inside Cloud Library. The application supports account-specific favorites, history and reading progress. Earlier checks recorded favorites and reading position persisting after refresh or sign-in.

Suggested flow: **sign in → open a book → add to favorites → read and change chapters → refresh/sign in again → verify persisted state**.

![Reader account showing saved favorite books.](/images/5-Workshop/minh-chung-final/A10-1-favorites.png)

*Reader account showing saved favorite books.*

## 2. Borrowing, returns and renewals

Readers submit loan requests, while librarians manage handovers, returns and available copies. Renewals, reservations and queues follow library rules. State transitions must be persisted and validated in the backend/DynamoDB rather than merely updating UI labels.

Suggested flow: **request a loan → librarian processes it → view active loan → return the copy → verify availability and record state**.

![Reader current-loans view with loan-status summary.](/images/5-Workshop/minh-chung-final/A10-2-current-loans.png)

*Reader current-loans view with loan-status summary.*

![Reader interface for loan tracking and renewal requests.](/images/5-Workshop/minh-chung-final/A10-3-loan-request.png)

*Reader interface for loan tracking and renewal requests.*

![Reader loan records showing an active and a returned loan.](/images/5-Workshop/minh-chung-final/A10-5-loan-records.png)

*Reader loan records showing an active and a returned loan.*

![Librarian circulation management overview.](/images/5-Workshop/minh-chung-final/A12-1-librarian-dashboard.png)

*Librarian circulation management overview.*

![Librarian tracking an active loan with return handling.](/images/5-Workshop/minh-chung-final/A12-2-librarian-loan.png)

*Librarian tracking an active loan with return handling.*

## 3. Author registration and manuscript approval

An author applies for approval, then can create manuscripts, write chapters, upload PDFs or covers and submit works for review. An administrator approves publishing; only authorized material becomes visible in the reading catalog. The project previously documented a two-chapter publication flow and cover update.

Suggested flow: **author application → approval → draft and save → submit for review → publish → open in the catalog**.

![Author workspace with draft list and editing actions.](/images/5-Workshop/minh-chung-final/A11-1-author-workspace.png)

*Author workspace with draft list and editing actions.*

![Author previewing a chapter-based manuscript.](/images/5-Workshop/minh-chung-final/A11-2-author-preview.png)

*Author previewing a chapter-based manuscript.*

![Manuscript metadata editing form.](/images/5-Workshop/minh-chung-final/A11-3-draft-editor.png)

*Manuscript metadata editing form.*

![Manuscript cover and display settings.](/images/5-Workshop/minh-chung-final/A11-4-cover-settings.png)

*Manuscript cover and display settings.*

![Chapter drafting and content management form.](/images/5-Workshop/minh-chung-final/A11-5-chapter-editor.png)

*Chapter drafting and content management form.*

![Draft-saving and preview controls.](/images/5-Workshop/minh-chung-final/A11-6-save-draft.png)

*Draft-saving and preview controls.*

![Administrator manuscript review screen.](/images/5-Workshop/minh-chung-final/A13-admin-reviews.png)

*Administrator manuscript review screen.*

## 4. Google Gemini assistant

The `final` release uses Gemini through the backend for library and book-related questions. The Gemini key is managed server-side, using AWS Secrets Manager and appropriate IAM permissions, and must never be exposed to the frontend.

The **28 November 2026** project notes record two successful questions on the CloudFront website: available books and loan limits/duration. The assistant answered **three loan requests and 14 days** with a policy citation, and the conversation persisted after reload. These are verified example interactions, not comprehensive model-accuracy results.

For the demo, ask one question about books and one about library rules, examine cited information and reopen the conversation. A model response without a reliable source should not be assumed correct.

![Gemini assistant answering a library question in Cloud Library.](/images/5-Workshop/minh-chung-final/A14-gemini-chat.png)

*Gemini assistant answering a library question in Cloud Library.*

## 5. Supporting features

The app provides **browser-based text-to-speech** for reading. **Amazon SES and EventBridge Scheduler** are configured as optional reminder components, but actual email delivery depends on deployment permissions and settings. The optional Bedrock/Knowledge Bases infrastructure is not the Gemini provider documented in this release.

**Source links:** [Reading screen](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/ReaderPage.jsx) · [Loans](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/LoansPage.jsx) · [Author workspace](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AuthorWorkspacePage.jsx) · [AI interface](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/src/pages/AssistantPage.jsx) · [Gemini adapter](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/gemini.mjs) · [Verified Gemini notes](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/AI_REPAIR_20261128.md).

![Book due-date notifications displayed inside Cloud Library.](/images/5-Workshop/minh-chung-final/A10-4-due-notifications.png)

*Book due-date notifications displayed inside Cloud Library.*

