---
title: Implementation
deprecated: false
hidden: true
metadata:
  title: New Orders API Implementation Guide | CJ Developer Portal
  description: >-
    A technical implementation guide for CJ's New Orders API createOrders
    GraphQL mutation, including the full schema, all supported parameters,
    item-level field definitions, and cURL and GraphQL request/response
    examples.
  keywords:
    - createOrders mutation
    - GraphQL mutation
    - CJ New Orders API
    - enterpriseId
    - actionTrackerId
    - cjEvent
    - item-level attribution
    - Situational Commissioning
    - SKU tracking
    - server-to-server API
  robots: index
next:
  pages:
    - slug: neworders-api-testing-and-validation
      title: New Orders API - Testing & Validation
      type: basic
---
# createOrders Mutation

This section covers the `createOrders` mutation — the request and response samples, all supported parameters, and code examples.

<PreflightNote
  items={[
    "Submit a maximum of 10,000 orders per request. New orders cannot include more than 100 line items per order.",
		"Event times must not be set in the future.",
    "Processing can take up to an hour. Verify orders in the Commission Detail report or Commission Detail API once processing is complete.",
    "Replace all placeholder values with your actual data. Placeholders and example values are for illustration only and should not appear in your final request."
  ]}
/>

<DynamicCodeBlock
  label="createOrders"
  language="graphql"
  snippet={`mutation {
  createOrders(newOrders: [{
    enterpriseId: {{enterpriseId}},
    actionTrackerId: {{actionTrackerId}},
    eventTime: "2026-04-07T18:08:36.089Z",
    orderId: "CJ-123",
    cjEvent: {cje cookie},
    amount: 75.48,
    discount: 10,
    coupon: "CJ-Coupon",
    currency: "USD",
    items: [
      { sku: "SKU-001", unitPrice: 29.99, quantity: 2, discount: 5.00 },
      { sku: "SKU-002", unitPrice: 15.50, quantity: 1, discount: 0.00 }
    ]
  }]) {
    orders {
      submissionId,
      orderReceivedTime,
      advertiser { enterpriseId },
      actionTracker { id },
      eventTime,
      orderId,
      cjEvent,
      amount,
      discount,
      coupon,
      currency,
      items {
        sku,
        unitPrice,
        quantity,
        discount
      }
    }
    errors {
      message, fields
    }
  }
}`}
  params={[
    { key: "enterpriseId", fallback: "{enterpriseId}" },
    { key: "actionTrackerId", fallback: "{actionTrackerId}" }
  ]}
/>

<DynamicCodeBlock
  label="cURL"
  language="bash"
  snippet={`curl 'https://tracking.api.cj.com/graphql' \\
  -X POST \\
  -H 'Authorization: Bearer <your-personal-access-token>' \\
  -H 'Content-Type: application/json' \\
  -d '{"query":"mutation { createOrders(newOrders: [{ enterpriseId: {{enterpriseId}}, actionTrackerId: {{actionTrackerId}}, eventTime: \\"2026-04-07T18:08:36.089Z\\", orderId: \\"CJ-123\\", cjEvent: \\"{cje cookie}\\", amount: 75.48, discount: 10.00, coupon: \\"CJ-Coupon\\", currency: \\"USD\\", items: [{ sku: \\"SKU-001\\", unitPrice: 29.99, quantity: 2, discount: 5.00 }, { sku: \\"SKU-002\\", unitPrice: 15.50, quantity: 1, discount: 0.00 }] }]) { orders { submissionId orderReceivedTime advertiser { enterpriseId } actionTracker { id } eventTime orderId cjEvent amount discount coupon currency items { sku unitPrice quantity discount } } errors { message fields } } }"}'`}
  params={[
    { key: "enterpriseId", fallback: "{enterpriseId}" },
    { key: "actionTrackerId", fallback: "{actionTrackerId}" }
  ]}
/>

## createOrders Parameters

<ExpandableParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID. A static value provided by CJ and unique to your account.",
      required: "Required",
      expandable: false,
      details: {
        type: "Integer",
        format: "Numeric",
        examples: [{ value: "1588519" }],
        note: "Locate this under Account > Settings in your CJ Account Manager dashboard. This value never changes.",
      },
    },
    {
      name: "actionTrackerId",
      description: "The CJ Action Tracker ID that identifies which action this order should be attributed to. Provided by CJ — each account may have multiple action trackers.",
      required: "Required",
      expandable: false,
      details: {
        type: "Integer",
        examples: [{ value: "494152" }],
        note: "The Action ID must belong to the same account as the Enterprise ID provided in the request.",
      },
    },
    {
      name: "eventTime",
      description: "The date and time the order was placed. Must not be in the future.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 8601 datetime in UTC",
        examples: [
          { value: "2024-01-15T18:08:36.089Z" },
        ],
        note: "Orders with an eventTime in the future will fail field-level validation.",
      },
    },
    {
      name: "orderId",
      description: "A unique identifier for the order in your system, such as an order number or invoice ID. Used to reconcile orders between your system and CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, dashes, and underscores only",
        examples: [
          { value: "ORD-2024-001234" },
          { value: "INV_987654" },
        ],
        note: "A unique order is defined by the combination of Order ID + Action ID + Enterprise ID. Do not include PII such as email addresses.",
      },
    },
    {
      name: "cjEvent",
      description: "The CJ Event ID used to attribute the order to the correct publisher. This is the primary attribution signal — use this whenever available.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: "7166ddf3b35b11eb834200a10a1eb972" },
        ],
        note: "Read this value from the cje cookie stored on your site. If cjEvent, AID, and PID are all provided, cjEvent takes precedence. If none are provided, the order will be accepted but will fail during processing.",
      },
    },
    {
      name: "amount",
      description: "The order total in the currency specified. Do not include shipping or tax.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Float",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: "89.97" },
          { value: "124.50" },
        ],
        note: "If a currency other than your functional currency is specified, CJ converts the amount automatically using current exchange rates.",
      },
    },
    {
      name: "currency",
      description: "Three-letter ISO 4217 currency code for the order amount. Defaults to the advertiser's functional currency if omitted.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-letter code",
        examples: [
          { value: "USD" },
          { value: "GBP" },
          { value: "EUR" },
        ],
        note: "If omitted, the transaction defaults to your account's functional currency.",
      },
    },
    {
      name: "discount",
      description: "Total discount applied to the order as a whole. Use for cart-level promotions such as a percentage off the entire order.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Float",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: "10.00" },
          { value: "5.50" },
        ],
        note: "For item-level discounts, use the discount field within each item in the items array instead.",
      },
    },
    {
      name: "coupon",
      description: "The coupon or voucher code applied to the transaction.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: "SAVE10" },
          { value: "WELCOME20" },
        ],
        note: "Omit this field if no coupon was applied.",
      },
    },
    {
      name: "items",
      description: "Array of line items in the order. Enables item-level attribution, Situational Commissioning, and advanced Insights reporting.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Array[OrderItemInput]",
        note: "Maximum 100 items per order. Each item must include sku, unitPrice, and quantity. See Item-Level Parameters below.",
      },
    },
  ]}
/>

## Item-Level Parameters

<ExpandableParamTable
  params={[
    {
      name: "sku",
      description: "The product identifier for the individual item purchased, such as a SKU or product ID.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, dashes, and underscores only",
        examples: [
          { value: "SKU-001" },
          { value: "PROD_4521" },
        ],
        note: "Maximum 100 characters. Spaces and special characters are not permitted. Maximum 100 items per order.",
      },
    },
    {
      name: "unitPrice",
      description: "The price of a single unit of the item. Do not multiply by quantity.",
      required: "Required",
      expandable: true,
      details: {
        type: "Float",
        format: "Numeric only — no currency symbols or commas",
        examples: [
          { value: "29.99" },
          { value: "3.00" },
        ],
        note: "Pass the price of one item regardless of quantity. For two items at 3.00 each, pass 3.00 — not 6.00.",
      },
    },
    {
      name: "quantity",
      description: "The number of units purchased for this item.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        format: "Whole numbers only",
        examples: [
          { value: "1" },
          { value: "3" },
        ],
        note: "Decimal quantities are not supported. For example, quantity=1.0 is read as quantity=10.",
      },
    },
    {
      name: "discount",
      description: "Discount applied to this specific item. Use for product-level promotions such as a sale price on an individual SKU.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Float",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: "5.00" },
        ],
        note: "The discount is divided evenly across all units. A 5.00 discount on 2 units at 10.00 each reduces each unit to 7.50, giving a subtotal of 15.00.",
      },
    },
  ]}
/>

## Attribution Parameters

When `cjEvent` is not available, you may optionally provide an Ad ID (AID) and Promotional Property ID (PID) for attribution. If `cjEvent` and AID/PID are all passed, `cjEvent` takes precedence and AID/PID are ignored.

