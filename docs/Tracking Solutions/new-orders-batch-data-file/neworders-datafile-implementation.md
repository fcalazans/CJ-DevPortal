---
title: Implementation
deprecated: false
hidden: true
metadata:
  title: New Orders Data File Implementation Guide | CJ Developer Portal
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
next:
  pages:
    - slug: neworders-datafile-testing-and-validation
      title: New Orders Data File - Testing & Validation
      type: basic
---
# Building Your New Orders File

<PreflightNote
  items={[
    "Each order requires a unique combination of actionTrackerId, enterpriseId, subscriptionId, and orderId to be processed.",
    "Replace all placeholder values with your actual data. Brackets are for illustration only and should not appear in your final file.",
    "Orders must use past dates — future event times are not accepted.",
    "Only CSV (Comma Separated Values) format is accepted. Do not include commas within field values, as they will break parsing."
  ]}
/>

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
          { label: "Example", value: "1234567" },
        ],
        note: "This value never changes. Locate it under Account > Settings in your CJ Account Manager dashboard.",
      },
    },
    {
      name: "pageType",
      description: "The type of page where the tag is deployed. Drives page-level segmentation and cross-channel journey tracking.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "PageType",
        allowedValues: [
          { value: "homepage" },
          { value: "product" },
          { value: "category" },
          { value: "cart" },
          { value: "confirmation" },
          { value: "other" },
        ],
        note: "See the PageType reference table for the full list of accepted values. Mismatched values will skew funnel attribution reporting.",
      },
    },
    {
      name: "referringChannel",
      description: "The marketing channel that referred the user before they arrived at your site. Only populate this on the landing page of the session.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "Affiliate" },
          { value: "Display" },
          { value: "Social" },
          { value: "Search" },
          { value: "Email" },
          { value: "Direct_Navigation" },
        ],
        note: "This field only needs to be populated on the page where the user first arrives. For Cross Channel Journey tracking, use the exact values shown above",
      },
    },
    {
      name: "cartSubtotal",
      description: "The subtotal of the shopping cart. Only populate this parameter on cart pages.",
      required: "Optional",
      expandable: false,
      details: {
        type: "Decimal",
        format: "Decimal number, max 2 decimal places",
        examples: [
          { label: "Example", value: "89.99" },
          { label: "Example", value: "124.50" },
        ],
        note: "Do not include taxes, shipping costs, or fees. Pass the pre-tax, pre-shipping subtotal only to ensure consistent cross-session data.",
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

<DataFileExample
  title="Orders Data File - Sample CSV"
  meta="UTF-8 · comma-delimited"
  verticals={{
    Retail: {
      description: "Standard e-commerce order with line items, quantities, and subtotals.",
      fields: [
        { key: "enterpriseId", note: "Your CJ Enterprise ID." },
        { key: "actionTrackerId", note: "CJ Action Tracker ID for this transaction type." },
        { key: "orderId", note: "Your internal unique order identifier." },
        { key: "cjEvent", note: "CJ click ID captured from the affiliate URL parameter." },
        { key: "eventDate", note: "ISO 8601 UTC timestamp of the order event." },
        { key: "amount", note: "Order subtotal excluding tax and shipping." },
        { key: "currency", note: "ISO 4217 currency code." },
        { key: "itemSku", note: "Manufacturer or retailer SKU." },
        { key: "itemQty", note: "Integer quantity of units ordered." },
        { key: "itemUnitPrice", note: "Unit price at time of purchase." },
        { key: "itemDiscount", note: "Per-unit discount applied. Use 0.00 if none." },
        { key: "coupon", note: "Promotional code applied at checkout, if any." },
      ],
      rows: [
        {
          enterpriseId: "1234567",
          actionTrackerId: "398210",
          orderId: "ORD-100421",
          cjEvent: "abc123def456",
          eventDate: "2025-06-15T14:22:00Z",
          amount: "149.98",
          currency: "USD",
          itemSku: "SKU-BLK-LG",
          itemQty: "2",
          itemUnitPrice: "74.99",
          itemDiscount: "0.00",
          coupon: "SUMMER10",
        },
        {
          enterpriseId: "1234567",
          actionTrackerId: "398210",
          orderId: "ORD-204532",
          cjEvent: "abc123def456",
          eventDate: "2025-06-14T19:11:00Z",
          amount: "51",
          currency: "USD",
          itemSku: "SKU-GRN-SM",
          itemQty: "4",
          itemUnitPrice: "24.99",
          itemDiscount: "20.00",
          coupon: "SUMMER10",
        },
      ],
    },
    Travel: {
      description: "Booking confirmation for flights, hotels, or packages.",
      fields: [
        { key: "enterpriseId", note: "Your CJ Enterprise ID." },
        { key: "actionTrackerId", note: "CJ Action Tracker ID for this transaction type." },
        { key: "orderId", note: "Your internal unique booking or reservation ID." },
        { key: "cjEvent", note: "CJ click ID captured from the affiliate URL parameter." },
        { key: "eventDate", note: "ISO 8601 UTC timestamp of booking confirmation." },
        { key: "amount", note: "Total booking value before taxes and fees." },
        { key: "currency", note: "ISO 4217 currency code." },
        { key: "destinationCountry", note: "Customer service destination country code, per ISO 3166-1 alpha 3 country code (USA, GBR, etc...)." },
        { key: "startDateTime", note: "Start of item duration (check-out date/time, departure date/time, contract end date/time, etc)." },
        { key: "endDateTime", note: "End of item duration (check-out date/time, departure date/time, contract end date/time, etc)." },
        { key: "guests", note: "Total number of travelers or guests on the booking." },
        { key: "class", note: "Service tier: economy, business, first, standard, premium." },
      ],
    rows: [
      {
        enterpriseId: "1234567",
        actionTrackerId: "441820",
        orderId: "BKG-55021",
        cjEvent: "trvl001abc",
        eventDate: "2025-06-15T09:10:00Z",
        amount: "1284.00",
        currency: "USD",
        destinationCountry: "GBR",
        startDateTime: "2025-07-25T00:00:00Z",
        endDateTime: "2025-08-04T00:00:00Z",
        guests: "2",
        class: "economy",
      },
      {
        enterpriseId: "1234567",
        actionTrackerId: "441820",
        orderId: "BKG-55022",
        cjEvent: "trvl002xyz",
        eventDate: "2025-06-15T14:45:00Z",
        amount: "3450.00",
        currency: "USD",
        destinationCountry: "FRA",
        startDateTime: "2025-09-01T00:00:00Z",
        endDateTime: "2025-09-08T00:00:00Z",
        guests: "1",
        class: "business",
      },
    ],
    },
    Finance: {
      description: "Account opening or loan application approval with product and term details.",
      fields: [
        { key: "enterpriseId", note: "Your CJ Enterprise ID." },
        { key: "actionTrackerId", note: "CJ Action Tracker ID for this transaction type." },
        { key: "orderId", note: "Your internal unique application or account ID." },
        { key: "cjEvent", note: "CJ click ID captured from the affiliate URL parameter." },
        { key: "eventDate", note: "ISO 8601 UTC timestamp of account open or approval." },
        { key: "fundedAmount", note: "Approved credit limit or loan amount in the stated currency." },
        { key: "currency", note: "ISO 4217 currency code." },
        { key: "applicationStatus", note: "Accepted values: credit-card, personal-loan, savings, mortgage." },
        { key: "contractLength", note: "Loan or promotional term length in months." },
        { key: "apr", note: "Annual percentage rate as a decimal string (e.g. 0.1999 = 19.99%)." },
      ],
    rows: [
      {
        enterpriseId: "1234567",
        actionTrackerId: "512930",
        orderId: "APP-20091",
        cjEvent: "fin001abc",
        eventDate: "2025-06-15T08:05:00Z",
        fundedAmount: "10000.00",
        currency: "USD",
        applicationStatus: "approved",
        contractLength: "12",
        apr: "0.1999",
      },
      {
        enterpriseId: "1234567",
        actionTrackerId: "512930",
        orderId: "APP-20092",
        cjEvent: "fin002def",
        eventDate: "2025-06-15T11:32:00Z",
        fundedAmount: "25000.00",
        currency: "USD",
        applicationStatus: "instant_approved",
        contractLength: "36",
        apr: "0.0849",
      },
    ],
    },
  }}
/>

# How to Upload

<DataFileUpload />

<br />

<br />
