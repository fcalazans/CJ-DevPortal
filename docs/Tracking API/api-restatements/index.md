---
title: Restatements
deprecated: false
hidden: true
icon: far fa-arrows-repeat
metadata:
  robots: index
---
# Order Restatements

Use the `restateOrders` GraphQL mutation to programmatically modify existing order attributes — commissions, item quantities, discounts, and more. Restatements can be sent for any commissionable order that is not already locked or closed.

***

## Overview

<FeatureGrid>
  <FeatureWhite icon="⚡" title="Real-time Processing" description="Submit restatements that process within 1–2 hours." />

  <FeatureWhite icon="🔄" title="Complete Overwrite" description="Submit the full order  — CJ's system will not calculate deltas." />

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

***

## Endpoints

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

## Implementation

### GraphQL Mutation

Use the `restateOrders` mutation to submit order restatements. Send the full current state of the order — not a partial update.

```graphql Travel GraphQL
mutation {
  restateOrders(restatedOrders:{
    enterpriseId: 1234567,
    actionTrackerId: 123456,
    orderId: "abc12345",
    updateTime: "2026-10-10T08:01:01.000Z",
    verticalParameters: {
        advertiserVertical: Travel,
        endDateTime: "2026-11-20T00:00:00.0-7:00",
        confirmationNumber: "YN25890C",
        originCity: "Los Angeles",
        originState: "California",
        destinationCity: "Seattle",
        destinationState: "Washington",
        noCancellation: "true"
    },
    items: [
       { unitPrice: 100.75, quantity: 1, sku: "flight", discount: 50.50 },
       { unitPrice: 100, quantity: 1, sku: "car_rental", discount: 0.00 }
    ],
    amount: 200.75,
    discount: 50.50,
    status: "Accepted"
  }) {
    orders {
      submissionId,
      orderReceivedTime,
      updateTime,
      verticalParameters { advertiserVertical, confirmationNumber, originCity, originState, destinationCity, destinationState, noCancellation}
      advertiser { enterpriseId }
      actionTracker { id }
      orderId
      discount
      items { unitPrice, quantity, sku, discount }
			status
    }
    errors { message, fields }
  }
}
```
```graphql Retail GraphQL
mutation {
  restateOrders(restatedOrders:{
    enterpriseId: 1234567,
    actionTrackerId: 123456,
    orderId: "abc12345",
    updateTime: "2026-10-10T08:01:01.000Z",
    verticalParameters: {
        advertiserVertical: Retail,
        customerStatus: "return",
        customerCountry: "US",
        category: "Shirts",
        campaignName: "FALL2026",
        paymentMethod: "Apple Pay"
    },
    items: [
       { unitPrice: 100, quantity: 2, sku: "band_tshirt_med", discount: 20 },
       { unitPrice: 150, quantity: 1, sku: "denim_button_up_large", discount: 0 }
    ],
    amount: 250,
    coupon: "20OFF",
    discount: 50
  }) {
    orders {
      submissionId,
      orderReceivedTime,
      updateTime,
      verticalParameters { advertiserVertical, customerStatus, customerCountry, category, campaignName, paymentMethod }
      advertiser { enterpriseId }
      actionTracker { id }
      orderId
      discount
      items { unitPrice, quantity, sku, discount }
			coupon
    }
    errors { message, fields }
  }
}
```
```graphql Finance GraphQL
mutation {
  restateOrders(restatedOrders:{
    enterpriseId: 1234567,
    actionTrackerId: 123456,
    orderId: "abc12345",
    updateTime: "2026-10-10T01:01:01.0-07:00",
    verticalParameters: {
        advertiserVertical: Finance,
        applicationStatus: "instant_approved",
        fundedAmount: 500,
        contractLength: 36,
        introductoryApr: 0,
    },
    items: [
       { unitPrice: 500, quantity: 1, sku: "checking_account", discount: 0 },
    ],
    amount: 500,
  }) {
    orders {
      submissionId,
      orderReceivedTime,
      updateTime,
      verticalParameters { advertiserVertical, applicationStatus, fundedAmount, contractlength, introductoryApr }
      advertiser { enterpriseId }
      actionTracker { id }
      orderId
      items { unitPrice, quantity, sku, discount }
    }
    errors { message, fields }
  }
}
```

### cURL Example

