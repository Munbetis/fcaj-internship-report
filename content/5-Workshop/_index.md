---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop: Building and Deploying Cloud Library Management System on AWS

**Cloud Library Management System** is an online library application that supports readers, authors, librarians and administrators in one system. This workshop covers the complete workflow: source code organization, frontend and API development, AWS service integration, website deployment, testing and operations.

The source of truth is the project's **`final` branch**. Its React/Vite frontend and Node.js/Express backend integrate with Amazon Cognito, DynamoDB, S3, API Gateway, Lambda, CloudFront and AWS deployment tooling. The library assistant uses **Google Gemini** through the backend, with its API key managed server-side.

- **Source code:** [Cloud Library Management System, final branch](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final)
- **Setup and usage:** [README.md on final](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/README.md)
- **Published website:** [Cloud Library on Amazon CloudFront](https://d1l9tu0i42lvdu.cloudfront.net/)

**My contribution:** I was responsible for data design and management, and also participated in integrating AWS storage and authentication services, source code integration, testing, troubleshooting and deployment updates. This workshop documents the team system rather than attributing all frontend, backend, AI or deployment work to one person.

The `final` release supports `npm start` to serve the frontend on a local computer while using the shared AWS backend. Actions may change real shared data, so the workshop distinguishes **using**, **developing** and **deploying** the application. Optional services, such as scheduled email reminders, must be validated separately before being considered fully operational.

**Evidence updated on 29 November 2026:** Figures in the workshop subpages come from the team's Cloud Library app and AWS Console. Account details are masked where needed; a captured status does not replace ongoing operational testing.

## Project demo video

This video introduces the Cloud Library Management System features and its AWS deployment.

<div style="width:100%;max-width:960px;margin:16px auto 22px;">
  <iframe src="https://drive.google.com/file/d/17DuRGNf56qKrVUPLyCdFL8xBnC2mhYUh/preview" title="Cloud Library Management System demo video" style="display:block;width:100%;aspect-ratio:16 / 9;border:0;border-radius:8px;background:#111;" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
  <p style="margin:10px 0 0;"><a href="https://drive.google.com/file/d/17DuRGNf56qKrVUPLyCdFL8xBnC2mhYUh/view?usp=sharing" target="_blank" rel="noopener noreferrer">Watch the demo video on Google Drive</a></p>
</div>

## Workshop contents

1. [5.1. System overview and architecture](5.1-Workshop-overview/)
2. [5.2. Environment preparation and source code](5.2-Prerequiste/)
3. [5.3. Database and book content](5.3-S3-vpc/)
4. [5.4. Application and AWS integrations](5.4-S3-onprem/)
5. [5.5. Testing, deployment, security and cost](5.5-Policy/)
6. [5.6. Operations and cleanup](5.6-Cleanup/)
