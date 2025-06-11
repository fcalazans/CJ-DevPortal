---
title: Implementation
deprecated: false
hidden: false
metadata:
  robots: index
---
## Step 1: Choose Your Environment

### Test Mode (Development)

**Endpoint:** `https://tracking.api.cj.com/graphqltest`

Use Test Mode to:

* Validate your integration without affecting live data
* Test API requests during development
* Verify request formatting and structure

**What Test Mode does:**

* ✅ Validates your request structure
* ✅ Processes orders through the system
* ❌ Does NOT post to production reports
* ❌ Does NOT validate order lock status

### Live Mode (Production)

**Endpoint:** `https://tracking.api.cj.com/graphql`

Switch to Live Mode when:

* Your integration is fully tested OR your account is currently in the onboarding/setup process
* You're ready to process real orders
* You want data to appear in Commission Detail reporting

***

## Step 2: Implement the createOrders Mutation

### Basic Request Structure

```graphql Standard
mutation { 
  createOrders(newOrders:[{ 
    enterpriseId: YOUR_ENTERPRISE_ID, 
    actionTrackerId: YOUR_ACTION_ID, 
    eventTime: "2025-05-09T18:08:36.089Z", 
    orderId: "unique-order-id", 
    cjEvent: "your-cj-event-id", 
    amount: 200.75, 
    discount: 50.50, 
    items: [ 
      { unitPrice: 100.75, quantity: 1, sku: "sku1", discount: 50.50 }, 
      { unitPrice: 100, quantity: 1, sku: "sku2", discount: 0.00 } 
    ], 
    coupon: "PROMO20", 
    currency: "USD" 
  }]) { 
    orders { 
      submissionId, 
      orderReceivedTime, 
      orderId, 
      amount 
    } 
    errors { 
      message,  
      fields 
    } 
  } 
} 
```
```Text Retail
```
```Text Travel
```
```Text Finance
```

### cURL Example

```bash
curl 'https://tracking.api.cj.com/graphql' \ 
 -X POST \ 
 -H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \ 
 -H 'Content-Type: application/json' \ 
 -d '{ 
   "query": "mutation { createOrders(newOrders: [{ enterpriseId: YOUR_ENTERPRISE_ID, actionTrackerId: YOUR_ACTION_ID, eventTime: \"2025-05-09T18:08:36.089Z\", orderId: \"unique-order-id\", cjEvent: \"your-cj-event-id\", amount: 200.75, discount: 50.50, items: [{ unitPrice: 100.75, quantity: 1, sku: \"sku1\", discount: 50.50 }], currency: \"USD\" }]) { orders { submissionId orderReceivedTime orderId amount } errors { message fields } } }" 
 }' 
```

***

## Step 3: Handle Responses and Verify Processing

### Successful Response Example

```json
{ 
  "data": { 
    "createOrders": { 
      "orders": [ 
        { 
          "submissionId": "19fdbe99-9220-11ea-8141-00000a00011b", 
          "orderReceivedTime": "2025-05-12T14:43:31.018Z", 
          "orderId": "unique-order-id", 
          "amount": 200.75 
        } 
      ], 
      "errors": null 
    } 
  } 
} 
```

### Verify Your Orders Were Processed

**Processing time:** Up to 2 hours or longer

**Where to check:**

1. **Commission Detail Report** in CJ Account Manager
2. **Commission Detail API** for programmatic access

> **Note:** Only successfully processed orders appear in these reports. If your order doesn't appear, it may have encountered an error during processing.