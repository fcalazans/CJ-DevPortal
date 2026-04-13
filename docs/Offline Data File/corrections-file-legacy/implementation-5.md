---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

This page covers how to build and submit a correction data file to CJ. Follow each step in order.

***

<PreflightNote
  items={[
  "You have read the Overview page and understand the three correction types (full, partial item-based, partial non-item-based).",
  "Your advertiser account is active and you have an existing data transfer subscription for corrections. Contact your CJ account representative to obtain your Subscription ID (SUBID) if you do not have one.",
  "You have the CJ Transaction ID (TID) or advertiser Order ID (OID) for each transaction you intend to correct. Either value can be used to identify a transaction, but at least one must be present per record.",
  "For partial corrections, if you need to correct the same transaction more than once, you must assign a unique Correction ID (ID field) to each submission. Without a unique ID, only one partial correction per transaction is permitted.",
  "Do not include characters that break your chosen file format (commas in CSV, tabs in tab-delimited, pipes in any format)."
]}
/>

***

## Step 1: Identify Your Correction Type

Before building your file, determine which correction type applies to each transaction. Your correction type affects which body fields are required and how the record must be structured.

* Use a **full correction** when the entire transaction should be reversed (complete return, cancellation, duplicate, or invalid credit card).
* Use a **partial item-based correction** when correcting the quantity or price of specific SKUs within an item-based order.
* Use a **partial non-item-based correction** when reducing the total amount of a standard (non-item-based) order without SKU-level detail.

A single file can contain a mix of all three correction types.

***

## Step 2: Obtain Your Subscription ID

Your data transfer subscription for corrections is separate from any action data subscription you may already have. Contact your CJ account representative if you have not yet set one up. CJ will provide a numeric Subscription ID (SUBID) that must appear in the header of every file you submit.

***

## Step 3: Build Your Data File Header

Every correction data file begins with a header that identifies your account. The header must appear once per file, before any correction records.

<ExpandableParamTable
  params={[
  {
    "name": "cid",
    "label": "CID",
    "type": "Numeric",
    "required": "Required",
    "description": "Your advertiser account number with CJ.",
    "example": "2539845",
    "allowedValues": "Numeric"
  },
  {
    "name": "subid",
    "label": "SUBID",
    "type": "Numeric",
    "required": "Required",
    "description": "Your subscription ID for correction data transfers, provided by CJ.",
    "example": "143",
    "allowedValues": "Numeric"
  },
  {
    "name": "encoding",
    "label": "ENCODING",
    "type": "String",
    "required": "Conditional",
    "description": "The character encoding of your file. Required only when using a non-default encoding. The default is CP1252 (Microsoft Codepage 1252). For delimited formats, include this field in the header when using a non-default character set.",
    "example": "UTF-8",
    "allowedValues": "CP1252 (default), UTF-8, ISO-8859-1, ISO-8859-15, US-ASCII"
  }
]}
/>

***

## Step 4: Build Your Correction Records

The body field structure differs depending on whether you are submitting item-based or non-item-based corrections. Both types share the `reason`, `tid`, and `oid` fields, and both support the optional `id` field for multiple corrections against the same transaction.

### Required field order

For all correction types, fields must appear in the following column order. Include an empty placeholder for any optional field that is not used when subsequent fields in the record carry values.

* **Full corrections:** `reason`, `tid`, `oid`
* **Item-based partial corrections:** `reason`, `tid`, `oid`, `item`
* **Non-item-based partial corrections:** `reason`, `tid`, `oid`, `amount`
* **All record types:** optionally append `id` as the final field

### Shared fields (all correction types)

<ExpandableParamTable
  params={[
  {
    "name": "reason",
    "label": "REASON",
    "type": "String",
    "required": "Required",
    "description": "The reason for the correction. Values are case-sensitive. Accepted values are: CC (invalid credit card), UQL (unqualified lead), CSSO (cannot ship / sold out), DUPO (duplicate order), RETRN (returned merchandise), OTHER (none of the above).",
    "example": "CC",
    "allowedValues": "CC, UQL, CSSO, DUPO, RETRN, OTHER (case-sensitive)"
  },
  {
    "name": "tid",
    "label": "TID",
    "type": "Numeric",
    "required": "Conditional",
    "description": "The unique Transaction ID that CJ assigns to each posted transaction. This value appears in the commission report in CJ Account Manager. Either TID or OID must be present. Include an empty placeholder if this field is omitted.",
    "example": "36841",
    "allowedValues": "Numeric. Placeholder required if omitted when OID is provided."
  },
  {
    "name": "oid",
    "label": "OID",
    "type": "Alphanumeric String",
    "required": "Conditional",
    "description": "The advertiser-supplied Order ID for the original transaction. Either OID or TID must be present. Must not contain personally identifiable information. Use only alphanumeric characters and URL-encode any special characters.",
    "example": "OtZ12fgRg5",
    "allowedValues": "Alphanumeric. Special characters must be URL-encoded. No PII."
  },
  {
    "name": "id",
    "label": "ID",
    "type": "String",
    "required": "Optional",
    "description": "A unique identifier for this specific correction record. Required when submitting more than one partial correction against the same transaction. Without a unique ID, only one partial correction per transaction is accepted. Each subsequent correction against the same transaction must use a new, unique ID value. Format: the literal prefix ID followed by a numeric string. Maximum length is 12 characters total.",
    "example": "ID837423423",
    "allowedValues": "Format: ID followed by numeric characters. Max 12 characters total (e.g., ID000000001)."
  }
]}
/>

### Item-based correction fields

