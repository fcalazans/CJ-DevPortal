---
title: Overview
excerpt: >-
  The New Orders API allows you to send order data directly to CJ for tracking
  and commission processing. This guide walks you through implementation,
  testing, and troubleshooting to ensure successful integration.
deprecated: false
hidden: true
metadata:
  robots: index
---
# What Counts as a "New Order"?
<SectionWhite anchor="new-order">
  A new order is a customer event defined by a unique combination of **Order ID** + **Action ID** + **Enterprise ID**. Each new order must not have been previously sent to CJ's system.
</SectionWhite>

# Before You Start
<SectionWhite anchor="requirements">
  <FeatureGrid>
    <FeatureWhite icon="🔑" title="Personal Access Token" description="Authenticate your API requests using a Personal Access Token generated in your CJ Developer account. Your email must first be added by your account SuperUser." />
    <FeatureWhite icon="🏢" title="Enterprise ID" description="Your unique CJ enterprise identifier. Provided by CJ during onboarding." />
    <FeatureWhite icon="🎯" title="Action Tracker ID" description="Your tracking action identifier, also provided by CJ. Used to associate orders with the correct tracking action." />
  </FeatureGrid>
</SectionWhite>

# Required Attribution Data
<SectionWhite anchor="attribution">
  Every new order must include data that allows CJ to attribute the order to a publisher partner. Choose one of the following methods:
  <IntegrationSteps>
    <Step title="CJ Event ID (cjEvent)" description="The recommended attribution method. Pass the CJ click ID captured from the affiliate link URL." badge="Recommended" badgeColor="#fbbf24" />
    <Step title="Ad ID (AID) + Promotional Property ID (PID)" description="An alternative attribution method. A publisher's Shopper ID (SID) is also required for loyalty and cashback publisher partners." />
    <Step title="Coupon Code Attribution" description="Order attribution is handled through a promotional coupon code. Use this method only when click-based attribution is unavailable." />
  </IntegrationSteps>
  > **Important:** If you provide both `cjEvent` and `AID/PID`, only the `cjEvent` will be used for attribution.
</SectionWhite>

# Technical Limitations
<SectionWhite anchor="limits">
  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
    <TrackingMethod icon="⏱️" title="No Future Event Times" description="Event timestamps must be in the past. Future-dated events will be rejected." />
    <TrackingMethod icon="📦" title="100 Items Per Order" description="A single order submission cannot contain more than 100 line items." />
    <TrackingMethod icon="📤" title="10,000 Orders Per Submission" description="Each API call can contain a maximum of 10,000 orders." />
  </div>
</SectionWhite>

# Step 1: Choose Your Environment
<SectionWhite anchor="environment">
  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(240px, 1fr))", gap: "16px" }}>
    <TrackingMethod icon="🧪" title="Test Mode" description="Use during development to validate request structure and formatting without affecting live data or production reports. Endpoint: https://tracking.api.cj.com/graphqltest" />
    <TrackingMethod icon="🚀" title="Live Mode (Production)" description="Switch to live once your integration is fully tested. Orders will appear in Commission Detail reporting. Endpoint: https://tracking.api.cj.com/graphql" />
  </div>
  > **Note:** Test Mode does not validate order lock status or post to production reports. Complete final validation in production using small test orders.
</SectionWhite>

# Step 2: Implement the createOrders Mutation
<SectionWhite anchor="mutation">
  Use the `createOrders` GraphQL mutation to submit one or more orders in a single request.

  **GraphQL**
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
      orders { submissionId, orderReceivedTime, orderId, amount } 
      errors { message, fields } 
    } 
  }
```

  **cURL**
```bash
  curl 'https://tracking.api.cj.com/graphql' \ 
   -X POST \ 
   -H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \ 
   -H 'Content-Type: application/json' \ 
   -d '{ "query": "mutation { createOrders(newOrders: [{ enterpriseId: YOUR_ENTERPRISE_ID, actionTrackerId: YOUR_ACTION_ID, eventTime: \"2025-05-09T18:08:36.089Z\", orderId: \"unique-order-id\", cjEvent: \"your-cj-event-id\", amount: 200.75, discount: 50.50, items: [{ unitPrice: 100.75, quantity: 1, sku: \"sku1\", discount: 50.50 }], currency: \"USD\" }]) { orders { submissionId orderReceivedTime orderId amount } errors { message fields } } }" }'