```bash bash
curl 'https://tracking.api.cj.com/graphql' \
  -X POST \
  -H 'Authorization: Bearer <your-personal-access-token>' \
  -d '{"query":"mutation { restateOrders(restatedOrders:{ enterpriseId: <your-enterprise-id>, actionTrackerId: <your-action-tracker-id>, orderId: \"myorderId\", updateTime: \"2025-05-01T01:01:01.0-07:00\", status: Pending, amount: 200.75, discount: 50.50, items: [{ unitPrice: 100.75, quantity: 1, sku: \"sku1\", discount: \"50.50\" }, { unitPrice: 100, quantity: 1, sku: \"sku2\", discount: \"0.00\" }] }) { orders { submissionId orderId updateTime amount discount items { unitPrice quantity sku discount } } errors { message, fields } } }"}'
```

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

### Open-ended Locking (Pending Actions)

For orders with an open-ended locking cycle, you must always pass the `status` field in the `restateOrders` ` request.

> **⚠️ Important:** If `status` is not passed for open-ended locking orders, the request **will not fail at receipt** — it will fail during processing. CJ's system identifies the locking cycle only when it attempts to process the change.

* The `restateOrders` mutation supports statuses of `Accepted` and `Pending`.

### Restatement Restrictions

The following **cannot** be changed via restatement:

* Whether an order is commissionable or non-commissionable
* Which publisher receives commission
* `enterpriseId`, `orderId`, `actionTrackerId`
* cjEvent values that differ from the original order
* `updateTime` timestamps in the future
* Any attributes would make a commissionable order non-commissionable (e.g., an excluded or exclusive coupon code)

***

## Sample Response

```json JSON Travel
 {
  "data": {
    "restateOrders": {
      "orders": [
        {
          "submissionId":      "bcae1c94-0ace-11eb-80b3-00000a00001c",
          "orderReceivedTime": "2026-10-10T08:01:03.000Z",
          "orderId":           "abc12345",
          "updateTime":        "2026-10-10T08:01:01.000Z",
          "amount":            200.75,
          "discount":          50.5,
          "status":            "Accepted",
          "items": [
            { "unitPrice": 100.75, "quantity": 1, "sku": "flight", "discount": 50.5 },
            { "unitPrice": 100,    "quantity": 1, "sku": "car_rental", "discount": 0 }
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
          "advertiser":    { "enterpriseId": "1234567" },
          "actionTracker": { "id": "123456" }
        }
      ],
      "errors": null
    }
  }
}
```
```json JSON Retail
 {
  "data": {
    "restateOrders": {
      "orders": [
        {
          "submissionId":      "bcae1c94-0ace-11eb-80b3-00000a00001c",
          "orderReceivedTime": "2026-10-10T08:01:03.000Z",
          "orderId":           "abc12345",
          "updateTime":        "2026-10-10T08:01:01.000Z",
          "amount":            250,
          "discount":          50,
          "coupon":            "FALL2026",
          "items": [
            { "unitPrice": 100, "quantity": 2, "sku": "band_tshirt_med", "discount": 20 },
            { "unitPrice": 150,    "quantity": 1, "sku": "denim_button_up_large", "discount": 0 }
          ],
          "verticalParameters": {
            "advertiserVertical": "Retail",
            "customerStatus":     "return",
            "customerCountry":    "US",
            "category":           "Shirts",
            "campaignName":       "FALL2026",
            "paymentMethod":      "Apple Pay"
          },
          "advertiser":    { "enterpriseId": "1234567" },
          "actionTracker": { "id": "123456" }
        }
      ],
      "errors": null
    }
  }
}
```
```json JSON Finance
 {
  "data": {
    "restateOrders": {
      "orders": [
        {
          "submissionId":      "bcae1c94-0ace-11eb-80b3-00000a00001c",
          "orderReceivedTime": "2026-10-10T08:01:03.000Z",
          "orderId":           "abc12345",
          "updateTime":        "2026-10-10T08:01:01.000Z",
          "amount":            500,
          "items": [
            { "unitPrice": 500, "quantity": 1, "sku": "checking_account", "discount": 0 }
          ],
          "verticalParameters": {
            "advertiserVertical": "Finance",
            "applicationStatus":  "instant_approved",
            "fundedAmount":       500,
            "contractLength":     36,
            "introductoryApr":    0
          },
          "advertiser":    { "enterpriseId": "1234567" },
          "actionTracker": { "id": "123456" }
        }
      ],
      "errors": null
    }
  }
}
```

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

<br />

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

<br />