These fields apply to partial corrections on item-based orders. Use `item (quantity)` to correct by number of units, or `item (amount)` to correct by a price value. Only one variant of the item field is used per record.

<ExpandableParamTable
  params={[
  {
    "name": "item_qty",
    "label": "ITEM (Quantity)",
    "type": "Structured String",
    "required": "Required if ITEM (Amount) is not used",
    "description": "Corrects the quantity of specific items in an item-based order. Format: SKU followed by a semicolon, then the quantity to correct. To correct multiple items in the same record, separate each item block with double semicolons. The quantity reduces the current quantity on the transaction: if the current quantity is 5 and you submit a correction of 2, the resulting quantity is 3. Positive and negative quantities produce the same result.",
    "example": "Single item: SKU1;2 | Multiple items: SKU1;2;;SKU2;1",
    "allowedValues": "Format: ItemID;Quantity. Double semicolons separate multiple items. Quantity may be positive or negative."
  },
  {
    "name": "item_amt",
    "label": "ITEM (Amount)",
    "type": "Structured String",
    "required": "Required if ITEM (Quantity) is not used",
    "description": "Corrects the unit price of specific items in an item-based order. Format: SKU followed by a colon, then the amount to deduct from the current gross amount for that item. To correct multiple items in the same record, separate each item block with double semicolons. For example, SKU1:12.55 reduces the gross amount associated with SKU1 by 12.55 in the account functional currency.",
    "example": "Single item: SKU1:12.55 | Multiple items: SKU1:12.55;;SKU2:8.99",
    "allowedValues": "Format: ItemID:Amount. Double semicolons separate multiple items. Amount is a decimal value in account functional currency."
  },
  {
    "name": "amount_whole_order",
    "label": "AMOUNT (Whole Order Adjustment)",
    "type": "Decimal",
    "required": "Optional",
    "description": "An order-level adjustment applied in addition to item-level corrections. The amount is distributed across all items in the order based on price. This field is only applicable to item-based correction records and is appended after the item field. Do not include this field if no whole order adjustment is needed.",
    "example": "100.99",
    "allowedValues": "Decimal value in account functional currency."
  }
]}
/>

### Non-item-based correction field

<ExpandableParamTable
  params={[
  {
    "name": "amount",
    "label": "AMOUNT",
    "type": "Decimal",
    "required": "Required for partial corrections",
    "description": "The portion of the original order total to correct. Use this field to reduce the commissioned amount by a specific value, for example to account for a partial refund or discount adjustment. This field applies to non-item-based partial corrections only. For full corrections, omit this field (or include an empty placeholder if the ID field follows).",
    "example": "100.99",
    "allowedValues": "Decimal value in account functional currency."
  }
]}
/>

***

## Step 5: Format and Structure Your File

### Header format for delimited files

For all delimited formats, header field names must be prefixed with `&`:

```
&CID=2539845
&SUBID=143
```

### Sample correction records

The following examples show the correct record format for each correction type in CSV. The same field order applies to tab-delimited and pipe-delimited formats.

**Non-item-based full corrections**

| Example                 | Description                                                |
| ----------------------- | ---------------------------------------------------------- |
| `CC,136841,OTZ1641541E` | Full correction with reason, TID, and OID                  |
| `CC,136841,`            | Full correction with reason and TID only (OID placeholder) |
| `CC,,OTZ1641541E`       | Full correction with reason and OID only (TID placeholder) |

**Non-item-based partial corrections**

| Example                                    | Description                                                |
| ------------------------------------------ | ---------------------------------------------------------- |
| `CC,136841,OTZ1641541E,100.99`             | Partial correction with amount                             |
| `CC,136841,OTZ1641541E,100.99,ID000000001` | Partial correction with unique ID for multiple corrections |

**Item-based full corrections**

| Example                 | Description                                           |
| ----------------------- | ----------------------------------------------------- |
| `CC,136841,OTZ1641541E` | Full correction with reason, TID, and OID             |
| `CC,136841,`            | Full correction with reason and TID (OID placeholder) |
| `CC,,OTZ1641541E`       | Full correction with reason and OID (TID placeholder) |

**Item-based partial corrections**

| Example                                    | Description                                                     |
| ------------------------------------------ | --------------------------------------------------------------- |
| `CC,136841,OTZ1641541E,100.99`             | Partial whole order adjustment                                  |
| `CC,136841,OTZ1641541E,SKU1;2`             | Partial quantity correction for one SKU                         |
| `CC,136841,OTZ1641541E,SKU1;2;;SKU2;1`     | Partial quantity corrections for multiple SKUs                  |
| `CC,136841,OTZ1641541E,SKU1;2,ID000000001` | Partial item correction with unique ID for multiple corrections |
| `CC,136841,OTZ1641541E,SKU1:12.55`         | Partial item amount (price) correction                          |

### CSV-specific rules

* If a comma appears within a field value, enclose the entire value in double quotes: `"z9320-sale,discount"`.
* If a value contains double quotes, enclose the entire value in double quotes and escape each internal quote by doubling it: `"big ""black"" dog"`.
* If you export from Excel, open the resulting file in a text editor and remove any trailing commas Excel adds to the header row. Files with malformed headers will not generate a Receipt email from CJ.

***

## Step 6: Submit Your File to CJ

Transfer your file to CJ using the delivery method and schedule defined in your correction data subscription. After the file is received, CJ sends a Receipt email confirming it was accepted for processing. After processing completes, a Results email details the outcome of each record.

See the Testing page for guidance on interpreting these emails and resolving errors.

***