<ExpandableParamTable
  params={[
    {
      name: "adId",
      description: "Link ID that is passed in the click-through to your site.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        note: "If none of cjEvent, aid, or pid are passed, the order will be accepted by the API but will fail during processing.",
      },
    },
    {
      name: "promotionalPropertyId",
      description: "Promotional Property ID. Referring Publisher promotional Id value that is passed in the click-through to your site.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        note: "Must be passed together with aid for fallback attribution.",
      },
    },
    {
      name: "sid",
      description: "Shopper ID (alphanumeric value) required if passed on click-through. This value is supplied by the publisher and passed in the click-through URL.",
      required: "Optional",
      expandable: true,
      details: {
        type: "alphanumeric",
        note: "The format is a text string of no more than 64 characters and is case sensitive.",
      },
    },
  ]}
/>

## Example Requests

```graphql Retail
mutation {
  createOrders(newOrders: [{
    enterpriseId: 1234567,
    actionTrackerId: 123456,
    eventTime: "2026-01-18T11:00:00.000Z",
    orderId: "ORD2026-001234",
    cjEvent: "7166ddf3b35b11eb834200a10a1eb972",
    amount: 89.97,
    discount: 10.00,
    coupon: "SAVE10",
    currency: "USD",
    verticalParameters: {
      customerStatus: "New",
      brand: "CJ",
      loyaltyStatus: "Yes"
    },
    items: [
      { sku: "SKU-001", unitPrice: 29.99, quantity: 2, discount: 5.00 },
      { sku: "SKU-002", unitPrice: 15.50, quantity: 1, discount: 0.00 }
    ]
  }]) {
    orders { submissionId, orderReceivedTime, orderId, amount,
             items { sku, unitPrice, quantity, discount }
    }
    errors { message, fields }
  }
}
```
```graphql Travel - Flights
mutation {
  createOrders(newOrders: [{
    enterpriseId: 1234567,
    actionTrackerId: 123456,
    eventTime: "2026-02-02T18:00:00.000Z",
    orderId: "BOOKING-YN25890C",
    cjEvent: "7166ddf3b35b11eb834200a10a1eb972",
    amount: 603.94,
    discount: 0,
    currency: "USD",
    verticalParameters: {
      flightType: "round_trip",
			iata: "LAX,SEA",
      originCity: "Los Angeles",
      originState: "CA",
      destinationCity: "Seattle",
      destinationState: "WA",
      startDateTime: "2026-05-15T00:00:00.000Z",
			endDateTime: "2026-05-15T10:00:00.000Z"
    },
    items: [
      { sku: "FLIGHT-001", unitPrice: 578.94, quantity: 1, discount: 0.00 },
      { sku: "SEAT-UPG", unitPrice: 25.00, quantity: 1, discount: 0.00 }
    ]
  }]) {
    orders { submissionId, orderId,
             verticalParameters { flightType, iata, originCity, destinationCity, endDateTime }
    }
    errors { message, fields }
  }
}
```
```graphql Travel - Hotels
mutation {
  createOrders(newOrders: [{
    enterpriseId: 1234567,
    actionTrackerId: 123456,
    eventTime: "2026-02-02T18:00:00.000Z",
    orderId: "HT-2208",
    cjEvent: "7166ddf3b35b11eb834200a10a1eb972",
    amount: 347.29,
    discount: 0,
    currency: "USD",
    verticalParameters: {
      guests: "3",
      roomType: "standard",
      rooms: "1",	
      brand: "hotel-name",
			startDateTime: "2026-06-02T00:00:00.000Z",
			endDateTime: "2026-06-10T00:00:00.000Z"
    },
    items: [
      { sku: "HOTEL-001", unitPrice: 347.29, quantity: 1, discount: 0.00 }
    ]
  }]) {
    orders { submissionId, orderId, amount,
             verticalParameters { brand, endDateTime }
    }
    errors { message, fields }
  }
}
```
```graphql Finance - Account Open
mutation {
  createOrders(newOrders: [{
    enterpriseId: 1234567,
    actionTrackerId: 123456,
    eventTime: "2026-03-15T18:00:00.000Z",
    orderId: "CHK00482231",
    cjEvent: "7166ddf3b35b11eb834200a10a1eb972",
    amount: 0,
    currency: "USD"
    verticalParameters: {
      applicationStatus: "approved",
      fundedAmount: 2000,
    }
  }]) {
    orders { submissionId, orderId }
    errors { message, fields }
  }
}
```
```graphql Network Services
mutation {
  createOrders(newOrders: [{
    enterpriseId: 1234567,
    actionTrackerId: 123456,
    eventTime: "2026-01-18T11:00:00.000Z",
    orderId: "23992123",
    cjEvent: "7166ddf3b35b11eb834200a10a1eb972",
    amount: 89.98,
    discount: 10.00,
    currency: "USD",
    verticalParameters: {
      annualFee: 9.99,
      contractLength: 12,
      contractType: "fios"
    },
    items: [
      { sku: "internet-fios", unitPrice: 59.99, quantity: 1, discount: 0 },
      { sku: "tv-bundle", unitPrice: 29.99, quantity: 1, discount: 0 }
    ]
  }]) {
    orders { submissionId, orderId, amount, cjEvent, currency
             items { sku, unitPrice, quantity, discount }
    }
    errors { message, fields }
  }
}
```

