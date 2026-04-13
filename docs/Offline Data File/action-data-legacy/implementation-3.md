---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

This page walks through every step required to go from initial system configuration to a successfully submitted action data file. Complete each step in order before moving to the next.

***

<PreflightNote
  items={[
  "You have read the Overview page and understand how CJ tracking parameters (AID, PID, SID) work.",
  "Your advertiser account is active and at least one action (sale or lead) is configured in CJ Account Manager under Program Terms.",
  "You have obtained your Subscription ID (SUBID) from CJ. This value is required in every file header.",
  "You understand your account functional currency. If you plan to submit files in a different currency, confirm the currency code with CJ before building your files."
]}
/>

***

## Step 1: Configure Your System to Capture CJ Parameters

When a user clicks a publisher link and arrives at your site, CJ appends AID, PID, and optionally SID to the landing URL as query string parameters. Your system must read and store these values at the moment of click, then associate them with any subsequent commissionable action that user completes.

Configure every page in your domain to accept these parameters, not only your designated landing pages. This gives publishers flexibility to link directly to product pages, category pages, or any other URL within your domain.

**Minimum requirements for parameter capture:**

Your system must read `AID`, `PID`, and `SID` from the query string on arrival and persist them for the duration of the referral period using a first-party cookie or equivalent session/database storage. If a user arrives without a SID, store an empty value as a placeholder. When a commissionable action occurs, retrieve the stored parameters and include them in your action data file.

***

## Step 2: Configure Your Referral Period and Program Terms

The referral period determines how long after a click a publisher will receive credit for a conversion. Log in to CJ Account Manager and navigate to Program Terms to set the following for each action:

* **Referral period:** The number of days the tracking cookie remains active (1 to 120 days; default is 45).
* **Action referral occurrences:** The number of times you will pay commission to a publisher for repeat conversions from the same cookie within the referral period.

Your back-end must enforce the referral period you configure. If a user arrives via a publisher link and returns to your domain 20 days later through a different URL, your system must still recognize and credit the original referring publisher, provided the referral period has not expired.

***

## Step 3: Obtain Your Subscription ID

Before CJ can accept your data files, a data transfer subscription must be created for your account. Contact your CJ account representative to request a subscription. CJ will provide a numeric Subscription ID (SUBID) that must appear in the header of every file you submit. Without a valid SUBID, CJ will not be able to match your file to your account.

***

## Step 4: Build Your Data File Header

Every data file begins with a header section that identifies your account and configures how CJ should interpret the file. The header precedes all action records and must appear exactly once per file.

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
    "description": "The Subscription ID for this data transfer, provided by CJ when your subscription is created.",
    "example": "123",
    "allowedValues": "Numeric"
  },
  {
    "name": "currency",
    "label": "CURRENCY",
    "type": "String",
    "required": "Optional",
    "description": "Three-character ISO currency code for the currency in which your action amounts are reported. Only include this field if you are submitting amounts in a currency other than your account functional currency. If omitted, amounts are treated as USD.",
    "example": "GBP",
    "allowedValues": "ISO 4217 three-character currency code (e.g., USD, GBP, EUR, CAD). Refer to the CJ Support Center for the current list of supported codes."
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
    "description": "The character encoding of your file. Required only when using a non-default encoding. The default encoding is CP1252 (Microsoft Codepage 1252). For delimited formats, include this field in the header. For XML, specify the encoding in the XML declaration before the header.",
    "example": "UTF-8",
    "allowedValues": "CP1252 (default), UTF-8, ISO-8859-1, ISO-8859-15, US-ASCII"
  }
]}
/>

***

## Step 5: Build Your Data File Body

Each line in the body section represents one commissionable action. Body fields must appear in every record and must follow the order defined in the table below, even when a field has no value. Use a placeholder (empty field position) for optional fields with no value.

<PreflightNote
  items={[
  "All body fields must be present in every record, even when empty. Do not omit columns.",
  "Fields must appear in the exact order listed in the table below.",
  "CJ rejects a transaction as a duplicate if the same OID was posted within the last 120 days. Only submit each transaction once.",
  "The SID field cannot be used in files submitted for bonus transactions.",
  "Do not include characters that break your chosen file format (for example, commas in CSV data or tabs in tab-delimited data).",
  "The OID field must not contain personally identifiable information such as email addresses. Use only alphanumeric characters; URL-encode any special characters."
]}
/>

