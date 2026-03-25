---
title: Copy of Testing & Validation
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  robots: index
---
# Troubleshooting & Common Errors: CJ Tracking API

Get quick solutions to common issues when working with CJ's Tracking API for **New Orders**, **Restatements**, and **Cancellations**. This guide is designed to help developers validate requests, isolate errors, and resolve issues efficiently.

***

<PreflightNote
  items={[
    "Ensure you have a valid Personal Access Token from the CJ Developer Portal.",
    "Confirm you are using the correct API endpoint for production or test mode.",
    "Verify your token is authorized for the advertiser account you are working with.",
    "Ensure your request includes required attribution data. cjEvent is preferred. AID and PID may be used as fallback values."
  ]}
/>

## Error Validation Order

CJ's Tracking API processes errors in a specific hierarchy. Fix errors in the following order:

1. Authentication errors
2. Schema errors
3. Authorization errors
4. Field-level validation errors
5. Processing errors

**Important:** You will only see the next error level after resolving the current one.

***

# Authentication Errors

## Error 1: Unauthorized or 401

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
        note: "This error usually means the Personal Access Token is missing, expired, incorrectly formatted, or not associated with the advertiser account."
      }
    }
  ]}
/>

**Symptoms**

* Request is rejected immediately
* Validation does not begin

**Common Causes**

* Missing or expired Personal Access Token
* Incorrect `Authorization` header format
* Token not associated with the advertiser account

**Solutions**

1. Verify the header format:

```bash
curl -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -XPOST https://tracking.api.cj.com/graphql
```

2. Generate a new token:
   * Navigate to [Personal Access Tokens](https://developers.cj.com/account/personal-access-tokens)
   * Log into your account
   * Create a new token with the appropriate scope

3. Check token age and status:
   * Tokens may expire after extended inactivity
   * Regenerate the token if necessary

**Expected Result**

The API returns a GraphQL response with HTTP 200.

***

# Schema & Query Structure Errors

## Error 2: Field does not exist on type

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
        note: "This error usually means the query contains misspelled fields, incorrect mutation names, deprecated fields, or incorrect casing."
      }
    }
  ]}
/>

**Symptoms**

* Query validation fails before the request is processed

**Common Causes**

* Misspelled field names
* Using deprecated fields
* Incorrect mutation name
* Incorrect field casing

**Solutions**

1. Verify mutation names:
   * `createOrders`
   * `restateOrders`
   * `cancelOrders`

2. Check field capitalization:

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

# Incorrect
mutation {
  createOrders(input: {
    orders: [{
      OrderId: "12345"
      CJEvent: "abc123"
    }]
  })
}
```

3. Reference the current schema:
   * Review the [Tracking API Reference](https://developers.cj.com/graphql/reference/private/Tracking)
   * Use GraphQL introspection in test mode if needed

**Expected Result**

The query passes schema validation and moves to the next validation stage.

***

# New Orders

Use this section to troubleshoot errors related to the `createOrders` mutation.

## Error 3: Order accepted but failed in processing

<ExpandableParamTable
  params={[
    {
      name: "Order accepted but failed in processing",
      description: "The request returns HTTP 200, but the order does not process successfully.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Processing Error",
        examples: [
          { value: "Order failed processing" }
        ],
        note: "This error usually occurs when attribution data is missing, eventTime is in the future, or the order payload contains invalid or incomplete data."
      }
    }
  ]}
/>

**Symptoms**

* API returns HTTP 200
* The order does not appear in Commission Detail

**Common Causes**

* Missing attribution data such as `cjEvent`, `AID`, or `PID`
* `eventTime` is in the future
* Invalid or incomplete order data

**Solutions**

1. Provide attribution data:

```graphql
mutation {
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
}
```

2. Verify `eventTime`:
   * Use a current or past timestamp
   * Format must be ISO 8601
   * Example: `2024-11-03T14:30:00Z`

3. Validate attribution priority:
   * **Preferred:** `cjEvent`
   * **Fallback:** `AID` + `PID`
   * If all values are present, `cjEvent` takes precedence

**Expected Result**

The order processes successfully and appears in Commission Detail within minutes.

***

## Error 4: Order ID already exists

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
        note: "This error occurs when the same order is submitted more than once or when order IDs are not unique."
      }
    }
  ]}
/>

**Symptoms**

* Duplicate order rejection

**Common Causes**

* Resubmitting the same order
* Not using unique order IDs
* Retry logic sending duplicates

**Solutions**

1. Use unique order identifiers:
   * Append a timestamp: `ORDER123_1699024800`
   * Include an attempt counter: `ORDER123_retry1`

2. Implement idempotency checks:

```javascript
const submittedOrders = new Set();

