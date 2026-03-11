---
title: Restatements
deprecated: false
hidden: true
icon: far fa-arrows-repeat
metadata:
  robots: index
---
# Order Restatements

Programmatically modify existing order attributes — commissions, item quantities, discounts, and more — using the `restateOrders` GraphQL mutation.

***

## Overview

Order restatements allow for changing or adding attributes to a commissionable order that is not already locked or closed. To update an order using the `restateOrders` mutation, you will send a full restatement of the order in its current state. This completely overwrites the current state of the order and updates it to contain only the information provided in the restatement.

<FeatureGrid>
  <FeatureWhite icon="⚡" title="Real-time Processing" description="Submit restatements that process within 1–2 hours." />

  <FeatureWhite icon="🔄" title="Complete Overwrite" description="Sends the full order state — CJ's system will not calculate deltas." />

  <FeatureWhite icon="📊" title="Commission Optimization" description="Publisher commissions and CJ fees are automatically recalculated based on new values." />

  <FeatureWhite icon="🔗" title="Flexible Integration" description="Works with orders submitted via Universal Tag, batch file, or server-to-server." />
</FeatureGrid>

***

## Prerequisites

Before starting, ensure you have the following:

<PreflightNote
  items={[
    "Personal Access Token — Required to authenticate API requests. Generate one in your CJ Developer account. Your email must first be added to the CJ Account Manager by your account SuperUser.",
    "Enterprise ID — Your unique CJ enterprise identifier, provided by CJ.",
    "Action Tracker ID — Your tracking action identifier, provided by CJ.",
    "Order ID — The unique identifier for the order to restate. Locate this in your original order submission or in Commission Detail reports."
  ]}
/>

***

## How Order Restatements Work

When you submit a restatement through the `restateOrders` mutation, here is what happens:

<IntegrationSteps title="Restatement Processing Flow">
  <Step number="01" title="CJ Identifies the Order" description="The system locates the specified order using enterpriseId, actionTrackerId, and orderId. The order must be commissionable and not locked or closed." badge="Required" badgeColor="#34d399" />

  <Step number="02" title="Order State is Completely Overwritten" description="The system replaces the current order state with the new values you provide — sale amount, item quantities, discounts, and vertical parameters. CJ does not calculate deltas." badge="Required" badgeColor="#34d399" />

  <Step number="03" title="Commission is Recalculated" description="Publisher commission and CJ fee are recalculated based on the new values provided in the restatement." badge="Automatic" badgeColor="#60a5fa" />

  <Step number="04" title="Two New Line Items Appear in Commission Detail" description="A zero record is created as a full reversal of the original order, followed by a record representing the new order state. Original data is preserved for audit purposes." badge="Automatic" badgeColor="#60a5fa" />
</IntegrationSteps>

## API Implementation

### GraphQL Mutation

Use the `restateOrders` mutation to submit order restatements. Send the full current state of the order — not a partial update.

<DynamicCodeBlock
  label="GraphQL"
  language="graphql"
  snippet={`mutation {
  restateOrders(
    restatedOrders: {
      enterpriseId:     {{enterpriseId}}
      actionTrackerId:  {{actionTrackerId}}
      orderId:          "myorderId"
      updateTime:       "2025-05-01T01:01:01.0-07:00"
      amount:           200.75
      discount:         50.50
      items: [
        { unitPrice: 100.75, quantity: 1, sku: "sku1", discount: 50.50 }
        { unitPrice: 100,    quantity: 1, sku: "sku2", discount: 0.00  }
      ]
      verticalParameters: {
        advertiserVertical:  Travel
        confirmationNumber:  "YN25890C"
        originCity:          "Los Angeles"
        originState:         "California"
        destinationCity:     "Seattle"
        destinationState:    "Washington"
        noCancellation:      "true"
      }
    }
  ) {
    orders {
      submissionId
      orderId
      orderReceivedTime
      updateTime
      amount
      discount
      status
      items { unitPrice quantity sku discount }
      verticalParameters {
        advertiserVertical confirmationNumber
        originCity originState destinationCity destinationState noCancellation
      }
      advertiser    { enterpriseId }
      actionTracker { id }
    }
    errors {
      message
      fields
    }
  }
}`}
  params={[
    { key: "enterpriseId",    fallback: "YOUR_ENTERPRISE_ID" },
    { key: "actionTrackerId", fallback: "YOUR_ACTION_TRACKER_ID" }
  ]}
/>

### cURL Example

