---
title: Troubleshooting & Error Reports
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

## Troubleshooting Common Issues (This is from the cancellation data file)

### File Upload Issues

**Problem:** File upload rejected

* **Solution:** Verify CSV format matches required column structure
* **Solution:** Check for special characters or formatting issues
* **Solution:** Ensure file size is within limits (typically 10MB maximum)

**Problem:** Partial file processing

* **Solution:** Review error report for specific line-item issues
* **Solution:** Validate data completeness and format consistency
* **Solution:** Resubmit failed transactions in a separate file

## Troubleshooting

### File Rejected

**Possible causes and fixes:**

* Column names do not match exactly — field names are case-sensitive
* File is not saved as UTF-8 encoded CSV (not XLS or XLSX)
* A required field is missing or empty in one or more rows
* `orderId` contains spaces or unsupported special characters
* File exceeds the 10 MB size limit — split into multiple files

### Partial File Processing

**Possible causes and fixes:**

* One or more rows have invalid `updateTime` formats or future dates
* An `orderId` does not match any order in the CJ system
* A `status` of `Declined` is missing for an order with open-ended
  locking

Review the error report email to identify specific failing rows.
Correct the data and resubmit only those rows in a new file.