## Example Responses

```json Retail
{
  "data": {
    "createOrders": {
      "orders": [
        {
          "submissionId": "7c2a7e50-92a4-11ea-bb37-0242ac130002",
          "orderReceivedTime": "2026-01-18T11:02:00.000Z",
          "orderId": "ORD2024-001234",
          "amount": 89.97,
          "items": [
            { "sku": "SKU-001", "unitPrice": 29.99, "quantity": 2, "discount": 5.00 },
            { "sku": "SKU-002", "unitPrice": 15.50, "quantity": 1, "discount": 0 }
          ]
        }
      ],
      "errors": null
    }
  }
}
```
```json Travel - Flights
{
  "data": {
    "createOrders": {
      "orders": [
        {
          "submissionId": "19fdbe99-9220-11ea-8141-00000a00011b",
          "orderId": "BOOKING-YN25890C",
          "verticalParameters": {
            "flightType": "round_trip",
            "iata": "LAX,SEA",
            "originCity": "Los Angeles",
            "destinationCity": "Seattle",
						"endDateTime": "2026-05-15T10:00:00.000Z"
          }
        }
      ],
      "errors": null
    }
  }
}
```
```json Travel - Hotels
{
  "data": {
    "createOrders": {
      "orders": [
        {
          "submissionId": "ab3d0d38-339f-11f1-92fa-99dbecce353f",
          "orderId": "HT-2208",
          "amount": 347.29,
          "verticalParameters": {
            "brand": "hotel-name",
						"endDateTime: "2026-06-10T00:00:00.000Z"
          }
        }
      ],
      "errors": null
    }
  }
}
```
```json Finance - Account Open
{
  "data": {
    "createOrders": {
      "orders": [
        {
          "submissionId": "4f8e3120-c651-11ee-864c-00155d011f08",
          "orderId": "CHK00482231"
        }
      ],
      "errors": null
    }
  }
}
```
```json Network Services
{
  "data": {
    "createOrders": {
      "orders": [
        {
          "submissionId": "b27a6c40-153b-11ef-92e1-325096b39f47",
          "orderId": "23992123",
          "amount": 89.98,
          "cjEvent": "7166ddf3b35b11eb834200a10a1eb972",
					"currency": "USD",
          "items": [
            { sku: "internet-fios", unitPrice: 59.99, quantity: 1, discount: 0 },
            { sku: "tv-bundle", unitPrice: 29.99, quantity: 1, discount: 0 }	
          ]
        }
      ],
      "errors": null
    }
  }
}
```

# Error Handling

<SectionWhite anchor="errors">
  The API returns immediate errors for issues related to authentication, schema, authorization, and field-level validation. Errors are returned in this order — fix each layer before the next becomes visible.

  <AdvancedTable
    data={[
      { "Category": "Authentication", "Description": "Missing authentication token", "Error Message": "Missing Token" },
      { "Category": "Authentication", "Description": "Invalid authentication token", "Error Message": "Invalid Token" },
      { "Category": "Authorization", "Description": "Enterprise ID not associated with the token provided", "Error Message": "Unauthorized" },
      { "Category": "Malformed Request", "Description": "Incorrectly formatted request body", "Error Message": "Invalid Syntax" },
      { "Category": "Schema Validation", "Description": "Missing required fields", "Error Message": "Validation error of type WrongType: argument ... is missing required fields" },
      { "Category": "Schema Validation", "Description": "Incorrect data format or type", "Error Message": "Validation error of type WrongType: argument ... is not a valid $FIELD_TYPE" },
      { "Category": "Field Validation", "Description": "Order contains more than 100 items", "Error Message": "Order may not have more than 100 items" },
      { "Category": "Field Validation", "Description": "Event time or update time is in the future", "Error Message": "Order may not have a eventTime/updateTime in the future" },
      { "Category": "Generic", "Description": "Excessive load on CJ system. Reduce batch size to 10,000 or fewer records.", "Error Message": "504 error code" },
    ]}
  />

  **Processing errors** — failures that occur after a successful API receipt — will not appear in Commission Detail reporting. Contact your CJ team member if orders are accepted but not appearing in reports.
</SectionWhite>
