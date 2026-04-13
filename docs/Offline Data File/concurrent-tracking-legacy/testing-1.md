---
title: Testing
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

Before submitting concluded action data to CJ, validate your file structure and content locally. This page covers how to check your file for common errors, how to interpret the Receipt and Results emails CJ sends after each submission, and how to resolve the most frequent rejection reasons specific to the concluded action file type.

***

<PreflightNote
  items={[
  "You have completed all steps on the Implementation page. Both your initiated and concluded actions are configured in CJ Account Manager.",
  "You have your Subscription ID (SUBID) from CJ for the concluded action transfer.",
  "You have at least one test OID from a real initiated action transaction to use in your test file. The OID must match exactly what was submitted with the original transaction.",
  "If you plan to use PROCESSTYPE=CUSTOMIZED, confirm with your CJ account representative that the header parameter and corresponding body fields are correctly configured for your program.",
  "You have access to a plain text editor (not Excel) to inspect the raw file content before submission."
]}
/>

***

## Step 1: Validate Your File Structure

Open your file in a plain text editor before submitting. Check each of the following:

**Header validation**

Confirm your header contains the required `CID` and `SUBID` fields. For delimited formats, header field names must be prefixed with `&` (for example, `&CID=936`). Verify that:

* The CID matches your advertiser account number.
* The SUBID matches the Subscription ID provided by CJ for this concluded action subscription.
* If you specified a DATEFMT, every event_date value in the body uses that exact format.
* If you specified an ENCODING other than the default (CP1252), the `&ENCODING=` field is present in the header.
* If you are submitting new amounts or using an audit period other than 90 days, `&PROCESSTYPE=CUSTOMIZED` is present in the header.

**Body record validation**

For each record, confirm:

* The OID is present, is 96 characters or fewer, contains only alphanumeric characters (special characters URL-encoded), and does not contain any personally identifiable information such as an email address.
* The OID exactly matches the Order ID recorded for the original initiated action, including case.
* The `orig_action_id` matches an active initiated action in your CJ Account Manager.
* The `new_action_id` matches the concluded action configured in your CJ Account Manager.
* The `event_date` conforms to the format defined in DATEFMT, or the US default (MM/DD/YYYY HH12:MI PM) if no DATEFMT is set. Future dates will be rejected.
* If PROCESSTYPE=CUSTOMIZED is in the header, the `audit_period` and `amount` values are present in the record or have empty placeholders in the correct field positions.
* If you are providing a value for AID or PID but not SID, empty placeholders are in place for the fields you are skipping.

**Delimiter and encoding validation**

* Confirm that no field value contains the file delimiter character (commas in CSV, tabs in tab-delimited, pipes in pipe-delimited).
* For CSV files, verify that values containing commas are enclosed in double quotes.
* For CSV files exported from Excel, open the file in a text editor and confirm that no trailing commas appear at the end of header lines. Remove them manually if present.
* Confirm that no line ends in trailing whitespace.

***

## Step 2: Test with a Small File First

Before submitting a full production batch, build a minimal test file with two to three records representing your most common scenarios. A useful test set includes: one record with only the required fields, and one record with all optional fields populated (audit_period, amount, AID, PID, SID).

Use OIDs from real initiated action transactions if available. Use unique OID values for test records. Because each OID can only be concluded once, any test OID that processes successfully will be permanently closed. Use a clearly identifiable test prefix (for example, `TEST-SiGnup-001`) or coordinate with your CJ account representative to have test transactions voided after validation.

If you are using PROCESSTYPE=CUSTOMIZED, include at least one test record that exercises the custom audit period and amount fields to confirm they parse and post correctly.

***

## Step 3: Submit Your File and Confirm Receipt

Transfer your file to CJ using the delivery method specified in your data transfer subscription. After the file is received, CJ sends a **Receipt email** to the email address associated with your advertiser account.

The Receipt email confirms that the file was accepted for queuing and processing. It does not mean the records have been validated or posted. If you do not receive a Receipt email within a reasonable period:

* Open your file in a text editor and check for trailing commas at the end of header lines (common in CSV files exported from Excel).
* Confirm the file was delivered to the correct location specified in your subscription.
* Confirm the SUBID in the file header matches the concluded action subscription, not the initiated action subscription.
* Contact your CJ account representative if the issue persists.

***

## Step 4: Review the Results Email

After processing completes, CJ sends a **Results email** summarizing the outcome of each record. Review this email to identify rejected records and the reason for each rejection.

Common rejection reasons for concluded action data files and how to resolve them:

**OID not found**
CJ could not find an original initiated action with a matching OID within the audit period. Verify that the OID in your record exactly matches the OID submitted with the original transaction, including case. Also confirm the original action was actually processed and credited by CJ before the concluding action was submitted.

**OID already concluded**
A concluding action against this OID has already been submitted and processed. Each OID can only be concluded once. If the previous submission was submitted in error, contact your CJ account representative to investigate before attempting to resubmit.

**Audit period exceeded**
The event_date in the record is more than the allowed number of days after the original action. If your program requires an audit period longer than 90 days, confirm that PROCESSTYPE=CUSTOMIZED is in the header and that the audit_period value in the body record is set correctly. Verify that the program terms in CJ Account Manager reflect the intended audit period.

**Invalid orig_action_id**
The `orig_action_id` value does not match an active initiated action in your account. Confirm the Action ID against your configured actions in CJ Account Manager under Program Terms.

**Invalid new_action_id**
The `new_action_id` value does not match an active concluded action in your account. Confirm the Action ID with your CJ account representative.

**Date format mismatch**
The event_date value in the record does not match the format specified in DATEFMT, or no DATEFMT was specified and the date is not in the US default format (MM/DD/YYYY HH12:MI PM). Correct the date format in the record or add the appropriate DATEFMT field to your header.

**Future date**
The event_date is in the future. CJ does not accept future-dated concluding actions. Correct the date to the actual event date and resubmit.

**Missing PROCESSTYPE in header**
A record contains an amount or custom audit period value but the header does not include `&PROCESSTYPE=CUSTOMIZED`. Add the header field and resubmit the full file.

**OID contains PII**
The OID field contains an email address or other personally identifiable information. Replace the OID with an alphanumeric transaction identifier and resubmit.

**Encoding error**
A character in the file falls outside the encoding specified in the header. Re-export the file with the correct encoding or remove the unsupported characters. Verify that the ENCODING header field matches the actual encoding of the file.

***

## Step 5: Confirm Concluded Transactions Appear in CJ Account Manager

After the Results email confirms your records processed successfully, log in to CJ Account Manager and verify that the concluded transactions appear in your transaction reports. Confirm that:

* Each concluded transaction is linked to the correct original action and publisher.
* The commission amount reflects the program terms for the concluded action (or the submitted amount if PROCESSTYPE=CUSTOMIZED was used).
* The event date and OID are recorded accurately.

If a successfully processed record does not appear in your reports within the expected timeframe, contact your CJ account representative with the OID and the file submission date for investigation.

***
