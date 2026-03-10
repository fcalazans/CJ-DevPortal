---
title: Restatements
deprecated: false
hidden: true
icon: far fa-arrows-repeat
metadata:
  robots: index
---
<br />

<br />

## Overview

Order restatements allow you to update or correct commission-eligible transactions that have already been tracked in the system. When you need to modify order details like amounts, item information, or other transaction attributes, restatements provide a structured way to ensure accurate commission calculations.

> **Important:** Restatements completely overwrite existing order data. The updated information you provide will replace **all** current order details — no delta calculation is performed.

***

## When to Use Order Restatements

<FeatureGrid>
  <FeatureWhite icon="💱" title="Correct Transaction Amounts" description="Adjust order totals after returns, exchanges, or pricing corrections to keep commission calculations accurate." />

  <FeatureWhite icon="📦" title="Update Item-Level Details" description="Modify SKUs, quantities, or unit prices for multi-item orders when the original submission contained incorrect data." />

  <FeatureWhite icon="✏️" title="Fix Data Entry Errors" description="Correct mistakes in previously submitted orders, such as wrong amounts, incorrect custom parameters, or missing fields." />

  <FeatureWhite icon="➕" title="Add Missing Information" description="Supplement existing transactions with data that wasn't available at the time of the original submission." />
</FeatureGrid>

***

## Restatement Rules and Limitations

<PreflightNote
  items={[
    "✅  You can update any order that is not locked or closed.",
    "✅  You can modify orders originally submitted through any tracking method — Universal Tag, batch file, or server-to-server.",
    "✅  You can change order amounts, item details, and custom parameters.",
    "✅  You can update orders with a status of Pending or Accepted.",
    "❌  You cannot change key identifying fields: Enterprise ID, Order ID, or Action ID.",
    "❌  You cannot modify which publisher receives commission.",
    "❌  You cannot convert a non-commissionable order to commissionable — submit it as a new order instead.",
    "❌  You cannot use future dates in the updateTime field.",
    "❌  You cannot include attributes that would make a commissionable order non-commissionable (e.g. excluded coupon codes). The entire restatement will fail if such attributes are present.",
  ]}
/>

***

## File Format Requirements

Create your restatement file as a **CSV (comma-separated values)** file with:

* **Header row** — lists all field names being submitted
* **Body rows** — corresponding data values for each record
* **Character encoding** — UTF-8 recommended

Custom Parameters can be included by prefixing any custom field name with `cp.` — for example, `cp.customerType` or `cp.campaignSource`.

***

## Required Fields

Every restatement file must include the following fields:

<ExpandableParamTable
  params={[
    {
      name: "companyId",
      description: "Your Company ID (CID) assigned by CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        note: "Example: 123456",
      },
    },
    {
      name: "enterpriseId",
      description: "Your advertiser account number assigned by CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        note: "Example: 253253984",
      },
    },
    {
      name: "subscriptionId",
      description: "The Subscription ID for your data file, provided by CJ. Only one Subscription ID and Enterprise ID combination is accepted per file.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        note: "Example: 224468",
      },
    },
    {
      name: "actionTrackerId",
      description: "The CJ-assigned Action ID for the commissionable sale or lead. This field cannot be changed from the original order.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        note: "Example: 5634",
      },
    },
    {
      name: "orderId",
      description: "Your unique order identifier. Truncated after 96 characters. Use alphanumeric characters only — URL-encode any special characters or spaces. Do not include PII such as email addresses.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, max 96 characters. URL-encode special characters.",
        note: "Example: Order1456",
      },
    },
    {
      name: "updateTime",
      description: "Timestamp of the update in ISO 8601 format. Future dates are not accepted.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 8601 — yyyy-mm-ddThh:mm:ss+/-hh:mm",
        allowedValues: [
          { value: "2021-05-12T03:04:05.6-07:00" },
          { value: "1970-03-27T12:18:14Z" },
        ],
        note: "Use Z as the zone designator for zero UTC offset. Future-dated timestamps will be rejected.",
      },
    },
  ]}
