---
title: Implementation (test)
deprecated: false
hidden: true
metadata:
  robots: index
---
# Building Your New Orders File

This section covers the file structure, all supported fields, item-level data formats, and a complete file example.

<PreflightNote
  items={[
    "Obtain your Company ID (companyId), Subscription ID (subscriptionId), and Action Tracker ID (actionTrackerId) from your CJ team before building your file.",
    "Every field listed in the header row must have a corresponding value in each data row. Use a placeholder value if data is unavailable for a given field.",
    "Only one Subscription ID and Enterprise ID combination is accepted per file.",
    "Do not include characters that break your file format — for example, unescaped commas in a CSV file.",
    "Custom Parameters can be included by prepending cp. to the parameter name (e.g., cp.mkt_channel).",
    "Replace all placeholder values with your actual data. Angle brackets are for illustration only and should not appear in your final file."
  ]}
/>

## Header Row

The first row of your file must contain the field names you intend to submit. Only include fields you are populating — unused fields do not need to appear in the header. The order of columns in the header determines the order of values in every data row.

## Body Fields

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

## Vertical Parameter Fields

Vertical parameter fields are optional and used to pass industry-specific data for advanced Insights reporting and Situational Commissioning. Include them in your header row and populate the corresponding values in each data row.

<FilterableParamTable
  description="All vertical parameter fields are optional. Include only the fields relevant to your business vertical and action type."
  columns={[
    { key: "field", label: "Field", isCode: true },
    { key: "vertical", label: "Vertical" },
  ]}
  filters={[
    {
      key: "vertical",
      label: "Vertical",
      options: ["Retail", "Travel", "Finance", "All"],
    },
  ]}
  searchKeys={["field"]}
  rows={[
    { field: "advertiserVertical", vertical: "All" },
    { field: "brand", vertical: "All" },
    { field: "businessUnit", vertical: "All" },
    { field: "campaignName", vertical: "All" },
    { field: "category", vertical: "All" },
    { field: "countryCode", vertical: "All" },
    { field: "couponDiscount", vertical: "All" },
    { field: "couponType", vertical: "All" },
    { field: "customerCountry", vertical: "All" },
    { field: "customerSegment", vertical: "All" },
    { field: "customerStatus", vertical: "All" },
    { field: "customerType", vertical: "All" },
    { field: "itemId", vertical: "All" },
    { field: "itemName", vertical: "All" },
    { field: "itemType", vertical: "All" },
    { field: "margin", vertical: "All" },
    { field: "marketingChannel", vertical: "All" },
    { field: "orderSubtotal", vertical: "All" },
    { field: "paymentMethod", vertical: "All" },
    { field: "platformId", vertical: "All" },
    { field: "pointOfSale", vertical: "All" },
    { field: "preorder", vertical: "All" },
    { field: "promotion", vertical: "All" },
    { field: "promotionAmount", vertical: "All" },
    { field: "promotionConditionThreshold", vertical: "All" },
    { field: "promotionConditionType", vertical: "All" },
    { field: "promotionEnds", vertical: "All" },
    { field: "promotionStarts", vertical: "All" },
    { field: "promotionType", vertical: "All" },
    { field: "quantity", vertical: "All" },
    { field: "state", vertical: "All" },
    { field: "taxAmount", vertical: "All" },
    { field: "taxType", vertical: "All" },
    { field: "upsell", vertical: "All" },
    { field: "bookingDate", vertical: "Travel" },
    { field: "bookingStatus", vertical: "Travel" },
    { field: "bookingValuePostTax", vertical: "Travel" },
    { field: "bookingValuePreTax", vertical: "Travel" },
    { field: "carOptions", vertical: "Travel" },
    { field: "city", vertical: "Travel" },
    { field: "class", vertical: "Travel" },
    { field: "confirmationNumber", vertical: "Travel" },
    { field: "cruiseType", vertical: "Travel" },
    { field: "delivery", vertical: "Travel" },
    { field: "destinationCity", vertical: "Travel" },
    { field: "destinationCountry", vertical: "Travel" },
    { field: "destinationId", vertical: "Travel" },
    { field: "destinationState", vertical: "Travel" },
    { field: "domestic", vertical: "Travel" },
    { field: "dropoffIata", vertical: "Travel" },
    { field: "duration", vertical: "Travel" },
    { field: "endDateTime", vertical: "Travel" },
    { field: "flightFareType", vertical: "Travel" },
    { field: "flightOptions", vertical: "Travel" },
    { field: "flightType", vertical: "Travel" },
    { field: "flyerMiles", vertical: "Travel" },
    { field: "guests", vertical: "Travel" },
    { field: "iata", vertical: "Travel" },
    { field: "itineraryId", vertical: "Travel" },
    { field: "location", vertical: "Travel" },
    { field: "minimumStayDuration", vertical: "Travel" },
    { field: "noCancellation", vertical: "Travel" },
    { field: "originCity", vertical: "Travel" },
    { field: "originCountry", vertical: "Travel" },
    { field: "originState", vertical: "Travel" },
    { field: "paidAtBookingPostTax", vertical: "Travel" },
    { field: "paidAtBookingPreTax", vertical: "Travel" },
    { field: "paymentModel", vertical: "Travel" },
    { field: "pickupIata", vertical: "Travel" },
    { field: "pickupId", vertical: "Travel" },
    { field: "port", vertical: "Travel" },
    { field: "prepaid", vertical: "Travel" },
    { field: "rating", vertical: "Travel" },
    { field: "rooms", vertical: "Travel" },
    { field: "roomType", vertical: "Travel" },
    { field: "serviceType", vertical: "Travel" },
    { field: "shipName", vertical: "Travel" },
    { field: "startDateTime", vertical: "Travel" },
    { field: "travelType", vertical: "Travel" },
    { field: "tripType", vertical: "Travel" },
    { field: "ancillarySpend", vertical: "Finance" },
    { field: "annualFee", vertical: "Finance" },
    { field: "applicationStatus", vertical: "Finance" },
    { field: "apr", vertical: "Finance" },
    { field: "aprTransfer", vertical: "Finance" },
    { field: "aprTransferTime", vertical: "Finance" },
    { field: "cardCategory", vertical: "Finance" },
    { field: "cashAdvanceFee", vertical: "Finance" },
    { field: "contractLength", vertical: "Finance" },
    { field: "contractType", vertical: "Finance" },
    { field: "creditLine", vertical: "Finance" },
    { field: "creditQuality", vertical: "Finance" },
    { field: "creditReport", vertical: "Finance" },
    { field: "fundedAmount", vertical: "Finance" },
    { field: "fundedCurrency", vertical: "Finance" },
    { field: "genre", vertical: "Finance" },
    { field: "introductoryApr", vertical: "Finance" },
    { field: "introductoryAprTime", vertical: "Finance" },
    { field: "loyaltyEarned", vertical: "Finance" },
    { field: "loyaltyFirstTimeSignup", vertical: "Finance" },
    { field: "loyaltyLevel", vertical: "Finance" },
    { field: "loyaltyRedeemed", vertical: "Finance" },
    { field: "loyaltyStatus", vertical: "Finance" },
    { field: "minimumBalance", vertical: "Finance" },
    { field: "minimumDeposit", vertical: "Finance" },
    { field: "prequalify", vertical: "Finance" },
    { field: "subscriptionFee", vertical: "Finance" },
    { field: "subscriptionLength", vertical: "Finance" },
    { field: "transferFee", vertical: "Finance" },
  ]}
