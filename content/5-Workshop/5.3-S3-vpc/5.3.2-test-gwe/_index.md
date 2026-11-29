---
title: "Query book records"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

# Standard Ebooks and online reading content

## 1. Editions included in the source

The `final` branch uses **Standard Ebooks** editions for chapter-based English reading content. It includes **12 books and 447 parts/chapters** (including supplementary pages), with accompanying metadata, text and covers.

Included titles comprise *Pride and Prejudice*, *Emma*, *Dracula*, *Frankenstein*, *Jane Eyre*, *The Adventures of Sherlock Holmes*, *The Picture of Dorian Gray* and *The Time Machine*. These form a curated application bundle, not the entire Standard Ebooks catalog.

## 2. Content pipeline

```text
Standard Ebooks → Import script → Edition data / manifest
                                ↓
                      app/server/standard-ebooks.mjs
                                ↓
                      API / DynamoDB / chapters
                                ↓
                        React catalog and reader
```

The importer is in `app/scripts/import-standard-ebooks.py`, the manifest is at `app/server/data/standard-ebooks/manifest.json`, and verification notes are in `app/docs/STANDARD_EBOOKS_VERIFICATION.md`.

The backend serves synchronized book data while chapters open **inside Cloud Library** rather than redirecting visitors to the source site. Full-text access may require application sign-in, depending on configuration.

## 3. Verify in the application

1. Visit [Cloud Library](https://d1l9tu0i42lvdu.cloudfront.net/) and open the book catalog.
2. Search for an included title such as *Dracula*.
3. Open the book and start reading; sign in with an approved account if requested.
4. Navigate between chapters and check titles, text and covers; compare with `manifest.json` when necessary.
5. Reload the page to check whether saved reading progress is restored for the account, if enabled.

Do not rerun the import script merely to view the bundled editions. Re-importing may change content or metadata and should be done only after reviewing and backing up the relevant data.

**Source links:** [Standard Ebooks files](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final/app/server/data/standard-ebooks) · [Importer](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/scripts/import-standard-ebooks.py) · [Book service](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/server/standard-ebooks.mjs) · [Book source documentation](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/blob/final/app/docs/STANDARD_EBOOKS.md).

![Shared Cloud Library catalog with Standard Ebooks and author-submitted books.](/images/5-Workshop/minh-chung-final/A06-1-catalog.png)

*Shared Cloud Library catalog with Standard Ebooks and author-submitted books.*

![Online chapter-based reading interface in Cloud Library.](/images/5-Workshop/minh-chung-final/A06-2-online-reader.png)

*Online chapter-based reading interface in Cloud Library.*