/>

> **Note:** Additional vertical-specific parameters may also be required depending on your account configuration. See the Vertical Parameters Reference for a complete list of available fields.

***

## Order Amount Fields

### Simple Sale Actions

For basic transactions, use the `amount` field:

<ExpandableParamTable
  params={[
    {
      name: "amount",
      description: "Transaction subtotal in decimal format. No currency symbols, commas, or special characters. Defaults to your account's functional currency.",
      required: "Conditionally Required",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only. No currency symbols or commas.",
        note: "Required for Simple Sale and Simple Lead Action Trackers. Example: 19.99",
      },
    },
    {
      name: "currency",
      description: "Three-character ISO 4217 currency code. Only include if the transaction currency differs from your account's functional currency.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-letter code",
        allowedValues: [
          { value: "USD" },
          { value: "GBP" },
          { value: "EUR" },
        ],
        note: "Refer to the Support Center for the full list of supported currency codes.",
      },
    },
  ]}
/>

### Advanced Sale Actions (Item-Based)

For orders with multiple items, use the individual item fields **or** the combined `items` field — not both.

<ExpandableParamTable
  params={[
    {
      name: "itemSku",
      description: "Product SKU for each item in the cart. Values must be alphanumeric, max 100 characters each, and must exactly match SKUs in your item lists and product catalog. Multiple values separated by semicolons.",
      required: "Conditionally Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric. Multiple values separated by semicolons. No semicolons within a value.",
        note: "Use itemSku + itemUnitPrice + itemQuantity (+ optional itemDiscount), OR use the combined items field. Example: sku123;sku456",
      },
    },
    {
      name: "itemUnitPrice",
      description: "Unit price for each item in the cart. Represents the per-unit price of each item. Multiple values separated by semicolons.",
      required: "Conditionally Required",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only. Multiple values separated by semicolons.",
        note: "Example: 10.99;19.99",
      },
    },
    {
      name: "itemQuantity",
      description: "Quantity for each item. Values must be integers greater than or equal to 1. Multiple values separated by semicolons.",
      required: "Conditionally Required",
      expandable: true,
      details: {
        type: "Integer",
        format: "Whole numbers >= 1. Multiple values separated by semicolons.",
        note: "Example: 2;1",
      },
    },
    {
      name: "itemDiscount",
      description: "Optional discount applied to each item. The discount applies to the total for the SKU — for example, a 2.56 discount on an item with quantity 2 distributes to 1.28 per unit. Multiple values separated by semicolons.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only. Multiple values separated by semicolons.",
        note: "Can be combined with a whole-order discount for orders using both item-level and order-level discounts. Example: 1.50;0",
      },
    },
    {
      name: "items",
      description: "Combined item field — an alternative to the individual itemSku / itemUnitPrice / itemQuantity fields. Each item is expressed as SKU;UnitPrice;Quantity with an optional ;Discount appended. Multiple items separated by double semicolons (;;).",
      required: "Conditionally Required",
      expandable: true,
      details: {
        type: "String",
        format: "sku;unitPrice;quantity[;discount] — multiple items separated by ;;",
        allowedValues: [
          { value: "sku123;19.99;1" },
          { value: "sku123;19.99;1;1.50  (with discount)" },
          { value: "sku123;19.99;1;;sku456;10.99;2  (multiple items)" },
          { value: "sku123;19.99;1;1.50;;sku456;10.99;2;0  (multiple with discounts)" },
        ],
        note: "Use the items field OR itemSku + itemUnitPrice + itemQuantity — not both.",
      },
    },
  ]}
/>

***

## Status and Correction Fields

