---
title: Restatements
deprecated: false
hidden: false
icon: far fa-up-right-and-down-left-from-center
metadata:
  robots: index
---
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