---
title: Testing
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

Before submitting correction data to CJ, validate your file structure and content locally. This page covers how to check each correction type for common errors, how to interpret the Receipt and Results emails CJ sends after each submission, and how to resolve the rejection reasons most specific to correction files.

***

<PreflightNote
  items={[
  "You have completed all steps on the Implementation page and have an active correction data subscription with a valid Subscription ID (SUBID).",
  "You have the TID or OID (or both) for each transaction you plan to correct. At least one must be present per record.",
  "If you need to submit more than one partial correction against the same transaction, you have assigned a unique ID value to each correction record.",
  "You have access to a plain text editor (not Excel) to inspect the raw file before submission.",
  "You understand which correction type (full, partial item-based, or partial non-item-based) applies to each record in your test file."
]}
/>

***

## Step 1: Validate Your File Structure

Open your file in a plain text editor before submitting. Check each of the following:

**Header validation**

Confirm your header contains the required `CID` and `SUBID` fields. For all delimited formats, header field names must be prefixed with `&` (for example, `&CID=2539845`). Verify that:

* The CID matches your advertiser account number.
* The SUBID matches the Subscription ID provided by CJ for correction data transfers (not an action data subscription ID).
* If you are using a non-default character encoding, `&ENCODING=` is present in the header and the value matches the actual encoding of the file.

**Body record validation**

For each record, confirm:

* The `reason` code is present, is one of the accepted values (`CC`, `UQL`, `CSSO`, `DUPO`, `RETRN`, `OTHER`), and is entered in the correct case. Reason codes are case-sensitive.
* At least one of `TID` or `OID` is present. If one is omitted, an empty placeholder occupies the correct field position.
* The `OID`, if present, contains only alphanumeric characters, no personally identifiable information, and has special characters URL-encoded.
* The field order is correct for the correction type: `reason`, `tid`, `oid` for full corrections; `reason`, `tid`, `oid`, `item` for item-based partial corrections; `reason`, `tid`, `oid`, `amount` for non-item-based partial corrections.
* For partial corrections, optional fields that are skipped but followed by a field with a value (such as `id`) have an empty placeholder in the correct column position.

**Item-based record validation**

For item-based partial corrections, additionally confirm:

* Quantity corrections use a semicolon between the item ID and the quantity value: `SKU1;2`.
* Amount (price) corrections use a colon between the item ID and the amount value: `SKU1:12.55`.
* Multiple items in the same record are separated by double semicolons: `SKU1;2;;SKU2;1`.
* Do not mix the semicolon and colon variants in the same item field.
* If a whole order adjustment is included alongside item corrections, it appears in the `amount` field after the `item` field.

**ID field validation (multiple partial corrections)**

If you are submitting more than one partial correction against the same transaction, confirm that:

* Each correction record uses a unique `id` value in the format `ID` followed by a numeric string (for example, `ID000000001`, `ID000000002`).
* The total length of the `id` value does not exceed 12 characters.
* A second correction against the same TID or OID that does not carry a unique `id` will be rejected as a duplicate.

**Delimiter and encoding validation**

* Confirm that no field value contains the file delimiter character used (commas in CSV, tabs in tab-delimited).
* Confirm that no field value contains a pipe character ( | ), regardless of the file delimiter type used.
* For CSV files exported from Excel, open the file in a text editor and confirm that no trailing commas appear at the end of header lines. Remove them manually if present.
* Confirm that no line ends in trailing whitespace.

***

## Step 2: Test with a Small File First

Before submitting a full production batch, build a minimal test file with one record of each correction type you plan to use: one full correction, one partial non-item-based correction, and one partial item-based correction if applicable. Use real TID or OID values from transactions that are eligible for correction.

If you are testing the multiple partial correction workflow (using the `id` field), include at least two records against the same transaction with distinct ID values to confirm the system accepts both.

Avoid reusing test records from previous submissions. If a full correction has already been applied to a transaction, a second correction attempt against the same TID or OID will be rejected.

***

## Step 3: Submit Your File and Confirm Receipt

Transfer your file to CJ using the delivery method specified in your correction data subscription. After the file is received, CJ sends a **Receipt email** to the email address associated with your advertiser account.

The Receipt email confirms the file was accepted for queuing. It does not mean the records have been validated or processed. If you do not receive a Receipt email within a reasonable period:

* Open the file in a text editor and check for trailing commas at the end of header lines (common in CSV files exported from Excel). A file with malformed headers will not generate a Receipt email.
* Confirm the file was delivered to the correct location specified in your subscription.
* Confirm the SUBID in the header matches your correction data subscription, not a different subscription.
* Contact your CJ account representative if the issue persists.

***

## Step 4: Review the Results Email

After processing completes, CJ sends a **Results email** summarizing the outcome of each record. Review this email to identify rejected records and the reason for each rejection.

Common rejection reasons for correction data files and how to resolve them:

**Transaction not found**
CJ could not match the TID or OID in the record to an existing transaction in your account. Verify that the TID or OID is correct and that the original transaction was posted to your account. Check whether the OID is an exact match to what was submitted with the original action, including case.

**Transaction already fully corrected**
The transaction identified by this TID or OID has already been fully corrected in a previous submission. A fully corrected transaction cannot be corrected again. If the previous correction was submitted in error, contact your CJ account representative.

**Duplicate partial correction**
A partial correction was submitted against a transaction that was already partially corrected, and no unique `id` value was provided to differentiate the records. To submit multiple partial corrections against the same transaction, each record must include a unique `id` value in the format `ID` followed by a numeric string. Resubmit with unique ID values for each correction attempt.

**Invalid reason code**
The `reason` value does not match one of the accepted codes, or the code was submitted in the wrong case. Accepted values are `CC`, `UQL`, `CSSO`, `DUPO`, `RETRN`, and `OTHER`. Correct the value and resubmit.

**Missing TID and OID**
Both the `tid` and `oid` fields are empty in the record. At least one must be present to identify the transaction. Add the appropriate value and resubmit.

**Malformed item field**
An item-based record has an incorrect item field format. Quantity corrections require a semicolon between the item ID and quantity (`SKU1;2`). Amount corrections require a colon between the item ID and the amount (`SKU1:12.55`). Multiple items must be separated by double semicolons. Verify the format and resubmit.

**Encoding error**
A character in the file falls outside the encoding specified in the header, or a non-default encoding was used but not declared in the header with `&ENCODING=`. Re-export the file with the correct encoding and add the encoding header field if necessary.

**OID contains PII**
The OID field contains an email address or other personally identifiable information. Replace the OID with an alphanumeric transaction identifier that does not include personal data and resubmit.

**Pipe character in field value**
A field value contains a pipe character ( | ). Pipe characters are not supported in any field value regardless of the file format used. Remove or replace the pipe character and resubmit.

***

## Step 5: Confirm Corrections Appear in CJ Account Manager

After the Results email confirms your records processed successfully, log in to CJ Account Manager and verify that the corrections appear in your transaction reports. Confirm that:

* Each corrected transaction shows the expected adjusted commission amount.
* Full corrections show the transaction reversed in its entirety.
* Partial corrections reflect the correct reduced amount or quantity.

If a successfully processed correction does not appear in your reports within the expected timeframe, contact your CJ account representative with the TID or OID and the file submission date for investigation.

***