<ExpandableParamTable
  params={[
  {
    "name": "aid",
    "label": "AID",
    "type": "Numeric",
    "required": "Required",
    "description": "The Link/Ad ID passed in the click-through URL. For bonus payments, include a placeholder and leave the field empty. All non-bonus actions must reference a valid AID.",
    "example": "9876543",
    "allowedValues": "Valid AID from your CJ account. Empty placeholder for bonus actions only."
  },
  {
    "name": "pid",
    "label": "PID",
    "type": "Numeric",
    "required": "Required",
    "description": "The publisher website ID passed in the click-through URL.",
    "example": "1122567",
    "allowedValues": "Numeric, up to 10 characters"
  },
  {
    "name": "cid",
    "label": "CID",
    "type": "Numeric",
    "required": "Required",
    "description": "Your advertiser account number. Must match the CID in the file header.",
    "example": "2539845",
    "allowedValues": "Must match header CID"
  },
  {
    "name": "amount",
    "label": "AMOUNT / ITEM",
    "type": "Decimal or Structured String",
    "required": "Required",
    "description": "The transaction value. The format depends on whether you use standard or item-based commissions. For standard sale or lead actions, provide the numeric subtotal (no currency symbols or commas). For item-based actions, provide item ID, unit amount, and quantity separated by semicolons, with double semicolons between multiple items. For bonus actions, provide the bonus amount. For lead actions with no monetary value, provide 0.",
    "example": "Standard: 19.99 | Single item: sku123;19.99;1 | Multiple items: sku123;19.99;1;;sku456;10.47;3 | Bonus: 500.00 | Lead (zero value): 4530;0;1",
    "allowedValues": "Numeric with decimal point for standard amounts. Alphanumeric item IDs up to 100 characters, no semicolons in item IDs. Quantity must be an integer >= 1."
  },
  {
    "name": "item_discount",
    "label": "Item Discount",
    "type": "Decimal",
    "required": "Optional",
    "description": "For item-based orders only. The discount amount applied to a set of items. Append this value at the end of the AMOUNT/ITEM field, after the quantity. The discount is distributed across all items in the quantity, not applied to individual items. Can be combined with the whole order discount field.",
    "example": "5125sku;10.47;2;2.55 (discount of 2.55 distributed across 2 units)",
    "allowedValues": "Decimal value. Item-based orders only."
  },
  {
    "name": "type",
    "label": "TYPE",
    "type": "Numeric or String",
    "required": "Required",
    "description": "The CJ-assigned Action ID for the commissionable action (sale or lead). For bonus submissions, use the literal value BONUS. Action IDs are not assigned to bonuses.",
    "example": "5634 (sale or lead action) | BONUS (bonus submission)",
    "allowedValues": "Valid Action ID from your CJ account, or the literal string BONUS"
  },
  {
    "name": "sid",
    "label": "SID",
    "type": "Alphanumeric",
    "required": "Conditional",
    "description": "The Shopper ID passed in the click-through URL. Required when an SID was passed at click time. If no SID was passed, include an empty placeholder in the field position. Case-sensitive. Cannot be used in bonus transaction files.",
    "example": "shoPPer8675309",
    "allowedValues": "Alphanumeric string, up to 64 characters, case-sensitive"
  },
  {
    "name": "date",
    "label": "DATE",
    "type": "Date/Time String",
    "required": "Required",
    "description": "The date and time the action occurred, in the format specified by the DATEFMT header field. If no DATEFMT is specified, the US default applies: MM/DD/YYYY HH12:MI PM. Future dates are not accepted.",
    "example": "04/09/2002 02:37 PM",
    "allowedValues": "Must match the format specified in the DATEFMT header field. Future dates are rejected."
  },
  {
    "name": "oid",
    "label": "OID",
    "type": "Alphanumeric String",
    "required": "Required",
    "description": "Your advertiser-supplied order or transaction identifier. CJ uses this value for duplicate detection: transactions sharing an OID posted within the last 120 days are rejected as duplicates. Must not contain personally identifiable information such as email addresses. Use only alphanumeric characters and URL-encode any special characters.",
    "example": "Order145683",
    "allowedValues": "Text string, truncated after 96 characters. Alphanumeric only; special characters must be URL-encoded."
  },
  {
    "name": "whole_order_discount",
    "label": "Whole Order Discount",
    "type": "Decimal",
    "required": "Optional",
    "description": "An order-level discount applied after the OID field. Supported for both standard and item-based orders. This field must appear directly after OID, before the coupon field.",
    "example": "10.99",
    "allowedValues": "Decimal value. Appears after OID in the record."
  },
  {
    "name": "coupon",
    "label": "COUPON",
    "type": "String",
    "required": "Optional",
    "description": "The coupon code applied to the order. Appears after the Whole Order Discount field. If no whole order discount is present, the coupon field must still be preceded by an empty placeholder field. The coupon cannot appear directly after OID. Cannot contain the delimiter character used by the file format.",
    "example": "SPRING25",
    "allowedValues": "Up to 256 characters. Any character except the file delimiter character (no pipes in pipe-delimited files, no tabs in tab-delimited files, etc.)."
  }
]}
/>

