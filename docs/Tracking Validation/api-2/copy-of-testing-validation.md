---
title: Copy of Testing & Validation - Dasha
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  robots: index
---
# Troubleshooting & Common Errors: CJ Tracking API

This guide helps developers troubleshoot CJ Tracking API integrations across three sections:

- **New Orders**
- **Restatements**
- **Cancellations**

---

<PreflightNote
  items={[
    "Ensure you have a valid Personal Access Token from the CJ Developer Portal.",
    "Confirm you are using the correct endpoint for test mode or production.",
    "Verify your token is authorized for the advertiser account.",
    "Ensure attribution data is included. cjEvent is preferred. AID and PID may be used as fallback values.",
  ]}
/>

## Error Validation Order

CJ's Tracking API processes errors in a specific hierarchy. Resolve errors in this order:

1. Authentication errors
2. Schema errors
3. Authorization errors
4. Field-level validation errors
5. Processing errors

You will only see the next error level after fixing the current one.

---

# Authentication Errors

## Error #1: Unauthorized or 401

<ExpandableParamTable
  params={[
    {
      name: "Unauthorized or 401",
      description: "The request is rejected before processing begins.",
      required: "Authentication",
      expandable: true,
      details: {
        type: "HTTP 401",
        examples: [
          { value: "HTTP/1.1 401 Unauthorized" }
        ],
        note: "Common causes include a missing or expired Personal Access Token, an incorrect Authorization header format, or a token that is not associated with the advertiser account. Verify that the request uses the Authorization header in the format Bearer YOUR_TOKEN_HERE. After fixing the issue, the API should return a GraphQL response with HTTP 200."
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

## Error #2: Field does not exist on type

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

Use this section to troubleshoot errors related to the `createOrders` mutation.

## Error #3: Order accepted but failed in processing

<ExpandableParamTable
  params={[
    {
      name: "Order accepted but failed in processing",
      description: "The request is accepted, but the order does not process successfully.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Processing Error",
        examples: [
          { value: "Order failed processing" }
        ],
        note: "Common causes include missing attribution data, a future eventTime, or invalid order data. Provide cjEvent when available, ensure eventTime is current or in the past, and validate all required order fields. Successful orders should appear in Commission Detail within minutes."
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

### Attribution Priority

- **Preferred:** `cjEvent`
- **Fallback:** `AID` and `PID`
- If all values are present, `cjEvent` takes precedence

## Error #4: Order ID already exists

<ExpandableParamTable
  params={[
    {
      name: "Order ID already exists",
      description: "A duplicate order submission was detected.",
      required: "Field Validation",
      expandable: true,
      details: {
        type: "Deduplication Error",
        examples: [
          { value: "Order ID already exists" },
          { value: "ORDER123_1699024800" },
          { value: "ORDER123_retry1" }
        ],
        note: "Common causes include resubmitting the same order, retry logic sending duplicates, or using non-unique order IDs. Use unique order identifiers and use restateOrders for updates instead of sending the same order again as a new order."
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

Use this section to troubleshoot errors related to the `restateOrders` mutation.

## Error #5: Cannot restate locked or closed order

<ExpandableParamTable
  params={[
    {
      name: "Cannot restate locked or closed order",
      description: "The restatement is rejected because the order can no longer be modified.",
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

## Error #6: Restatement would make order non-commissionable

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

## Understanding Restatement Records

When a restatement processes successfully, you will see two new records in Commission Detail:

1. A reversal record for the original order
2. A new state record with the updated order information

This creates a full audit trail while updating commission amounts.

---

# Cancellations

Use this section to troubleshoot errors related to the `cancelOrders` mutation.

## Error #7: Order requires Declined status

<ExpandableParamTable
  params={[
    {
      name: "Order requires Declined status",
      description: "The cancellation is rejected because orderStatus is required.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Cancellation Error",
        examples: [
          { value: "Declined" }
        ],
        note: "This usually applies to programs using open-ended locking. Include orderStatus with the value Declined when required. For programs using standard locking, the status field may not be necessary."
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

## Error #8: Order not found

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

<DynamicCodeBlock
  label="Exact Order ID Example"
  language="graphql"
  snippet={`cancelOrders(input: {
  orders: [{
    orderId: "ORDER-123"
  }]
})`}
/>

---

# Rate Limiting & Performance Errors

## Error #9: Too many requests or timeout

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

## Error #10: Internal Server Error

<ExpandableParamTable
  params={[
    {
      name: "Internal Server Error",
      description: "An unexpected system error occurs during processing.",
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

<FilterableParamTable
  description="Use this table as a quick reference for common Tracking API error categories."
  columns={[
    { key: "errorType", label: "Error Type" },
    { key: "httpStatus", label: "HTTP Status" },
    { key: "cause", label: "Typical Cause" },
    { key: "fix", label: "Quick Fix" },
  ]}
  searchKeys={["errorType", "cause", "fix"]}
  rows={[
    { errorType: "Authentication", httpStatus: "401", cause: "Invalid token", fix: "Regenerate Personal Access Token" },
    { errorType: "Schema Validation", httpStatus: "200 + errors", cause: "Malformed query", fix: "Check field names and structure" },
    { errorType: "Authorization", httpStatus: "200 + errors", cause: "Insufficient permissions", fix: "Verify account access level" },
    { errorType: "Missing Attribution", httpStatus: "200 (processes but fails)", cause: "No cjEvent, AID, or PID", fix: "Add attribution data" },
    { errorType: "Duplicate Order", httpStatus: "200 + errors", cause: "Order ID exists", fix: "Use unique IDs or restatement" },
    { errorType: "Locked Order", httpStatus: "200 + errors", cause: "Past locking period", fix: "Use cancellation instead" },
    { errorType: "Rate Limiting", httpStatus: "429 or timeout", cause: "Too many requests", fix: "Reduce batch size and add delays" },
    { errorType: "Internal Error", httpStatus: "500", cause: "System issue", fix: "Retry with exponential backoff" },
  ]}
/>