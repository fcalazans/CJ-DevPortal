---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
## Step 1: Understanding Your Order Data

### What Makes an Order "New"?

A new order is one you haven't entered before. Each order needs three pieces of information to be unique:

* **Your Order ID**: The order number from your system
* **Action Tracker ID**: Action ID for commissionable sale or lead
* **Your Enterprise ID**: Your account number

### Order Limits

* Maximum 100 products per order
* Orders must be from the past (no future dates)
* Each order can only be submitted once

## Step 2: Connecting Orders to Publishers

This is the most critical step — determining which publisher should receive credit for each sale.

### Best Method: CJ Event ID (Recommended)

The **CJ Event ID** is a unique code created when someone clicks an affiliate link. This is the most accurate way to attribute orders.

**Example**: 5b1a8148b3a811eb80e89e3f0a1c0e12

### Alternative Methods

If you don't have the CJ Event ID, you can use:

* **Ad ID (AID)**: Returned in the adId column; identifies the specific ad or link associated with the order.
* **Publisher ID (PID)**: Returned in the promotionalPropertyId column; identifies which publisher's site the customer originated from.

### Important Rules

1. If you have the CJ Event ID, use it (other IDs will be ignored)
2. If you don't have CJ Event ID, include both Ad ID and Publisher ID
3. If you don't have any of these, the order will fail to process

## Step 3: Creating Your CSV File

### Required Information for Every Order

Your spreadsheet needs these columns (headers):

| Column Name     | What It Is                                                                                                           | Example                     |
| :-------------- | :------------------------------------------------------------------------------------------------------------------- | :-------------------------- |
| enterpriseId    | Your CJ account number                                                                                               | 112233                      |
| actionTrackerId | Action ID for commissionable sale or lead                                                                            | 6653                        |
| orderId         | Order ID for the commissionable event, duplicate order IDs in the same file will result in only one being processed. | ORDER123                    |
| eventTime       | When the order was placed                                                                                            | 2021-05-12T03:04:05.6-07:00 |
| amount          | Total order value                                                                                                    | 49.33                       |
| currency        | Currency code                                                                                                        | USD                         |

### Parameter Details

<ParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Advertiser account number",
      required: "Required"
    },
    {
      name: "actionTrackerId",
      description: "Action ID for commissionable sale or lead",
      required: "Required"
    },
    {
      name: "orderId",
      description: "Order ID for the commissionable event, duplicate order IDs in the same file will result in only one being processed",
      required: "Required"
    },
    {
      name: "eventTime",
      description: "NEED TO EDIT",
      required: "Required"
    },
		{
      name: "cjEvent",
      description: "Unique CJ-generated token passed to your site, on click, that stores referring publisher data for cookieless attribution.",
      required: "Required"
    },
		{
      name: "adId",
      description: "Link ID that is passed in the click-through to your site.",
      required: "Required if cjEvent is not present"
    },
		{
      name: "promotionalPropertyId",
      description: "Promotional Property ID. Referring Publisher promotional Id value that is passed in the click-through to your site.",
      required: "Required if cjEvent is not present"
    },
		{
      name: "sid",
      description: "Shopper ID (alphanumeric value) required if passed on click-through. This value is supplied by the publisher and passed in the click-through URL. The format is a text string of no more than 64 characters and is case sensitive.",
      required: "Not Required"
    },
    {
      name: "amount",
      description: "All values must be in decimal format with no symbols (e.g., $, commas). If not specified, prices default to the advertiser's functional currency. Simple Sale Actions: Represents the subtotal of a sale or lead-based action.",
      required: "Required for Simple Actions"
    },
		{
      name: "discount",
      description: "Any discounts applied at the order level",
      required: "Required"
    },
 		{
      name: "currency",
      description: "Three-character code representing the currency in which your transaction should be processed.",
      required: "Required"
    },
		{
      name: "coupon",
      description: "Coupon code used",
      required: "Required"
    },
		{
      name: "items",
      description: "Encodes all item data in one field. Includes SKU, unit price, quantity, and optional discount. Use in place of separate fields. Separate items with ;;.",
      required: "Required"
    },
		{
      name: "itemSku",
      description: "Product SKU or identifier",
      required: "Required"
    },
		{
      name: "itemUnitPrice",
      description: "Price per individual item",
      required: "Required"
    },
		{
      name: "itemQuantity",
      description: "Number of items purchased",
      required: "Required"
    },
		{
      name: "itemDiscount",
      description: "Discount applied to this item",
      required: "Required"
    },
		{
      name: "itemDiscount",
      description: "Discount applied to this item",
      required: "Required"
    },
  ]}
/>