if (!submittedOrders.has(orderId)) {
  await submitOrder(orderId);
  submittedOrders.add(orderId);
}
```

3. Use restatements for updates:
   * Do not resend the order as a new order
   * Use `restateOrders` instead

**Expected Result**

Each order ID is processed once successfully.

***

# Restatements

Use this section to troubleshoot errors related to the `restateOrders` mutation.

## Error 5: Cannot restate locked or closed order

<ExpandableParamTable
  params={[
    {
      name: "Cannot restate locked or closed order",
      description: "The order can no longer be modified through a restatement.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Business Logic Error",
        examples: [
          { value: "Cannot restate locked or closed order" }
        ],
        note: "This error usually occurs when the order has passed the locking period, the publisher has already been paid, or the order is marked as closed."
      }
    }
  ]}
/>

**Symptoms**

* Restatement request is rejected for an existing order

**Common Causes**

* Order passed the locking period
* Publisher already received payment
* Order is marked as closed

**Solutions**

1. Check the order status in Commission Detail:
   * Log into CJ Account Manager
   * View the order's current lock status
   * Verify the posting date

2. Use cancellation instead:
   * If the order is locked, use `cancelOrders`
   * Then submit a corrected new order if needed

3. Plan restatements within the locking window:
   * Default locking window is often 30 days from posting
   * Confirm your program's specific locking rules
   * Submit corrections promptly

**Expected Result**

Restatement is accepted for unlocked orders only.

***

## Error 6: Restatement would make order non-commissionable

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
        note: "This error occurs when the restatement adds an excluded coupon code, a publisher-exclusive coupon, or changes attribution to an ineligible source."
      }
    }
  ]}
/>

**Symptoms**

* Restatement is rejected even though the order exists

**Common Causes**

* Adding an excluded coupon code
* Adding a publisher-exclusive coupon assigned to another publisher
* Changing attribution to an ineligible source

**Solutions**

1. Review coupon exclusions:

```graphql
mutation {
  restateOrders(input: {
    orders: [{
      orderId: "ORDER123"
      couponCode: "VALID_COUPON"
    }]
  })
}
```

2. Use cancellation instead:
   * Do not attempt to restate an order into a non-commissionable state
   * Use `cancelOrders` if the order should no longer be commissionable

3. Validate coupon eligibility:
   * Check coupon settings in Account Manager
   * Confirm the coupon is not excluded or publisher-exclusive

**Expected Result**

Restatement maintains commission eligibility and processes successfully.

## Understanding Restatement Records

When a restatement processes successfully, you will see **two new records** in Commission Detail:

1. A reversal record for the original order
2. A new state record with the updated order information

This creates a complete audit trail while updating commission amounts.

***

# Cancellations

Use this section to troubleshoot errors related to the `cancelOrders` mutation.

## Error 7: Order requires Declined status

<ExpandableParamTable
  params={[
    {
      name: "Order requires Declined status",
      description: "Cancellation is rejected because orderStatus is required.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Cancellation Error",
        examples: [
          { value: "Declined" }
        ],
        note: "This requirement usually applies to programs using open-ended locking."
      }
    }
  ]}
/>

**Symptoms**

* Cancellation request is rejected for an open-ended locking program

**Common Causes**

* Order uses open-ended locking
* Missing required `orderStatus`
* Incorrect status value

**Solutions**

1. Check locking configuration:
   * Verify whether your program uses open-ended locking
   * Contact CJ support if you are unsure

2. Include the required status for open-ended locking:

```graphql
mutation {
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
}
```

3. For standard cancellations:

```graphql
mutation {
  cancelOrders(input: {
    orders: [{
      orderId: "ORDER123"
    }]
  })
}
```

**Expected Result**

The order is cancelled successfully and amounts are set to zero where applicable.

***

## Error 8: Order not found

<ExpandableParamTable
  params={[
    {
      name: "Order not found",
      description: "The specified order cannot be located.",
      required: "Validation",
      expandable: true,
      details: {
        type: "Lookup Error",
        examples: [
          { value: "ORDER-123" }
        ],
        note: "This error usually means the order ID is incorrect, the order was never created successfully, or the identifier does not match exactly."
      }
    }
  ]}
/>

**Symptoms**

* Cancellation fails because the order cannot be found

**Common Causes**

* Incorrect order ID
* Order never successfully created
* Typo in the identifier

**Solutions**

1. Verify the order ID in Commission Detail:
   * Search by order ID in reporting
   * Check for small variations in spelling
   * Confirm the order was originally accepted

2. Check order creation logs:
   * Review the response from the original `createOrders` call
   * Verify the order was not rejected initially

3. Use the exact order ID:

```graphql
cancelOrders(input: {
  orders: [{
    orderId: "ORDER-123"
  }]
})
```

**Expected Result**

Cancellation succeeds for an existing order with the exact matching ID.

***

# Rate Limiting & Performance Errors

## Error 9: Too many requests or timeout

<ExpandableParamTable
  params={[
    {
      name: "Too many requests or timeout",
      description: "Requests are rejected or slowed because request volume exceeds system limits.",
      required: "Performance",
      expandable: true,
      details: {
        type: "429 or Timeout",
        examples: [
          { value: "429 Too Many Requests" },
          { value: "1000-5000 orders per batch" },
          { value: "10000 orders maximum per request" }
        ],
        note: "This error usually occurs when too many concurrent connections are used, batch sizes are too large, or overall request volume is too high."
      }
    }
  ]}
/>

**Symptoms**

* Requests are rejected
* Responses are slow
* Timeouts occur during submission

**Common Causes**

* Exceeding 120 concurrent connections
* Submitting more than 10,000 orders at once
* Excessive load on CJ systems

**Solutions**

1. Batch orders appropriately:
   * Maximum: 10,000 orders per request
   * Recommended: 1,000 to 5,000 orders per batch
   * Split large submissions into multiple requests

2. Implement rate limiting:

```javascript
async function submitOrderBatches(orders) {
  const batchSize = 5000;

  for (let i = 0; i < orders.length; i += batchSize) {
    const batch = orders.slice(i, i + batchSize);
    await submitToTracking(batch);

    if (i + batchSize < orders.length) {
      await new Promise(resolve => setTimeout(resolve, 2000));
    }
  }
}
```

3. Handle connection limits:
   * Reduce concurrent connections
   * Implement exponential backoff on failures
   * Queue requests during high traffic

**Expected Result**

Requests complete consistently with proper pacing and batching.

***

## Error 10: Internal Server Error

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
        note: "This error is usually temporary and may be caused by excessive system load, temporary service disruption, or malformed data."
      }
    }
  ]}
/>

**Symptoms**

* A generic server error is returned
* The response does not clearly identify the root cause

**Common Causes**

* Excessive system load
* Temporary service disruption
* Malformed data causing processing failure

**Solutions**

1. Implement retry logic:

```javascript
async function apiCallWithRetry(mutation, maxRetries = 3) {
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
}
```

2. Check CJ system status:
   * Monitor for service alerts
   * Contact CJ support for extended outages

3. Validate in test mode first:
   * Use the test endpoint before moving to production

**Expected Result**

The request succeeds after retry or after the service issue is resolved.

***

# Test Mode vs Production

## Using Test Mode

Test mode runs requests through the full validation flow but does **not** post transactions to production reporting.

**Test endpoint**

```text
https://tracking-test.api.cj.com/graphql
```

**Production endpoint**

```text
https://tracking.api.cj.com/graphql
```

**Best Practices**

* Validate all new integrations in test mode first
* Test error handling scenarios
* Verify data format before production deployment
* Use production only after successful testing

***

# Validation Checklist

Before submitting to production, verify:

* Personal Access Token is valid and authorized
* GraphQL query syntax is correct
* Order IDs are unique
* eventTime is not in the future
* Attribution data is included
* Batch size is under 10,000 orders
* Currency codes use valid ISO 4217 values
* Amounts use proper decimal format
* Requests pass in test mode
* Error handling is implemented

***

# Debugging Steps

When encountering an error:

1. Check the error hierarchy position
2. Review the complete error response
3. Log the full request and response
4. Test with a single order first
5. Compare a working request to a failing request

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
      }
    }
  }
}
```

