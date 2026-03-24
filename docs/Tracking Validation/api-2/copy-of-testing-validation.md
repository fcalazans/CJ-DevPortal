---
title: Copy of Testing & Validation - Dasha
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  robots: index
---
# Troubleshooting & Common Errors: CJ Tracking API

This guide helps troubleshoot CJ Tracking API integrations across three key areas:

<div style={{ display: "flex", gap: "8px", marginBottom: "16px" }}>
  <span style={{ background: "#e0f2fe", padding: "4px 10px", borderRadius: "6px", fontSize: "12px" }}>New Orders</span>
  <span style={{ background: "#ecfdf5", padding: "4px 10px", borderRadius: "6px", fontSize: "12px" }}>Restatements</span>
  <span style={{ background: "#fef3c7", padding: "4px 10px", borderRadius: "6px", fontSize: "12px" }}>Cancellations</span>
</div>

---

<PreflightNote
  items={[
    "Ensure you have a valid Personal Access Token from the CJ Developer Portal.",
    "Confirm you are using the correct endpoint (test vs production).",
    "Verify your token is authorized for the advertiser account.",
    "Ensure attribution data is included (cjEvent preferred, or AID + PID).",
  ]}
/>

---

## Error Validation Order

Fix errors in the following order:

1. Authentication  
2. Schema  
3. Authorization  
4. Field validation  
5. Processing  

**Important:** You will only see the next error after resolving the previous one.

---

# 🔐 Authentication Errors

## Error #1 — Unauthorized (401)

<ExpandableParamTable
  params={[
    {
      name: "Unauthorized / 401",
      description: "Request rejected before processing begins.",
      required: "Authentication",
      expandable: true,
      details: {
        type: "HTTP 401",
        note: "Authentication failure.",
        additional: [
          "Missing or expired token",
          "Incorrect Authorization header",
          "Token not linked to advertiser account"
        ],
        resolution: [
          "Use Authorization: Bearer YOUR_TOKEN",
          "Regenerate token",
          "Verify advertiser permissions"
        ],
        example: "HTTP/1.1 401 Unauthorized",
        code: `curl -H "Authorization: Bearer YOUR_TOKEN_HERE" -XPOST https://tracking.api.cj.com/graphql`,
        expected: "Returns HTTP 200 with GraphQL response."
      },
    },
  ]}
/>

---

# 🧩 Schema & Query Errors

## Error #2 — Invalid Field / Schema Error

<ExpandableParamTable
  params={[
    {
      name: "Field does not exist",
      description: "GraphQL query structure is invalid.",
      required: "Schema",
      expandable: true,
      details: {
        type: "GraphQL",
        note: "Query validation failure.",
        additional: [
          "Misspelled fields",
          "Wrong mutation name",
          "Incorrect casing"
        ],
        resolution: [
          "Use createOrders / restateOrders / cancelOrders",
          "Verify orderId, cjEvent",
          "Check latest schema"
        ],
        example: "Field 'OrderId' is not defined",
        code: `orderId: "12345" // correct (not OrderId)`,
        expected: "Query passes validation."
      },
    },
  ]}
/>

---

# 🟦 New Orders

## Error #3 — Order Failed in Processing

<ExpandableParamTable
  params={[
    {
      name: "Order accepted but failed in processing",
      description: "Request succeeds but order does not process.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Processing",
        note: "Occurs after 200 OK response.",
        additional: [
          "Missing attribution",
          "Future eventTime",
          "Invalid data"
        ],
        resolution: [
          "Use cjEvent (preferred)",
          "Ensure eventTime is not in future",
          "Validate payload"
        ],
        example: `{
  "errors": [
    {
      "message": "Order failed processing",
      "orderId": "ORDER123"
    }
  ]
}`,
        code: `eventTime: "2024-11-03T10:30:00Z"`,
        expected: "Order appears in Commission Detail."
      },
    },
  ]}
/>

---

## Error #4 — Duplicate Order

<ExpandableParamTable
  params={[
    {
      name: "Order ID already exists",
      description: "Duplicate order submission.",
      required: "Validation",
      expandable: true,
      details: {
        type: "Deduplication",
        note: "Order ID must be unique.",
        additional: [
          "Duplicate submission",
          "Retry logic issue",
          "Non-unique IDs"
        ],
        resolution: [
          "Ensure unique orderId",
          "Track submissions",
          "Use restateOrders for updates"
        ],
        example: "Order ID already exists",
        code: `ORDER123_1699024800`,
        expected: "Order processed once."
      },
    },
  ]}
/>

---

# 🟩 Restatements

