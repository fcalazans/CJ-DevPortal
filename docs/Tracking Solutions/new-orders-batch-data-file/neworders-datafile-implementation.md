---
title: Implementation
excerpt: >-
  Format and submit new affiliate order records to CJ using a structured CSV
  file, with support for item-level data, custom parameters, and both manual and
  SFTP upload methods.
deprecated: false
hidden: true
metadata:
  description: >-
    This section covers how to submit new order data to CJ using a CSV file. It
    includes field definitions, formatting requirements, and item-level
    parameter references.
  keywords:
    - New Orders
    - CSV
    - Data Import
    - Order Attribution
    - Item-Level Tracking
    - Action Tracker
    - cjEvent
    - Order ID
    - Batch Submission
    - SFTP Upload
    - Situational Commissioning
    - SKU
    - Custom Parameters
    - ISO 8601
    - Currency
    - Coupon
    - Publisher Attribution
    - Commission Detail
  robots: index
---
# New Order CSV

This section covers how to submit new order data to CJ using a CSV file. It includes field definitions, formatting requirements, and item-level parameter references.

<div style={{ marginBottom: "24px" }}>
  <div style={{ fontSize: "12px", fontWeight: 700, color: "#64748b", textTransform: "uppercase", letterSpacing: "0.08em", marginBottom: "10px" }}>Keywords</div>
  <div style={{ display: "flex", flexWrap: "wrap", gap: "8px" }}>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>New Orders</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>CSV</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Data Import</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Order Attribution</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Item-Level Tracking</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Action Tracker</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>cjEvent</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Order ID</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Batch Submission</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>SFTP Upload</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Situational Commissioning</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>SKU</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Custom Parameters</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>ISO 8601</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Currency</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Coupon</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Publisher Attribution</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Commission Detail</span>
  </div>
</div>

<PreflightNote
  items={[
    "Each order requires a unique combination of Order ID, Action Tracker ID, and Enterprise ID to be processed.",
    "Replace all placeholder values with your actual data. Brackets are for illustration only and should not appear in your final file.",
    "Orders must use past dates — future event times are not accepted.",
    "Save your file in CSV (Comma Separated Values) format. Do not include commas within field values, as they will break parsing."
  ]}
/>

# Building Your New Orders File

## Header Row

The first row of your file must contain the field names you intend to submit. Only include fields you are populating — unused fields do not need to appear in the header. The order of columns in the header determines the order of values in every data row.

## Header Fields

<ExpandableParamTable
  params={[
    {
      name: "companyId",
      description: "Return either companyId or enterpriseId — at least one account identifier must be present.",
      required: "Required",
      expandable: false,
    },
    {
      name: "enterpriseId",
      description: "Return either companyId or enterpriseId — at least one account identifier must be present in each record.",
      required: "Required",
      expandable: false,
    },
    {
      name: "subscriptionId",
      description: "The Subscription ID for this new order data file - only one subcriptionId is accepted per file.",
      required: "Required",
      expandable: false,
    },
    {
      name: "actionTrackerId",
      description: "This is a static value provided by CJ. Each account may have multiple actions and each will be referenced by a different actionTrackerId value.",
      required: "Required",
      expandable: false,
    },
    {
      name: "orderId",
      description: "Your internal Order ID that uniquely identifies the transaction. Used to reconcile orders between your system and CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric only. Truncated after 96 characters.",
        examples: [
          { value: "Order145683" },
          { value: "ORD-2024-001234" },
        ],
        note: "Do not include PII such as full or partial email addresses.",
      },
    },
    {
      name: "eventTime",
      description: "The date and time the order was placed. Future dates are not accepted.",
      required: "Required",
      expandable: true,
      details: {
        type: "number",
        format: "ISO 8601 preferred. Multiple formats supported — see note.",
        examples: [
          { value: "1970-03-27T12:13:14-05:00" },
          { value: "1970-03-27T12:18:14Z" },
          { value: "09/15/2023 14:30:45" },
          { value: "2023-09-15 14:30:45" },
          { value: "15-Sep-2023 14:30" },
        ],
        note: "ISO 8601 with Z as the UTC zone designator is preferred. If no time zone offset is provided, CJ interprets the time as UTC. Future dates are rejected.",
      },
    },
    {
      name: "cjEvent",
      description: "The unique CJ-generated token passed to your site on click. Stores referring publisher data and is the primary attribution signal.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        examples: [{ value: "adlj3gw5WWjns97fgwsf" }],
        note: "Either cjEvent or the adId + promotionalPropertyId combination must be provided. If cjEvent and AID/PID are all passed, cjEvent takes precedence. If none are provided, the order will fail in processing.",
      },
    },
    {
      name: "adId",
      description: "The CJ Link ID passed in the affiliate click-through URL to your site. Used as a fallback attribution signal when cjEvent is unavailable.",
      required: "Conditionally Required",
      expandable: true,
      details: {
        type: "Integer",
        examples: [{ value: "9876543" }],
        note: "Must be provided together with promotionalPropertyId if cjEvent is not available.",
      },
    },
    {
      name: "promotionalPropertyId",
      description: "The referring publisher's Promotional Property ID passed in the affiliate click-through URL. Used as a fallback attribution signal when cjEvent is unavailable.",
      required: "Conditionally Required",
      expandable: true,
      details: {
        type: "Integer",
        examples: [{ value: "1122567" }],
        note: "Must be provided together with adId if cjEvent is not available.",
      },
    },
    {
      name: "sid",
      description: "Shopper ID supplied by the publisher and passed in the click-through URL. Include this only if it was passed on click-through.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, max 64 characters, case sensitive",
        examples: [{ value: "shoPPer8675309" }],
      },
    },
    {
      name: "amount",
      description: "The order subtotal of the transaction. Do not include shipping, tax, or fees. Required for standard (non-item-based) actions.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only — no dollar signs, commas, or currency symbols",
        examples: [
          { value: "19.99" },
          { value: "124.50" },
        ],
        note: "Values default to the advertiser's functional currency if currency is not specified.",
      },
    },
    {
      name: "discount",
      description: "Whole order discount applied to the transaction. Supported for both standard and item-based orders.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, max 2 decimal places",
        examples: [{ value: "10.99" }],
        note: "For item-level discounts on advanced actions, use itemDiscount or the discount value within the items field instead.",
      },
    },
    {
      name: "currency",
      description: "Three-character ISO 4217 code representing the currency in which the transaction should be processed.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-letter currency code",
        examples: [
          { value: "USD" },
          { value: "GBP" },
          { value: "EUR" },
        ],
        note: "Refer to the CJ Support Center for the full list of supported currency codes.",
      },
    },
    {
      name: "coupon",
      description: "The coupon or promotional code applied to the order.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        format: "Max 256 characters",
        examples: [{ value: "SPRING25" }],
        note: "Omit this field if no coupon was applied.",
      },
    },
  ]}