***

# Getting Additional Help

## Check Commission Detail Reports

To verify order status:

1. Log into CJ Account Manager
2. Navigate to Commission Detail
3. Search by order ID, date range, or commission ID
4. Review transaction history and corrections

## Developer Resources

* [Tracking API Reference](https://developers.cj.com/graphql/reference/private/Tracking)
* [Personal Access Tokens](https://developers.cj.com/account/personal-access-tokens)
* [Commission Detail API](https://developers.cj.com/graphql/reference/Commission%20Detail)

<br />

***

# Quick Reference: Error Codes

* **Authentication** — HTTP 401 — Invalid token — Regenerate Personal Access Token
* **Schema Validation** — HTTP 200 with errors — Malformed query — Check field names and structure
* **Authorization** — HTTP 200 with errors — Insufficient permissions — Verify account access level
* **Missing Attribution** — HTTP 200 but processing fails — No `cjEvent`, `AID`, or `PID` — Add attribution data
* **Duplicate Order** — HTTP 200 with errors — Order ID already exists — Use unique IDs or restatement
* **Locked Order** — HTTP 200 with errors — Past locking period — Use cancellation instead
* **Rate Limiting** — HTTP 429 or timeout — Too many requests — Reduce batch size and add delays
* **Internal Error** — HTTP 500 — System issue — Retry with exponential backoff

<br />

NEW:

# Troubleshooting & Common Errors: CJ Tracking API

Get quick solutions to common issues when working with CJ's Tracking API for **New Orders**, **Restatements**, and **Cancellations**. This guide is designed to help developers validate requests, isolate errors, and resolve issues efficiently.

***

<PreflightNote
  items={[
    "Ensure you have a valid Personal Access Token from the CJ Developer Portal.",
    "Confirm you are using the correct API endpoint for production or test mode.",
    "Verify your token is authorized for the advertiser account you are working with.",
    "Ensure your request includes required attribution data. cjEvent is preferred. AID and PID may be used as fallback values."
  ]}
/>

***

## Error Validation Order

CJ's Tracking API processes errors in a specific hierarchy. Fix errors in the following order:

1. **Authentication errors**
2. **Schema errors**
3. **Authorization errors**
4. **Field-level validation errors**
5. **Processing errors**

**Important:** You will only see the next error level after resolving the current one.

---

# Authentication Errors

## Error 1: Unauthorized or 401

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
        note: "This error usually means the Personal Access Token is missing, expired, incorrectly formatted, or not associated with the advertiser account."
      }
    }
  ]}
