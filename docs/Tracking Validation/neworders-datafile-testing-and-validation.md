---
title: New Orders Data File - Testing & Validation
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  title: New Orders Data File Testing & Validation Guide | CJ Developer Portal
  description: >-
    Learn how to upload your New Orders Data File via manual or SFTP methods and
    validate your import results by interpreting CJ's processing status emails.
  keywords:
    - New Orders Data File
    - CJ data file upload
    - SFTP file upload CJ
    - CJ new orders testing
    - data file validation CJ
    - import results email CJ
    - CJ file processing status
    - affiliate order data file
    - CJ Developer Portal guides
    - new orders batch validation
  robots: index
---
# How to Upload Your Data File

<DataFileUpload />

# Validating Import Results Emails

### After a file is processed successfully, you will first receive an email from CJ confirming receipt of the file, and a second with the processing status and results. The results email will typically have a subject of "CJ New Orders File Processed - [result_status]" and will include aggregated processing results.

#### Result Statuses:

* ✅**Success** = There are 0 errors.
* ⚠️**Partial Failure** = There are a mix of successful and failed records.
* ❌**Failure** = All records have failed.

<br />