## Error #5 — Locked Order

<ExpandableParamTable
  params={[
    {
      name: "Cannot restate locked or closed order",
      description: "Order cannot be modified after locking.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Business Logic",
        note: "Occurs after locking period.",
        additional: [
          "Order locked",
          "Publisher paid",
          "Order closed"
        ],
        resolution: [
          "Check Commission Detail",
          "Use cancelOrders instead",
          "Submit earlier"
        ],
        example: "Order cannot be restated",
        expected: "Restatement works only for unlocked orders."
      },
    },
  ]}
/>

---

## Error #6 — Non-Commissionable Restatement

<ExpandableParamTable
  params={[
    {
      name: "Restatement would make order non-commissionable",
      description: "Restatement invalidates commission eligibility.",
      required: "Validation",
      expandable: true,
      details: {
        type: "Business Rule",
        note: "Commission cannot be removed via restatement.",
        additional: [
          "Excluded coupon",
          "Publisher-specific coupon",
          "Invalid attribution"
        ],
        resolution: [
          "Remove invalid coupon",
          "Use cancelOrders instead",
          "Validate coupon rules"
        ],
        example: "Restatement rejected",
        expected: "Restatement maintains commission eligibility."
      },
    },
  ]}
/>

---

### Understanding Restatement Records

When successful, restatements create:

1. Negative reversal record  
2. Updated order record  

---

# 🟨 Cancellations

## Error #7 — Missing Declined Status

<ExpandableParamTable
  params={[
    {
      name: "Order requires 'Declined' status",
      description: "Required for open-ended locking.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Cancellation",
        note: "Applies to open-ended programs.",
        additional: [
          "Missing orderStatus",
          "Incorrect config"
        ],
        resolution: [
          "Add orderStatus: 'Declined'",
          "Confirm locking setup"
        ],
        code: `orderStatus: "Declined"`,
        expected: "Order cancelled successfully."
      },
    },
  ]}
/>

---

## Error #8 — Order Not Found

<ExpandableParamTable
  params={[
    {
      name: "Order not found",
      description: "Order cannot be located.",
      required: "Validation",
      expandable: true,
      details: {
        type: "Lookup",
        note: "Order must exist.",
        additional: [
          "Wrong ID",
          "Order not created",
          "Typo"
        ],
        resolution: [
          "Verify in Commission Detail",
          "Check createOrders response",
          "Use exact case-sensitive ID"
        ],
        example: "Order not found",
        expected: "Cancellation succeeds."
      },
    },
  ]}
/>

---

# ⚙️ Performance & System Errors

## Error #9 — Rate Limiting

<ExpandableParamTable
  params={[
    {
      name: "Too many requests / timeout",
      description: "System limits exceeded.",
      required: "Performance",
      expandable: true,
      details: {
        type: "429",
        note: "High request volume.",
        additional: [
          "Too many requests",
          "Large batches",
          "High concurrency"
        ],
        resolution: [
          "Batch 1K–5K orders",
          "Add delays",
          "Throttle requests"
        ],
        example: "429 Too Many Requests",
        expected: "Requests succeed with pacing."
      },
    },
  ]}
/>

---

## Error #10 — Internal Server Error

<ExpandableParamTable
  params={[
    {
      name: "Internal Server Error",
      description: "Unexpected system issue.",
      required: "Server",
      expandable: true,
      details: {
        type: "500",
        note: "Temporary system issue.",
        additional: [
          "System load",
          "Service disruption",
          "Malformed data"
        ],
        resolution: [
          "Retry with backoff",
          "Test in test mode",
          "Log request/response"
        ],
        example: "500 Internal Server Error",
        expected: "Retry succeeds."
      },
    },
  ]}
/>

---

# Test Mode vs Production

<DynamicCodeBlock
  label="Endpoints"
  language="text"
  snippet={`Test: https://tracking-test.api.cj.com/graphql
Production: https://tracking.api.cj.com/graphql`}
/>

---

# Validation Checklist

- Token valid  
- Query correct  
- Unique orderId  
- eventTime valid  
- Attribution included  
- Batch size < 10,000  
- Tested in test mode  

---

# Debugging Steps

1. Fix errors in order  
2. Log request + response  
3. Test single order  
4. Compare working vs failing  