/>

* Request is rejected immediately
* Validation does not begin

**Common Causes**

* Missing or expired Personal Access Token
* Incorrect `Authorization` header format
* Token not associated with the advertiser account

**Solutions**

1. Verify the header format:

```bash
curl -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -XPOST https://tracking.api.cj.com/graphql
```

2. Generate a new token:
   * Navigate to [Personal Access Tokens](https://developers.cj.com/account/personal-access-tokens)
   * Log into your account
   * Create a new token with the appropriate scope

3. Check token age and status:
   * Tokens may expire after extended inactivity
   * Regenerate the token if necessary

**Expected Result**

The API returns a GraphQL response with HTTP 200.

---

# Schema & Query Structure Errors

## Error 2: Field does not exist on type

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
        note: "This error usually means the query contains misspelled fields, incorrect mutation names, deprecated fields, or incorrect casing."
      }
    }
  ]}
/>

* Query validation fails before the request is processed
* Examples: "Field 'OrderId' is not defined" or "Field 'CJEvent' is not defined"

**Common Causes**

* Misspelled field names
* Using deprecated fields
* Incorrect mutation name
* Incorrect field casing

**Solutions**

1. Verify mutation names:
   * `createOrders`
   * `restateOrders`
   * `cancelOrders`

2. Check field capitalization:

```graphql
# ✓ Correct
mutation {
  createOrders(input: {
    orders: [{
      orderId: "12345"
      cjEvent: "abc123"
    }]
  })
}

# ✗ Incorrect
mutation {
  createOrders(input: {
    orders: [{
      OrderId: "12345"
      CJEvent: "abc123"
    }]
  })
}
```