***

## Step 6: Format and Structure Your File

### Delimited Formats (CSV, Tab, Pipe)

All three delimited formats share the same structural rules:

* Each action must appear on a single line. Line breaks within a record are not permitted.
* No control characters (including tabs in non-tab-delimited files) or extra spaces may appear in field values.
* Header and body lines must not end in trailing whitespace, commas, pipes, or tabs. This is a common issue when exporting from Excel.
* Item-based amounts must use the exact format: `ItemID;UnitAmount;Quantity`, with double semicolons separating multiple items.
* For item-based actions with a zero amount (such as a lead), provide `0` in the unit amount position.

**CSV-specific rules:**

* If a comma appears within a field value, enclose the entire value in double quotes: `"z9320-sale,discount"`.
* If a value contains double quotes, enclose the entire value in double quotes and escape each internal quote by doubling it: `"big ""black"" dog"`.
* If you export from Excel, open the resulting CSV in a text editor and remove any trailing commas Excel adds to the header row before submitting. Files with trailing header commas will not be recognized by CJ and will not generate a Receipt email.

**CSV file example (simple sale and lead)**

```
&CID=936
&SUBID=123
&DATEFMT=MM/DD/YYYY HH12:MI PM
10310,1245,936,5.99,6457,XYZ12345,10/09/2001 04:17 PM,sale-1443,,SPRING25
10313,1245,936,0,3566,,10/09/2001 04:16 PM,lead 4567
,1245,936,78.49,BONUS,,10/09/2001 04:16 PM,bonus-1533
```

**CSV file example (item-based sale and lead)**

```
&CID=936
&SUBID=123
&DATEFMT=MM/DD/YYYY HH12:MI PM
10310,1245,936,4647sku;17.59;1,6457,XYZ12345,10/09/2001 04:17 PM,sale-1443,2.45,SPRING25
10249,1245,936,5125sku;10.47;2;;7329sku;8.96;1,5642,,10/09/2001 04:17 PM,sale-423,,SPRING25
,1245,936,78.49,BONUS,,10/09/2001 04:16 PM,bonus-1533
10313,1245,936,4530;0;1,3566,,10/09/2001 04:16 PM,lead 4567
```

***

### XML Format

Your XML file must be a well-formed XML document conforming to the CJ DTD at:

```
http://www.jdoqocy.com/content/dtd/advertiser_action_data_1_1.dtd
```

Additional XML-specific requirements:

* XML tags are case-sensitive. Use only lowercase tag names as defined in the DTD.
* No control characters or extra spaces may appear inside XML tags.
* Pipe characters ( | ) are not valid in XML field values.
* The following characters must be escaped with their XML entity codes:

| Character | Description    | Code to Use |
| --------- | -------------- | ----------- |
| `<`       | less than      | `&lt;`      |
| `>`       | greater than   | `&gt;`      |
| `&`       | ampersand      | `&amp;`     |
| `'`       | apostrophe     | `&apos;`    |
| `"`       | quotation mark | `&quot;`    |