For orders with open-ended locking, include the `status` field as shown below.

<DynamicCodeBlock
  label="Bash"
  language="bash"
  snippet={`curl 'https://tracking.api.cj.com/graphql' \\
  -X POST \\
  -H 'Authorization: Bearer <your-personal-access-token>' \\
  -d '{"query":"mutation { restateOrders(restatedOrders:{ enterpriseId: {{enterpriseId}}, actionTrackerId: {{actionTrackerId}}, orderId: \\"myorderId\\", updateTime: \\"2025-05-01T01:01:01.0-07:00\\", status: Pending, amount: 200.75, discount: 50.50, items: [{ unitPrice: 100.75, quantity: 1, sku: \\"sku1\\", discount: \\"50.50\\" }, { unitPrice: 100, quantity: 1, sku: \\"sku2\\", discount: \\"0.00\\" }] }) { orders { submissionId orderId updateTime amount discount items { unitPrice quantity sku discount } } errors { message, fields } } }"}'`}
  params={[
    { key: "enterpriseId",    fallback: "YOUR_ENTERPRISE_ID" },
    { key: "actionTrackerId", fallback: "YOUR_ACTION_TRACKER_ID" }
  ]}
/>

## Restatement Rules & Requirements

### Basic Requirements

<AdvancedTable
  data={[
    {
      "Requirement": "Order State",
      "Description": "Orders must be commissionable and not locked or closed."
    },
    {
      "Requirement": "Order Type",
      "Description": "Can only be sent for commissionable orders. Restatements cannot change a non-commissionable order to commissionable — submit those as new orders."
    },
    {
      "Requirement": "Complete Overwrite",
      "Description": "Restatements completely overwrite existing order details. CJ's system will not calculate deltas on restatements."
    },
    {
      "Requirement": "Key Fields",
      "Description": "Cannot change the Enterprise ID, Order ID, or Action Tracker ID."
    },
    {
      "Requirement": "Update Time",
      "Description": "Cannot be sent with update times in the future."
    },
    {
      "Requirement": "cjEvent Value",
      "Description": "You can send a cjEvent value, but CJ's system will not use it if it differs from the original order."
    },
    {
      "Requirement": "Commissionability",
      "Description": "Restatements do not allow for changing whether an order is or is not commissionable, nor changing which publisher receives commission."
    }
  ]}
  />


### Open-ended Locking (Pending Actions)

For orders with an open-ended locking cycle, you must always pass the `status` field in the `restateOrders` and `cancelOrders` requests.

> **⚠️ Important:** If `status` is not passed for open-ended locking orders, the request **will not fail at receipt** — it will fail during processing. CJ's system identifies the locking cycle only when it attempts to process the change.

* The `restateOrders` mutation supports statuses of `Accepted` and `Pending`.
* The `cancelOrders` mutation supports a status of `Declined`.
* Cancellations sent with a status will not process for non-open-ended actions.

### Restatement Restrictions

The following changes **cannot** be made via restatement:

* ❌ Cannot change whether an order is commissionable or non-commissionable
* ❌ Cannot change which publisher receives commission
* ❌ Cannot modify key identifying fields: `enterpriseId`, `orderId`, `actionTrackerId`
* ❌ Cannot send cjEvent values that differ from the original order
* ❌ Cannot process with future update timestamps
* ❌ Will fail if any attributes would make a commissionable order non-commissionable (e.g., an excluded or exclusive coupon code)

***

<br />

<br />



<br />

<DynamicCodeBlock
  label="Bash"
  language="bash"
  snippet={`curl 'https://tracking.api.cj.com/graphql' \\
  -X POST \\
  -H 'Authorization: Bearer <your-personal-access-token>' \\
  -d '{"query":"mutation { restateOrders(restatedOrders:{ enterpriseId: {{enterpriseId}}, actionTrackerId: {{actionTrackerId}}, orderId: \\"myorderId\\", updateTime: \\"2025-05-01T01:01:01.0-07:00\\", status: Pending, amount: 200.75, discount: 50.50, items: [{ unitPrice: 100.75, quantity: 1, sku: \\"sku1\\", discount: \\"50.50\\" }, { unitPrice: 100, quantity: 1, sku: \\"sku2\\", discount: \\"0.00\\" }] }) { orders { submissionId orderId updateTime amount discount items { unitPrice quantity sku discount } } errors { message, fields } } }"}'`}
  params={[
    { key: "enterpriseId",    fallback: "YOUR_ENTERPRISE_ID" },
    { key: "actionTrackerId", fallback: "YOUR_ACTION_TRACKER_ID" }
  ]}