3. Reference the current schema:
   * Review the [Tracking API Reference](https://developers.cj.com/graphql/reference/private/Tracking)
   * Use GraphQL introspection in test mode if needed

**Expected Result**

The query passes schema validation and moves to the next validation stage.

---

# New Orders

Use this section to troubleshoot errors related to the `createOrders` mutation.

## Successful New Order Response Example

### GraphQL Mutation

```graphql
mutation {
  createOrders(newOrders:[{
    enterpriseId: <your-enterprise-id>,
    actionTrackerId: 18,
    eventTime: "2020-05-09T18:08:36.089Z",
    orderId:"2011",
    cjEvent: "7166ddf3b35b11eb834200a10a1eb972",
    amount: 200.75,
    discount: 50.50,
    verticalParameters: {
      advertiserVertical: Travel,
      confirmationNumber: "YN25890C"
      originCity: "Los Angeles",
      originState: "California",
      destinationCity: "Seattle",
      destinationState: "Washington",
      noCancellation: "true"
    },
    items: [
       { unitPrice: 100.75, quantity: 1, sku: "sku1", discount: 50.50 },
       { unitPrice: 100, quantity: 1, sku: "sku2", discount: 0.00 }
    ],
    coupon: "SALE20",
    currency: "USD"
  }]) {
    orders {
        submissionId,
      	orderReceivedTime,
        advertiser { enterpriseId },
      	actionTracker { id },
        eventTime,
      	orderId,
      	cjEvent,
      	amount,
     	discount,
        verticalParameters { advertiserVertical, confirmationNumber, originCity, originState, destinationCity, destinationState, noCancellation },
        items {
            unitPrice,
            quantity,
            sku,
            discount
        },
        coupon,
        currency
    }
    errors {
        message, fields
    }
  }
}
```

### cURL Command

```bash
curl 'https://tracking.api.cj.com/graphql' \
 -X POST \
 -H 'Authorization: Bearer <your-personal-access-token>' \
 -d '{"query":"mutation  { createOrders(newOrders: [{ enterpriseId: <your-enterprise-id>, actionTrackerId: 18, eventTime: \"2020-05-09T18:08:36.089Z\", orderId: \"2011\", cjEvent: \"7166ddf3b35b11eb834200a10a1eb972\", amount: 200.75, discount: 50.50, verticalParameters: { advertiserVertical: Travel, confirmationNumber: \"YN25890C\", originCity: \"Los Angeles\", originState: \"California\", destinationCity: \"Seattle\", destinationState: \"Washington\", noCancellation: \"true\" }, items: [ { unitPrice: 100.75, quantity: 1, sku: \"sku1\", discount: \"50.50\"}, { unitPrice: 100, quantity: 1, sku: \"sku2\", discount: \"0.00\"} ], coupon: \"SALE20\",  currency: \"USD\" }]) { orders { submissionId orderReceivedTime advertiser { enterpriseId } actionTracker { id } eventTime orderId cjEvent amount discount verticalParameters { advertiserVertical confirmationNumber originCity originState destinationCity destinationState noCancellation } items { unitPrice quantity sku discount } coupon currency } errors { message fields } } }"}'
```

### Success Response

```json
{
  "data": {
    "createOrders": {
      "orders": [
        {
          "submissionId": "19fdbe99-9220-11ea-8141-00000a00011b",
          "orderReceivedTime": "2021-05-12T14:43:31.018Z",
          "advertiser": {
            "enterpriseId": "your-enterprise-id"
          },
          "actionTracker": {
            "id": "18"
          },
          "eventTime": "2020-05-09T18:08:36.089Z",
          "orderId": "2011",
          "cjEvent": "7166ddf3b35b11eb834200a10a1eb972",
          "amount": 200.75,
          "discount": 50.5,
          "verticalParameters": {
            "advertiserVertical": "Travel",
            "confirmationNumber": "YN25890C",
            "originCity": "Los Angeles",
            "originState": "California",
            "destinationCity": "Seattle",
            "destinationState": "Washington",
            "noCancellation": "true"
          },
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
          ],
          "coupon": "SALE20",
          "currency": "USD"
        }
      ],
      "errors": null
    }
  }
}
```

---

## Error 3: Order accepted but failed in processing

<ExpandableParamTable
  params={[
    {
      name: "Order accepted but failed in processing",
      description: "The request returns HTTP 200, but the order does not process successfully.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Processing Error",
        examples: [
          { value: "Order failed processing" }
        ],
        note: "This error usually occurs when attribution data is missing, eventTime is in the future, or the order payload contains invalid or incomplete data."
      }
    }
  ]}
/>

* API returns HTTP 200
* The order does not appear in Commission Detail

**Common Causes**

* Missing attribution data such as `cjEvent`, `AID`, or `PID`
* `eventTime` is in the future
* Invalid or incomplete order data

**Solutions**

1. Provide attribution data:

```graphql
mutation {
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
}
```

2. Verify `eventTime`:
   * Use a current or past timestamp
   * Format must be ISO 8601
   * Example: `2024-11-03T14:30:00Z`

3. Validate attribution priority:
   * **Preferred:** `cjEvent`
   * **Fallback:** `AID` + `PID`
   * If all values are present, `cjEvent` takes precedence

**Expected Result**

The order processes successfully and appears in Commission Detail within minutes.

---

## Error 4: Order ID already exists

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
        note: "This error occurs when the same order is submitted more than once or when order IDs are not unique."
      }
    }
  ]}
/>

* Duplicate order rejection

**Common Causes**

* Resubmitting the same order
* Not using unique order IDs
* Retry logic sending duplicates

**Solutions**

1. Use unique order identifiers:
   * Append a timestamp: `ORDER123_1699024800`
   * Include an attempt counter: `ORDER123_retry1`

2. Implement idempotency checks:

