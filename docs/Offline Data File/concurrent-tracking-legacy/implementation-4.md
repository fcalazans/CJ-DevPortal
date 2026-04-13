---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

This page walks through every step required to configure your 2-action program and submit a Concluded Action Data file to CJ. Complete each step in order before moving to the next.

***

<PreflightNote
  items={[
  "You have read the Overview page and understand how the initiated and concluded action sequence works.",
  "Your advertiser account is active in CJ Account Manager.",
  "Your initiated action (lead or sale) is already configured and receiving transactions before you set up the concluded action.",
  "You have obtained your Subscription ID (SUBID) from CJ for the concluded action transfer. This value is required in every file header.",
  "You are not using item-based commission program terms. This transfer type does not support item-level data.",
  "You have determined your audit period. If transactions may conclude more than 90 days after the original action, coordinate with your CJ account representative before building files."
]}
/>

***

## Step 1: Configure Your Initiated Action in CJ Account Manager

The concluded action program requires an initiated action to exist before the concluded action can be set up. The initiated action is the original online event that CJ tracks and attributes to a publisher at the time of occurrence. This is typically a booking confirmation, a lead form submission, or a trial sign-up.

Log in to CJ Account Manager and navigate to Program Terms. Confirm that your initiated action is active and receiving transactions. Record its Action ID. You will reference this value as `orig_action_id` in every record of your concluded action data file.

***

## Step 2: Configure Your Concluded Action in CJ Account Manager

Work with your CJ account representative to set up the concluded action in CJ Account Manager. During setup, you will configure:

* **Concluded action type and commission:** The action ID and commission structure that applies when the concluding event occurs.
* **Audit period:** The number of days following the original action during which a concluding action qualifies for commission. The default is 90 days. If your program requires a longer or shorter window, specify this during setup.
* **Amount handling:** Whether the commission is based on the original transaction amount or a new amount submitted in the concluding data file. If you plan to submit a new amount, you must include `processtype=customized` in your file header.

Record the concluded Action ID assigned by CJ. You will use this as the `new_action_id` field in every body record.

***

## Step 3: Obtain Your Subscription ID

CJ will provision a data transfer subscription for your concluded action program. Contact your CJ account representative to request this if it has not already been set up. CJ will provide a numeric Subscription ID (SUBID) that must appear in the header of every file you submit.

***

## Step 4: Build Your Data File Header

Every concluded action data file begins with a header section that identifies your account and configures how CJ should interpret the file. The header must appear once per file, before any body records.

<ExpandableParamTable
  params={[
  {
    "name": "cid",
    "label": "CID",
    "type": "Numeric",
    "required": "Required",
    "description": "Your advertiser account number. This value must match the CID values in your file body.",
    "example": "2532539845",
    "allowedValues": "Numeric, up to 15 characters"
  },
  {
    "name": "subid",
    "label": "SUBID",
    "type": "Numeric",
    "required": "Required",
    "description": "The Subscription ID for this data transfer, provided by CJ when your concluded action subscription is created.",
    "example": "123",
    "allowedValues": "Numeric"
  },
  {
    "name": "datefmt",
    "label": "DATEFMT",
    "type": "String",
    "required": "Optional",
    "description": "The date format used for all event date values in the file body. Required only if you are not using the US default format. The default US format is MM/DD/YYYY HH12:MI PM. Use the format placeholders listed below to construct your format string. Future dates are not accepted.",
    "example": "DD-MON-YYYY HH24:MI",
    "allowedValues": "Constructed from: YYYY (4-digit year), YY (2-digit year), MM (2-digit month), DD (2-digit day), MON (3-letter month abbreviation), MONTH (full month name), HH24 (24-hour), HH12 (12-hour, requires AM/PM)"
  },
  {
    "name": "encoding",
    "label": "ENCODING",
    "type": "String",
    "required": "Conditional",
    "description": "The character encoding of your file. Required only when using a non-default encoding. The default encoding is CP1252 (Microsoft Codepage 1252). Include this field in the header for delimited formats when using a non-default character set.",
    "example": "UTF-8",
    "allowedValues": "CP1252 (default), UTF-8, ISO-8859-1, ISO-8859-15, US-ASCII"
  },
  {
    "name": "processtype",
    "label": "PROCESSTYPE",
    "type": "String",
    "required": "Conditional",
    "description": "Required when either: (1) the original action occurred more than 90 days ago and you need a custom audit period, or (2) you are submitting a new sale amount in the body that differs from the original transaction amount. When this field is present in the header, you must provide corresponding audit_period and amount values in the body records.",
    "example": "CUSTOMIZED",
    "allowedValues": "CUSTOMIZED (the only accepted value)"
  }
]}
/>

