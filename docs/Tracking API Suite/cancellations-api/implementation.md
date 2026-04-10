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

<br />
