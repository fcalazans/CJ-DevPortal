---
title: Error Report
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  title: New Orders Data File Error Report Guide | CJ Developer Portal
  description: >-
    A complete guide to pre-validating your New Orders Data File before upload,
    interpreting error codes in the error report, and correcting and
    re-uploading rejected orders.
  keywords:
    - New Orders Data File error report
    - CJ data file error codes
    - data file upload validation CJ
    - CJ order file troubleshooting
    - DuplicateOrderID error CJ
    - NoCorrelatedEvents error CJ
    - affiliate data file rejected orders
    - CJ batch file pre-validation
    - order file format errors CJ
    - CJ Developer Portal error report
  robots: index
---
## Before You Upload: Pre-Validation Checklist

### 1. Validate Order Data Structure

**Check Order Uniqueness**

* Confirm each order has a unique combination of: Order ID + Action Tracker ID + Enterprise ID
* Scan your file for duplicate Order IDs (only the first instance will process)

**Verify Data Completeness**

* Confirm all required fields contain values:
  * `enterpriseId` (your account number)
  * `actionTrackerId` (action ID)
  * `orderId` (unique order identifier)
  * `eventTime` (order timestamp)
  * `amount` (order value)
  * `currency` (currency code)

**Validate Data Limits**

* Check no order contains more than 100 products
* Verify all `eventTime` dates are in the past (no future dates)

### 2. Validate Attribution Data

**CJ Event ID (Priority Check)**

* If you have CJ Event IDs, confirm they follow the correct format (32-character alphanumeric string)
* Example: `5b1a8148b3a811eb80e89e3f0a1c0e12`

**Alternative Attribution (If No Event ID)**

* Verify both `PID` (Publisher ID) and `AID` (Ad ID) are present for each order
* Confirm PIDs match active publishers in your program
* Check that AIDs correspond to valid ad placements

**Attribution Failure Test**

* Identify any orders missing all attribution data (Event ID, PID, or AID)
* Remove or fix these orders before upload (they will fail processing)

### 3. Validate File Formatting

**CSV Structure Check**

* Verify file is saved as `.csv` format (not `.xlsx` or `.txt`)
* Confirm UTF-8 encoding to preserve special characters
* Check header row uses exact column names (case-sensitive)

**Data Format Validation**

* **Amount field**: No currency symbols ($), no commas (use `49.33` not `$49.33` or `49,33`)
* **Currency field**: Three-letter ISO 4217 codes only (USD, EUR, GBP)
* **Date format**: ISO 8601 format (`2021-05-12T03:04:05.6-07:00`)
* **Numeric fields**: Numbers only (no letters in `enterpriseId`, `actionTrackerId`)

**Item-Level Data (If Applicable)**

* If using combined items format, verify syntax: `sku;unitPrice;quantity[;discount]`
* Check multiple items are separated with `;;`
* Example: `sku123;19.99;1;;sku456;10.47;3;2.99`
* Confirm item quantities don't exceed 100 products per order
* Verify items field is not empty if you're including item-level data

**Custom Parameters**

* Verify custom columns start with `cp.` prefix
* Check no prohibited characters in custom values

### 4. Validate Publisher Program Enrollment

**Publisher-Action Relationship Check**

* Verify publishers are enrolled in your program
* Confirm publishers are joined to the specific Action ID terms in your file
* Check that Action IDs in your file match active, commissioned actions

**Referral Period Validation**

* Calculate time between click (if known) and order date
* Verify it falls within your program's referral period (typically 30-90 days)
* Orders outside this window will be rejected

### 5. Run Test Upload

**Small Batch Test**

* Extract 5-10 representative orders from your full file
* Include orders with different attribution methods (Event ID, PID/AID)
* Include orders with and without item-level details
* Upload test file using your chosen method

**Expected Results**

* Receipt confirmation email arrives within minutes
* Processing results email arrives within 1-2 hours

***

## After Upload: Post-Validation Steps

### 1. Review Processing Notifications

**Check Both Emails**

* **Email 1 - Receipt Confirmation**: Verifies file received
* **Email 2 - Processing Results**: Shows success/failure status

**Interpret Results**

