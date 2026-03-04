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

<Callout icon="📋" theme="default">
  If there are any questions regarding required parameters, please contact a Client Integration Engineer.
</Callout>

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
