---
title: Restatements
deprecated: false
hidden: true
icon: far fa-arrows-repeat
metadata:
  title: >-
    CJ Order Restatements: GraphQL API Guide & Best Practices | CJ Developer
    Portal
  description: >-
    Learn how to use CJ’s GraphQL API to update or correct commissionable orders
    with order restatements. Discover rules, required parameters, code samples,
    and troubleshooting tips for server-side order updates—ensuring accurate
    commission reporting and compliance.
  keywords:
    - CJ order restatements
    - GraphQL API for CJ
    - CJ commission updates
    - restateOrders mutation
    - CJ affiliate order corrections
    - CJ order locking rules
    - CJ GraphQL code samples
    - CJ API authentication
    - CJ order status updates
    - CJ vertical parameters
    - CJ commission detail reporting
    - CJ order restatement errors
    - CJ API troubleshooting
    - CJ server-side order updates
    - CJ enterprise ID requirements
  robots: index
---
# Order Restatements

**Base URL:** `https://tracking.api.cj.com/graphql/`

Order restatements let you update or correct the attributes of a commissionable order that has not yet been locked or closed. When you send a restatement, you are sending the **full current state of the order** — CJ's system will completely overwrite the existing order with the data you provide.

***

## How Restatements Work

A restatement is not a delta update. Whatever you send in the `restateOrders` mutation becomes the new state of the order. Fields you omit will be removed. Fields you include will replace what was previously on the order.

For every restatement that successfully processes, Commission Detail reports will include two new records with two unique commission IDs — one as a full reversal of the prior state, and one representing the new state of the order.

***

## Rules for Restatements

<ExpandableParamTable
  params={[
    {
      name: "Overwrites, not deltas",
      description: "Restatements replace the entire order. CJ's system does not calculate or apply partial changes — send the complete intended state of the order.",
      required: "Rule",
      expandable: false,
    },
    {
      name: "Commissionable orders only",
      description: "Restatements can only be sent for orders that are commissionable. Non-commissionable orders cannot be restated.",
      required: "Rule",
      expandable: false,
    },
    {
      name: "Unlocked and open orders only",
      description: "Restatements cannot be sent for orders that are locked or closed.",
      required: "Rule",
      expandable: false,
    },
    {
      name: "Any original tracking method",
      description: "Restatements can be sent for orders originally reported through any method — Universal Tag, batch file, or server-to-server.",
      required: "Rule",
      expandable: false,
    },
    {
      name: "Cannot change key identifiers",
      description: "Restatements cannot change the Enterprise ID, Order ID, or Action Tracker ID of the original order.",
      required: "Rule",
      expandable: false,
    },
    {
      name: "Status required for open-ended locking",
      description: "For orders with an open-ended locking cycle, the Status field must be included in every restatement request with a value of Pending or Accepted. If Status is omitted, the request will fail at processing.",
      required: "Rule",
      expandable: true,
      details: {
        type: "OrderStatus",
        allowedValues: [
          { value: "Pending" },
          { value: "Accepted" },
        ],
        note: "The request will not fail at receipt — CJ identifies the locking cycle when processing the change, so the error will appear later. Always pass Status to avoid silent processing failures.",
      },
    },
    {
      name: "No future update times",
      description: "Restatements cannot be sent with an updateTime value set in the future.",
      required: "Rule",
      expandable: false,
    },
    {
      name: "Cannot change commissionability or publisher",
      description: "Restatements cannot change whether an order is commissionable, nor which publisher earns the commission. If you want to make a non-commissionable order commissionable, send it as a new order instead.",
      required: "Rule",
      expandable: true,
      details: {
        note: "You may include a cjEvent value in a restatement, but if it differs from the original order CJ's system will ignore the new value — the original publisher attribution is preserved.",
      },
    },
    {
      name: "Cannot include disqualifying coupon codes",
      description: "If a restatement includes an excluded or exclusive coupon code that would make the order non-commissionable, the restatement will fail and the order will not be changed.",
      required: "Rule",
      expandable: false,
    },
  ]}
/>

***

## Prerequisites

<ExpandableParamTable
  params={[
    {
      name: "Personal Access Token",
      description: "Required for authentication on every request. Obtain from the CJ Developer Portal.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Enterprise ID",
      description: "Your CJ Enterprise ID. Must match the account that owns the Action Tracker ID provided in the request.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Action Tracker ID",
      description: "The ID of the action tracker associated with the original order. Must belong to the same account as the Enterprise ID.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Order ID",
      description: "The unique identifier for the order you are restating. Must match the original order exactly.",
      required: "Required",
      expandable: false,
    },
  ]}