```graphql
errors {
  message
  orderId
  path
  extensions {
    code
  }
}


----------------------
OLD
# Troubleshooting & Common Errors: CJ Tracking API

Get quick solutions to common issues when working with CJ's Tracking API for new orders, restatements, and cancellations. This guide helps developers and technical users resolve errors efficiently.

***

## Prerequisites

Before troubleshooting, verify you have:

* Valid Personal Access Token from [CJ Developer Portal](https://developers.cj.com/account/personal-access-tokens)
* Correct API endpoint (production vs test mode)
* Appropriate authorization for your advertiser account
* Required attribution data (cjEvent, AID, or PID)

***

<br />

## Error Validation Order

CJ's Tracking API processes errors in a specific hierarchy. Fix errors in this order:

1. **Authentication Errors** - Invalid or missing credentials
2. **Schema Errors** - Malformed GraphQL queries
3. **Authorization Errors** - Insufficient permissions
4. **Field-Level Validation Errors** - Invalid data values
5. **Processing Errors** - Business logic failures

**Important:** You'll only see the next error level after fixing the current one.

***

## Common Authentication Errors

### Error: "Unauthorized" or "401"

**Symptoms:** Request rejected before processing

**Common Causes:**

* Missing or expired Personal Access Token
* Incorrect Authorization header format
* Token not associated with advertiser account

**Solutions:**

1. **Verify header format:**

```bash
curl -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -XPOST https://tracking.api.cj.com/graphql
```

2. **Generate new token:**
   * Navigate to [Personal Access Tokens](https://developers.cj.com/account/personal-access-tokens)
   * Log into your account
   * Create new token with appropriate scope

3. **Check token expiration:**
   * Tokens may expire after extended inactivity
   * Regenerate if token is older than 90 days

**Expected Result:** API returns GraphQL response with 200 status code

***

## Schema & Query Structure Errors

### Error: "Field '...' doesn't exist on type '...'"

**Symptoms:** Query validation fails

**Common Causes:**

* Misspelled field names
* Using deprecated fields
* Incorrect mutation name

**Solutions:**

1. **Verify mutation names:**
   * `createOrders` (not createOrder)
   * `restateOrders` (not updateOrders)
   * `cancelOrders` (not deleteOrders)

2. **Check field capitalization:**

```graphql
# Correct
mutation {
  createOrders(input: {
    orders: [{
      orderId: "12345"
      cjEvent: "abc123"
    }]
  })
}

# Incorrect - wrong casing
mutation {
  createOrders(input: {
    orders: [{
      OrderId: "12345"  # Should be orderId
      CJEvent: "abc123" # Should be cjEvent
    }]
  })
}
```

3. **Reference current schema:**
   * Review [Tracking API Reference](https://developers.cj.com/graphql/reference/private/Tracking)
   * Use GraphQL introspection in test mode

**Expected Result:** Query passes validation phase

***

## New Orders Errors

### Error: "Order accepted but failed in processing"

**Symptoms:** API accepts request (200 OK) but order doesn't appear in Commission Detail

**Common Causes:**

* Missing attribution data (cjEvent, AID/PID)
* Future event times
* Invalid data format

**Solutions:**

1. **Provide attribution data:**

```graphql
mutation {
  createOrders(input: {
    orders: [{
      orderId: "ORDER123"
      cjEvent: "YOUR_CJ_EVENT_ID"  # Best option
      eventTime: "2024-11-03T10:30:00Z"
      items: [{
        quantity: 1
        perItemSaleAmount: "29.99"
        # ... other fields
      }]
    }]
  }) {
    ok
    errors {
      message
      orderId
    }
  }
}
```

2. **Verify event time is not in future:**
   * Use current or past timestamps
   * Format: ISO 8601 (YYYY-MM-DDTHH:mm:ssZ)
   * Example: "2024-11-03T14:30:00Z"

3. **Attribution priority:**
   * **Best:** cjEvent (captured from Universal Tag)
   * **Fallback:** AID + PID combination
   * **Note:** If all three provided, cjEvent takes precedence

**Expected Result:** Order appears in Commission Detail report within minutes

***

### Error: "Order ID already exists"

**Symptoms:** Duplicate order rejection

**Common Causes:**

* Resubmitting the same order
* Not using unique order IDs
* Retry logic sending duplicates

**Solutions:**

1. **Use unique order identifiers:**
   * Append timestamp: `ORDER123_1699024800`
   * Include attempt counter: `ORDER123_retry1`

2. **Implement idempotency checks:**

```javascript
// Example: Track submitted orders
const submittedOrders = new Set();

