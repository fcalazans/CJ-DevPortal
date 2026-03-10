---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
# New Order CSV

This section covers how to submit new order data to CJ using a CSV file. It includes field definitions, formatting requirements, and item-level parameter references.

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
      description: "Your CJ Advertiser Company ID (CID). Provided by CJ and unique to your account.",
      required: "Required",
      expandable: false,
      details: {
        type: "Integer",
        examples: [{ value: "123456" }],
        note: "Locate this in your CJ Account Manager dashboard under Account > Settings.",
      },
    },
    {
      name: "enterpriseId",
      description: "Your CJ Advertiser account number. Provided by CJ.",
      required: "Optional",
      expandable: false,
      details: {
        type: "Integer",
        examples: [{ value: "2532539845" }],
      },
    },
    {
      name: "subscriptionId",
      description: "The Subscription ID for this new order data file. Provided by CJ. Only one Subscription ID and Enterprise ID combination is accepted per file.",
      required: "Required",
      expandable: false,
      details: {
        type: "Integer",
        examples: [{ value: "224468" }],
        note: "Contact your CJ team if you do not have a Subscription ID.",
      },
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
        note: "Do not include PII such as full or partial email addresses. URL-encode any special characters or extra spaces. A unique order is defined by Order ID + Action ID + Enterprise ID.",
      },
    },
    {
      name: "actionTrackerId",
      description: "The CJ-assigned Action Tracker ID for the commissionable sale or lead.",
      required: "Required",
      expandable: false,
      details: {
        type: "Integer",
        examples: [{ value: "5634" }],
        note: "The Action ID must belong to the same account as the Enterprise ID in the request.",
      },
    },
    {
      name: "eventTime",
      description: "The date and time the order was placed. Future dates are not accepted.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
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
      description: "The unique CJ-generated token passed to your site on click. Stores referring publisher data and is the primary attribution signal for cookieless tracking.",
      required: "Conditionally Required",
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
      expandable: false,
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
      expandable: false,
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
      description: "The order subtotal for Simple Sale or Simple Lead actions. Do not include shipping, tax, or fees. Required for standard (non-item-based) actions.",
      required: "Required for Simple Sale / Simple Lead Actions",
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
      required: "Optional",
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
      required: "Optional",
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

<Callout icon="☑️" theme="default">
  Custom Parameters may also be added by prepending "cp." to a Custom Parameter name.
</Callout>

## Item-Level Fields

Item-level data is required for Advanced Sale Actions (item-based commissions). You can provide item data using either the **combined `items` field** or the **four separate item fields** (`itemSku`, `itemUnitPrice`, `itemQuantity`, `itemDiscount`). Do not mix both approaches in the same file.

<ExpandableParamTable
  params={[
    {
      name: "items",
      description: "Combined field for passing all item-level data in a single column. Includes SKU, unit price, quantity, and optional item discount per line item. Separate multiple items with double semicolons (;;).",
      required: "Conditionally Required for Advanced Actions",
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
      required: "Conditionally Required for Advanced Actions",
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
      required: "Conditionally Required for Advanced Actions",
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
      required: "Conditionally Required for Advanced Actions",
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
      required: "Optional",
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

<br />

<NewOrdersDataFile />


# Verifying Your Submission

<SectionWhite anchor="verify">
  After submitting your file, CJ sends two email notifications:

  **CJ Import Receipt Confirmation** — confirms your file was received and queued. Receipt does not guarantee successful processing.

  **CJ New Orders File Processed** — sent after processing completes. Includes a status of Success, Partial Failure, or Failure and aggregated results. For Partial Failure or Failure results, review the details in the email body or the attached report file to identify which records failed and why before resubmitting.

  Successfully processed orders appear in the Commission Detail report. You can also access this data via the [Commission Detail API](/graphql/reference/Commission%20Detail).
</SectionWhite>

<br />

## Step 1: Understanding Your Order Data

### What Makes an Order "New"?

A new order is one you haven't submitted before. Each order needs three pieces of information to be unique:

* **Order ID** — The order number from your system
* **Action Tracker ID** — Action ID for the commissionable sale or lead
* **Enterprise ID** — Your CJ account number

### Order Limits

* Maximum 100 products per order
* Orders must use past dates — future event times are not accepted
* Each order can only be submitted once

## Step 2: Connecting Orders to Publishers

This is the most critical step — determining which publisher should receive credit for each sale.

### Best Method: CJ Event ID (Recommended)

The **CJ Event ID** is a unique code created when someone clicks an affiliate link. This is the most accurate way to attribute orders.

**Example**: `5b1a8148b3a811eb80e89e3f0a1c0e12`

### Alternative Methods

If you don't have the CJ Event ID, you can use:

* **Ad ID (`adId`)**: Identifies the specific ad or link associated with the order.
* **Publisher ID (`promotionalPropertyId`)**: Identifies which publisher's site the customer originated from.

### Attribution Rules

1. If you have the CJ Event ID, use it — other IDs will be ignored.
2. If you don't have a CJ Event ID, include both Ad ID and Publisher ID.
3. If none of these are available, the order will fail to process.

## Step 3: CSV Parameters

<ExpandableParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID. A static value provided by CJ and unique to your account.",
      required: "Required",
      expandable: false,
      details: {
        type: "ID",
        format: "Numeric string",
        examples: [
          { value: "112233" },
        ],
      },
    },
    {
      name: "subscriptionId",
      description: "The Subscription ID for the new order data file. Provided by CJ. Only one Subscription ID and Enterprise ID combination is accepted per file.",
      required: "Required",
      expandable: false,
      details: {
        type: "ID",
        format: "Numeric string",
      },
    },
    {
      name: "orderId",
      description: "A unique identifier for the order, such as an order number or invoice ID. Used to reconcile orders between your system and CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "ID",
        format: "Alphanumeric, dashes, and underscores only",
        examples: [
          { value: "ORDER-00123" },
          { value: "INV_987654" },
        ],
        note: "Truncated after 96 characters. Do not include PII such as email addresses. Spaces and special characters are not permitted. Duplicate order IDs in the same file will result in only one being processed.",
      },
    },
    {
      name: "actionTrackerId",
      description: "A static value provided by CJ. Each account may have multiple actions, each referenced by a different actionTrackerId.",
      required: "Required",
      expandable: false,
      details: {
        type: "ID",
        format: "Numeric string",
        examples: [
          { value: "6653" },
        ],
      },
    },
    {
      name: "eventTime",
      description: "The date and time of the transaction event.",
      required: "Required",
      expandable: true,
      details: {
        type: "DateTime",
        format: "ISO 8601 standard format",
        examples: [
          { value: "2024-03-15T14:30:00Z" },
          { value: "2024-03-15T14:30:00-05:00" },
        ],
        note: "Future dates are not accepted. If a format with no time zone offset is used, the time zone will default to UTC.",
      },
    },
    {
      name: "cjeventOrder",
      description: "The CJ Event ID from the cje cookie stored on the advertiser's site. Used to attribute the order to the correct CJ event.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        note: "Read this value directly from the cje cookie. If the cookie is not present, do not pass an empty string — omit the parameter entirely.",
      },
    },
    {
      name: "adId",
      description: "Link ID that is passed in the click-through to your site. Identifies the specific ad or link associated with the order.",
      required: "Required if cjeventOrder is not present",
      expandable: false,
      details: {
        type: "ID",
        format: "Numeric string",
      },
    },
    {
      name: "promotionalPropertyId",
      description: "Referring publisher promotional ID value that is passed in the click-through to your site.",
      required: "Required if cjeventOrder is not present",
      expandable: false,
      details: {
        type: "ID",
        format: "Numeric string",
      },
    },
    {
      name: "amount",
      description: "The order subtotal in the currency specified by the currency parameter. Do not include shipping or tax.",
      required: "Required for Simple Actions",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, max 2 decimal places. No currency symbols or commas.",
        examples: [
          { value: "89.99" },
          { value: "124.50" },
        ],
        note: "Do not include shipping or tax. If a currency other than your functional currency is specified, CJ converts the amount automatically using current exchange rates.",
      },
    },
    {
      name: "currency",
      description: "Three-letter currency code identifying the currency of the order amount. Defaults to the advertiser's functional currency if omitted.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-letter currency code",
        examples: [
          { value: "USD" },
          { value: "GBP" },
          { value: "EUR" },
        ],
        note: "If omitted, the transaction will default to your account's functional currency.",
      },
    },
    {
      name: "discount",
      description: "Discount amount applied to the whole order.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: "10.00" },
          { value: "5.50" },
        ],
        note: "Use this for cart-level promotions such as a percentage off the entire order or a flat order discount. For item-level discounts, use the discount field within each item.",
      },
    },
    {
      name: "coupon",
      description: "The coupon or voucher code used in the transaction.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: "SAVE20" },
          { value: "WELCOME10" },
        ],
        note: "Leave empty or omit if no coupon was used.",
      },
    },
    {
      name: "sid",
      description: "Shopper ID. Required if passed on click-through. Supplied by the publisher and passed in the click-through URL.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric text string, max 64 characters. Case sensitive.",
      },
    },
  ]}