/>

## Item-Level Fields

Item-level data is required for Advanced Sale Actions (item-based commissions). You can provide item data using either the **combined `items` field** or the **four separate item fields** (`itemSku`, `itemUnitPrice`, `itemQuantity`, `itemDiscount`). Do not mix both approaches in the same file.

<ExpandableParamTable
  params={[
    {
      name: "items",
      description: "Combined field for passing all item-level data in a single column. Includes SKU, unit price, quantity, and optional item discount per line item. Separate multiple items with double semicolons (;;).",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "sku;unitPrice;quantity or sku;unitPrice;quantity;discount — separate multiple items with ;;",
        examples: [
          { value: "sku123;19.99;1" },
          { value: "sku123;19.99;1;1.99" },
          { value: "sku123;19.99;1;;sku456;10.47;3" },
          { value: "sku123;19.99;1;1.99;;sku456;10.47;3;2.99" },
        ],
        note: "SKU values must be alphanumeric, max 100 characters, and must not contain semicolons. SKU values must exactly match values in your CJ item lists and product catalog for item-based commissions to function correctly. Item discount applies to the total for that SKU — a 2.56 discount on quantity 2 distributes to 1.28 per unit.",
      },
    },
    {
      name: "itemSku",
      description: "Item SKU for each product in the cart. Use as an alternative to the combined items field. Multiple values separated by a semicolon.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, max 100 characters per SKU, semicolon-delimited",
        examples: [{ value: "sku123;sku456;sku789" }],
        note: "SKU values must exactly match values in your item lists and product catalog. Do not include semicolons within individual SKU values.",
      },
    },
    {
      name: "itemUnitPrice",
      description: "Unit price for each item in the cart. Corresponds positionally to itemSku values. Multiple values separated by a semicolon.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, semicolon-delimited",
        examples: [{ value: "10.99;19.99;25.55" }],
        note: "Represents the unit price of one item — do not multiply by quantity.",
      },
    },
    {
      name: "itemQuantity",
      description: "Quantity of each item purchased. Corresponds positionally to itemSku values. Multiple values separated by a semicolon.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        format: "Whole numbers ≥ 1, semicolon-delimited",
        examples: [{ value: "2;1;4" }],
        note: "Decimal quantities are not supported.",
      },
    },
    {
      name: "itemDiscount",
      description: "Item-level discount for each SKU. Applies to the total for that SKU across all units. Multiple values separated by a semicolon. Use 0 for items with no discount.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, semicolon-delimited",
        examples: [{ value: "1.50;0;3.25" }],
        note: "A discount of 2.56 on an item with quantity 2 distributes to 1.28 per unit. Can be used alongside the whole order discount field to track both levels of discount simultaneously.",
      },
    },
  ]}
/>

<Callout icon="📘" theme="info">
  Track additional order details by prefixing any custom column name with `cp.` — for example, `cp.customer_preference` or `cp.campaign_status`. Custom parameters can be added to any vertical and will be passed through alongside your standard fields.
</Callout>

# Example Data Files

<NewOrdersDataFile />

# Verifying Your Submission

<SectionWhite anchor="verify">
  After submitting your file, CJ sends two email notifications:

  **CJ Import Receipt Confirmation** — confirms your file was received and queued. Receipt does not guarantee successful processing.

  **CJ New Orders File Processed** — sent after processing completes. Includes a status of Success, Partial Failure, or Failure and aggregated results. For Partial Failure or Failure results, review the details in the email body or the attached report file to identify which records failed and why before resubmitting.

  Successfully processed orders appear in the Commission Detail report. You can also access this data via the [Commission Detail API](/graphql/reference/Commission%20Detail).
</SectionWhite>

## How to Upload

Choose the method that fits your workflow. Both methods accept the same CSV format.

### Method 1: Manual Upload

1. Log into your [CJ Affiliate account](https://members.cj.com).
2. Navigate to **Account** → **Subscriptions**.
3. Select **Upload a File**.
4. Choose your prepared CSV file and click **Upload**.

### Method 2: SFTP Upload

1. Connect to CJ's SFTP server using your credentials.
2. Upload your CSV file to the root folder.
3. The file will be processed automatically — no further action required.

<br />