```
</SectionWhite>

# Step 3: Handle the Response
<SectionWhite anchor="response">
  A successful response returns a `submissionId` and `orderReceivedTime` for each processed order. If any errors occur, they are returned in the `errors` array alongside a `message` and the affected `fields`.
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

  Orders typically appear in the **Commission Detail Report** within 2 hours. You can also verify processing programmatically via the **Commission Detail API**.
</SectionWhite>

# Travel & Vertical-Specific Parameters
<SectionWhite anchor="verticals">
  For travel bookings and other industry verticals, you can pass additional `verticalParameters` to enrich your conversion data.
```graphql
  verticalParameters: { 
    advertiserVertical: Travel, 
    confirmationNumber: "YN25890C", 
    originCity: "Los Angeles", 
    originState: "California", 
    destinationCity: "Seattle", 
    destinationState: "Washington", 
    noCancellation: "true" 
  }
```

  For a full list of supported verticals and parameters, visit the [Vertical Parameters page](https://developers.cj.com/docs/advertiser-site-tracking/vertical-parameters) on the CJ Developer Portal.
</SectionWhite>

# Troubleshooting
<SectionWhite anchor="troubleshooting">
  <FeatureGrid>
    <FeatureWhite icon="🔍" title="Order Not in Reports" description="Check that your cjEvent is valid and recent, your orderId is unique, your actionTrackerId belongs to your account, and your eventTime is not before the original click time." />
    <FeatureWhite icon="❌" title="Request Rejected" description="Verify your Authorization header format, confirm your JSON is valid, ensure event times are not in the future, and split orders with more than 100 items into smaller batches." />
    <FeatureWhite icon="⚙️" title="Test vs. Production Gaps" description="Some validations — including order lock status and open-ended locking — only run in production. Always do a final pass with small test orders in the live environment." />
  </FeatureGrid>
</SectionWhite>

# Best Practices
<SectionWhite anchor="best-practices">
  <IntegrationSteps>
    <Step title="Start in Test Mode" description="Validate your integration and request structure before sending any live data." />
    <Step title="Use Small Batches First" description="Begin with 1–10 orders and verify they appear correctly in Commission Detail reporting before scaling up." />
    <Step title="Always Include cjEvent" description="Use CJ Event ID as your primary attribution method whenever available for the most accurate publisher crediting." />
    <Step title="Implement Retry Logic" description="Handle failed requests gracefully by implementing retry logic with exponential backoff for transient errors." />
    <Step title="Monitor Processing Times" description="Allow up to 2 hours for orders to appear in reports. Build this window into any downstream alerting or reconciliation workflows." />
  </IntegrationSteps>
</SectionWhite>

# Quick Reference
<SectionWhite anchor="reference">
  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
    <TrackingMethod icon="🧪" title="Test Endpoint" description="https://tracking.api.cj.com/graphqltest — Development and integration validation." />
    <TrackingMethod icon="🚀" title="Production Endpoint" description="https://tracking.api.cj.com/graphql — Live order processing and reporting." />
    <TrackingMethod icon="📦" title="Order Limits" description="Max 100 items per order. Max 10,000 orders per submission." />
    <TrackingMethod icon="⏱️" title="Processing Time" description="Orders typically appear in Commission Detail reports within 2 hours." />
  </div>
</SectionWhite>







OLD FORMAT

## What Counts as a "New Order"?

A new order is a customer event defined by a unique combination of:

* **Order ID** + **Action ID** + **Enterprise ID**

Each new order must not have been previously sent to CJ's system.

***

## Before You Start: Essential Requirements

### Authentication

You'll need a Personal Access Token to authenticate your API requests. If you don't have one yet, you can [generate a Personal Access Token](https://developers.cj.com/account/personal-access-tokens) in your CJ Developer account.

> **Note for developers:** To access the CJ Developer Portal, your email address must first be added to the CJ Account Manager by your account SuperUser (administrator).

### Prerequisites

Before starting, ensure you have:

* [] **Enterprise ID** - Your unique CJ enterprise identifier (provided by CJ)
* [] **Action Tracker ID** - Your tracking action identifier (provided by CJ)

### Required Attribution Data

To attribute an order to a publisher partner, every new order **must** include data that allows CJ to attribute the order to a publisher. You have three options (in order of preference):

1. **CJ Event ID** (Recommended) - Pass this in the `cjEvent` field
2. **Ad ID (AID) + Promotional Property ID (PID)** - Alternative attribution method. A publisher's **Shopper ID (SID)** is required for loyalty and cashback publisher partners.
3. **Coupon Code Attribution** - Order will be attributed through promotional coupon codes

> **Important:** If you provide both `cjEvent` and `AID/PID`, only the `cjEvent` will be used.

### Technical Limitations

* ❌ Event times cannot be in the future
* ❌ Maximum 100 items per order
* ❌ Maximum 10,000 orders per submission

***

## Step 1: Choose Your Environment

### Test Mode (Development)

**Endpoint:** `https://tracking.api.cj.com/graphqltest`

