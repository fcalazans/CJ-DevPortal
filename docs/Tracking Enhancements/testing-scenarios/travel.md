---
title: Travel
deprecated: false
hidden: true
icon: far fa-rectangle-history
metadata:
  robots: index
---
Travel implementations have two phases: the initial purchase and — if you're using [Open Ended Lifecycle](https://docs.cj.com) — a second update once the reservation is consumed (trip taken, ticket used).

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

| Outcome                          | CJ Solution      | What it does                                                      |
| -------------------------------- | ---------------- | ----------------------------------------------------------------- |
| Reservation used / accepted      | **Restatement**  | Updates the status to `Accepted` — the commission becomes payable |
| Reservation cancelled / declined | **Cancellation** | Updates the status to `Declined` — no commission is paid          |

#### Accepted — Restatement

Use the [Restatement API](../tracking-api/restatements.md) or [Restatement Data File](../offline-datafile/restatements.md) to mark the original order as commissionable.

```graphql API Accepted !!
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
```Text CSV Data File Accepted !!
```

**Verify:**

* The `orderId` matches the one from the initial purchase exactly
* The status parameter notes `Accepted`

***

#### Declined — Cancellation

Use the [Cancellation API](../tracking-api/cancellations.md) or [Cancellation Data File](../offline-datafile/cancellations.md) to void the pending order.

**Via API:**

```graphql API Declined !!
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
```Text CSV Data File Declined
```

**Verify:**

* The `orderId` matches the original pending order exactly
* The status parameter notes `Declined`