/>

***

## Parameters

<ExpandableParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID.",
      required: "Required",
      details: {
        type: "Integer",
        format: "Numeric",
        note: "This value is provided by CJ and cannot be changed on a restatement."
      }
    },
    {
      name: "actionTrackerId",
      description: "The action ID associated with the original order.",
      required: "Required",
      details: {
        type: "Integer",
        format: "Numeric",
        note: "Must belong to the same account as the enterpriseId provided. Cannot be changed on a restatement."
      }
    },
    {
      name: "orderId",
      description: "Unique identifier for the order to restate.",
      required: "Required",
      details: {
        type: "String",
        note: "Locate this in your original order submission or Commission Detail reports. Cannot be changed on a restatement."
      }
    },
    {
      name: "updateTime",
      description: "Timestamp of the restatement request. Cannot be a future timestamp.",
      required: "Required",
      details: {
        type: "String",
        format: "ISO 8601 — e.g. 2025-05-01T01:01:01.0-07:00",
        note: "Restatements sent with future timestamps will be rejected."
      }
    },
    {
      name: "amount",
      description: "Total order amount for the restated order.",
      required: "Optional",
      details: {
        type: "Decimal",
        format: "e.g. 200.75",
        note: "This completely replaces the existing order amount — do not send a delta."
      }
    },
    {
      name: "discount",
      description: "Total discount amount applied to the order.",
      required: "Optional",
      details: {
        type: "Decimal",
        format: "e.g. 50.50"
      }
    },
    {
      name: "items",
      description: "Array of order items. Each item includes unitPrice, quantity, sku, and discount.",
      required: "Optional",
      details: {
        type: "Array of objects",
        note: "Send the complete list of items in the order's current state — not just changed items."
      }
    },
    {
      name: "status",
      description: "Required for orders with open-ended locking cycles. Accepted values: Pending, Accepted.",
      required: "Conditional",
      details: {
        type: "String",
        allowedValues: [
          { label: "restateOrders", value: "Pending" },
          { label: "restateOrders", value: "Accepted" },
          { label: "cancelOrders",  value: "Declined" }
        ],
        note: "If omitted for open-ended locking orders, the request will fail during processing — not at receipt."
      }
    },
    {
      name: "verticalParameters",
      description: "Vertical-specific fields such as Travel parameters (confirmationNumber, originCity, destinationCity, noCancellation).",
      required: "Optional",
      details: {
        type: "Object — VerticalParametersInput",
        examples: [
          { value: "advertiserVertical: Travel" },
          { value: "confirmationNumber: \"YN25890C\"" },
          { value: "originCity: \"Los Angeles\"" },
          { value: "destinationCity: \"Seattle\"" },
          { value: "noCancellation: \"true\"" }
        ]
      }
    }
  ]}
/>

***

## Sample Response

<DynamicCodeBlock
  label="JSON — Sample Response"
  language="json"
  snippet={`{
  "data": {
    "restateOrders": {
      "orders": [
        {
          "submissionId":      "bcae1c94-0ace-11eb-80b3-00000a00001c",
          "orderReceivedTime": "2021-05-13T15:49:34.002Z",
          "orderId":           "myorderId",
          "updateTime":        "2025-05-01T08:01:01Z",
          "amount":            200.75,
          "discount":          50.5,
          "items": [
            { "unitPrice": 100.75, "quantity": 1, "sku": "sku1", "discount": 50.5 },
            { "unitPrice": 100,    "quantity": 1, "sku": "sku2", "discount": 0    }
          ],
          "verticalParameters": {
            "advertiserVertical": "Travel",
            "confirmationNumber": "YN25890C",
            "originCity":         "Los Angeles",
            "originState":        "California",
            "destinationCity":    "Seattle",
            "destinationState":   "Washington",
            "noCancellation":     "true"
          },
          "advertiser":    { "enterpriseId": "15058" },
          "actionTracker": { "id": "22" }
        }
      ],
      "errors": null
    }
  }
}`}
  params={[]}
/>

***

## Testing Your Integration

### Test Mode

Use the test endpoint during development to validate requests without impacting production data.

**Test endpoint:** `https://tracking.api.cj.com/graphqltest`

