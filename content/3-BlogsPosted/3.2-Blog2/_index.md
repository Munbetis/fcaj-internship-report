---
title: "Blog 2: Amazon Cognito and User Authentication in Cloud Library"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Amazon Cognito and User Authentication in Cloud Library

**Prepared with Quang Vỹ.**  
[View the Facebook post](https://www.facebook.com/share/p/1F4Kb9ockL/)

While developing **Cloud Library Management System**, user authentication and account management became essential requirements. The application serves several user groups, including readers, authors, librarians, and administrators, so it needs a reliable way to verify identity and support access controls.

Our team chose **Amazon Cognito**, an AWS service for user identity and authentication. This article introduces Cognito User Pools and App Clients and describes their role in registration, email verification, and login in Cloud Library.

## 1. Overview of Amazon Cognito

Amazon Cognito provides identity and authentication capabilities for web and mobile applications. Instead of implementing every aspect of authentication from scratch, developers can use it for sign-up, login, contact verification, and password recovery.

Two important Cognito components are:

- **User Pools:** Manage application user accounts and authenticate users.
- **Identity Pools:** Can provide temporary AWS credentials so applications can access permitted AWS resources.

Cloud Library primarily uses Cognito **User Pools**.

## 2. User Pools and App Clients

A **User Pool** maintains the accounts for an application. Depending on its settings, users may register with an email address, verify the account, and sign in using the permitted authentication methods.

An **App Client** represents an application connecting to the User Pool. It defines relevant authentication flows and application settings.

I created and configured a User Pool and App Client for Cloud Library in the **Asia Pacific (Singapore)** AWS Region, then used this setup to test the account features.

![Cloud Library Amazon Cognito User Pool](/images/3-Blogs/Blogs2/blog2_image4.png)

*Cloud Library Amazon Cognito User Pool overview.*

## 3. Applying Cognito in Cloud Library

Cloud Library's readers, authors, librarians, and administrators have different responsibilities. Authentication is the first step toward identifying who is using the application.

### Registration

A user enters the required information in the registration interface. The application sends a request to Cognito to create an account in the User Pool.

![Reader registration screen](/images/3-Blogs/Blogs2/blog2_image1.png)

*Reader registration screen in Cloud Library.*

### Email verification

Following registration, the user completes the email verification flow configured for the system. I tested the verification screen and the process of confirming a new account before login.

![Email verification screen](/images/3-Blogs/Blogs2/blog2_image2.png)

*Email verification screen. Verification codes are not published.*

### Login

After confirmation, users can log in. If the credentials are valid, Cognito authenticates the user and returns the tokens associated with the configured authentication flow. The application can use those results to establish a session and protect functions that require authentication.

### Working with application data

Cognito handles identity verification while DynamoDB stores business information. For example, when a user saves a favorite book, the application must associate it with the correct account. I confirmed in testing that favorites remained after signing out and back in.

## 4. Authentication vs. Authorization

**Authentication** checks who the user is, for example by validating sign-in credentials. **Authorization** determines which operations that authenticated user may perform.

In Cloud Library, readers can browse and save favorites, authors can submit books for review, librarians manage library operations, and administrators access system management functions.

Cognito supports authentication and identity. However, the application and backend must still enforce business-specific permissions. Simply hiding a button in the user interface is not enough to protect an operation.

## 5. Challenges and Practical Lessons

At first I needed time to distinguish User Pools, App Clients, and the various stages of email verification. Integrating the frontend with AWS also meant checking configuration values and how the application handles responses.

The experience reinforced several points:

- Decide on sign-up and sign-in methods early.
- Test the entire sequence: registration, email verification, login, and logout.
- Do not store user passwords in a business-data table.
- Distinguish authentication from authorization.
- Never commit passwords, tokens, or App Client Secrets to public source code.
- Validate tokens and permissions in the backend for protected actions.

Testing login alone is not enough. The full account lifecycle must work consistently.

## 6. Conclusion

Cognito reduces the need to develop and operate every component of an authentication system. In Cloud Library it is an important part of user account management, and working with it helped me understand identity, authorization, and application data more clearly.

I plan to continue learning about tokens, API protection, and secure role-based access checks.

## References

- [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/)
- [Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)
- [Cognito App Clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html)

#AWS #AWSStudyGroup #FCAJ #AmazonCognito #CloudComputing #CloudLibrary