* Empty field values must use a self-closing placeholder tag (for example, `<sid/>`).
* XML comments are supported: `<!-- this data will be ignored -->`.
* For item-based data, the `<item>` block must contain `<item_id>`, `<item_amt>`, and `<item_qty>` tags in that order.

**XML declaration (character set not specified)**

```xml
<?xml version="1.0"?>
<!DOCTYPE advertiser_action_data SYSTEM "http://www.jdoqocy.com/content/dtd/advertiser_action_data_1_1.dtd">
```

**XML declaration (character set specified)**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE advertiser_action_data SYSTEM "http://www.jdoqocy.com/content/dtd/advertiser_action_data_1_1.dtd">
```

**XML example: simple sale**

```xml
<?xml version="1.0"?>
<!DOCTYPE advertiser_action_data SYSTEM "http://www.jdoqocy.com/content/dtd/advertiser_action_data_1_1.dtd">
<advertiser_action_data>
  <header>
    <cid>2539845</cid>
    <subid>123</subid>
    <datefmt>MM/DD/YYYY HH12:MI PM</datefmt>
  </header>
  <action>
    <aid>10314</aid>
    <pid>1245</pid>
    <cid>936</cid>
    <amount>19.99</amount>
    <type>5634</type>
    <sid>XYZ12345</sid>
    <date>10/09/2001 04:14 PM</date>
    <oid>order 145683</oid>
  </action>
  <action>
    <aid>10313</aid>
    <pid>1245</pid>
    <cid>936</cid>
    <amount>0</amount>
    <type>3566</type>
    <sid/>
    <date>10/09/2001 04:16 PM</date>
    <oid>lead 456767</oid>
  </action>
  <action>
    <aid>10249</aid>
    <pid>1245</pid>
    <cid>936</cid>
    <amount>20.94</amount>
    <type>5642</type>
    <sid>JOE44667</sid>
    <date>10/09/2001 04:17 PM</date>
    <oid>order-144321</oid>
    <coupon>SPRING25</coupon>
  </action>
</advertiser_action_data>
```

**XML example: item-based commissions with currency override**

```xml
<?xml version="1.0"?>
<!DOCTYPE advertiser_action_data SYSTEM "http://www.jdoqocy.com/content/dtd/advertiser_action_data_1_1.dtd">
<advertiser_action_data>
  <header>
    <cid>2539845</cid>
    <subid>123</subid>
    <datefmt>MM/DD/YYYY HH12:MI PM</datefmt>
    <currency>GBP</currency>
  </header>
  <action>
    <aid>10314</aid>
    <pid>1245</pid>
    <cid>936</cid>
    <item>
      <item_id>5125sku</item_id>
      <item_amt>10.47</item_amt>
      <item_qty>2</item_qty>
    </item>
    <item>
      <item_id>6834sku</item_id>
      <item_amt>15.67</item_amt>
      <item_qty>1</item_qty>
    </item>
    <type>5634</type>
    <sid>XYZ12345</sid>
    <date>10/09/2001 04:14 PM</date>
    <oid>order 145683</oid>
  </action>
  <action>
    <aid>10313</aid>
    <pid>1245</pid>
    <cid>936</cid>
    <item>
      <item_id>3520</item_id>
      <item_amt>0</item_amt>
      <item_qty>1</item_qty>
    </item>
    <type>3566</type>
    <sid/>
    <date>10/09/2001 04:16 PM</date>
    <oid>lead 456767</oid>
    <coupon>SPRING25</coupon>
  </action>
</advertiser_action_data>
```

***

## Step 7: Submit Your File to CJ

Once your file is built and validated (see the Testing page), transfer it to CJ according to the delivery method and schedule defined in your data transfer subscription. Your subscription specifies the transfer protocol, the delivery schedule, and the expected file naming convention. Contact your CJ account representative if you need to review or update your subscription settings.

After CJ receives your file, you will receive a Receipt email confirming that the file was accepted for processing. After processing completes, you will receive a Results email detailing the outcome of each record. See the Testing page for guidance on interpreting these emails and resolving errors.

***