/>

## File Examples

```csv Standard Order (Simple Sale)
enterpriseId,companyId,subscriptionId,actionTrackerId,orderId,eventTime,cjEvent,amount,discount,currency,coupon
112233,5566789,1234,6653,ABC123,2021-05-12T03:04:05.6-07:00,5b1a8148b3a811eb80e89e3f0a1c0e12,49.33,12.76,USD,FALLSALE
```

```csv Order with Items (Advanced Sale — Separate Fields)
enterpriseId,companyId,subscriptionId,actionTrackerId,orderId,eventTime,cjEvent,discount,currency,itemSku,itemUnitPrice,itemQuantity,itemDiscount
112233,5566789,1234,6653,ABC123,2021-05-12T03:04:05.6-07:00,5b1a8148b3a811eb80e89e3f0a1c0e12,12.76,USD,sku123;sku456,29.99;15.50,2;1,5.00;0
```

```csv Order with Items (Advanced Sale — Combined items Field)
enterpriseId,companyId,subscriptionId,actionTrackerId,orderId,eventTime,cjEvent,discount,currency,items
112233,5566789,1234,6653,ABC123,2021-05-12T03:04:05.6-07:00,5b1a8148b3a811eb80e89e3f0a1c0e12,12.76,USD,sku123;29.99;2;5.00;;sku456;15.50;1;0
```

```csv Order with Vertical Parameters (Travel)
enterpriseId,companyId,subscriptionId,actionTrackerId,orderId,eventTime,cjEvent,amount,discount,currency,coupon,advertiserVertical,bookingDate,bookingStatus,brand,cp.mkt_channel
112233,5566789,1234,6653,ABC123,2021-05-12T03:04:05.6-07:00,5b1a8148b3a811eb80e89e3f0a1c0e12,49.33,12.76,USD,FALLSALE,Travel,4/11/2021,Confirmed,HotelBookingCo,affiliate
```

# Verifying Your Submission

<SectionWhite anchor="verify">
  After submitting your file, CJ sends two email notifications:

  **CJ Import Receipt Confirmation** — confirms your file was received and queued. Receipt does not guarantee successful processing.

  **CJ New Orders File Processed** — sent after processing completes. Includes a status of Success, Partial Failure, or Failure and aggregated results. For Partial Failure or Failure results, review the details in the email body or the attached report file to identify which records failed and why before resubmitting.

  Successfully processed orders appear in the Commission Detail report. You can also access this data via the [Commission Detail API](/graphql/reference/Commission%20Detail).
</SectionWhite>