```javascript
const submittedOrders = new Set();

if (!submittedOrders.has(orderId)) {
  await submitOrder(orderId);
  submittedOrders.add(orderId);
}
```

3. Use restatements for updates:
   * Do not resend the order as a new order
   * Use `restateOrders` instead

**Expected Result**

Each order ID is processed once successfully.

---

# Restatements

Use this section to troubleshoot errors related to the `restateOrders` mutation.

## Successful Restatement Response Example

### GraphQL Mutation

```graphql
mutation {
  restateOrders(restatedOrders:{
    enterpriseId: <your-enterprise-id>,
    actionTrackerId: 22,
    orderId: "33",
    updateTime: "2020-10-10T01:01:01.0-07:00",
    verticalParameters: {
        advertiserVertical: Travel,
        confirmationNumber: "YN25890C",
        originCity: "Los Angeles",
        originState: "California",
        destinationCity: "Seattle",
        destinationState: "Washington",
        noCancellation: "true",
    },
    items: [
       { unitPrice: 100.75, quantity: 1, sku: "sku1", discount: 50.50 },
       { unitPrice: 100, quantity: 1, sku: "sku2", discount: 0.00 }
    ],
    amount: 200.75,
    discount: 50.50,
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
    }
    errors { message, fields }
  }
}
```

### cURL Command

```bash
curl 'https://tracking.api.cj.com/graphql' \
 -X POST \
 -H 'Authorization: Bearer <your-personal-access-token>' \
 -d '{"query":"mutation { restateOrders(restatedOrders:{ enterpriseId: <your-enterprise-id>, actionTrackerId: 22, orderId: \"33\", updateTime: \"2020-10-10T01:01:01.0-07:00\", status: Pending, verticalParameters: { advertiserVertical: Travel, confirmationNumber: \"YN25890C\", originCity: \"Los Angeles\", originState: \"California\", destinationCity: \"Seattle\", destinationState: \"Washington\", noCancellation: \"true\", }, items: [ { unitPrice: 100.75, quantity: 1, sku: \"sku1\", discount: \"50.50\" }, { unitPrice: 100, quantity: 1, sku: \"sku2\", discount: \"0.00\" } ], amount: 200.75, discount: 50.50, }) { orders { submissionId, orderReceivedTime, status, updateTime, verticalParameters { advertiserVertical, confirmationNumber, originCity, originState, destinationCity, destinationState, noCancellation} advertiser { enterpriseId } actionTracker { id } orderId discount items { unitPrice, quantity, sku, discount } } errors { message, fields } } }"}'
```

### Success Response

