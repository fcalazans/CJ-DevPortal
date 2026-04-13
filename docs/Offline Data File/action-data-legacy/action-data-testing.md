---
title: Testing
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

Before submitting production action data to CJ, validate your file structure and content locally. This page covers how to check your file for common errors, how to interpret the Receipt and Results emails CJ sends after each submission, and how to resolve the most frequent rejection reasons.

***

<PreflightNote
  items={[
  "You have completed all steps on the Implementation page, including obtaining your Subscription ID (SUBID) from CJ.",
  "Your system is capturing and storing AID, PID, and SID from click-through URLs and associating them with completed transactions.",
  "You have at least one complete test transaction with a known AID, PID, and OID value to use in your test file.",
  "You have access to a text editor that displays raw characters (not Excel) to inspect your file before submission."
]}
/>

***

## Step 1: Validate Your File Structure

Open your file in a plain text editor before submitting. Check each of the following:

**Header validation**

Confirm that your header contains at a minimum the required `CID` and `SUBID` fields. For delimited formats, header field names must be prefixed with `&` (for example, `&CID=936`). For XML, header fields appear inside `<header>` tags. Verify that:

* The CID in the header matches your advertiser account number and matches the CID field in every body record.
* The SUBID matches the Subscription ID provided by CJ.
* If you specified a DATEFMT, all date values in the body use that exact format.
* If you specified an ENCODING, the header field is present and spelled correctly. Non-default encodings (anything other than CP1252) require this field for delimited files.

**Body record validation**

For each record in the file body, confirm:

* All required fields are present in the correct column order, including empty placeholder positions for optional fields with no value.
* The AID value is a valid link ID from your CJ account. Bonus records must use an empty placeholder for AID.
* The OID contains only alphanumeric characters. Special characters must be URL-encoded. The OID must not contain email addresses or other personally identifiable information.
* Date values match the format defined in DATEFMT (or the default US format if DATEFMT is not set). Future dates will be rejected.
* Amount values contain only numbers and a decimal point. No currency symbols, commas, or spaces.
* For item-based records, verify the format `ItemID;UnitAmount;Quantity` and that multiple items are separated by double semicolons.
* SID values do not appear in bonus transaction records.

**Delimiter and encoding validation**

* Confirm that no field value contains the file delimiter character (commas in CSV, tabs in tab-delimited, pipes in pipe-delimited).
* For CSV files, verify that values containing commas are enclosed in double quotes.
* For CSV files exported from Excel, open the file in a text editor and confirm that no trailing commas appear at the end of header lines. Remove them manually if present.
* Confirm that no line ends in trailing whitespace.
* For XML files, verify that reserved characters (`<`, `>`, `&`, `'`, `"`) are replaced with their XML entity equivalents.

***

## Step 2: Test with a Small File First

Before submitting a full production batch, construct a minimal test file containing two to four records that represent your most common transaction types: a standard sale, a lead with no SID, and optionally a bonus or item-based transaction.

Use real AID and PID values from actual publisher clicks if available. If you are testing before going live, ask your CJ account representative whether a sandbox or staging environment is available for your subscription.

Use unique OID values for test records. Because CJ rejects any OID that posted within the last 120 days as a duplicate, test OIDs that are submitted and processed will block resubmission with the same OID for 120 days. Use a clearly identified test prefix (for example, `TEST-order-001`) that you can filter out during duplicate checking, or coordinate with CJ to have test transactions voided.

***

## Step 3: Submit Your File and Confirm Receipt

Transfer your file to CJ using the delivery method specified in your data transfer subscription. After the file is received, CJ sends a **Receipt email** to the email address associated with your advertiser account.

The Receipt email confirms that CJ accepted the file for queuing and processing. It does not mean the records have been validated or posted. If you do not receive a Receipt email within a reasonable period:

* Open your file in a text editor and check for trailing commas at the end of header lines (common in CSV files exported from Excel). A file with malformed headers will not generate a Receipt email.
* Confirm the file was delivered to the correct location specified in your subscription.
* Confirm the SUBID in your file header is correct.
* Contact your CJ account representative if the issue persists.

***

## Step 4: Review the Results Email

After processing completes, CJ sends a **Results email** summarizing the outcome of each record in the file. Review this email to identify any records that were rejected and the reason for each rejection.

Common rejection reasons and how to resolve them:

**Duplicate OID**
The same OID was submitted and processed within the last 120 days. Do not resubmit the record. If the transaction is legitimate and you believe the original posting was in error, contact CJ to investigate before submitting a corrected record.

**Invalid AID**
The AID value does not match an active link in your CJ account, or the field was left empty on a non-bonus record. Verify the AID against your active links in CJ Account Manager and resubmit.

**Invalid Action Type**
The TYPE field value does not correspond to an active action ID in your account. Confirm the action ID in CJ Account Manager under Program Terms.

**Date format mismatch**
The date value in the record does not match the format specified in DATEFMT, or no DATEFMT was specified and the date is not in the US default format (MM/DD/YYYY HH12:MI PM). Correct the date format in the record or add the appropriate DATEFMT to your header.

**Future date**
The event date in the record is in the future. CJ does not accept future-dated transactions. Correct the date to the actual transaction date and resubmit.

**Encoding error**
A character in the file falls outside the specified encoding. If you specified `UTF-8` but the file contains characters outside the UTF-8 range, re-export the file with the correct encoding or remove the unsupported characters. Verify that the ENCODING header field matches the actual file encoding.

**SID in bonus record**
A SID value was included in a record with a BONUS type. Remove the SID value from all bonus records and resubmit.

**Malformed item data**
An item-based record has an incorrect item format. Confirm the structure is `ItemID;UnitAmount;Quantity` and that multiple items are separated by `;;`. Verify that item IDs do not contain semicolons and are 100 characters or fewer.

**OID contains PII**
The OID field contains an email address or other personally identifiable information. Replace the OID with an alphanumeric transaction identifier that does not include personal information.

***

## Step 5: Confirm Actions Appear in CJ Account Manager

After the Results email confirms your records processed successfully, log in to CJ Account Manager and verify that the actions appear in your transaction reports. Confirm that:

* The publisher (PID) credited matches the publisher that referred the original click.
* The action type and commission amount match your Program Terms.
* The OID and action date are recorded accurately.

If a successfully processed record does not appear in your reports within the expected timeframe, contact your CJ account representative with the OID and the file submission date for investigation.

***