Use Test Mode to:

* Validate your integration without affecting live data
* Test API requests during development
* Verify request formatting and structure

**What Test Mode does:**
✅ Validates your request structure
✅ Processes orders through the system
❌ Does NOT post to production reports
❌ Does NOT validate order lock status

### Live Mode (Production)

**Endpoint:** `https://tracking.api.cj.com/graphql`

Switch to Live Mode when:

* Your integration is fully tested
* You're ready to process real orders
* You want data to appear in Commission Detail reporting

***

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

***

## Industry-Specific Features

### Travel Industry Example

For travel bookings, you can include additional vertical parameters:

```graphql
verticalParameters: { 
  advertiserVertical: Travel, 
  confirmationNumber: "YN25890C", 
  originCity: "Los Angeles", 
  originState: "California", 
  destinationCity: "Seattle", 
  destinationState: "Washington", 
  noCancellation: "true" 
} 
```

### Other Industries and Parameters

For all other verticals and additional available vertical parameters, visit the [Vertical Parameters page](https://developers.cj.com/docs/advertiser-site-tracking/vertical-parameters) on the CJ Developer Portal.

***

## Troubleshooting Common Issues

### Order Not Appearing in Reports

**Possible causes:**

* Order failed validation during processing
* Duplicate order ID detected
* Missing or invalid attribution data (cjEvent, AID, or PID)
* Action ID doesn't belong to your Enterprise ID
* Incorrect eventTime submission (order occurs before the cjEvent click time)

**Solutions:**

1. Verify your `cjEvent` is valid and recent
2. Ensure `orderId` is unique within your system
3. Confirm `actionTrackerId` belongs to your account
4. Confirm your eventTime conversion is accurate

### API Request Rejected

**Common issues:**

* Invalid authentication token
* Malformed GraphQL query
* Future event times
* More than 100 items in a single order

**Quick fixes:**

* Check your Authorization header format
* Validate JSON structure
* Ensure event times are in the past
* Split large orders into smaller batches

### Test Mode vs. Production Discrepancies

Some validation rules only apply in production:

* Order lock status checking
* Open-ended locking validation

Always perform final testing in production with small test orders.

***

## Best Practices

### Development Workflow

1. **Start in Test Mode** - Validate your integration
2. **Use small batches** - Begin with 1-10 orders
3. **Monitor Commission Reports** - Verify orders appear correctly
4. **Scale gradually** - Increase batch sizes once stable

### Data Quality

* **Consistent formatting** - Use the same date/time format throughout
* **Accurate attribution** - Always include valid cjEvent when possible
* **Complete item data** - Include all required fields for items

### Performance

* **Batch efficiently** - Send up to 10,000 orders per request
* **Handle errors gracefully** - Implement retry logic for failed requests
* **Monitor processing times** - Allow up to 2 hours for order processing

***

## Quick Reference

| Environment | Endpoint                                  | Use Case              |
| ----------- | ----------------------------------------- | --------------------- |
| Test        | `https://tracking.api.cj.com/graphqltest` | Development & Testing |
| Production  | `https://tracking.api.cj.com/graphql`     | Live Order Processing |

**Key Limits:**

* 100 items per order maximum
* 10,000 orders per submission maximum
* Processing time: Up to 2+ hours