***

## Step 5: Build Your Data File Body

Each line in the body section represents one concluding action. Body fields must appear in every record and must follow the order defined in the table below. Include an empty placeholder for optional fields with no value when subsequent fields in the record do carry values.

<PreflightNote
  items={[
  "Each OID can only be concluded one time. A second concluding submission against the same OID will be rejected.",
  "The OID must match the Order ID recorded for the original (initiated) action exactly, including case.",
  "OID values must not contain personally identifiable information such as email addresses. Use only alphanumeric characters and URL-encode any special characters.",
  "OID values are truncated after 96 characters.",
  "If you include PROCESSTYPE=CUSTOMIZED in your header, you must provide the audit_period and amount values in the body.",
  "If you provide a value for AID or PID but not SID, include an empty placeholder for the fields you are skipping.",
  "Do not include characters that break your chosen file format (commas in CSV, tabs in tab-delimited, pipes in pipe-delimited)."
]}
/>

<ExpandableParamTable
  params={[
  {
    "name": "oid",
    "label": "OID",
    "type": "String",
    "required": "Required",
    "description": "The advertiser-supplied Order ID of the original (initiated) action that this concluding action references. CJ uses this value to match the concluding action to the correct publisher credit. The OID must be an exact match to the OID submitted with the original action. Each OID can only be concluded once. Must not contain personally identifiable information.",
    "example": "SiGnup145693",
    "allowedValues": "Alphanumeric string, up to 96 characters. Special characters must be URL-encoded."
  },
  {
    "name": "orig_action_id",
    "label": "ORIG_ACTION_ID",
    "type": "String",
    "required": "Required",
    "description": "The CJ-assigned Action ID for the original (initiated) action, such as the lead or booking action that was credited to the publisher at the time of the original transaction.",
    "example": "563423",
    "allowedValues": "String, up to 10 characters"
  },
  {
    "name": "new_action_id",
    "label": "NEW_ACTION_ID",
    "type": "String",
    "required": "Required",
    "description": "The CJ-assigned Action ID for the concluded action. This is the new action type that generates the commission transaction when the concluding event is confirmed.",
    "example": "582347",
    "allowedValues": "String, up to 10 characters"
  },
  {
    "name": "event_date",
    "label": "EVENT_DATE",
    "type": "Date/Time String",
    "required": "Required",
    "description": "The date and time the concluding action occurred. This value is used to protect against duplicate submissions and other processing issues. Must conform to the format specified in DATEFMT, or the US default (MM/DD/YYYY HH12:MI PM) if no DATEFMT is set. Future dates are not accepted. If a date other than the actual concluding date is required, contact your CJ Client Integration Engineer before submitting.",
    "example": "11/13/2003 04:17 PM",
    "allowedValues": "Must match DATEFMT format. Future dates are rejected."
  },
  {
    "name": "audit_period",
    "label": "AUDIT_PERIOD",
    "type": "Integer",
    "required": "Optional",
    "description": "The number of days following the original action during which a concluding action qualifies for commission. The default is 90 days. Include this field when PROCESSTYPE=CUSTOMIZED is in your header. If you are not providing a value but are providing a value for AMOUNT, AID, PID, or SID in the same record, include an empty placeholder in this field position.",
    "example": "90",
    "allowedValues": "Integer. Any positive whole number of days. Must be included when PROCESSTYPE=CUSTOMIZED is in the header."
  },
  {
    "name": "amount",
    "label": "AMOUNT",
    "type": "Decimal",
    "required": "Optional",
    "description": "The final transaction amount associated with the concluding action in your account functional currency. Use this field to submit an amount that differs from the original booking amount, for example when a customer modifies a travel reservation after booking. Requires PROCESSTYPE=CUSTOMIZED in the header. If you are not providing a value but are providing a value for AID, PID, or SID in the same record, include an empty placeholder in this field position.",
    "example": "18.99",
    "allowedValues": "Numeric with decimal point. No currency symbols or commas. Defaults to account functional currency if no currency override is specified."
  },
  {
    "name": "aid",
    "label": "AID",
    "type": "Numeric",
    "required": "Optional",
    "description": "The Link/Ad ID associated with the concluding action. If you are not providing a value but are providing a value for PID or SID in the same record, include an empty placeholder in this field position.",
    "example": "9876543",
    "allowedValues": "Numeric"
  },
  {
    "name": "pid",
    "label": "PID",
    "type": "Numeric",
    "required": "Optional",
    "description": "The publisher website ID associated with the concluding action. If you are not providing a value but are providing a value for SID in the same record, include an empty placeholder in this field position.",
    "example": "1122567",
    "allowedValues": "Numeric"
  },
  {
    "name": "sid",
    "label": "SID",
    "type": "String",
    "required": "Optional",
    "description": "The publisher Shopper ID associated with the concluding action.",
    "example": "Shopper827374y5",
    "allowedValues": "Alphanumeric string"
  }
]}
/>