/>

## Item-Level Parameters

For orders with multiple products, or when different products have different commission rates, you can include item-level detail. Maximum 100 items per order.

<ExpandableParamTable
  params={[
    {
      name: "itemId",
      description: "The identifier for the individual item purchased, such as a SKU or product ID.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, dashes, and underscores only",
        examples: [
          { value: "SKU-001" },
          { value: "PROD_4521" },
        ],
        note: "Maximum 100 items per order. SKU values must be 100 characters or fewer. Spaces and special characters are not permitted.",
      },
    },
    {
      name: "unitPrice",
      description: "The price of a single unit of the item. Do not multiply by quantity.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only, no currency symbols or commas",
        examples: [
          { value: "13.49" },
          { value: "3.00" },
        ],
        note: "Pass the price of one item regardless of quantity. For example, pass 3.00 for two items at 3.00 each — not 6.00. Maximum 100 items per order.",
      },
    },
    {
      name: "quantity",
      description: "The number of units purchased for this item. Multiplied by unitPrice to calculate the item total.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        format: "Whole numbers only",
        examples: [
          { value: "1" },
          { value: "3" },
        ],
        note: "Decimal quantities are not supported. For example, quantity=1.0 is read as quantity=10. Maximum 100 items per order.",
      },
    },
    {
      name: "discount",
      description: "Discount applied to this specific item in the transaction. Use this for product-level promotions such as a sale price on an individual SKU. For order-wide discounts, use the top-level discount parameter.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: "5.00" },
        ],
        note: "The discount is divided evenly across all units. For example, a 5.00 discount on 2 units at 10.00 each reduces each unit to 7.50, giving a subtotal of 15.00.",
      },
    },
  ]}
