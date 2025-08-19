---
title: API - Submitting Restatements
deprecated: false
hidden: false
metadata:
  title: CJ API Restatements
  description: >-
    Learn how to use CJ's Order Restatement API to programmatically modify order
    attributes, adjust commission amounts, and update order details. Complete
    guide with GraphQL examples, testing procedures, and troubleshooting tips
    for developers.
  keywords:
    - CJ restatement API
    - order restatement
    - restateOrders mutation
    - commission adjustment
    - GraphQL restatement
    - CJ tracking API
    - order modification
    - affiliate order updates
    - how to restate CJ orders
    - CJ API order modification guide
    - troubleshoot CJ restatement errors
  robots: index
---
# Restatement API Documentation

## Overview

The Restatement API enables advertisers to modify existing order attributes programmatically, allowing changes to commission amounts, item quantities, discount values, and other order details. This functionality is equivalent to the traditional "partial correction" process available through batch corrections.

### Key Benefits

* **Dynamic order management** - Modify order attributes programmatically without manual intervention
* **Commission optimization** - Adjust commission payments based on actual order fulfillment
* **Real-time processing** - Submit restatements that process within 2 hours
* **Complete order overwrite** - Send full restatement of order in its current state
* **Flexible integration** - Use GraphQL mutations for modern API integration

### Authentication