```json
{
  "data": {
    "restateOrders": {
      "orders": [
        {
          "submissionId": "bcae1c94-0ace-11eb-80b3-00000a00001c",
          "orderReceivedTime": "2021-05-13T15:49:34.002Z",
          "updateTime": "2020-10-10T08:01:01Z",
          "verticalParameters": {
            "advertiserVertical": "Travel",
            "confirmationNumber": "YN25890C",
            "originCity": "Los Angeles",
            "originState": "California",
            "destinationCity": "Seattle",
            "destinationState": "Washington",
            "noCancellation": "true"
          },
          "advertiser": {
            "enterpriseId": "15058"
          },
          "actionTracker": {
            "id": "22"
          },
          "orderId": "33",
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

---

## Error 5: Cannot restate locked or closed order

<ExpandableParamTable
  params={[
    {
      name: "Cannot restate locked or closed order",
      description: "The order can no longer be modified through a restatement.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Business Logic Error",
        examples: [
          { value: "Cannot restate locked or closed order" }
        ],
        note: "This error usually occurs when the order has passed the locking period, the publisher has already been paid, or the order is marked as closed."
      }
    }
  ]}
/>

* Restatement request is rejected for an existing order

**Common Causes**

* Order passed the locking period
* Publisher already received payment
* Order is marked as closed

**Solutions**

1. Check the order status in Commission Detail:
   * Log into CJ Account Manager
   * View the order's current lock status
   * Verify the posting date

2. Use cancellation instead:
   * If the order is locked, use `cancelOrders`
   * Then submit a corrected new order if needed

3. Plan restatements within the locking window:
   * Default locking window is often 30 days from posting
   * Confirm your program's specific locking rules
   * Submit corrections promptly

**Expected Result**

Restatement is accepted for unlocked orders only.

---

## Error 6: Restatement would make order non-commissionable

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
        note: "This error occurs when the restatement adds an excluded coupon code, a publisher-exclusive coupon, or changes attribution to an ineligible source."
      }
    }
  ]}
/>

* Restatement is rejected even though the order exists

**Common Causes**

* Adding an excluded coupon code
* Adding a publisher-exclusive coupon assigned to another publisher
* Changing attribution to an ineligible source

**Solutions**

1. Review coupon exclusions:

```graphql
mutation {
  restateOrders(input: {
    orders: [{
      orderId: "ORDER123"
      couponCode: "VALID_COUPON"
    }]
  })
}
```

2. Use cancellation instead:
   * Do not attempt to restate an order into a non-commissionable state
   * Use `cancelOrders` if the order should no longer be commissionable

3. Validate coupon eligibility:
   * Check coupon settings in Account Manager
   * Confirm the coupon is not excluded or publisher-exclusive

**Expected Result**

Restatement maintains commission eligibility and processes successfully.

### Understanding Restatement Records

When a restatement processes successfully, you will see **two new records** in Commission Detail:

1. A reversal record for the original order
2. A new state record with the updated order information

This creates a complete audit trail while updating commission amounts.

---

# Cancellations

Use this section to troubleshoot errors related to the `cancelOrders` mutation.

## Successful Cancellation Response Example

### GraphQL Mutation

```graphql
mutation cancelOrder {
  cancelOrders(cancelledOrders:{
    enterpriseId: 1113122
    actionTrackerId: 1
    orderId: "myorderId"
    updateTime: "2020-10-10T01:01:01.0-07:00"
    correctionReason: InvalidCreditCard
    status: Declined
  }) {
    orders {
      submissionId
      status
    }
    errors { 
      message
      fields 
    }
  }
}
```

### cURL Command

```bash
curl 'https://tracking.api.cj.com/graphql' \
 -X POST \
 -H 'Authorization: Bearer <your-personal-access-token>' \
 -d '{"query":"mutation { cancelOrders(cancelledOrders:{ enterpriseId: <your-enterprise-id>, actionTrackerId: 22, orderId: \"33\", updateTime: \"2020-10-10T01:01:01.0-07:00\", correctionReason: InvalidCreditCard, status: Declined }) { orders { submissionId, status } errors { message, fields } } }"}'
