---
title: Errors & Troubleshooting
deprecated: false
hidden: true
metadata:
  robots: index
---
## Languages

The CJ Shopping (Google Format) feed is supported in the following languages. Use the **Content Language** field in the feed setup to indicate the language of the content in your feed. For example, if your product descriptions are written in French, set your feed language to French.

| Language                |
| ----------------------- |
| Chinese (Simplified)    |
| Chinese (Traditional)   |
| Czech                   |
| Danish                  |
| Dutch                   |
| English (GB)            |
| English (US)            |
| French                  |
| German                  |
| Indonesian              |
| Italian                 |
| Japanese                |
| Norwegian               |
| Polish                  |
| Portuguese (Brazil)     |
| Russian                 |
| Spanish                 |
| Spanish (Latin America) |
| Swedish                 |
| Ukrainian               |

You may pass header values and enumerated field values in your feed in any of the supported languages. Fields with enumerated values include:

* Availability
* Unit pricing measure
* Google product category
* Identifier exists
* Condition
* Adult
* Is bundle
* Age group
* Shipping
* Shipping label
* Shipping weight, length, width and height
* Tax

Regardless of the language you import in, all enumerated values will be displayed and exported to publishers in English. This ensures consistency for publishers subscribed to multiple advertiser feeds.

> **Note:** The CJ Travel and Experiences feed is only supported in English. All header values and enumerated values must be in English. Product names and descriptions may be in any language.

***

## Transferring Your File

There are two ways to transfer your product feed file to CJ: **POST** or **FETCH**.

### POST to CJ SFTP

Use the POST method to send your file directly to CJ's SFTP server.

**Passwords**

All CJ SFTP subscriptions on your account share the same password.

* **New password:** If you select this method and have no other SFTP subscriptions in your CJ account, an SFTP account and password will be generated for you. This information will be emailed to the addresses you indicated when you registered your feed.
* **Forgot password:** CJ cannot retrieve SFTP passwords. To reset, click **Reset Password** on the Feeds page. All registered users on all of your SFTP subscriptions (including non-product-feed subscriptions) will receive the new credentials.

> **Warning:** Resetting your SFTP password resets the password for **all** subscriptions using SFTP — not just product feeds. Review all subscriptions under **Account > ADMIN > Subscriptions** before resetting. Resetting cannot be undone.

**Submitting Your Feed**

Your product feed will update every time you submit it. Deliver your files to the root directory. Do not create new folders or deliver to a different directory — your file will not process.

Publishers who subscribe to receive an export of your feed may receive a new copy each time you submit one.

***

### FETCH from Your FTP, SFTP, or HTTP/S

For all FETCH methods, CJ will fetch your file once per day. The system schedules fetch jobs throughout the day; you cannot control when your file will be retrieved. If you need your feed to update more than once per day, use POST to CJ SFTP instead.

| Transfer Method | Requirements                                                                                                                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FTP or SFTP** | Provide the host name, username, password, directory, and port.                                                                                                                                    |
| **HTTP/S**      | Provide the URL where your file is hosted. URL must not be password-protected. CJ requires SSL certificates signed by a trusted certificate authority — self-signed certificates are not accepted. |

CJ recommends that if you use a FETCH method, you only give CJ access to the files you want to use for your product feed.

***

### Transferring Large Files

If your feed file is larger than 4 GB, zip the file in `.zip` format before submitting. CJ does not accept files over 20 GB.

***

## Filename Requirements

No matter which transfer method you select, you must indicate the exact name of your product feed file when registering your feed. CJ uses this filename to identify your file in the data transfer system.

* The filename is **case sensitive** and must include the full file extension (e.g. `myfeed.csv` or `myfeed.xml`).
* Your filename must remain consistent — do not include changing values such as date stamps.
* If you are using HTTP/S, the filename does not need to appear in the URL. However, it must match the name of the file available at that URL.

If the filename of the file you submit does not match the filename on your registration, your file will not be recognized and you will receive no import confirmation or results notification.

***

## Understanding Error Messaging

Each time you submit your product feed, you will receive two emails sent to all email addresses registered on the feed:

* **Receipt confirmation email** — Delivered as soon as CJ receives your feed. Confirms that your file reached the system.
* **Results email** — Delivered once your file has been processed. The subject line will indicate whether the import was successful or resulted in failure.

**File-level failures** occur when a file contains a formatting error or when every single product in the file was rejected. A file may process successfully and still contain line-level errors.

**Line-level errors** are included in the results email body as a summary listing the error type, the affected field, and the number of occurrences. An attached JSON file provides details on up to 15 products with unique examples of each error.

**Error severity:**

* If a required field produces an error, **the product is rejected**.
* If an optional field produces an error, the product is typically accepted without that value, or the value is truncated.

Refer to the individual field information in the spec pages for field-specific error details.

