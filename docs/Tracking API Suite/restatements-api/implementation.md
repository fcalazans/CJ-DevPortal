---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
## Restatement Parameters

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

## Restatement Examples

### Restatement Mutation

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
```curl
curl 'https://tracking.api.cj.com/graphql' \
  -X POST \
  -H 'Authorization: Bearer <your-personal-access-token>' \
  -d '{"query":"mutation { restateOrders(restatedOrders:{ enterpriseId: <your-enterprise-id>, actionTrackerId: 22, orderId: \"33\", updateTime: \"2020-10-10T01:01:01.0-07:00\", status: Pending, verticalParameters: { advertiserVertical: Travel, confirmationNumber: \"YN25890C\", originCity: \"Los Angeles\", originState: \"California\", destinationCity: \"Seattle\", destinationState: \"Washington\", noCancellation: \"true\" }, items: [ { unitPrice: 100.75, quantity: 1, sku: \"sku1\", discount: \"50.50\" }, { unitPrice: 100, quantity: 1, sku: \"sku2\", discount: \"0.00\" } ], amount: 200.75, discount: 50.50 }) { orders { submissionId orderReceivedTime status updateTime verticalParameters { advertiserVertical confirmationNumber originCity originState destinationCity destinationState noCancellation } advertiser { enterpriseId } actionTracker { id } orderId discount items { unitPrice quantity sku discount } } errors { message fields } } }"}'
```

### Restatement Response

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
