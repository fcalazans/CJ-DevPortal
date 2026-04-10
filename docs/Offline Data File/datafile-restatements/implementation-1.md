---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
<PreflightNote
  items={[
    "Verify that the orders you intend to restate are commissionable and not locked or closed.",
    "Restatements overwrite all existing order data — always submit the complete, current state of the order, not just the fields you want to change.",
    "Do not include PII (such as email addresses) in the orderId field, and avoid special characters that may break your file format.",
    "Contact your Client Integration Engineer if you are unsure about your subscriptionId, actionTrackerId, or file submission method.",
  ]}
/>

## File Format Requirements

Create your restatement file as a **CSV (comma-separated values)** file with:

* **Header row** — lists all field names being submitted
* **Body rows** — corresponding data values for each record
* **Character encoding** — UTF-8 recommended

<Callout icon="📘">
  Custom Parameters can be included by prefixing any custom field name with `cp.` — for example, `cp.customerType` or `cp.campaignSource`.
</Callout>

***

## Body Fields

The table below lists all body fields (required and optional) supported in your ASCII file. Each header value must have a corresponding body value. Blank values can be passed for non-required fields when no data is available.

> **Note:** Do not include characters in your data that break your import format (e.g., commas inside CSV field values).

<ExpandableParamTable
  params={[
    {
      name: "companyId",
      description: "Advertiser Company ID (CID) provided by CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [{ value: "123456" }],
      },
    },
    {
      name: "enterpriseId",
      description: "Advertiser account number provided by CJ.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [{ value: "2532539845" }],
      },
    },
    {
      name: "subscriptionId",
      description: "The Subscription ID for the order restatements data file. This ID is provided by CJ. Only one Subscription ID and Enterprise ID combination is accepted per file.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [{ value: "224468" }],
      },
    },
    {
      name: "orderId",
      description: "The advertiser-supplied Order ID that identifies the transaction. Truncated after the 96th character. CJ prohibits submission of personally identifiable information — such as a full or partial email address — in this field.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Text string, max 96 characters. Use alphanumeric characters only. URL-encode any special characters or extra spaces.",
        note: "Including non-alphanumeric characters may cause errors. This field cannot be changed from the original order.",
        examples: [{ value: "Order145683" }],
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
        examples: [{ value: "5634" }],
      },
    },
    {
      name: "updateTime",
      description: "The timestamp of the restatement update. Future dates are not accepted.",
      required: "Required",
      expandable: true,
      details: {
        type: "DateTime",
        format: "ISO 8601 — yyyy-mm-ddThh24:mm:ss+/-hh:mm. Use Z as the zone designator for zero UTC offset.",
        note: "Future-dated timestamps will be rejected.",
        examples: [
          { value: "1970-03-27T12:13:14-05:00" },
          { value: "1970-03-27T12:18:14Z" },
        ],
      },
    },
    {
      name: "status",
      description: "Required for orders with open-ended locking (Pending Actions). Must be Pending or Accepted. Declined status may only be passed in Order Cancellations files, not restatements.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "Enum",
        note: "Only include this field when restating orders that use open-ended locking. Do not pass Declined here — use Order Cancellations instead.",
        allowedValues: [
          { value: "Pending" },
          { value: "Accepted" },
        ],
      },
    },
    {
      name: "correctionReason",
      description: "States the reason for restating the order. Used for internal tracking and reporting.",
      required: "No",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "InvalidCreditCard" },
          { value: "UnqualifiedLead" },
          { value: "CannotShipSoldOut" },
          { value: "DuplicateOrder" },
          { value: "ReturnedMerchandise" },
          { value: "Other" },
        ],
      },
    },
    {
      name: "amount",
      description: "The subtotal of a sale or lead-based action. All values must be in decimal format. No currency symbols, dollar signs, or commas. If not specified, prices default to the advertiser's functional currency.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only, decimal format. No currency symbols or commas.",
        note: "Required if using a Simple Sale or Simple Lead Action Tracker. The value must correspond to the associated Action Tracker ID.",
        examples: [{ value: "19.99" }],
      },
    },
    {
      name: "currency",
      description: "Three-character code representing the currency in which the transaction should be processed. Only include this field if you wish to specify a currency other than your account's functional currency.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-character currency code",
        note: "Refer to the CJ Support Center for the most current list of supported currency codes.",
        examples: [{ value: "USD" }, { value: "GBP" }, { value: "EUR" }],
      },
    },
    {
      name: "itemSku",
      description: "Item SKU for each item in the cart, for item-based (Advanced Sale Action) orders. Values must be alphanumeric, max 100 characters each, and must exactly match SKUs in your item lists and product catalog. Multiple values separated by semicolons. Cannot contain semicolons within a value.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric. Multiple values separated by semicolons. Max 100 characters per value. No semicolons within a value.",
        note: "For Approved Advanced Actions, use either itemSku + itemUnitPrice + itemQuantity (+ optional itemDiscount) OR the combined items field — not both.",
        examples: [{ value: "sku123;sku456;sku789" }],
      },
    },
    {
      name: "itemUnitPrice",
      description: "Unit price for each item in the cart, for item-based orders. Represents the per-unit price of each item. Multiple values separated by semicolons.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only. Multiple values separated by semicolons.",
        note: "For Approved Advanced Actions, use either itemSku + itemUnitPrice + itemQuantity OR the combined items field — not both.",
        examples: [{ value: "10.99;19.99;25.55" }],
      },
    },
    {
      name: "itemQuantity",
      description: "Quantity for each item in the cart, for item-based orders. Values must be integers greater than or equal to 1. Multiple values separated by semicolons.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "Integer",
        format: "Whole numbers >= 1. Multiple values separated by semicolons.",
        note: "For Approved Advanced Actions, use either itemSku + itemUnitPrice + itemQuantity OR the combined items field — not both.",
        examples: [{ value: "2;1;4" }],
      },
    },
    {
      name: "itemDiscount",
      description: "Optional item-level discount for item-based orders only. The discount amount applies to the total for each Item SKU — for example, an item with quantity 2 and a discount of 2.56 distributes 1.28 per unit. Multiple values separated by semicolons.",
      required: "No",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only. Multiple values separated by semicolons.",
        note: "Can be used in conjunction with a whole order discount field for orders that use both item-level and order-level discounts.",
        examples: [{ value: "1.50;0;3.25" }],
      },
    },
    {
      name: "items",
      description: "Combined item field — an alternative to the individual itemSku, itemUnitPrice, and itemQuantity fields. Each item is expressed as SKU;UnitPrice;Quantity with an optional ;Discount. Multiple items are separated by double semicolons (;;).",
      required: "Conditional",
      expandable: true,
      details: {
        type: "String",
        format: "SKU;unitPrice;quantity[;discount] — multiple items separated by ;;",
        note: "Use the items field OR the individual itemSku + itemUnitPrice + itemQuantity fields — not both. Item Unit Price represents the unit price after item-level discounts if itemDiscount is not passed separately. Item discount applies to the total for each SKU.",
        examples: [
          { value: "sku123;19.99;1  (single item)" },
          { value: "sku123;19.99;1;1.99  (single item with discount)" },
          { value: "sku123;19.99;1;;sku456;10.47;3  (multiple items)" },
          { value: "sku123;19.99;1;1.99;;sku456;10.47;3;2.99  (multiple items with discounts)" },
        ],
      },
    },
  ]}
/>

***

## Vertical Parameters

Vertical-specific parameters (e.g. travel, finance, retail) are not included here. To view the full list of available vertical parameters that can be appended to your restatement file, see the [Vertical Parameters](doc:vertical-parameters) page.

***

## CSV File Example

The following is a sample CSV restatement