***

## Step 6: Format and Structure Your File

### Delimited Formats (CSV, Tab, Pipe)

All three delimited formats share the same structural rules:

* Each concluding action must appear on a single line. Line breaks within a record are not permitted.
* No control characters (including tabs in non-tab-delimited files) or extra spaces may appear in field values.
* Header and body lines must not end in trailing whitespace, commas, pipes, or tabs. This is a common issue when exporting from Excel.

**CSV-specific rules:**

* If a comma appears within a field value, enclose the entire value in double quotes: `"z9320-sale,discount"`.
* If a value contains double quotes, enclose the entire value in double quotes and escape each internal quote by doubling it: `"big ""black"" dog"`.
* If you export from Excel, open the resulting CSV in a text editor and remove any trailing commas Excel adds to the header row before submitting. Files with malformed headers will not generate a Receipt email from CJ.

**CSV file example (with PROCESSTYPE=CUSTOMIZED and optional fields)**

The following example uses a customized audit period and includes optional AID and PID values on one record. Empty placeholders are used to maintain column positions.

```
&CID=936
&SUBID=123
&DATEFMT=MM/DD/YYYY HH12:MI PM
&PROCESSTYPE=CUSTOMIZED
O-1965,123456,789000,12/01/2014 07:35 AM,30,25.00
O-1970,123456,789000,12/01/2014 07:45 AM,30,10.00,1123999,56892
O-1973,123456,789000,12/01/2014 08:05 PM,30,50.00,3990077,45671,Affiliate-A
```

**Record breakdown for the example above:**

* Record 1 (`O-1965`): OID, orig_action_id, new_action_id, event_date, audit_period (30 days), amount (25.00). No AID, PID, or SID.
* Record 2 (`O-1970`): Same structure, with AID (1123999) and PID (56892) included.
* Record 3 (`O-1973`): Same structure, with AID, PID, and SID (Affiliate-A) included.

***

## Step 7: Submit Your File to CJ

Transfer your file to CJ according to the delivery method and schedule defined in your data transfer subscription. After CJ receives your file, you will receive a Receipt email confirming the file was accepted for processing. After processing completes, you will receive a Results email detailing the outcome of each record.

See the Testing page for guidance on interpreting these emails and resolving errors.

***