| Column Header Name | Description                                                                                                                                                                                                                         | Format         | Example  | Required |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | -------- | -------- |
| enterpriseId       | Advertiser account number                                                                                                                                                                                                           | Numeric        | 112233   | Yes      |
| actionTrackerId    | Action ID for commissionable sale or lead                                                                                                                                                                                           | Numeric        | 6653     | Yes      |
| orderId            | Order ID for the commissionable event, duplicate order IDs in the same file will result in only one being processed                                                                                                                 | Alphanumeric   | ORDER123 | Yes      |
| eventTime          | NEED TO REWRITE THIS SECTION                                                                                                                                                                                                        | Yes            |          |          |
| amount             | All values must be in decimal format with no symbols (e.g., $, commas). If not specified, prices default to the advertiser's functional currency.<br />Simple Sale Actions: Represents the subtotal of a sale or lead-based action. | Decimal Format | 49.33    | Yes      |
| currency           | Three-character code representing the currency in which your transaction should be processed.                                                                                                                                       | ISO 4217       | USD      | Yes      |

### Item Level Details **NEED TO REWRITE THIS SECTION**

### Item-Level Details (Advanced)

If you need to track individual products within orders (for advanced commission structures), you can include item-level information. This is useful when different products have different commission rates or when you need detailed product reporting.

#### Item-Level Column Options

| Column Name   | Description                   | Format         | Example  |
| ------------- | ----------------------------- | -------------- | -------- |
| itemSku       | Product SKU or identifier     | Alphanumeric   | SHOE-001 |
| itemUnitPrice | Price per individual item     | Decimal Format | 79.99    |
| itemQuantity  | Number of items purchased     | Numeric        | 2        |
| itemDiscount  | Discount applied to this item | Decimal Format | 15.00    |

**Items (Combined)**

| Column Name      | Description                                                                                                                                             | Format                                                                              | Example                                                                | Required                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------- |
| Items (combined) | Encodes all item data in one field. Includes SKU, unit price, quantity, and optional discount. Use in place of separate fields. Separate items with ;;. | sku;unitPrice;quantity[;discount] **Multiple items**: join each item string with ;; | sku123;19.99;1 sku123;19.99;1;1.99 sku123;19.99;1;;sku456;10.47;3;2.99 | Yes (if using this format instead of separate fields) |

### Optional

| Column Name | What It Is            | Example |
| ----------- | --------------------- | ------- |
| discount    | Any discounts applied | 12.76   |
| coupon      | Coupon code used      | SAVE20  |

### Adding Custom Information

You can track additional details by adding cp. before the column name:

* cp.customer_type for customer segment
* cp.marketing_channel for traffic source
* cp.campaign_name for specific campaigns

### Important Formatting Tips

* Save as CSV (Comma Separated Values) format
* Don't include commas in your data (they break the format)
* Use empty cells for missing optional information
* Keep date format consistent

### Key Things to Notice

* ✅ **Header row with exact column names**
* ✅ **Each order on its own row**
* ✅ **Unique Order IDs for each transaction**
* ✅ **CJ Event IDs for proper attribution**
* ✅ **Consistent date format**
* ✅ **Empty cells for missing optional data (like coupon in row 3)**
* ✅ **Custom parameters with "cp." prefix**

## Step 5: Uploading Your File

### Method 1: Manual Upload (Recommended for Most Users)

This is more of a manual approach:

1. Log into your CJ Affiliate account
2. Navigate to **Account** → **Subscriptions**
3. Select **Upload a File**
4. Choose your CSV file
5. Click **Upload**

### Method 2: SFTP Upload (For Advanced Users)

This can be used to set up an automated approach for uploading new order files via SFTP. If you do not have your CJ SFTP login credentials, please reach out to your CJ Client Integration Engineer. If you have SFTP credentials:

1. Connect to CJ's SFTP server
2. Upload your CSV file to the root folder
3. File will be processed automatically

## Step 6: Setting Your Upload Schedule

### Recommended Upload Frequency

To ensure timely tracking and reduce the risk of missing or delayed commissions, we recommend uploading new order files on a **daily or weekly basis**.

### Suggested Schedule

* **Daily Uploads:** Ideal for programs with high order volume or time-sensitive reporting needs.
* **Weekly Uploads:** Suitable for moderate order volume or internal batch processing workflows.

### Why This Schedule Works

* Provides near real-time visibility into performance
* Supports more accurate and timely commission reporting

### Monthly Checklist

* [ ] Export order data from your e-commerce system
* [ ] Filter for affiliate-driven orders
* [ ] Create CSV file with proper attribution
* [ ] Upload to CJ Affiliate
* [ ] Check processing notifications
* [ ] Address any errors or failures

## Monitoring Your Uploads

### What to Expect After Upload

You'll receive two emails:

1. **Receipt Confirmation**: "We got your file"
2. **Processing Results**: "Here's what happened"

### Processing Results Explained

* **Success**: All orders processed correctly ✅
* **Partial Failure**: Some orders worked, some didn't ⚠️
* **Failure**: Nothing worked, check your file ❌
