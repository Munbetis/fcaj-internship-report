---
title: "Blog 4: Understanding AWS Amplify: Architecture and Practical Considerations"
date: 2026-11-28
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Understanding AWS Amplify: Architecture and Practical Considerations

**Prepared with Quang Vỹ.**  
[View the Facebook post](https://www.facebook.com/share/p/19rQ7f2TDL/)

When I first explored how to publish a React/Vite website on AWS, the number of separate configuration steps felt overwhelming. A typical deployment can involve S3 for files, CloudFront for content delivery, AWS Certificate Manager for HTTPS certificates, and a CI/CD pipeline to avoid rebuilding and uploading everything by hand.

That was my motivation for studying **AWS Amplify**. Exploring how it works and sketching its architecture helped me understand both its conveniences and the details that beginners can easily misunderstand.

*Scope note:* This article documents a study of Amplify. **Cloud Library uses AWS CLI and AWS CloudFormation for deployment activities; it was not deployed using Amplify.**

## 1. What Is AWS Amplify?

AWS Amplify is not a separate cloud infrastructure replacing AWS services. It provides a development and deployment experience built on services such as S3, CloudFront, Cognito, DynamoDB, and Lambda. It helps frontend and mobile developers build and connect these components through a more unified workflow.

AWS Amplify has evolved through two broad generations:

- **Gen 1:** Primarily used an interactive CLI workflow and Amplify Studio, with CloudFormation templates generated underneath.
- **Gen 2:** Takes a code-first approach using TypeScript and AWS CDK for backend components such as authentication, data, storage, and functions. Developers can also use isolated cloud sandbox environments.

## 2. How the AWS Amplify Architecture Works

![Illustrative AWS Amplify architecture for this study](/images/3-Blogs/Blogs4/blog4_image1.jpeg)

*Illustrative AWS Amplify architecture. This is not Cloud Library's actual deployment architecture.*

The diagram highlights two flows. First, a developer pushes changes from a local editor to GitHub. The repository can trigger Amplify to fetch the code, install dependencies such as `npm ci`, run the build, and publish an HTTPS site. Managed hosting is designed to avoid exposing users to an incomplete deployment if a new build fails.

Second, when users visit the application, the system involves:

- **Amplify Hosting**, which delivers frontend assets through a content distribution network.
- **Amplify Backend**, which helps connect common capabilities to underlying AWS services.

These capabilities include authentication using Amazon Cognito, storage using Amazon S3, data access commonly involving DynamoDB, and application functions using AWS Lambda.

## 3. Common Misconceptions and Practical Notes

### Hosting and backend can be used separately

Using Amplify Hosting does **not** require using Amplify Backend. A frontend hosted with Amplify can connect to external services or separately created AWS resources such as Cognito, API Gateway, Lambda, DynamoDB, and S3.

### Single-page application routes can return 404

A React or Vue application may load its home page successfully but show a 404 when someone refreshes a nested URL such as `/books/123`. That happens when the server tries to find a physical file for a client-side route. Rewrites and redirects can be configured so appropriate routes fall back to `index.html`.

### Frontend environment variables are not a place for secrets

Environment variables in a hosting console are convenient for API URLs or public app configuration. However, values exposed through `VITE_` or `NEXT_PUBLIC_` are included in browser-accessible code. AWS access keys and secret keys must **never** be placed there.

### When a different deployment approach may be preferable

Systems needing extensive network customization, specialized Kubernetes-based microservices, or detailed control over CDN and firewall configurations may benefit from managing AWS services separately rather than using Amplify as the primary abstraction.

## 4. Conclusion

Studying Amplify made it clearer how source code can move from GitHub through automated builds to an HTTPS website, and how a frontend may connect to AWS backend services. Amplify can make delivery faster, but it does not eliminate the need to understand the underlying infrastructure, access controls, and deployment trade-offs.

## References

- [AWS Amplify Hosting documentation](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)

#AWS #AWSAmplify #AmazonWebServices #CloudComputing #Serverless #WebDevelopment #AWSStudyGroupVN #FCAJ