/>

***

## Request Parameters

### OrderRestateRequest

<ExpandableParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID. Must match the account that owns the actionTrackerId.",
      required: "Required",
      expandable: false,
      details: { type: "ID" },
    },
    {
      name: "actionTrackerId",
      description: "The Action Tracker ID associated with the original order.",
      required: "Required",
      expandable: false,
      details: { type: "NonNegativeInt" },
    },
    {
      name: "orderId",
      description: "The unique order identifier for the order being restated. Must match the original order exactly.",
      required: "Required",
      expandable: false,
      details: { type: "String" },
    },
    {
      name: "updateTime",
      description: "The timestamp for this restatement in UTC ISO 8601 format. Cannot be set in the future.",
      required: "Required",
      expandable: true,
      details: {
        type: "Instant",
        format: "UTC ISO 8601 — yyyy-mm-ddThh:mm:ss.sssZ",
        examples: [
          { value: "2020-10-10T01:01:01.0-07:00" },
          { value: "2020-10-10T08:01:01Z" },
        ],
        note: "Use the Z designator for UTC offset. Past timestamps only — future timestamps will cause the request to fail.",
      },
    },
    {
      name: "amount",
      description: "The updated order total in the currency specified. Do not include taxes or shipping.",
      required: "Optional",
      expandable: true,
      details: {
        type: "NonNegativeDecimalNumber",
        format: "Numeric string, e.g. \"200.75\"",
        examples: [
          { value: "200.75" },
          { value: "99.00" },
        ],
        note: "This value represents the restated order total. Send the full updated amount, not a delta.",
      },
    },
    {
      name: "discount",
      description: "Total discount applied to the order as a whole. For item-level discounts, use the discount field within each item object.",
      required: "Optional",
      expandable: true,
      details: {
        type: "NonNegativeDecimalNumber",
        format: "Numeric string, e.g. \"50.50\"",
        examples: [
          { value: "50.50" },
          { value: "0.00" },
        ],
        note: "Pass 0.00 if no discount applies. Do not omit if the original order included a discount.",
      },
    },
    {
      name: "coupon",
      description: "Coupon or voucher code applied to the restated order. Do not pass an excluded or exclusive coupon — this will cause the restatement to fail.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: "SAVE20" },
        ],
        note: "If a coupon code would make the order non-commissionable, the restatement will be rejected and the original order will remain unchanged.",
      },
    },
    {
      name: "currency",
      description: "Three-letter ISO 4217 currency code for the order amount.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-letter code",
        examples: [
          { value: "USD" },
          { value: "GBP" },
          { value: "EUR" },
        ],
        note: "Defaults to the advertiser's functional currency if omitted. Submitting an empty value will cause a transaction error.",
      },
    },
    {
      name: "status",
      description: "Required for orders with open-ended locking cycles. Indicates the current status of the order at the time of restatement.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "OrderStatus",
        allowedValues: [
          { value: "Pending" },
          { value: "Accepted" },
        ],
        note: "Must be included for all open-ended locking orders. If omitted, the request will be accepted but will fail silently during processing.",
      },
    },
    {
      name: "correctionReason",
      description: "An optional reason code describing why the order is being restated.",
      required: "Optional",
      expandable: true,
      details: {
        type: "CorrectionReason",
        allowedValues: [
          { value: "BadDebt" },
          { value: "Bankruptcy" },
          { value: "BookingCanceled" },
          { value: "CannotShipSoldOut" },
          { value: "Compliance" },
          { value: "DuplicateOrder" },
          { value: "InvalidCreditCard" },
          { value: "Other" },
          { value: "ReturnedMerchandise" },
          { value: "UnqualifiedLead" },
        ],
      },
    },
    {
      name: "cjEvent",
      description: "The CJ Event ID (click ID) associated with the original order. Included for reference only — if the value differs from the original, CJ's system will ignore it.",
      required: "Optional",
      expandable: false,
      details: { type: "ID" },
    },
    {
      name: "items",
      description: "Array of item objects representing all items in the restated order. Only populate on item-based actions.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Array — [OrderItemInput!]",
        format: "JSON array of item objects",
        examples: [
          { value: '[{ "sku": "sku1", "unitPrice": 100.75, "quantity": 1, "discount": 50.50 }]' },
          { value: '[{ "sku": "sku1", "unitPrice": 100.75, "quantity": 1, "discount": 50.50 }, { "sku": "sku2", "unitPrice": 100, "quantity": 1, "discount": 0.00 }]' },
        ],
        note: "Maximum 100 items per order. Each item must include sku, unitPrice, and quantity. The discount field within each item represents a product-level discount and is divided evenly across all units of that item.",
      },
    },
    {
      name: "verticalParameters",
      description: "Optional vertical-specific attributes for the order such as travel details, finance fields, or retail metadata.",
      required: "Optional",
      expandable: true,
      details: {
        type: "VerticalParametersInput",
        note: "See the Vertical Parameters reference for the full list of supported fields by vertical. Common fields include advertiserVertical, confirmationNumber, originCity, destinationCity, and noCancellation.",
      },
    },
    {
      name: "customParameters",
      description: "Array of custom name-value pairs for advertiser-specific data not covered by standard or vertical parameters.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Array — [NameValuePairInput!]",
        format: "Array of { name: String!, value: String! }",
        examples: [
          { value: '[{ "name": "campaignId", "value": "SUMMER2024" }]' },
        ],
      },
    },
    {
      name: "bypassChannel",
      description: "Used to attribute the restatement to a specific bypass channel. Advertiser-specific use only.",
      required: "Optional",
      expandable: true,
      details: {
        type: "BypassChannelInput",
        format: "{ name: String!, timestamp: Instant! }",
      },
    },
  ]}
