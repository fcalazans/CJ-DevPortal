---
title: Testing Scenarios
deprecated: false
hidden: true
icon: far fa-rectangle-history
metadata:
  robots: index
---
This guide walks you through the required test scenarios for your vertical before going live with CJ tracking. Each vertical has different conversion events and discount structures — use the scenarios below to confirm your implementation is firing correctly and that the data CJ receives matches what your platform generates.

<Callout icon="🚧" theme="warn">
  The scenarios on this page represent commonly tested situations for each vertical. They are not exhaustive — your account may have additional action trackers, custom parameters, or program-specific requirements that require further testing. Contact your CJ Integration Engineer for a complete list of scenarios specific to your account setup.
</Callout>

## Getting a Test Link

Before you can test, you need a CJ test link. This generates a unique `cjevent` value that ties your test conversion back to a tracked click.

<GetTestLink />

## Retail

Retail implementations must cover three discount scenarios. CJ supports both order-level and item-level discounts, and each affects the commissionable subtotal differently. Test all three to ensure your tag handles every case.

### Scenario 1: No Discount

A standard full-price purchase with no discounts applied.

```javascript Universal Tag Example
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_ACTION_TRACKER_ID',
  orderId: 'TEST-ORD-001',
  currency: 'USD',
  amount: '89.97',
  discount: '0.00',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje'),
  items: [
    { itemId: 'SKU-001', unitPrice: 29.99, quantity: 3, discount: 0.00 }
  ]
};
```
```Text API Example !!
```
```Text S2S Example !!
```
```Text Data File Example !!
```

**Verify:**

* `amount` equals the product total (no tax, no shipping)
* `discount` is `"0.00"` or omitted
* Item `discount` is `0.00` or omitted

***

### Scenario 2: Whole Order Discount

A discount applied at the order level (e.g. a sitewide promo code). Item prices are unchanged; the discount comes off the total.

```javascript Universal Tag Example
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_ACTION_TRACKER_ID',
  orderId: 'TEST-ORD-002',
  currency: 'USD',
  amount: '89.97',
  discount: '10.00',
  coupon: 'SAVE10',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje'),
  items: [
    { itemId: 'SKU-001', unitPrice: 29.99, quantity: 3, discount: 0.00 }
  ]
};
```
```Text API Example !!
```
```Text S2S Example !!
```
```Text Data File Example !!
```

**Verify:**

* `amount` reflects the pre-discount product total
* `discount` at the order level matches the promo applied
* Item-level `discount` is `0.00` — do not double-count the discount

***

### Scenario 3: Item-Level Discount

A discount applied to a specific product (e.g. a sale price on one SKU). The discount is passed on the item, not the order.

```javascript Universal Tag Example
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_ACTION_TRACKER_ID',
  orderId: 'TEST-ORD-003',
  currency: 'USD',
  amount: '89.97',
  discount: '0.00',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje'),
  items: [
    { itemId: 'SKU-001', unitPrice: 29.99, quantity: 2, discount: 5.00 },
    { itemId: 'SKU-002', unitPrice: 14.99, quantity: 2, discount: 0.00 }
  ]
};
```
```Text API Example !!
```
```Text S2S Example !!
```
```Text Data File Example !!
```

**Verify:**

* Order-level `discount` is `0.00`
* Item `discount` is set only on the discounted SKU
* `amount` reflects the full pre-discount product total (item discounts are factored out separately)

***

### Scenario 4: Combination Discount (Whole Orders & Item-Level Discount)

A discount applied to a specific product (e.g. a sale price on one SKU) & a discount applied to the whole order. The discount is passed on the item AND the order.

```javascript Universal Tag Example
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_ACTION_TRACKER_ID',
  orderId: 'TEST-ORD-003',
  currency: 'USD',
  amount: '89.97',
  discount: '0.00',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje'),
  items: [
    { itemId: 'SKU-001', unitPrice: 29.99, quantity: 2, discount: 5.00 },
    { itemId: 'SKU-002', unitPrice: 14.99, quantity: 2, discount: 0.00 }
  ]
};
```
```Text API Example !!
```
```Text S2S Example !!
```
```Text Data File Example !!
```

**Verify:**

* Order-level `discount` is reflecting the discount applied at the order level.
* Item `discount` is returning in the respective product level.
* `amount` reflects the full pre-discount product total (item discounts are factored out separately)

***

## Finance

Finance implementations typically track lead events rather than purchases. The conversion tag fires when a user completes a defined milestone — such as submitting an application or receiving an approval decision.

### Scenario 1: Application Submitted

Fire the conversion tag when the user submits their application form. The `amount` field is typically `"0.00"` for lead-based action trackers.

```javascript Universal Tag Example
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_LEAD_ACTION_TRACKER_ID',
  orderId: 'TEST-APP-001',
  currency: 'USD',
  amount: '0.00',
  applicationStatus: "Pending",
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje')
};
```
```Text API Example !!
```
```Text S2S Example !!
```
```Text Data File Example !!
```

**Verify:**

