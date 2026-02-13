---
title: Troubleshooting & QA
deprecated: false
hidden: false
icon: far fa-seal-exclamation
metadata:
  robots: index
---
### Common Issues and Solutions

#### ❌ Orders Not Attributed to Publishers

**What happened**: Your orders processed but publishers didn't get credit

**Fix**: Check that you included CJ Event ID, Ad ID, or Publisher ID for each order

#### ❌ Duplicate Order Errors

**What happened**: "This order already exists" error message

**Fix**: Make sure each Order ID is only used once in your file and hasn't been uploaded before

#### ❌ File Format Errors

**What happened**: File won't process or shows formatting errors

**Fix**:

* Save file as CSV format (not Excel)
* Remove commas from your data fields
* Check that all required columns are present

#### ❌ Future Date Errors

**What happened**: "Invalid date" or "future timestamp" errors

**Fix**: Ensure all order dates are in the past, not future dates

#### ❌ Missing Required Fields

**What happened**: Orders fail with "missing data" errors

**Fix**: Double-check that enterpriseId, actionTrackerId, orderId, eventTime, amount, and currency are filled in for every row