<ExpandableParamTable
  params={[
    {
      name: "status",
      description: "Required for orders with open-ended locking (Pending Actions). Do not include this field if your orders do not use open-ended locking. Note: Declined status is not valid in restatements — use Order Cancellations files instead.",
      required: "Conditionally Required",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "Pending" },
          { value: "Accepted" },
        ],
        note: "Only include this field when restating orders that use open-ended locking.",
      },
    },
    {
      name: "correctionReason",
      description: "The reason for submitting the restatement. Used for internal tracking and reporting purposes.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "InvalidCreditCard" },
          { value: "UnderageCustomer" },
          { value: "Cancellation" },
          { value: "Return" },
          { value: "Other" },
        ],
        note: "Optional but recommended for audit clarity.",
      },
    },
  ]}
/>

***

## Sample CSV File

```
enterpriseId,companyId,subscriptionId,actionTrackerId,orderId,updateTime,status,itemSku,itemUnitPrice,itemQuantity,itemDiscount,currency,correctionReason,cp.customerType
1113122,5566789,264255,155,ABC123,2021-05-12T03:04:05.6-07:00,Pending,sku123,19.99,1,3.23,USD,InvalidCreditCard,Returning
```

***

## File Submission Process

<IntegrationSteps title="Submission at a Glance">
  <Step title="Prepare Your CSV File" description="Build your restatement file following the format requirements above. Validate all field formats, especially timestamps and numeric values, before submission." badge="Required" />

  <Step title="Submit Through the Data Transfer System" description="Upload your file using your designated upload method in the Data Transfer system. Contact your Client Integration Engineer if you need access credentials." badge="Required" />

  <Step title="Monitor Email Notifications" description="Watch for the Import Receipt Confirmation and the Processing Results notification. Review any failure details and resubmit corrected records as needed." badge="Required" />
</IntegrationSteps>

***

## Processing Notifications

After submitting your restatement file, you will receive two automated email notifications:

<SectionWhite>
  **1. Import Receipt Confirmation**

  Sent immediately upon submission to confirm that the system has received your file.

  ***

  **2. Order Restatements File Processed — \[Status]**

  Sent once processing is complete, with aggregated results for your file. The `[Status]` value will be one of the following:

  | Status              | Meaning                                                                                               |
  | ------------------- | ----------------------------------------------------------------------------------------------------- |
  | **Success**         | All records processed without errors.                                                                 |
  | **Partial Failure** | Some records succeeded, others failed. Review the details in the email body or attached error report. |
  | **Failure**         | All records failed to process. Correct your file and resubmit.                                        |
</SectionWhite>

***

## Troubleshooting

### File Upload Failures

| Issue                      | Resolution                                                                        |
| -------------------------- | --------------------------------------------------------------------------------- |
| Special characters in data | Remove commas and unescaped semicolons from data values                           |
| Incorrect date format      | Ensure all timestamps follow ISO 8601: `yyyy-mm-ddThh:mm:ss+/-hh:mm`              |
| Missing required fields    | Verify all mandatory fields are present and correctly formatted in the header row |

### Processing Errors

| Error                         | Resolution                                                              |
| ----------------------------- | ----------------------------------------------------------------------- |
| Locked or closed order        | Orders that are locked or closed cannot be restated                     |
| Invalid Action ID             | Verify `actionTrackerId` matches an existing commissionable transaction |
| Future-dated `updateTime`     | Update times cannot be set in the future                                |
| Non-commissionable attributes | Remove any coupon codes or parameters that would disqualify the order   |

***

## Best Practices

<FeatureGrid>
  <FeatureWhite icon="🧪" title="Test With Small Batches" description="Submit a small test file before sending large restatement batches to catch formatting issues early." />

  <FeatureWhite icon="🗂️" title="Keep Backup Copies" description="Retain copies of your original order data before submitting restatements, in case you need to reference or restore previous values." />

  <FeatureWhite icon="📝" title="Document Correction Reasons" description="Use the correctionReason field consistently. This improves audit trails and makes it easier to investigate discrepancies later." />

  <FeatureWhite icon="✔️" title="Validate Before Submitting" description="Check all data formats — especially timestamps, numeric fields, and SKU values — before submission to avoid unnecessary processing errors." />

  <FeatureWhite icon="📬" title="Monitor Processing Results" description="Review every processing notification and address failed records promptly to keep commission data accurate and up to date." />