if (!submittedOrders.has(orderId)) {
  await submitOrder(orderId);
  submittedOrders.add(orderId);
}
```

3. **Use restatements for updates:**
   * Don't resend as new order
   * Use `restateOrders` mutation instead

**Expected Result:** Each order ID processes once successfully

***

## Order Restatement Errors

### Error: "Cannot restate locked or closed order"

**Symptoms:** Restatement rejected for existing order

**Common Causes:**

* Order passed locking period
* Publisher already received payment
* Order marked as closed

**Solutions:**

1. **Check order status in Commission Detail:**
   * Navigate to CJ Account Manager
   * View order's current lock status
   * Verify posting date

2. **Use cancellation instead:**
   * For locked orders, use `cancelOrders`
   * Then submit new order with correct data

3. **Plan restatements within locking window:**
   * Default: 30 days from posting date
   * Check your program's specific locking period
   * Submit corrections promptly

**Expected Result:** Restatement accepted for unlocked orders only

***

### Error: "Restatement would make order non-commissionable"

**Symptoms:** API rejects restatement that removes commission eligibility

**Common Causes:**

* Adding excluded coupon code
* Adding exclusive coupon (assigned to different publisher)
* Changing attribution to ineligible source

**Solutions:**

1. **Review coupon exclusions:**

```graphql
# Check if coupon code is excluded
mutation {
  restateOrders(input: {
    orders: [{
      orderId: "ORDER123"
      # Remove or change excluded coupon
      couponCode: "VALID_COUPON"  
      # ... other fields
    }]
  })
}
```

2. **Use cancellation for non-commissionable scenarios:**
   * Don't attempt to restate with excluded criteria
   * Cancel order instead: `cancelOrders`

3. **Validate coupon eligibility:**
   * Check coupon settings in Account Manager
   * Ensure coupon isn't publisher-exclusive

**Expected Result:** Restatement maintains commission eligibility

***

### Understanding Restatement Records

**How restatements appear in reports:**

When a restatement processes successfully, you'll see **two new records** in Commission Detail:

1. **Zero record:** Full reversal of original order (negative values)
2. **New state record:** Complete order with updated information

This provides full audit trail while updating commission amounts.

***

## Order Cancellation Errors

### Error: "Order requires 'Declined' status"

**Symptoms:** Cancellation rejected for open-ended locking orders

**Common Causes:**

* Order uses open-ended locking
* Missing required status field
* Incorrect status value

**Solutions:**

1. **Check locking configuration:**
   * Verify if your program uses open-ended locking
   * Contact CJ support if uncertain

2. **Include status for open-ended locking:**

```graphql
mutation {
  cancelOrders(input: {
    orders: [{
      orderId: "ORDER123"
      orderStatus: "Declined"  # Required for open-ended
    }]
  }) {
    ok
    errors {
      message
      orderId
    }
  }
}
```

3. **Standard cancellations (fixed locking):**

```graphql
mutation {
  cancelOrders(input: {
    orders: [{
      orderId: "ORDER123"
      # No status needed for standard locking
    }]
  })
}
```

**Expected Result:** Order cancelled with all amounts set to zero

***

### Error: "Order not found"

**Symptoms:** Cannot cancel non-existent order

**Common Causes:**

* Incorrect order ID
* Order never successfully created
* Typo in order identifier

**Solutions:**

1. **Verify order ID in Commission Detail:**
   * Search by order ID in reporting
   * Check for slight variations in spelling
   * Confirm order was originally accepted

2. **Check order creation logs:**
   * Review response from original `createOrders` call
   * Verify order wasn't rejected initially

3. **Use exact order ID:**

```graphql
# Ensure exact match - case sensitive
cancelOrders(input: {
  orders: [{
    orderId: "ORDER-123"  # Not "order-123" or "ORDER_123"
  }]
})
```

**Expected Result:** Cancellation succeeds for existing orders

***

## Rate Limiting & Performance Errors

### Error: "Too many requests" or Timeout

**Symptoms:** Requests rejected or slow responses

**Common Causes:**

* Exceeding 120 concurrent connections
* Submitting more than 10,000 orders at once
* Excessive load on CJ system

**Solutions:**

1. **Batch orders appropriately:**
   * Maximum: 10,000 orders per request
   * Recommended: 1,000-5,000 orders per batch
   * Split large submissions into multiple requests

2. **Implement rate limiting:**

```javascript
// Example: Batch with delay
async function submitOrderBatches(orders) {
  const batchSize = 5000;
  
  for (let i = 0; i < orders.length; i += batchSize) {
    const batch = orders.slice(i, i + batchSize);
    await submitToTracking(batch);
    
    // Wait between batches
    if (i + batchSize < orders.length) {
      await new Promise(resolve => setTimeout(resolve, 2000));
    }
  }
}
```

3. **Handle connection limits:**
   * Reduce concurrent connections
   * Implement exponential backoff on failures
   * Queue requests during high traffic

**Expected Result:** Consistent API availability with proper pacing

***

### Generic Error: "Internal Server Error"

**Symptoms:** Cryptic error message without specific cause

**Common Causes:**

* Excessive system load
* Temporary service disruption
* Malformed data causing processing failure

**Solutions:**

1. **Implement retry logic:**

```javascript
async function apiCallWithRetry(mutation, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await executeGraphQL(mutation);
    } catch (error) {
      if (error.message.includes('Internal Server Error')) {
        // Wait with exponential backoff
        await new Promise(resolve => 
          setTimeout(resolve, Math.pow(2, attempt) * 1000)
        );
      } else {
        throw error; // Don't retry other errors
      }
    }
  }
  throw new Error('Max retries exceeded');
}
```

2. **Check CJ system status:**
   * Monitor for service alerts
   * Contact CJ support for extended outages

3. **Test in test mode first:**
   * Endpoint: `https://tracking-test.api.cj.com/graphql`
   * Validate query structure without production impact