<SectionWhite anchor="test-mode-details">
  Any API requests sent to the test endpoint are subject to the same validation as the production endpoint. CJ will run all requests through order processing, but **will not post results into production reporting** and they will not impact any real data for your affiliate program.

  A CJ team member can provide you with the results of your testing during development.

  > **Note:** Test Mode will **not** validate whether an order is locked, closed, or uses open-ended locking. Something may process correctly in Test Mode and error in production based on the order's status.
</SectionWhite>

### Production Endpoint

Once testing is complete, switch to the production endpoint.

**Production endpoint:** `https://tracking.api.cj.com/graphql`

All valid requests will be run through order processing and posted into production reporting.

***

## Verifying Restatements

### Commission Detail Reporting

Successful restatements create **two new records** in Commission Detail reporting:

1. A **"zero" record** — a full reversal of the original order.
2. A record representing the **new state of the order**, including all information from the restatement.

### Checking Processing Status

<SectionWhite anchor="processing-status">
  **Processing Time:** Up to 1–2 hours

  **Verification methods:**

  * Commission Detail API
  * Commission Detail Report in CJ Account Manager
  * Contact CJ support for details on requests that were accepted but did not appear in reporting — include your `submissionId`
</SectionWhite>

***

## Processing Requests

When your Tracking API request is sent successfully, CJ's order processing system validates the following:

<FilterableParamTable
  columns={[
    { key: "check",  label: "Validation Check" },
    { key: "detail", label: "What CJ Verifies" }
  ]}
  filters={[]}
  searchKeys={["check", "detail"]}
  rows={[
    {
      check:  "Order exists",
      detail: "For restatements and cancellations, the order must be found in CJ's system and must be a commissionable order."
    },
    {
      check:  "Order is not locked or closed",
      detail: "The order must be in a state that allows changes."
    },
    {
      check:  "Action ID ownership",
      detail: "The Action Tracker ID must belong to the same account as the Enterprise ID provided in the request."
    },
    {
      check:  "Commissionability unchanged",
      detail: "Restatements cannot change a commissionable order to non-commissionable."
    },
    {
      check:  "Publisher commission unchanged",
      detail: "Restatements cannot change which publisher earns commission on the order."
    },
    {
      check:  "Status field present (open-ended locking)",
      detail: "For orders with an open-ended locking cycle, the Status field must be included in the restatement or cancellation request."
    }
  ]}
/>

***

## Best Practices

### Submission Limits & Considerations

<SectionWhite anchor="submission-limits">
  * **Maximum 10,000 orders** per API request
  * **No limit** on the number of modifications per individual order
  * Every successful order change creates **two additional records** in Commission Detail reporting
</SectionWhite>

### Workflow Recommendations

* Validate order state before attempting a restatement
* Send the **complete** order data — restatements overwrite all existing details
* Always include the `status` field for orders with open-ended locking cycles
* Monitor processing results through Commission Detail reports
* Test thoroughly in Test Mode before deploying to production

***

## Troubleshooting

<AdvancedTable
  data={[
    {
      "Issue": "Request accepted but order not restated",
      "Possible Cause": "Order is locked or closed",
      "Solution": "Verify order status before restating. Test Mode does not validate lock/close status."
    },
    {
      "Issue": "Order not found",
      "Possible Cause": "Incorrect orderId or enterpriseId",
      "Solution": "Verify the order exists in CJ's system and belongs to your account."
    },
    {
      "Issue": "Restatement makes order non-commissionable",
      "Possible Cause": "Invalid coupon code or excluded attribute submitted",
      "Solution": "Review order attributes for exclusions before submission. The restatement will fail and the order will not be changed."
    },
    {
      "Issue": "Processing delays",
      "Possible Cause": "High volume period",
      "Solution": "Allow up to 2 hours for processing to complete."
    },
    {
      "Issue": "Open-ended locking error",
      "Possible Cause": "Missing status field",
      "Solution": "Include the status field with a value of Pending or Accepted."
    },
    {
      "Issue": "cjEvent not updated",
      "Possible Cause": "cjEvent value differs from original order",
      "Solution": "CJ's system will not use a cjEvent value that differs from the original order. This is expected behavior."
    }
  ]}
/>

### Getting Help

If restatements fail to process after successful submission:

1. Check Commission Detail reports for error indicators
2. Verify all required fields were included and the order is in a valid state
3. Contact CJ by logging into the **Support Center** to update an existing case or create a new one

Include the following when contacting support:

* `submissionId`
* API mutation details used
* Time of request
* Original order details

<br />
