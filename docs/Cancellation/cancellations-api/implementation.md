---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
## Cancellations Parameters

<ExpandableParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID. Must match the account that owns the Action Tracker ID.",
      required: "Required",
      expandable: true,
      details: {
        type: "ID",
        format: "Numeric string",
        examples: [{ value: "1234567" }],
        note: "Found in CJ Account Manager under Account > Settings.",
      },
    },
    {
      name: "actionTrackerId",
      description: "The ID of the action tracker associated with the original order.",
      required: "Required",
      expandable: true,
      details: {
        type: "NonNegativeInt",
        format: "Integer",
        examples: [{ value: "123456" }],
        note: "Must belong to the same account as your Enterprise ID.",
      },
    },
    {
      name: "orderId",
      description: "The unique identifier for the order you are canceling. Must match the original order exactly.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric",
        examples: [{ value: "ORD-2025-001234" }, { value: "ABC123XYZ" }],
      },
    },
    {
      name: "updateTime",
      description: "Timestamp for when the cancellation is processed.",
      required: "Required",
      expandable: true,
      details: {
        type: "Instant",
        format: "ISO 8601 datetime",
        examples: [{ value: "2025-04-09T14:30:00Z" }],
        note: "Cannot be in the future.",
      },
    },
    {
      name: "correctionReason",
      description: "Reason for the cancellation.",
      required: "Optional",
      expandable: true,
      details: {
        type: "CorrectionReason",
        format: "Enum",
        allowedValues: [
          { value: "RETURNED" },
          { value: "FRAUD" },
          { value: "DUPLICATE" },
          { value: "OTHER" },
        ],
      },
    },
    {
      name: "status",
      description: "Order status. Required for open-ended locking orders.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "OrderCancellationStatus",
        format: "Enum",
        allowedValues: [{ value: "Declined" }],
        note: "Only required if the order uses open-ended locking. Must be set to Declined.",
      },
    },
  ]}
/>

***

## Cancellation Examples

### Cancellation Mutation

```graphql
mutation cancelOrder
{
  cancelOrders(cancelledOrders:{
    enterpriseId:1113122
  	actionTrackerId:1
    orderId:"myorderId"
    updateTime:"2020-10-10T01:01:01.0-07:00"
    correctionReason:InvalidCreditCard
    status:Declined
  })
  {
    orders {
      submissionId
      status
    }
    errors { message, fields }
  }
}
```
```curl
curl 'https://tracking.api.cj.com/graphql' \\
 -X POST \\
 -H 'Authorization: Bearer <your-personal-access-token>' \\
 -d '{"query":"mutation { cancelOrders(cancelledOrders:{ enterpriseId: <your-enterprise-id>, actionTrackerId: 22, orderId: \\"33\\", updateTime: \\"2020-10-10T01:01:01.0-07:00\\", correctionReason: InvalidCreditCard, status: Declined }) { orders { submissionId, status } errors { message, fields } } }"}'
```

### Cancellation Response

```json
{
  "data": {
    "cancelOrders": {
      "orders": [
        {
          "submissionId": "bcae41b7-0ace-11eb-80b2-000c0a0001f8",
          "status": "Declined"
        }
      ],
      "errors": null
    }
  }
}
```

<br />