**Expected Result:** Successful processing after retry or resolution

***

## Test Mode vs Production

### Using Test Mode

Test mode processes orders through full validation but **doesn't post to production reporting**.

**Test endpoint:**

```
https://tracking-test.api.cj.com/graphql
```

**Production endpoint:**

```
https://tracking.api.cj.com/graphql
```

**Best practices:**

* Validate all new integrations in test mode first
* Test error handling scenarios
* Verify data format before production deployment
* Use production only after successful testing

***

## Validation Checklist

Before submitting to production, verify:

* ✅ Personal Access Token is valid and authorized
* ✅ GraphQL query syntax is correct
* ✅ Order IDs are unique
* ✅ Event times are in past (not future)
* ✅ Attribution data included (cjEvent preferred)
* ✅ Batch size under 10,000 orders
* ✅ Currency codes are valid ISO 4217
* ✅ Amounts use proper decimal format
* ✅ Successfully tested in test mode
* ✅ Error handling implemented

***

## Debugging Steps

When encountering an error:

1. **Check error hierarchy position:**
   * Fix authentication first
   * Then schema errors
   * Then field validation
   * Finally business logic

2. **Review complete error response:**

```graphql
mutation {
  createOrders(input: {...}) {
    ok
    errors {
      message
      orderId
      path
      extensions {
        code
        # Additional context
      }
    }
  }
}
```

3. **Enable detailed logging:**
   * Log full request and response
   * Include timestamps
   * Track error patterns

4. **Isolate the issue:**
   * Test with single order first
   * Gradually increase complexity
   * Compare working vs failing requests

***

## Getting Additional Help

### Check Commission Detail Reports

Verify order status:

1. Log into CJ Account Manager
2. Navigate to Commission Detail report
3. Search by order ID, date range, or commission ID
4. Review transaction history and corrections

### Developer Resources

* [Tracking API Reference](https://developers.cj.com/graphql/reference/private/Tracking)
* [Personal Access Tokens](https://developers.cj.com/account/personal-access-tokens)
* [Commission Detail API](https://developers.cj.com/graphql/reference/Commission%20Detail)

***

## Related Resources

* [New Orders Implementation Guide](https://developers.cj.com/docs/advertiser-api-tracking/new-orders)
* [Order Restatements Guide](https://developers.cj.com/docs/advertiser-api-tracking/restatements)
* [Order Cancellations Guide](https://developers.cj.com/docs/advertiser-api-tracking/cancellations)
* [Universal Tag Integration](https://developers.cj.com/docs/advertiser-site-tracking/universal-tag-integration)
* [GraphQL Best Practices](https://graphql.org/learn/best-practices/)

***

## Quick Reference: Error Codes

| Error Type          | HTTP Status               | Typical Cause            | Quick Fix                        |
| ------------------- | ------------------------- | ------------------------ | -------------------------------- |
| Authentication      | 401                       | Invalid token            | Regenerate Personal Access Token |
| Schema Validation   | 200 + errors              | Malformed query          | Check field names and structure  |
| Authorization       | 200 + errors              | Insufficient permissions | Verify account access level      |
| Missing Attribution | 200 (processes but fails) | No cjEvent/AID/PID       | Add attribution data             |
| Duplicate Order     | 200 + errors              | Order ID exists          | Use unique IDs or restatement    |
| Locked Order        | 200 + errors              | Past locking period      | Use cancellation instead         |
| Rate Limiting       | 429 or timeout            | Too many requests        | Reduce batch size, add delays    |
| Internal Error      | 500                       | System issue             | Retry with exponential backoff   |

***