/>

### Items (Combined Format)

As an alternative to separate item columns, all item data can be encoded in a single `items` field. Separate multiple items with `;;`.

| Format                            | Example                               |
| --------------------------------- | ------------------------------------- |
| `sku;unitPrice;quantity`          | `sku123;19.99;1`                      |
| `sku;unitPrice;quantity;discount` | `sku123;19.99;1;1.99`                 |
| Multiple items                    | `sku123;19.99;1;;sku456;10.47;3;2.99` |

### Custom Parameters

Track additional details by prefixing any column name with `cp.`:

* `cp.customer_type` — customer segment
* `cp.marketing_channel` — traffic source
* `cp.campaign_name` — specific campaign

## Step 4: Uploading Your File

### Method 1: Manual Upload

1. Log into your CJ Affiliate account.
2. Navigate to **Account** → **Subscriptions**.
3. Select **Upload a File**.
4. Choose your CSV file and click **Upload**.

### Method 2: SFTP Upload (Automated)

If you do not have your CJ SFTP login credentials, contact your CJ Client Integration Engineer. Once you have credentials:

1. Connect to CJ's SFTP server.
2. Upload your CSV file to the root folder.
3. The file will be processed automatically.

## Step 5: Upload Schedule

To ensure timely tracking and reduce the risk of missing or delayed commissions, upload new order files on a **daily or weekly basis**.

* **Daily uploads** — Ideal for high order volume or time-sensitive reporting.
* **Weekly uploads** — Suitable for moderate volume or batch processing workflows.

## Monitoring Your Uploads

After uploading, you will receive two emails:

1. **Receipt Confirmation** — Confirms the file was received.
2. **Processing Results** — Reports what was processed.

### Processing Statuses

* **Success** — All orders processed correctly ✅
* **Partial Failure** — Some orders processed, some did not ⚠️
* **Failure** — No orders processed; check your file for errors ❌
