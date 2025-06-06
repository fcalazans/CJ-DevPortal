---
title: Conversion Page Tag
excerpt: >-
  The Conversion Page Tag is designed to be placed exclusively on transaction
  completion or confirmation pages, to accurately report conversions and
  attribute them back to affiliate partners. On this page, developers will
  implement the conversion tracking script, configure essential parameters.
deprecated: false
hidden: false
metadata:
  robots: index
---
## Step 2: Implement Conversion Tracking

### 2.1 Add Conversion Tag to Confirmation Pages

Place this code **only** on order confirmation, thank you, or conversion complete pages:

```html Item Level Details (Advanced)
<!-- BEGIN CJ CONVERSION TAG -->
<script type="text/javascript">
if (!window.cj) window.cj = {};
cj.order = {
    enterpriseId: 'YOUR_ENTERPRISE_ID',
    pageType: 'conversionConfirmation',
    orderId: 'UNIQUE_ORDER_ID',
    cjeventOrder: 'CJE_COOKIE_VALUE',
    actionTrackerId: 'ACTION_TRACKER_ID',
    currency: 'CURRENCY',
    amount: 'ORDER_AMOUNT',
    discount: 'DISCOUNT_AMOUNT',
    coupon: 'COUPON_CODE',
		items: [
        {
            itemId: 'PRODUCT_SKU_1',
            unitPrice: 29.99,
            quantity: 2,
            discount: 5.00
        },
        {
            itemId: 'PRODUCT_SKU_2', 
            unitPrice: 15.50,
            quantity: 1,
            discount: 0
        }
    ]
};
</script>
<script type='text/javascript'>
(function(a,b,c,d){
    a='https://www.mczbf.com/tags/[TAG_ID]/tag.js';
    b=document;c='script';d=b.createElement(c);d.src=a;
    d.type='text/java'+c;d.async=true;
    d.id='cjapitag';
    a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
})();
</script>
<!-- END CJ CONVERSION TAG -->
```
```html No Item Level Details (Simple)
<!-- BEGIN CJ CONVERSION TAG -->
<script type="text/javascript">
if (!window.cj) window.cj = {};
cj.order = {
    enterpriseId: 'YOUR_ENTERPRISE_ID',
    pageType: 'conversionConfirmation',
    orderId: 'UNIQUE_ORDER_ID',
    cjeventOrder: 'CJE_COOKIE_VALUE',
    actionTrackerId: 'ACTION_TRACKER_ID',
    currency: 'CURRENCY',
    amount: 'ORDER_AMOUNT',
    discount: 'DISCOUNT_AMOUNT',
    coupon: 'COUPON_CODE'
};
</script>
<script type='text/javascript'>
(function(a,b,c,d){
    a='https://www.mczbf.com/tags/[TAG_ID]/tag.js';
    b=document;c='script';d=b.createElement(c);d.src=a;
    d.type='text/java'+c;d.async=true;
    d.id='cjapitag';
    a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
})();
</script>
<!-- END CJ CONVERSION TAG -->
```

> 📋 **Note**
>
> The `TAG_ID` value required in the script URL will be provided by your Client Integration Engineer during the setup process.

⚠️ Important\
The above code is an example template. You must replace all placeholder values (shown in ALL\_CAPS) with your actual dynamic values before implementing on your website. See the parameter configuration table below for specific requirements.

### 2.2 Configure Conversion Parameters

| Parameter         | Type   | Description                           | Required   |
| ----------------- | ------ | ------------------------------------- | ---------- |
| `enterpriseId`    | String | Your CJ Enterprise ID                 | ✅ Yes      |
| `pageType`        | String | Always `'conversionConfirmation'`     | ✅ Yes      |
| `orderId`         | String | Unique order identifier (no PII)      | ✅ Yes      |
| `actionTrackerId` | String | Conversion action ID (provided by CJ) | ✅ Yes      |
| `currency`        | String | ISO currency code (e.g., 'USD')       | ✅ Yes      |
| `amount`          | String | Order total (excluding tax/shipping)  | ✅ Yes      |
| `cjeventOrder`    | String | Value from 'cje' cookie               | ✅ Yes      |
| `discount`        | String | Total discount amount                 | ⚪ Optional |
| `coupon`          | String | Coupon/promo code used                | ⚪ Optional |
| `userId`          | String | Unique customer identifier            | ⚪ Optional |
| `emailHash`       | String | SHA-256 hash of customer email        | ⚪ Optional |

***

## Step 3: Advanced Implementation (Item-Level Tracking)

For advanced conversion tracking with item-level details, extend the `cj.order` object:

```javascript
cj.order = {
    // ... standard parameters above ...
    items: [
        {
            itemId: 'PRODUCT_SKU_1',
            unitPrice: 29.99,
            quantity: 2,
            discount: 5.00
        },
        {
            itemId: 'PRODUCT_SKU_2', 
            unitPrice: 15.50,
            quantity: 1,
            discount: 0
        }
    ]
};
```

### Item Parameters

| Parameter   | Type    | Description                                                         | Required   |
| ----------- | ------- | ------------------------------------------------------------------- | ---------- |
| `itemId`    | String  | Product SKU/ID (≤100 chars, alphanumeric + dashes/underscores only) | ✅ Yes      |
| `unitPrice` | Number  | Price per individual item                                           | ✅ Yes      |
| `quantity`  | Integer | Number of items (no decimals)                                       | ✅ Yes      |
| `discount`  | Number  | Discount per item                                                   | ⚪ Optional |

***