/>

***

## Code Samples

### GraphQL Mutation

```graphql
mutation {
  restateOrders(restatedOrders: {
    enterpriseId: <your-enterprise-id>,
    actionTrackerId: 22,
    orderId: "33",
    updateTime: "2020-10-10T01:01:01.0-07:00",
    status: Pending,
    amount: 200.75,
    discount: 50.50,
    verticalParameters: {
      advertiserVertical: Travel,
      confirmationNumber: "YN25890C",
      originCity: "Los Angeles",
      originState: "California",
      destinationCity: "Seattle",
      destinationState: "Washington",
      noCancellation: "true",
    },
    items: [
      { unitPrice: 100.75, quantity: 1, sku: "sku1", discount: 50.50 },
      { unitPrice: 100, quantity: 1, sku: "sku2", discount: 0.00 }
    ],
  }) {
    orders {
      submissionId
      orderReceivedTime
      status
      updateTime
      orderId
      discount
      advertiser { enterpriseId }
      actionTracker { id }
      items { unitPrice, quantity, sku, discount }
      verticalParameters {
        advertiserVertical
        confirmationNumber
        originCity
        originState
        destinationCity
        destinationState
        noCancellation
      }
    }
    errors { message, fields }
  }
}
```

### cURL

```bash
curl 'https://tracking.api.cj.com/graphql' \
  -X POST \
  -H 'Authorization: Bearer <your-personal-access-token>' \
  -d '{"query":"mutation { restateOrders(restatedOrders:{ enterpriseId: <your-enterprise-id>, actionTrackerId: 22, orderId: \"33\", updateTime: \"2020-10-10T01:01:01.0-07:00\", status: Pending, verticalParameters: { advertiserVertical: Travel, confirmationNumber: \"YN25890C\", originCity: \"Los Angeles\", originState: \"California\", destinationCity: \"Seattle\", destinationState: \"Washington\", noCancellation: \"true\" }, items: [ { unitPrice: 100.75, quantity: 1, sku: \"sku1\", discount: \"50.50\" }, { unitPrice: 100, quantity: 1, sku: \"sku2\", discount: \"0.00\" } ], amount: 200.75, discount: 50.50 }) { orders { submissionId orderReceivedTime status updateTime verticalParameters { advertiserVertical confirmationNumber originCity originState destinationCity destinationState noCancellation } advertiser { enterpriseId } actionTracker { id } orderId discount items { unitPrice quantity sku discount } } errors { message fields } } }"}'
```

### Sample Response

```json
{
  "data": {
    "restateOrders": {
      "orders": [
        {
          "submissionId": "bcae1c94-0ace-11eb-80b3-00000a00001c",
          "orderReceivedTime": "2021-05-13T15:49:34.002Z",
          "status": "Pending",
          "updateTime": "2020-10-10T08:01:01Z",
          "orderId": "33",
          "discount": 50.5,
          "advertiser": { "enterpriseId": "15058" },
          "actionTracker": { "id": "22" },
          "items": [
            { "unitPrice": 100.75, "quantity": 1, "sku": "sku1", "discount": 50.5 },
            { "unitPrice": 100, "quantity": 1, "sku": "sku2", "discount": 0 }
          ],
          "verticalParameters": {
            "advertiserVertical": "Travel",
            "confirmationNumber": "YN25890C",
            "originCity": "Los Angeles",
            "originState": "California",
            "destinationCity": "Seattle",
            "destinationState": "Washington",
            "noCancellation": "true"
          }
        }
      ],
      "errors": null
    }
  }
}
```

