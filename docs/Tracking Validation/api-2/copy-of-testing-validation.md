---
title: Copy of Testing & Validation - Dasha
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  robots: index
---
# Troubleshooting & Common Errors: CJ Tracking API

This guide helps developers troubleshoot CJ Tracking API integrations across three key areas:

- **New Orders**
- **Restatements**
- **Cancellations**

---

<PreflightNote
  items={[
    "Ensure you have a valid Personal Access Token from the CJ Developer Portal.",
    "Confirm you are using the correct endpoint (test vs production).",
    "Verify your token is authorized for the advertiser account.",
    "Ensure attribution data is included (cjEvent preferred, or AID + PID).",
  ]}
/>

## Error Validation Order

CJ's Tracking API processes errors in a specific hierarchy. Always resolve errors in this order:

1. Authentication
2. Schema validation
3. Authorization
4. Field-level validation
5. Processing

**Important:** You will only see the next error level after fixing the current one.

---

# Authentication Errors

## Error #1 - Unauthorized / 401

<ExpandableParamTable
  params={[
    {
      name: "Unauthorized / 401",
      description: "Request rejected before processing begins.",
      required: "Authentication",
      expandable: true,
      details: {
        type: "HTTP 401",
        examples: [
          { value: "HTTP/1.1 401 Unauthorized" }
        ],
        note: "Common causes include a missing or expired Personal Access Token, an incorrect Authorization header format, or a token that is not associated with the advertiser account. Verify that the request uses the Authorization header in the format 'Bearer YOUR_TOKEN_HERE'. Once corrected, the API should return a GraphQL response with HTTP 200."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="Authorization Header Example"
  language="bash"
  snippet={`curl -H "Authorization: Bearer YOUR_TOKEN_HERE" \\
  -XPOST https://tracking.api.cj.com/graphql`}
/>

---

# Schema & Query Structure Errors

## Error #2 - Field does not exist on type

<ExpandableParamTable
  params={[
    {
      name: "Field does not exist on type",
      description: "The GraphQL query structure is invalid.",
      required: "Schema",
      expandable: true,
      details: {
        type: "GraphQL Validation Error",
        examples: [
          { value: "Field 'OrderId' is not defined" },
          { value: "Field 'CJEvent' is not defined" }
        ],
        note: "Common causes include misspelled field names, incorrect mutation names, or incorrect field casing. Use createOrders, restateOrders, and cancelOrders exactly as documented. Verify fields such as orderId and cjEvent against the current Tracking API schema."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="Schema Example"
  language="graphql"
  snippet={`# Correct
mutation {
  createOrders(input: {
    orders: [{
      orderId: "12345"
      cjEvent: "abc123"
    }]
  })
}

# Incorrect
mutation {
  createOrders(input: {
    orders: [{
      OrderId: "12345"
      CJEvent: "abc123"
    }]
  })
}`}
/>

---

# New Orders

## Error #3 - Order accepted but failed in processing

<ExpandableParamTable
  params={[
    {
      name: "Order accepted but failed in processing",
      description: "The request is accepted but the order does not process successfully.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Processing Error",
        examples: [
          { value: "Order failed processing" }
        ],
        note: "Common causes include missing attribution data, a future eventTime, or invalid order data. Provide cjEvent when available, ensure eventTime is current or in the past, and validate all required order fields. Orders that process successfully should appear in Commission Detail within minutes."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="New Order Example"
  language="graphql"
  snippet={`mutation {
  createOrders(input: {
    orders: [{
      orderId: "ORDER123"
      cjEvent: "YOUR_CJ_EVENT_ID"
      eventTime: "2024-11-03T10:30:00Z"
      items: [{
        quantity: 1
        perItemSaleAmount: "29.99"
      }]
    }]
  }) {
    ok
    errors {
      message
      orderId
    }
  }
}`}
/>

## Error #4 - Order ID already exists

<ExpandableParamTable
  params={[
    {
      name: "Order ID already exists",
      description: "Duplicate order submission detected.",
      required: "Field Validation",
      expandable: true,
      details: {
        type: "Deduplication Error",
        examples: [
          { value: "Order ID already exists" },
          { value: "ORDER123_1699024800" },
          { value: "ORDER123_retry1" }
        ],
        note: "Common causes include resubmitting the same order, retry logic sending duplicates, or using non-unique order IDs. Use unique order identifiers and use restateOrders for updates instead of resending the order as a new order."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="Idempotency Example"
  language="javascript"
  snippet={`const submittedOrders = new Set();

if (!submittedOrders.has(orderId)) {
  await submitOrder(orderId);
  submittedOrders.add(orderId);
}`}
/>

---

# Restatements

## Error #5 - Cannot restate locked or closed order

<ExpandableParamTable
  params={[
    {
      name: "Cannot restate locked or closed order",
      description: "Restatement rejected for an order that can no longer be modified.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Business Logic Error",
        examples: [
          { value: "Cannot restate locked or closed order" }
        ],
        note: "Common causes include the order passing the locking period, the publisher already being paid, or the order being marked as closed. Check the order status in Commission Detail. If the order is locked, use cancelOrders and then submit a corrected new order if needed."
      },
    },
  ]}
/>

## Error #6 - Restatement would make order non-commissionable

<ExpandableParamTable
  params={[
    {
      name: "Restatement would make order non-commissionable",
      description: "The restatement would remove commission eligibility.",
      required: "Validation",
      expandable: true,
      details: {
        type: "Business Rule Error",
        examples: [
          { value: "Restatement would make order non-commissionable" }
        ],
        note: "This can happen when the restatement adds an excluded coupon code, a publisher-exclusive coupon, or changes attribution to an ineligible source. Review coupon eligibility and use cancelOrders instead when the order should no longer be commissionable."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="Restatement Example"
  language="graphql"
  snippet={`mutation {
  restateOrders(input: {
    orders: [{
      orderId: "ORDER123"
      couponCode: "VALID_COUPON"
    }]
  })
}`}
/>

### Understanding Restatement Records

When a restatement processes successfully, you will see **two new records** in Commission Detail:

1. A zero or reversal record for the original order
2. A new state record with the updated order information

This provides a full audit trail while updating commission amounts.

---

# Cancellations

## Error #7 - Order requires Declined status

<ExpandableParamTable
  params={[
    {
      name: "Order requires Declined status",
      description: "Cancellation rejected because orderStatus is required.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Cancellation Error",
        examples: [
          { value: "Declined" }
        ],
        note: "This usually applies to programs using open-ended locking. Include orderStatus: 'Declined' when required. For programs using standard locking, the status field may not be necessary."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="Cancellation Example for Open-Ended Locking"
  language="graphql"
  snippet={`mutation {
  cancelOrders(input: {
    orders: [{
      orderId: "ORDER123"
      orderStatus: "Declined"
    }]
  }) {
    ok
    errors {
      message
      orderId
    }
  }
}`}
/>

## Error #8 - Order not found

<ExpandableParamTable
  params={[
    {
      name: "Order not found",
      description: "The order cannot be located for cancellation.",
      required: "Validation",
      expandable: true,
      details: {
        type: "Lookup Error",
        examples: [
          { value: "ORDER-123" }
        ],
        note: "Common causes include an incorrect order ID, a typo, or an order that was never successfully created. Verify the original createOrders response and confirm the exact case-sensitive order ID in Commission Detail before attempting cancellation."
      },
    },
  ]}
/>

---

# Rate Limiting & Performance Errors

## Error #9 - Too many requests or timeout

<ExpandableParamTable
  params={[
    {
      name: "Too many requests or timeout",
      description: "Requests are rejected or slowed due to high volume.",
      required: "Performance",
      expandable: true,
      details: {
        type: "429 or Timeout",
        examples: [
          { value: "429 Too Many Requests" },
          { value: "1000-5000 orders per batch" },
          { value: "10000 orders maximum per request" }
        ],
        note: "Common causes include too many concurrent connections, submitting too many orders at once, or excessive load. Batch large submissions into smaller requests, add delays between batches, and implement throttling or exponential backoff."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="Batching Example"
  language="javascript"
  snippet={`async function submitOrderBatches(orders) {
  const batchSize = 5000;

  for (let i = 0; i < orders.length; i += batchSize) {
    const batch = orders.slice(i, i + batchSize);
    await submitToTracking(batch);

    if (i + batchSize < orders.length) {
      await new Promise(resolve => setTimeout(resolve, 2000));
    }
  }
}`}
/>

## Error #10 - Internal Server Error

<ExpandableParamTable
  params={[
    {
      name: "Internal Server Error",
      description: "Unexpected system error during processing.",
      required: "Server",
      expandable: true,
      details: {
        type: "HTTP 500",
        examples: [
          { value: "500 Internal Server Error" }
        ],
        note: "This is usually temporary and may be caused by excessive system load, a temporary service disruption, or malformed data. Retry with exponential backoff, validate the request in test mode, and log full request and response details."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="Retry Logic Example"
  language="javascript"
  snippet={`async function apiCallWithRetry(mutation, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await executeGraphQL(mutation);
    } catch (error) {
      if (error.message.includes('Internal Server Error')) {
        await new Promise(resolve =>
          setTimeout(resolve, Math.pow(2, attempt) * 1000)
        );
      } else {
        throw error;
      }
    }
  }

  throw new Error('Max retries exceeded');
}`}
/>

---

# Test Mode vs Production

<DynamicCodeBlock
  label="Endpoints"
  language="text"
  snippet={`https://tracking-test.api.cj.com/graphql
https://tracking.api.cj.com/graphql`}
/>

Test mode validates requests through the full validation flow but does not post transactions to production reporting.

---

# Validation Checklist

- Personal Access Token is valid and authorized
- GraphQL query syntax is correct
- Order IDs are unique
- eventTime is not in the future
- Attribution data is included
- Batch size is under 10,000 orders
- Currency codes use valid ISO 4217 values
- Amounts use proper decimal format
- Requests pass in test mode
- Error handling is implemented

---

# Debugging Steps

1. Fix errors in validation order
2. Review the complete error response
3. Log the full request and response
4. Test with a single order first
5. Compare a working request to a failing request

<DynamicCodeBlock
  label="GraphQL Error Response Example"
  language="graphql"
  snippet={`mutation {
  createOrders(input: {...}) {
    ok
    errors {
      message
      orderId
      path
      extensions {
        code
      }
    }
  }
}`}
/>

---

# Quick Reference: Error Codes

| Error Type | HTTP Status | Typical Cause | Quick Fix |
| --- | --- | --- | --- |
| Authentication | 401 | Invalid token | Regenerate Personal Access Token |
| Schema Validation | 200 + errors | Malformed query | Check field names and structure |
| Authorization | 200 + errors | Insufficient permissions | Verify account access level |
| Missing Attribution | 200 (processes but fails) | No cjEvent, AID, or PID | Add attribution data |
| Duplicate Order | 200 + errors | Order ID exists | Use unique IDs or restatement |
| Locked Order | 200 + errors | Past locking period | Use cancellation instead |
| Rate Limiting | 429 or timeout | Too many requests | Reduce batch size and add delays |
| Internal Error | 500 | System issue | Retry with exponential backoff |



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
````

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
