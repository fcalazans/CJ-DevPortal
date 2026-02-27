---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

# Step 1: Choose Your Environment

<SectionWhite anchor="environment">
  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(240px, 1fr))", gap: "16px" }}>
    <TrackingMethod
      icon="🧪"
      title="Test Mode (Development)"
      description="Endpoint: https://tracking.api.cj.com/graphqltest — Use to validate your integration without affecting live data, test API requests during development, and verify request formatting and structure. 
✅ Validates your request structure
✅ Processes orders through the system 
❌ Does NOT post to production reports 
❌ Does NOT validate order lock status"
    />

    <TrackingMethod icon="🚀" title="Live Mode (Production)" description="Endpoint: https://tracking.api.cj.com/graphql — Switch to Live Mode when your integration is fully tested, you're ready to process real orders, and you want data to appear in Commission Detail reporting." />
  </div>
</SectionWhite>

# Step 2: Implement the createOrders Mutation

<SectionWhite anchor="mutation">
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
</SectionWhite>

# Step 3: Handle Responses and Verify Processing

<SectionWhite anchor="response">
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
</SectionWhite>

# Industry-Specific Features

<SectionWhite anchor="verticals">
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
</SectionWhite>

# Troubleshooting Common Issues

<SectionWhite anchor="troubleshooting">
  <FeatureGrid>
    <FeatureWhite icon="🔍" title="Order Not Appearing in Reports" description="Possible causes: Order failed validation during processing, duplicate order ID detected, missing or invalid attribution data (cjEvent, AID, or PID), Action ID doesn't belong to your Enterprise ID, incorrect eventTime submission (order occurs before the cjEvent click time). Solutions: 1) Verify your cjEvent is valid and recent 2) Ensure orderId is unique within your system 3) Confirm actionTrackerId belongs to your account 4) Confirm your eventTime conversion is accurate." />

    <FeatureWhite icon="❌" title="API Request Rejected" description="Common issues: Invalid authentication token, malformed GraphQL query, future event times, more than 100 items in a single order. Quick fixes: Check your Authorization header format, validate JSON structure, ensure event times are in the past, split large orders into smaller batches." />

    <FeatureWhite icon="⚙️" title="Test Mode vs. Production Discrepancies" description="Some validation rules only apply in production: order lock status checking, open-ended locking validation. Always perform final testing in production with small test orders." />
  </FeatureGrid>
</SectionWhite>

# Best Practices

<SectionWhite anchor="best-practices">
  ### Development Workflow

  <IntegrationSteps>
    <Step title="Start in Test Mode" description="Validate your integration." />

    <Step title="Use Small Batches" description="Begin with 1–10 orders." />

    <Step title="Monitor Commission Reports" description="Verify orders appear correctly." />

    <Step title="Scale Gradually" description="Increase batch sizes once stable." />
  </IntegrationSteps>

  ### Data Quality

  * **Consistent formatting** — Use the same date/time format throughout
  * **Accurate attribution** — Always include valid `cjEvent` when possible
  * **Complete item data** — Include all required fields for items

  ### Performance

  * **Batch efficiently** — Send up to 10,000 orders per request
  * **Handle errors gracefully** — Implement retry logic for failed requests
  * **Monitor processing times** — Allow up to 2 hours for order processing
</SectionWhite>

# Quick Reference

<SectionWhite anchor="reference">
  | Environment | Endpoint                                  | Use Case              |
  | ----------- | ----------------------------------------- | --------------------- |
  | Test        | `https://tracking.api.cj.com/graphqltest` | Development & Testing |
  | Production  | `https://tracking.api.cj.com/graphql`     | Live Order Processing |

  **Key Limits:**

  * 100 items per order maximum
  * 10,000 orders per submission maximum
  * Processing time: Up to 2+ hours
</SectionWhite>

***

<br />

OLD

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

* Your integration is fully tested OR your account is currently in the onboarding/setup process
* You're ready to process real orders
* You want data to appear in Commission Detail reporting

## Step 2: Implement the createOrders Mutation

### Basic Request Structure

```graphql General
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