```

### Success Response

```json
{
  "data": {
    "cancelOrders": {
      "orders": [
        {
          "submissionId": "bcae41b7-0ace-11eb-80b2-000c0a0001f8",
          "status": "Declined"
        }
      ],
      "errors": null
    }
  }
}
```

---

## Error 7: Order requires Declined status

<ExpandableParamTable
  params={[
    {
      name: "Order requires Declined status",
      description: "Cancellation is rejected because orderStatus is required.",
      required: "Processing",
      expandable: true,
      details: {
        type: "Cancellation Error",
        examples: [
          { value: "Declined" }
        ],
        note: "This requirement usually applies to programs using open-ended locking."
      }
    }
  ]}
/>

* Cancellation request is rejected for an open-ended locking program

**Common Causes**

* Order uses open-ended locking
* Missing required `orderStatus`
* Incorrect status value

**Solutions**

1. Check locking configuration:
   * Verify whether your program uses open-ended locking
   * Contact CJ support if you are unsure

2. Include the required status for open-ended locking:

```graphql
mutation {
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
}
```

3. For standard cancellations:

```graphql
mutation {
  cancelOrders(input: {
    orders: [{
      orderId: "ORDER123"
    }]
  })
}
```

**Expected Result**

The order is cancelled successfully and amounts are set to zero where applicable.

---

## Error 8: Order not found

<ExpandableParamTable
  params={[
    {
      name: "Order not found",
      description: "The specified order cannot be located.",
      required: "Validation",
      expandable: true,
      details: {
        type: "Lookup Error",
        examples: [
          { value: "ORDER-123" }
        ],
        note: "This error usually means the order ID is incorrect, the order was never created successfully, or the identifier does not match exactly."
      }
    }
  ]}
/>

* Cancellation fails because the order cannot be found

**Common Causes**

* Incorrect order ID
* Order never successfully created
* Typo in the identifier

**Solutions**

1. Verify the order ID in Commission Detail:
   * Search by order ID in reporting
   * Check for small variations in spelling
   * Confirm the order was originally accepted

2. Check order creation logs:
   * Review the response from the original `createOrders` call
   * Verify the order was not rejected initially

3. Use the exact order ID:

```graphql
cancelOrders(input: {
  orders: [{
    orderId: "ORDER-123"
  }]
})
```

**Expected Result**

Cancellation succeeds for an existing order with the exact matching ID.

---

# Rate Limiting & Performance Errors

## Error 9: Too many requests or timeout

<ExpandableParamTable
  params={[
    {
      name: "Too many requests or timeout",
      description: "Requests are rejected or slowed because request volume exceeds system limits.",
      required: "Performance",
      expandable: true,
      details: {
        type: "429 or Timeout",
        examples: [
          { value: "429 Too Many Requests" },
          { value: "1000-5000 orders per batch" },
          { value: "10000 orders maximum per request" }
        ],
        note: "This error usually occurs when too many concurrent connections are used, batch sizes are too large, or overall request volume is too high."
      }
    }
  ]}
/>

* Requests are rejected or slowed
* Responses are slow
* Timeouts occur during submission

**Common Causes**

* Exceeding 120 concurrent connections
* Submitting more than 10,000 orders at once
* Excessive load on CJ systems

**Solutions**

1. Batch orders appropriately:
   * Maximum: 10,000 orders per request
   * Recommended: 1,000 to 5,000 orders per batch
   * Split large submissions into multiple requests

2. Implement rate limiting:

```javascript
async function submitOrderBatches(orders) {
  const batchSize = 5000;

  for (let i = 0; i < orders.length; i += batchSize) {
    const batch = orders.slice(i, i + batchSize);
    await submitToTracking(batch);

    if (i + batchSize < orders.length) {
      await new Promise(resolve => setTimeout(resolve, 2000));
    }
  }
}
```

3. Handle connection limits:
   * Reduce concurrent connections
   * Implement exponential backoff on failures
   * Queue requests during high traffic

**Expected Result**

Requests complete consistently with proper pacing and batching.

---

## Error 10: Internal Server Error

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
        note: "This error is usually temporary and may be caused by excessive system load, temporary service disruption, or malformed data."
      }
    }
  ]}
/>

* A generic server error is returned
* The response does not clearly identify the root cause

**Common Causes**

* Excessive system load
* Temporary service disruption
* Malformed data causing processing failure

**Solutions**

1. Implement retry logic:

```javascript
async function apiCallWithRetry(mutation, maxRetries = 3) {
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
}
```

2. Check CJ system status:
   * Monitor for service alerts
   * Contact CJ support for extended outages

3. Validate in test mode first:
   * Use the test endpoint before moving to production

**Expected Result**

The request succeeds after retry or after the service issue is resolved.

---

# Test Mode vs Production

## Using Test Mode

Test mode runs requests through the full validation flow but does **not** post transactions to production reporting.

**Test endpoint**

```text
https://tracking-test.api.cj.com/graphql
```

**Production endpoint**

```text
https://tracking.api.cj.com/graphql
```

**Best Practices**

* Validate all new integrations in test mode first
* Test error handling scenarios
* Verify data format before production deployment
* Use production only after successful testing

***

# Validation Checklist

Before submitting to production, verify:

* Personal Access Token is valid and authorized
* GraphQL query syntax is correct
* Order IDs are unique
* eventTime is not in the future
* Attribution data is included
* Batch size is under 10,000 orders
* Currency codes use valid ISO 4217 values
* Amounts use proper decimal format
* Requests pass in test mode
* Error handling is implemented

***

# Debugging Steps

When encountering an error:

1. Check the error hierarchy position
2. Review the complete error response
3. Log the full request and response
4. Test with a single order first
5. Compare a working request to a failing request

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
      }
    }
  }
}
```

***

# Getting Additional Help

## Check Commission Detail Reports

To verify order status:

1. Log into CJ Account Manager
2. Navigate to Commission Detail
3. Search by order ID, date range, or commission ID
4. Review transaction history and corrections

## Developer Resources

* [Tracking API Reference](https://developers.cj.com/graphql/reference/private/Tracking)
* [Personal Access Tokens](https://developers.cj.com/account/personal-access-tokens)
* [Commission Detail API](https://developers.cj.com/graphql/reference/Commission%20Detail)

<br />

***

# Quick Reference: Error Codes

* **Authentication** — HTTP 401 — Invalid token — Regenerate Personal Access Token
* **Schema Validation** — HTTP 200 with errors — Malformed query — Check field names and structure
* **Authorization** — HTTP 200 with errors — Insufficient permissions — Verify account access level
* **Missing Attribution** — HTTP 200 but processing fails — No `cjEvent`, `AID`, or `PID` — Add attribution data
* **Duplicate Order** — HTTP 200 with errors — Order ID already exists — Use unique IDs or restatement
* **Locked Order** — HTTP 200 with errors — Past locking period — Use cancellation instead
* **Rate Limiting** — HTTP 429 or timeout — Too many requests — Reduce batch size and add delays
* **Internal Error** — HTTP 500 — System issue — Retry with exponential backoff
