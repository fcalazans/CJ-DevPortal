---
title: Retail
deprecated: false
hidden: true
metadata:
  robots: index
---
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