* ✅ **Success**: All orders imported (record count matches your file)
* ⚠️ **Partial Failure**: Some orders rejected (download error report)
* ❌ **Failure**: No orders processed (check file format and required fields)

### 2. Validate Imported Data

**Record Count Verification**

* Compare processed order count against your CSV row count (minus header)
* Formula: `CSV rows - 1 = Processed orders`

**Sample Order Spot Check**

* Select 3-5 orders from your file
* Navigate to **Account → Reports → Transaction Details**
* Verify these orders appear with correct:
  * Order ID
  * Order amount
  * Event date
  * Publisher attribution

**Commission Calculation Check**

* Choose orders with different products or commission structures
* Confirm calculated commissions match your program rules
* Check item-level commissions if using product-specific rates

### 3. Address Errors and Rejections

**Download Error Report** (If Applicable)

* Access error report from processing results email attachment
* Error report is delivered as a `.txt` file (comma-separated format)
* Open with text editor or import into spreadsheet software

**Understanding the Error Report Format**

The error report contains four columns:

| Column        | Description                                                | Example                                                                       |
| ------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Row Number    | Line number from your original CSV file (excluding header) | `1`                                                                           |
| Order ID      | The Order ID that failed processing                        | `123456`                                                                      |
| Error Code    | System code identifying the error type                     | `DuplicateOrderID`                                                            |
| Error Message | Human-readable explanation of the error                    | `The Enterprise ID + Order ID + Action ID is a duplicate of a previous order` |

**Example Error Report:**

```
Row Number,Order ID,Error Code,Error Message
1,123456,DuplicateOrderID,Duplicate Order ID,The Enterprise ID + Order ID + Action ID is a duplicate of a previous order
```

**How to Read the Report:**

1. **Row Number** tells you which line in your original upload file failed
2. **Order ID** helps you identify the specific transaction in your system
3. **Error Code** categorizes the problem (use the table below for solutions)
4. **Error Message** provides detailed explanation of what went wrong

**Common Error Codes and Solutions**

| Error Code                     | Error Message                                          | What It Means                                                              | How to Fix                                                                                                               |
| ------------------------------ | ------------------------------------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `DuplicateOrderID`             | Enterprise ID + Order ID + Action ID is a duplicate    | This exact order was already submitted                                     | Verify order is truly new. If not, remove order - already processed                                                      |
| `Invalid Event Time`           | Invalid Date Field type for column eventTime           | Date format doesn't match required ISO 8601 format                         | Convert date to format: `YYYY-MM-DDTHH:MM:SS.S-TZ` (e.g., `2021-05-12T03:04:05.6-07:00`)                                 |
| `NoCorrelatedEvents`           | No publisher information found                         | Missing or invalid Event ID, PID, or AID                                   | Add valid CJ Event ID, or include both Publisher ID and Ad ID                                                            |
| `NoProgramTerms`               | This publisher is not joined to the Advertiser program | Publisher hasn't enrolled in your affiliate program                        | Contact publisher to join your program, or remove order from file                                                        |
| `NoActionTerms`                | Publisher joined to program but not to Action ID terms | Publisher enrolled in program but not approved for this specific Action ID | Verify Action ID is correct; contact publisher to join Action ID terms, or use different Action ID                       |
| `EventNotWithinReferralPeriod` | Order not completed within the referral period         | Too much time elapsed between click and purchase                           | Verify order date is correct; check your program's referral period settings; order cannot be processed if outside window |
| `NoItems`                      | Items value missing or includes invalid item value     | Item-level data format is incorrect or empty                               | Check items syntax: `sku;unitPrice;quantity[;discount]`; verify no empty items field if using item-level tracking        |

**Additional Format Errors**

* **Missing required field**: Empty cell in required column → Fill in missing data and re-upload
* **Invalid currency code**: Non-ISO currency code → Use 3-letter ISO 4217 code (USD, EUR, GBP)
* **Future date**: `eventTime` is after today → Correct date to past timestamp
* **Product limit exceeded**: More than 100 items → Split order or reduce item count

**Re-Upload Rejected Orders**

* Create new CSV with only rejected orders
* Apply corrections based on error codes
* Re-validate using pre-upload checklist
* Upload corrected file

***