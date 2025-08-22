---
title: API - Submitting Cancellations
deprecated: false
hidden: false
metadata:
  title: API Submitting Cancellations
  description: >-
    Learn how to use CJ's Order Cancellation API to programmatically cancel
    orders, prevent commission charges, and manage transactions. Complete guide
    with GraphQL examples, testing procedures, and troubleshooting tips for
    developers and marketers.
  keywords:
    - CJ cancellation API
    - order cancellation
    - cancelOrders mutation
    - commission correction
    - GraphQL cancellation
    - CJ tracking API
    - order management
    - commission reversal
    - how to cancel CJ orders
    - CJ API order cancellation guide
    - troubleshoot CJ cancellation errors
  robots: index
---
# Cancellation API Documentation

## Overview

The Cancellation API enables advertisers to cancel existing orders programmatically, ensuring no commission or fees are charged for cancelled transactions. This functionality is equivalent to the traditional "full correction" process available through batch corrections.

### Key Benefits

* **Automated order management** - Cancel orders programmatically without manual intervention
* **Commission control** - Prevent commission payments on invalid or cancelled orders
* **Real-time processing** - Submit cancellations that process within 2 hours
* **Flexible integration** - Use GraphQL mutations for modern API integration

### Authentication

You'll need a Personal Access Token to authenticate your API requests. If you don't have one yet, you can [generate a Personal Access Token](https://developers.cj.com/account/personal-access-tokens) in your CJ Developer account.

> **Note for developers:** To access the CJ Developer Portal, your email address must first be added to the CJ Account Manager by your account SuperUser (administrator).

### Prerequisites

Before starting, ensure you have:

* **Enterprise ID** - Your unique CJ enterprise identifier (provided by CJ)
* **Action Tracker ID** - Your tracking action identifier (provided by CJ)
* **Order ID** - Unique identifier for the order to cancel (from your original order submission or Commission Detail reports)

## How Order Cancellations Work

When you cancel an order through the `cancelOrders` mutation:

1. CJ's system identifies the specified order
2. The system sets all financial values to zero:
   * Sale amount → $0
   * Item quantities → 0
   * Publisher commission → $0
   * CJ fee → $0
3. The cancellation appears as a new line item in Commission Detail reporting

### Important Considerations

> **Note:** Cancellations cannot modify order attributes. To change order details before cancelling, use the `restateOrders` mutation first.

## Cancellation Rules and Requirements

### Basic Requirements

| Requirement             | Description                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------ |
| **Order State**         | Orders must be in an editable state and not locked for processing                    |
| **Order Modifications** | Use `restateOrders` for partial order returns or before cancelling if changes needed |
| **Correction Reason**   | Optional but recommended for tracking                                                |

### Programs with Open-ended Locking Cycles

Programs using open-ended locking (pending actions) have additional requirements for order cancellations. To ensure successful processing, review the specific parameters and implementation details at: URL:XXX

## API Implementation

### GraphQL Mutation Structure

```graphql
mutation cancelOrder {
  cancelOrders(cancelledOrders: {
    enterpriseId: [your_enterprise_id]
    actionTrackerId: [your_action_tracker_id]
    orderId: "myorderId"
    updateTime: "2025-05-01T01:01:01.0-07:00"
    correctionReason: InvalidCreditCard
  }) {
    orders {
      submissionId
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
 -d '{"query":"mutation { cancelOrders(cancelledOrders:{ enterpriseId: [your_enterprise_id], actionTrackerId: [your_action_tracker_id], orderId: \"myorderId\", updateTime: \"2025-05-01T01:01:01.0-07:00\", correctionReason: InvalidCreditCard }) { orders { submissionId } errors { message, fields } } }"}'
```

### Required Parameters

| Parameter          | Type              | Description                       | Required |
| ------------------ | ----------------- | --------------------------------- | -------- |
| `enterpriseId`     | Integer           | Your CJ Enterprise ID             | Yes      |
| `actionTrackerId`  | Integer           | The action ID for the order       | Yes      |
| `orderId`          | String            | Unique order identifier           | Yes      |
| `updateTime`       | ISO 8601 DateTime | Timestamp of cancellation request | Yes      |
| `correctionReason` | String            | Reason for cancellation           | No       |

### Sample Response

```json
{
  "data": {
    "cancelOrders": {
      "orders": [
        {
          "submissionId": "bcae41b7-0ace-11eb-80b2-000c0a0001f8"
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

### Production Endpoint

Once testing is complete, switch to the production endpoint:

```
https://tracking.api.cj.com/graphql
```

## Verifying Cancellations

### Commission Detail Reporting

Successful cancellations create one new record in Commission Detail.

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

Common error scenarios:

* Order not found
* Order already locked/closed
* Invalid Enterprise ID or Action ID

### Workflow Recommendations

1. **Validate order state** before attempting cancellation
2. **Use correction reasons** to track cancellation patterns
3. **Monitor processing** through Commission Detail reports
4. **Test thoroughly** in Test Mode before production deployment

## Troubleshooting Guide

### Common Issues and Solutions

| Issue                                    | Possible Cause                    | Solution                                        |
| ---------------------------------------- | --------------------------------- | ----------------------------------------------- |
| Request accepted but order not cancelled | Order is locked or closed         | Verify order status before cancelling           |
| Order not found                          | Incorrect orderId or enterpriseId | Verify order exists and belongs to your account |
| Processing delays                        | High volume period                | Allow up to 2 hours for processing              |

### Getting Help

If cancellations fail to process after successful submission:

1. Check Commission Detail reports for error indicators
2. Verify all required fields were included
3. Contact CJ by logging into the [Support Center](https://members.cj.com/member/login/) to update an existing case or create a new one. Include:
   * Submission ID
   * API mutation details
   * Time of request