You'll need a Personal Access Token to authenticate your API requests. If you don't have one yet, you can [generate a Personal Access Token](https://developers.cj.com/account/personal-access-tokens) in your CJ Developer account.

> **Note for developers:** To access the CJ Developer Portal, your email address must first be added to the CJ Account Manager by your account SuperUser (administrator).

### Prerequisites

Before starting, ensure you have:

* [ ] **Enterprise ID** - Your unique CJ enterprise identifier (provided by CJ)
* [ ] **Action Tracker ID** - Your tracking action identifier (provided by CJ)
* [ ] **Order ID** - Unique identifier for the order to restate (from your original order submission or Commission Detail reports)

## How Order Restatements Work

When you restate an order through the `restateOrders` mutation:

1. CJ's system identifies the specified order
2. The system completely overwrites the current order state with new values:
   * Sale amount → Updated amount
   * Item quantities → Updated quantities
   * Discount values → Updated discounts
   * Publisher commission → Recalculated based on new values
   * CJ fee → Recalculated based on new values
3. The restatement appears as two new line items in Commission Detail reporting
4. Original order data is preserved for audit purposes

### Important Considerations

> **Note:** Restatements overwrite the existing order details; CJ's system will not calculate deltas on restatements. To cancel an order completely, use the `cancelOrders` mutation.

## Restatement Rules and Requirements

### Basic Requirements

| Requirement            | Description                                              |
| ---------------------- | -------------------------------------------------------- |
| **Order State**        | Orders must be commissionable and not locked or closed   |
| **Order Type**         | Can only be sent for commissionable orders               |
| **Complete Overwrite** | Restatements completely overwrite existing order details |
| **Key Fields**         | Cannot change Enterprise ID, Order ID, or Action ID      |
| **Update Time**        | Cannot be sent with future timestamps                    |

### Programs with Open-ended Locking Cycles

Programs using open-ended locking (pending actions) have additional requirements for order restatements. Orders with open-ended locking must contain a Status field value of `Pending` or `Accepted` in order to process successfully.

## API Implementation

### GraphQL Mutation Structure

```graphql
mutation restateOrder {
  restateOrders(restatedOrders: {
    enterpriseId: [your_enterprise_id]
    actionTrackerId: [your_action_tracker_id]
    orderId: "myorderId"
    updateTime: "2025-05-01T01:01:01.0-07:00"
    amount: 200.75
    discount: 50.50
    items: [
      { unitPrice: 100.75, quantity: 1, sku: "sku1", discount: 50.50 },
      { unitPrice: 100, quantity: 1, sku: "sku2", discount: 0.00 }
    ]
    verticalParameters: {
      advertiserVertical: Travel
      confirmationNumber: "YN25890C"
      originCity: "Los Angeles"
      originState: "California"
      destinationCity: "Seattle"
      destinationState: "Washington"
    }
  }) {
    orders {
      submissionId
      orderId
      updateTime
      amount
      discount
      items {
        unitPrice
        quantity
        sku
        discount
      }
    }
    errors {
      message
      fields
    }
  }
}
```

### cURL Example

```bash
curl 'https://tracking.api.cj.com/graphql' \
 -X POST \
 -H 'Authorization: Bearer <your-personal-access-token>' \
 -d '{"query":"mutation { restateOrders(restatedOrders:{ enterpriseId: [your_enterprise_id], actionTrackerId: [your_action_tracker_id], orderId: \"myorderId\", updateTime: \"2025-05-01T01:01:01.0-07:00\", amount: 200.75, discount: 50.50, items: [{ unitPrice: 100.75, quantity: 1, sku: \"sku1\", discount: 50.50 }, { unitPrice: 100, quantity: 1, sku: \"sku2\", discount: 0.00 }] }) { orders { submissionId orderId updateTime amount discount items { unitPrice quantity sku discount } } errors { message, fields } } }"}'
```

### Required Parameters

| Parameter         | Type              | Description                            | Required    |
| ----------------- | ----------------- | -------------------------------------- | ----------- |
| `enterpriseId`    | Integer           | Your CJ Enterprise ID                  | Yes         |
| `actionTrackerId` | Integer           | The action ID for the order            | Yes         |
| `orderId`         | String            | Unique order identifier                | Yes         |
| `updateTime`      | ISO 8601 DateTime | Timestamp of restatement request       | Yes         |
| `amount`          | Decimal           | Total order amount                     | No          |
| `discount`        | Decimal           | Total discount amount                  | No          |
| `items`           | Array             | Array of order items with details      | No          |
| `status`          | String            | Required for open-ended locking cycles | Conditional |

### Sample Response

```json
{
  "data": {
    "restateOrders": {
      "orders": [
        {
          "submissionId": "bcae1c94-0ace-11eb-80b3-00000a00001c",
          "orderId": "myorderId",
          "updateTime": "2025-05-01T08:01:01Z",
          "amount": 200.75,
          "discount": 50.5,
          "items": [
            {
              "unitPrice": 100.75,
              "quantity": 1,
              "sku": "sku1",
              "discount": 50.5
            },
            {
              "unitPrice": 100,
              "quantity": 1,
              "sku": "sku2",
              "discount": 0
            }
          ]
        }
      ],
      "errors": null
    }
  }
}
```

## Testing Your Integration

### Test Mode Endpoint

Use the test endpoint during development to avoid impacting production data:

```
https://tracking.api.cj.com/graphqltest
```

**Test Mode Features:**

* Full validation of API requests
* Simulated order processing
* No impact on production data or reporting
* Results available from CJ support team
* Does not validate order lock/close status

### Production Endpoint

Once testing is complete, switch to the production endpoint:

```
https://tracking.api.cj.com/graphql
```

## Verifying Restatements

### Commission Detail Reporting

Successful restatements create two new records in Commission Detail reporting: one "zero" record as a full reversal of the original order, and one record representing the new state of the order.

### Checking Processing Status

* **Processing Time**: Up to 2 hours
* **Verification Methods**:
  * Commission Detail API
  * Commission Detail Report in CJ Account Manager
  * Contact CJ support for failed processing details

## Best Practices

### Submission Limits

* Maximum 10,000 orders per API request
* No limit on modifications per individual order
* Each modification creates two new reporting records

### Workflow Recommendations

1. **Validate order state** before attempting restatement
2. **Send complete order data** as restatements overwrite existing details
3. **Include Status field** for orders with open-ended locking cycles
4. **Monitor processing** through Commission Detail reports
5. **Test thoroughly** in Test Mode before production deployment

## Troubleshooting Guide

### Common Issues and Solutions

| Issue                                      | Possible Cause                     | Solution                                                |
| ------------------------------------------ | ---------------------------------- | ------------------------------------------------------- |
| Request accepted but order not restated    | Order is locked or closed          | Verify order status before restating                    |
| Order not found                            | Incorrect orderId or enterpriseId  | Verify order exists and belongs to your account         |
| Restatement makes order non-commissionable | Invalid coupon codes or attributes | Review order attributes for exclusions                  |
| Processing delays                          | High volume period                 | Allow up to 2 hours for processing                      |
| Open-ended locking error                   | Missing Status field               | Include Status field with 'Pending' or 'Accepted' value |

### Restatement Restrictions

* Cannot change whether an order is commissionable or non-commissionable
* Cannot change which publisher receives commission
* Cannot modify key identifying fields (Enterprise ID, Order ID, Action ID)
* Cannot send cjEvent values that differ from original order
* Cannot process with future update times

### Getting Help

If restatements fail to process after successful submission:

1. Check Commission Detail reports for error indicators
2. Verify all required fields were included and order is in valid state
3. Contact CJ by logging into the [Support Center](https://members.cj.com/member/login/) to update an existing case or create a new one. Include:
   * Submission ID
   * API mutation details
   * Time of request
   * Original order details