* The tag fires on the post-submission confirmation page (not on click of the submit button)
* `orderId` is unique per application — do not reuse the same ID across test submissions
* `cjeventOrder` is populated from the cookie set by your test link
* `applicationStatus` notes the status of the application.

***

### Scenario 2: Account Approved / Account Declined

If your program tracks account decisions as separate events, you need an action tracker per outcome. Typically, this is handled via a back-end tracking solution since it requires an offline action.

**Account Approved** — fire on the approval confirmation page:

```javascript New Orders Data File !!
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_APPROVED_ACTION_TRACKER_ID',
  orderId: 'TEST-APP-002',
  currency: 'USD',
  amount: '0.00',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje')
};
```
```Text API Example !!
```
```Text S2S Example !!
```

**Account Declined** — fire on the declined confirmation page (if your program commissions declined leads):

```javascript New Orders Data File !!
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_DECLINED_ACTION_TRACKER_ID',
  orderId: 'TEST-APP-003',
  currency: 'USD',
  amount: '0.00',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje')
};
```
```Text API Example !!
```
```Text S2S Example !!
```

**Verify:**

* Each decision state uses the correct `actionTrackerId` for that outcome
* The `orderId` is unique per decision event
* If declined leads are not commissionable in your program, confirm with your CJ Integration Engineer whether a tag should fire at all for that state

***

## Travel

Travel implementations have two phases: the initial purchase and — if you're using [Open Ended Lifecycle](https://docs.cj.com) — a second update once the reservation is consumed (trip taken, ticket used). Test both phases.

### Scenario 1: Initial Ticket / Reservation Purchase

Fire the conversion tag at checkout when the reservation is confirmed. If you are using Open Ended Lifecycle, the order enters a `Pending` state in CJ until you send back the final outcome.

```javascript
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_ACTION_TRACKER_ID',
  orderId: 'TEST-RES-001',
  currency: 'USD',
  amount: '450.00',
  discount: '0.00',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje'),
  items: [
    { itemId: 'ROUTE-JFK-LAX', unitPrice: 225.00, quantity: 2, discount: 0.00 }
  ]
};
```

**Verify:**

* The tag fires on the reservation confirmation page
* `orderId` is unique and matches the reservation ID you will reference when sending the final status back
* `amount` excludes taxes and fees

***

### Scenario 2: Open Ended Lifecycle — Sending the Final Status

After the reservation is consumed, you must send CJ an update using the same `orderId` from the initial purchase. The outcome determines which solution to use:

| Outcome                          | CJ Solution      | What it does                                                     |
| -------------------------------- | ---------------- | ---------------------------------------------------------------- |
| Reservation used / accepted      | **Restatement**  | Updates the order to `Accepted` — the commission becomes payable |
| Reservation cancelled / declined | **Cancellation** | Voids the order — no commission is paid                          |

#### Accepted — Restatement

Use the [Restatement API](../tracking-api/restatements.md) or [Restatement Data File](../offline-datafile/restatements.md) to mark the original order as commissionable.

**Via API (GraphQL):**

```graphql
mutation {
  createOrderRestatement(input: {
    companyId: "YOUR_COMPANY_ID"
    orderId: "TEST-RES-001"
    actionTrackerId: "YOUR_ACTION_TRACKER_ID"
    amount: "450.00"
    currency: "USD"
    correctedItems: [
      { itemSku: "ROUTE-JFK-LAX", unitPrice: "225.00", quantity: 2 }
    ]
  }) {
    success
  }
}
```

**Via Data File (CSV):**

```text
companyId,enterpriseId,actionTrackerId,orderId,amount,currency,updateTime,itemSku,itemUnitPrice,itemQuantity
YOUR_COMPANY_ID,YOUR_ENTERPRISE_ID,YOUR_ACTION_TRACKER_ID,TEST-RES-001,450.00,USD,2024-06-15T10:00:00Z,ROUTE-JFK-LAX,225.00,2
```

**Verify:**

* The `orderId` matches the one from the initial purchase exactly
* The order status in CJ moves from `Pending` to `Accepted`

***

#### Declined — Cancellation

Use the [Cancellation API](../tracking-api/cancellations.md) or [Cancellation Data File](../offline-datafile/cancellations.md) to void the pending order.

**Via API:**

```graphql
mutation {
  createOrderCancellation(input: {
    companyId: "YOUR_COMPANY_ID"
    orderId: "TEST-RES-001"
    correctionReason: Cancellation
  }) {
    success
  }
}
```

**Via Data File (CSV):**

```
companyId,enterpriseId,actionTrackerId,orderId,correctionReason,updateTime
YOUR_COMPANY_ID,YOUR_ENTERPRISE_ID,YOUR_ACTION_TRACKER_ID,TEST-RES-001,Cancellation,2024-06-15T10:00:00Z
```

**Verify:**

* The `orderId` matches the original pending order exactly
* The order is voided in CJ and no commission is generated

***

## How the Commissionable Subtotal is Calculated

Once your test conversions are firing, use the formula below to confirm CJ is calculating the commissionable subtotal the same way your platform does.

<CommissionableSubtotal />
