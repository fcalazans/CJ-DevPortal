---
title: New Orders API
excerpt: >-
  The New Orders API allows you to send order data directly to CJ for tracking
  and commission processing. This guide walks you through implementation,
  testing, and troubleshooting to ensure successful integration.
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: implementation
      title: Implementation
      type: basic
---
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

* **Enterprise ID** - Your unique CJ enterprise identifier (provided by CJ)
* **Action Tracker ID** - Your tracking action identifier (provided by CJ)
* **GraphQL** - The schema utilized is GraphQL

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
<br />

***