***

## Testing Your Restatement

Use the test endpoint to validate requests without affecting production data:

**Test endpoint:** `https://tracking.api.cj.com/graphqltest/`

**Production endpoint:** `https://tracking.api.cj.com/graphql/`

The test endpoint applies the same schema and field-level validation as production and runs requests through order processing — but does not post results into production reporting. Note that test mode does not validate whether an order is locked, closed, or uses open-ended locking, so it is possible for a request to succeed in test but fail in production based on order status.

***

## Verifying Your Request Processed

Successful restatements appear in Commission Detail reporting as two new line items tied to the original order:

* A **zero record** — a full reversal of the prior order state
* A **restatement record** — the new state of the order with all updated values

You can access this in CJ Account Manager under Commission Detail reporting, or via the Commission Detail API. Processing can take up to an hour. If your restatement does not appear after that window, contact your CJ team member for assistance.

***

## Limits

<ExpandableParamTable
  params={[
    {
      name: "Orders per submission",
      description: "Maximum number of orders that can be included in a single API request.",
      required: "Limit",
      expandable: false,
    },
    {
      name: "Items per order",
      description: "Maximum number of item objects allowed within a single order's items array.",
      required: "Limit",
      expandable: true,
      details: {
        note: "Maximum 100 items per order. Requests exceeding this limit will return a validation error: \"Order may not have more than 100 items\".",
        examples: [{ value: "100 items max per order" }],
      },
    },
    {
      name: "Number of restatements per order",
      description: "There is no limit to how many times an individual order can be restated. However, every restatement adds two records to Commission Detail reporting — keep this in mind for publisher and internal reporting visibility.",
      required: "Note",
      expandable: false,
    },
  ]}
/>

***

## Error Handling

### Real-Time Validation Errors

Errors are returned immediately for schema, authentication, authorization, and field-level issues. CJ processes errors in this order — fix the first error before expecting to see subsequent ones.

<FilterableParamTable
  columns={[
    { key: "category", label: "Category" },
    { key: "description", label: "Error Description" },
    { key: "message", label: "Error Message", isCode: true },
  ]}
  filters={[
    {
      key: "category",
      label: "Category",
      options: ["Authentication", "Authorization", "Schema", "Field Validation", "Generic"],
    },
  ]}
  searchKeys={["description", "message"]}
  rows={[
    { category: "Authentication", description: "Missing authentication token", message: "Missing Token" },
    { category: "Authentication", description: "Invalid authentication token", message: "Invalid Token" },
    { category: "Authorization", description: "Enterprise ID is not associated with the token provided", message: "Unauthorized" },
    { category: "Schema", description: "Incorrectly formatted request", message: "Invalid Syntax" },
    { category: "Schema", description: "Missing required fields", message: "Validation error of type WrongType: argument ... is missing required fields $FIELDS" },
    { category: "Schema", description: "Incorrect data format or type", message: "Validation error of type WrongType: argument ... with value ... is not a valid $FIELD_TYPE" },
    { category: "Schema", description: "Incorrect entry for a value-restricted field", message: "Validation error of type WrongType: argument ... is not a valid $FIELD_Value" },
    { category: "Schema", description: "Unsupported field name in request", message: "Validation error of type WrongType: argument ... contains a field not in $QUERY_TYPE" },
    { category: "Field Validation", description: "Too many items in the order", message: "Order may not have more than 100 items" },
    { category: "Field Validation", description: "updateTime is set in the future", message: "Order may not have an updateTime in the future" },
    { category: "Generic", description: "Excessive load on the CJ system", message: "504" },
  ]}
/>

> If you receive a **504** error, reduce the number of records to 10,000 or fewer and resubmit.

### Processing Errors

Some errors are not returned immediately — they occur when CJ's order processing system evaluates the request after receipt. Common processing failure reasons:

* The order could not be found or is not commissionable
* The order is locked or closed
* The Action Tracker ID does not belong to the advertiser account
* The restatement would change commissionability or publisher attribution
* The order uses open-ended locking but no `status` field was passed

If a request was accepted but does not appear in Commission Detail reporting after processing, contact your CJ team member for details.

<br />