***

## Using Your Product Feed for Item-Level Commissioning

If your CJ integration passes SKUs in your transaction data (item-based pixel or batch), you can use your product feed to populate product lists in your CJ account. To do so, the `id` value in your product feed must exactly match the SKU you pass in your pixel or batch.

**Setup requirements:**

1. Your product lists must be set up in your account **before** submitting your product feed.
2. You must pass your product list names as values in your feed.
3. When registering your feed, set the **Field to Use for Item Level Commissioning** to the field that contains your product list names. Values must match exactly and are case-sensitive.

**Which field to use, by feed type:**

| Feed                         | Eligible Fields                                                                                                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Shopping (Google Format)** | `google_product_category`, `product_type`, or any `custom_label` field                                                                                              |
| **Travel and Experiences**   | `brand`, `brand_id`, `category_name`, `city`, `country`, `province_state`, `travel_type`, `custom_identifier_1`, `custom_identifier_2`, or any `custom_label` field |

For assistance with product lists or item-level commissioning, contact the CJ Affiliate Customer Support team.

***

## Common Processing Mistakes

* Make sure your file contains all required fields, and that field names contain no spaces. Field names must appear exactly as listed in the feed specifications.
* Include the `condition` field — CJ requires it, though Google does not.
* Make sure `id` values contain only alphanumeric characters, dashes, and underscores. Other special characters in `id` values will prevent item-based commissioning from functioning properly.
* Remove or rename any fields that CJ doesn't accept but Google does — unsupported fields generate warnings.
* Make sure the file format (CSV, pipe-delimited, tab-delimited, XML) matches the format you selected when you registered your feed.
* Make sure your filename exactly matches (including extension) the name you registered with your feed.

***

## Troubleshooting

**I submitted a feed but got no confirmation that it was received or processed.**

* Does the filename of the file you submitted match the filename you registered? This is the most common cause.
* Did you submit via the delivery method indicated on your registration? For example, are you posting to CJ FTP instead of CJ SFTP?
* If using Fetch from FTP/SFTP, are your credentials correct? Is the password right and directory accurate?
* If using Fetch from HTTP/S, is the URL accurate? Does the link require a password?
* Is your email address listed in the notifications section of your feed registration?

***

**I submitted a feed and the whole file was rejected.**

* Does your feed include all minimum required fields? Refer to the spec requirements for your feed type.
* Did you submit in a supported format?
* For XML files, is your XML formatted correctly?
* Were all individual products in your feed rejected? A file must have at least one acceptable product to process.

***

**I submitted a feed and got an "unable to parse file" error message.**

* Did you submit a feed in the correct format for your registered feed type?
* For delimited files, did you submit a plain text file? CJ does not accept Excel documents, Google Sheets, or other spreadsheet formats.
* Did you include an unsupported file header? The current feed system only requires column names — no separate header block with account information.
* Did you include the column names? These are required.
* Is your file delimited in the format you selected? For example, did you register as CSV but submit a pipe-delimited file?
* Did you select the correct option for quoted fields? Most files should select "Yes." Only select "No" if your file uses quotation marks exclusively in field content, never to separate values.

***

**I want to use CJ SFTP but do not have my SFTP password.**

CJ cannot retrieve SFTP passwords. If you do not have your password, reset it by navigating to **Campaigns > Ad Assets > Product Feeds** and clicking **Reset Password**.

> **Note:** Resetting resets the SFTP password for **all** subscriptions using SFTP — not just product feeds. Review all subscriptions under **Account > ADMIN > Subscriptions** before resetting. Resetting cannot be undone.

***

**I want to pass HTML or other markup in my feed.**

CJ will accept feeds with markup in content fields such as `title` and `description`. Values are passed escaped — CJ will not render the markup. Publishers will see the raw HTML tags, not the formatted output.

***

**I want to include fields in my feed that are not in the spec.**

Any fields not supported in the CJ spec will generate a warning, but the feed will be accepted and sent to publishers without that value.

***

**I got a "Wrong Number of Fields" error where the system "Expected X fields, but got Y instead."**

If you send your file in CSV format, the system likely read a comma inside a field value (e.g. in keywords or description) as a delimiter.

To fix: navigate to **Campaigns > Ad Assets > Product Feeds > Edit** for the feed. Under **File Content**, set **Do you use quoted fields?** to **Yes**, then save and resubmit. Setting "Yes" tells the system to treat quotation marks as field enclosures rather than reading commas as delimiters.

***

**My feed was accepted but publishers cannot see my products.**

* If publishers cannot find your products in the product search page or Product Search API, check that you selected **Yes** for **Product Search Results and API** on your feed registration.
* If publishers cannot see your product feed to subscribe to an export, check your **Product Exports** setting to confirm you have not restricted exports to certain publisher groups.