</FeatureGrid>

<br />

<br />

OLD CONTENT:

# Order Restatements Guide

## Overview

Order restatements allow you to update or correct commission-eligible transactions that have already been tracked in the system. When you need to modify order details like amounts, item information, or other transaction attributes, restatements provide a way to ensure accurate commission calculations.

> **Important**: Restatements completely overwrite existing order data. The updated information you provide will replace all current order details.

## When to Use Order Restatements

Use order restatements when you need to:

* Correct transaction amounts due to returns, exchanges, or pricing adjustments
* Update item-level details for multi-item orders
* Fix data entry errors in previously submitted orders
* Add missing information to existing transactions

## Restatement Rules and Limitations

Before creating your restatement file, review these critical requirements:

### ✅ What You Can Do

* Update any order that is not locked or closed
* Modify orders originally submitted through any tracking method (Universal Tag, batch file, or server-to-server)
* Change order amounts, item details, and custom parameters
* Update orders with "Pending" or "Accepted" status

### ❌ What You Cannot Do

* Change key identifying fields (Enterprise ID, Order ID, Action ID)
* Modify which publisher receives commission
* Convert non-commissionable orders to commissionable (submit as new orders instead)
* Use future dates in the update time field
* Include attributes that would make a commissionable order non-commissionable

> **Warning**: If your restatement includes excluded coupon codes or other attributes that would make an order non-commissionable, the entire restatement will fail.

## File Format Requirements

### File Structure

Create your restatement file as a CSV (comma-separated values) format with:

* **Header row**: Contains all field names
* **Body rows**: Contains corresponding data values
* **Character encoding**: UTF-8 recommended

### Required Fields

Every restatement file must include these fields:

| Field Name        | Description                                                         | Example                       |
| ----------------- | ------------------------------------------------------------------- | ----------------------------- |
| `companyId`       | Your Company ID (CID)                                               | `123456`                      |
| `enterpriseId`    | Your account number                                                 | `253253984`                   |
| `subscriptionId`  | Provided Subscription ID for your data file                         | `224468`                      |
| `actionTrackerId` | Assigned Action ID for the transaction                              | `5634`                        |
| `orderId`         | Your unique order identifier (max 96 characters, alphanumeric only) | `Order1456`                   |
| `updateTime`      | Timestamp in ISO 8601 format                                        | `2021-05-12T03:04:05.6-07:00` |

> **Note**: Additional vertical-specific parameters may also be required depending on your account configuration. See the [Vertical Parameters Reference](vertical-parameters-reference) for a complete list of available fields.

### Date and Time Format

Use ISO 8601 standard format for all timestamps:

* Format: `yyyy-mm-ddThh:mm:ss+/-hh:mm`
* Example: `2021-05-12T03:04:05.6-07:00`
* **Note**: Future dates are not accepted

## Order Amount Fields

### Simple Sale Actions

For basic transactions, use the `amount` field:

| Field Name | Description                                                       | Example |
| ---------- | ----------------------------------------------------------------- | ------- |
| `amount`   | Transaction subtotal in decimal format                            | `19.99` |
| `currency` | Three-character currency code (if different from account default) | `USD`   |

### Advanced Sale Actions (Item-Based)

For orders with multiple items, use these item-specific fields:

| Field Name      | Description                                      | Example         |
| --------------- | ------------------------------------------------ | --------------- |
| `itemSku`       | Product SKUs separated by semicolons             | `sku123;sku456` |
| `itemUnitPrice` | Unit prices separated by semicolons              | `10.99;19.99`   |
| `itemQuantity`  | Quantities (integers ≥1) separated by semicolons | `2;1`           |
| `itemDiscount`  | Optional item discounts separated by semicolons  | `1.50;0`        |

#### Alternative: Combined Items Field

You can also use the `items` field to combine all item information:

```
Single item: sku123;19.99;1
Multiple items: sku123;19.99;1;;sku456;10.99;2
With discounts: sku123;19.99;1;1.50;;sku456;10.99;2;0
```

## Status and Correction Fields

| Field Name         | Description                                                                                                          | Valid Values                                                               |
| ------------------ | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `status`           | Required for orders with open-ended locking. Do not include this field if your orders do not use open-ended locking. | `Pending`, `Accepted`                                                      |
| `correctionReason` | Reason for the restatement                                                                                           | `InvalidCreditCard`, `UnderageCustomer`, `Cancellation`, `Return`, `Other` |

## Custom Parameters

Add custom tracking parameters by prefixing field names with `cp.`:

* Header: `cp.customFieldName`
* Example: `cp.customerType`, `cp.campaignSource`

## Sample CSV File

```csv
enterpriseId,companyId,subscriptionId,actionTrackerId,orderId,updateTime,status,itemSku,itemUnitPrice,itemQuantity,itemDiscount,currency,correctionReason,cp.customerType
1113122,5566789,264255,155,ABC123,2021-05-12T03:04:05.6-07:00,Pending,sku123,19.99,1,3.23,USD,InvalidCreditCard,Returning
```

## File Submission Process

1. **Prepare your CSV file** following the format requirements above
2. **Submit through the Data Transfer system** using your designated upload method
3. **Monitor email notifications** for processing status updates

## Processing Notifications

After submitting your restatement file, you'll receive automated email notifications:

### 1. Import Receipt Confirmation

Confirms that the system has received your file submission.

### 2. Processing Results Notification

Subject line format: "Order Restatements File Processed - [Status]"

**Status Types:**

* **Success**: All records processed without errors
* **Partial Failure**: Some records succeeded, others failed
* **Failure**: All records failed to process

The results email includes:

* Aggregated processing statistics
* Details about any failed records
* Attached error report (for partial failures or complete failures)

## Troubleshooting Common Issues

### File Upload Failures

* **Special characters**: Remove commas, semicolons (except as field separators), and other formatting characters from data values
* **Date format**: Ensure all timestamps follow ISO 8601 format
* **Required fields**: Verify all mandatory fields are present and properly formatted

### Processing Errors

* **Locked orders**: Cannot restate orders that are locked or closed
* **Invalid Action IDs**: Verify the `actionTrackerId` matches an existing commissionable transaction
* **Future dates**: Update times cannot be in the future
* **Non-commissionable attributes**: Remove any coupon codes or parameters that would make the order non-commissionable

## Best Practices

1. **Test with small batches** before submitting large restatement files
2. **Keep backup copies** of your original order data
3. **Document correction reasons** clearly for audit purposes
4. **Validate data formats** before submission to avoid processing errors
5. **Monitor processing results** and address any failed records promptly

## Related Resources

* **Data Transfer System Setup**: Contact your Client Integration Engineer for access credentials
* **Supported Currency Codes**: Check the Support Center for current list
* **Custom Parameter Guidelines**: Review your account settings for approved custom fields

***

_For technical support with order restatements, contact your Client Integration Engineer or submit a support ticket through the platform._

# SEO Metadata for Order Restatements Guide

## Meta Description

Complete order restatements guide with CSV file format, field requirements, and processing rules. Update affiliate commission-eligible transactions accurately.

## SEO Title

Order Restatements CSV File Guide | Commission Junction

## Primary Keywords

* Order restatements CSV
* Commission Junction restatements
* Affiliate order corrections
* CSV order restatements
* Order restatement file format
* Commission adjustments CSV
* Affiliate transaction updates
* Order modification tracking

## Long-tail Keywords

* How to create order restatements CSV file
* Commission Junction order restatements format
* Affiliate order correction CSV template
* Order restatement file requirements
* CSV format for order corrections
* Affiliate commission restatement process
* Order data correction file structure

## Content Tags

* CSV File Format
* Data Processing
* Commission Tracking
* Affiliate Marketing
* Order Management
* File Import
