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

- ✅ Validates your request structure
- ✅ Processes orders through the system
- ❌ Does NOT post to production reports
- ❌ Does NOT validate order lock status

### Live Mode (Production)

**Endpoint:** `https://tracking.api.cj.com/graphql`

Switch to Live Mode when:

* Your integration is fully tested OR your account is currently in the onboarding/setup process
* You're ready to process real orders
* You want data to appear in Commission Detail reporting
--- 

## Step 2: Implement the createOrders Mutation 

### Basic Request Structure 

```graphql 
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

---