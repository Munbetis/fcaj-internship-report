---
title: "Blog 1: Amazon DynamoDB and Its Application in the Cloud Library Management System"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Amazon DynamoDB and Its Application in the Cloud Library Management System

**Prepared with Quang Vỹ.**  
[View the Facebook post](https://www.facebook.com/share/p/19uBdTjbJs/)

During my internship in the First Cloud AI Journey (FCAJ) program, I explored AWS services while working on the team project **Cloud Library Management System**, particularly its database component. Coming from a background in relational databases, I found that designing and retrieving data in Amazon DynamoDB required a different way of thinking. This article brings together the concepts and practical lessons I learned.

## 1. Overview of Amazon DynamoDB

Amazon DynamoDB is a fully managed NoSQL database service provided by AWS. It supports low-latency data access and scales with application demand. Developers do not need to operate database servers or manage the underlying infrastructure, allowing them to focus on application development and data modeling.

DynamoDB organizes information through three basic concepts:

- **Table:** A collection of data.
- **Item:** An individual record in a table.
- **Attribute:** A property of an item.

Every item is identified by a primary key. Depending on the design, that key may consist of a Partition Key alone, or a Partition Key combined with a Sort Key. Unlike a typical relational design, DynamoDB encourages developers to think about how the application will access information before defining its keys.

## 2. Introducing the Cloud Library Management System

Cloud Library is a team project to develop an online library management system. It helps readers find books, read online, and manage information associated with a library. Its features include book management, user accounts, favorites, and submissions from authors.

The project uses several AWS services. **Amazon Cognito** handles user authentication, while **Amazon DynamoDB** stores application and business data. My own work focused on organizing the data and testing database operations.

![Cloud Library book catalog](/images/3-Blogs/Blogs1/blog1_image1.png)

*Cloud Library book catalog.*

## 3. Applying DynamoDB to the System

Before designing the database, I identified the types of data the system needed and the ways its functions would retrieve that data. Book records can contain a book ID, title, author, category, and other descriptive fields. The `bookId` identifies a particular book.

For user-related information, it is important to distinguish authentication data from application data. Cognito supports registration, email verification, and sign-in, while DynamoDB stores business data such as the user's favorite books.

I tested the favorites feature and then signed out and back in. The favorites remained available, showing that the application could associate data with the right account and preserve it across login sessions.

![Book records stored in Amazon DynamoDB](/images/3-Blogs/Blogs1/blog1_image2.png)

*Book records stored in the CloudLibraryWorkspace table on Amazon DynamoDB.*

The project also has workflows for author submissions and borrowing and returning books. These require careful data modeling as the system's functions are integrated.

## 4. Important Considerations in Data Modeling

### Primary key design

The choice of Partition Key and Sort Key directly affects how data is organized and retrieved. Common application queries should be identified before choosing the key structure.

### Selecting the right read operation

DynamoDB provides several ways to access data:

- **GetItem** retrieves one item when its complete key is known.
- **Query** retrieves items using key conditions.
- **Scan** reads through data in a table or index and can consume considerable capacity if used unnecessarily.

For example, retrieving a book by its ID is generally better handled by a key-based access pattern than by scanning a whole table and filtering the result.

### Identifying access patterns

Before creating a table, I found it helpful to ask:

- Which fields will users search by?
- Do we need to retrieve favorites by user or by book?
- Which information is accessed frequently?
- Is an additional index required for another query pattern?

These questions highlighted that DynamoDB data modeling should begin with the application's access requirements.

## 5. Challenges and Lessons Learned

My initial difficulty was moving away from relational database habits, where I tended to create separate tables linked by foreign keys. DynamoDB required more attention to the queries the application actually performs. Combining Cognito identity and DynamoDB data also required a clear understanding of each service's responsibility.

My main lessons were to define functional requirements first, avoid arbitrary key choices, test with a small dataset, verify persisted results after user actions, and consider access control, performance, and cost from the start.

## 6. Conclusion

Using DynamoDB taught me more than how to create tables or perform CRUD operations. It helped me think about data structure in terms of actual access needs. I plan to explore Access Patterns, Global Secondary Indexes (GSIs), and query optimization further as the Cloud Library project evolves.

I hope these notes are useful to anyone starting with DynamoDB, and I welcome practical experiences from other developers.

## References

- [Amazon DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/)
- [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/)

#AWS #AWSStudyGroup #FCAJ #AmazonDynamoDB #NoSQL
