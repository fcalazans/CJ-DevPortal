---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

Correction data files allow advertisers to reconcile transactions recorded in CJ against merchandise returns and order cancellations that occurred after the original transaction was posted. This ensures publishers are only commissioned on amounts that were actually collected from customers.

Rather than manually applying corrections one at a time inside CJ Account Manager, advertisers can submit a structured flat file containing hundreds or thousands of correction records in a single transfer. CJ processes the file and adjusts publisher commissions accordingly.

***

<PreflightNote
  items={[
  "Corrections can be submitted on a rolling daily basis, or before the 10th of the month for transactions that occurred during the prior calendar month.",
  "For programs with return periods longer than 30 days, CJ recommends submitting corrections on a rolling daily basis, or submitting extension data to extend the correction window by an additional 30 days.",
  "You must have an active data transfer subscription configured with CJ before you can submit correction files. Contact your CJ account representative to obtain your Subscription ID (SUBID).",
  "Pipe characters ( | ) are not supported as values in any field, regardless of the file delimiter type used.",
  "The OID field must not contain personally identifiable information such as email addresses. Use only alphanumeric characters and URL-encode any special characters."
]}
/>

***

## Three Types of Corrections

CJ correction data files support three distinct correction types. You can mix correction types within a single file.

**Full correction**
A full correction reverses the entire original action. The full transaction amount is voided and any commission credited to the publisher is reversed. Use this for complete returns, order cancellations, invalid credit card transactions, and duplicate orders.

**Partial item-based correction**
A partial item-based correction adjusts the quantity or amount for specific items within an item-based order. Use this when a customer returns individual SKUs from a multi-item order, or when an item-level price adjustment is needed. Multiple items within the same order can be corrected in a single record using double semicolons as separators.

**Partial non-item-based correction**
A partial non-item-based correction reduces the total amount of a standard (non-item-based) order by a specified value. Use this for whole-order discount adjustments, partial refunds, or when specific SKU-level data is not available.

***

## Correction Reason Codes

Every correction record requires a reason code. The following codes are accepted (values are case-sensitive):

| Code    | Description            |
| ------- | ---------------------- |
| `CC`    | Invalid credit card    |
| `UQL`   | Unqualified lead       |
| `CSSO`  | Cannot ship / sold out |
| `DUPO`  | Duplicate order        |
| `RETRN` | Returned merchandise   |
| `OTHER` | None of the above      |

***

## Submission Schedule

CJ offers two submission options:

**Rolling daily submission** is recommended for programs with high return volume or return periods longer than 30 days. Files can be submitted at any point during the month as returns and cancellations occur.

**Monthly submission** (before the 10th of the month) covers transactions from the prior calendar month. This works well for programs with low return volume and short return windows.

If your return period extends beyond 30 days and monthly submission is not sufficient, contact your CJ account representative about submitting extension data to extend the correction window by an additional 30 days.

***

## Supported File Formats

Correction data files are accepted in the following formats:

* **Comma-delimited (CSV)**
* **Tab-delimited**
* **Pipe-delimited**

See the Implementation page for full field definitions, format requirements, and sample records for each correction type.

***
