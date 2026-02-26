---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
next:
  pages:
    - slug: conversion-page-tag
      title: Conversion Page Tag
      type: basic
---
# Site Page Tag

<SectionWhite>
  Place this script on **every page** of your website, including homepage, product pages, category pages, and cart pages (but **not** on conversion confirmation pages).
</SectionWhite>

<DynamicCodeBlock
  label="Site Page Tag"
  snippet={`<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: 'YOUR_ENTERPRISE_ID',
    pageType: 'PAGE_TYPE_VALUE',
    referringChannel: 'REFERRING_CHANNEL', // required for Cross Channel Journey
    cartSubtotal: CART_SUBTOTAL_VALUE,
    items: [
      { itemId: 'sku1', unitPrice: 9.99, quantity: 2, discount: 0 },
      { itemId: 'sku2', unitPrice: 5.99, quantity: 1, discount: 0 }
      ]
};
</script>

<script type='text/javascript'>
(function(a,b,c,d){
    a='https://www.mczbf.com/tags/{{tagId}}/tag.js';
    b=document;c='script';d=b.createElement(c);d.src=a;
    d.type='text/java'+c;d.async=true;
    d.id='cjapitag';
    a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
})();
</script>`}
  params={[{ key: "tagId", fallback: "[TagId]" },{key:"enterpriseId", fallback: "[enterpriseId]"}]}
/>

```html
<!-- BEGIN CJ TRACKING CODE -->
<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: 'YOUR_ENTERPRISE_ID',
    pageType: 'PAGE_TYPE_VALUE',
    referringChannel: 'REFERRING_CHANNEL', // required for Cross Channel Journey
    cartSubtotal: CART_SUBTOTAL_VALUE,
    items: [
      { itemId: 'sku1', unitPrice: 9.99, quantity: 2, discount: 0 },
      { itemId: 'sku2', unitPrice: 5.99, quantity: 1, discount: 0 }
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
<!-- END CJ TRACKING CODE -->
```

<Callout icon="📋" theme="default">
  ### The `TAG_ID` value required in the script URL will be provided by your Client Integration Engineer during the setup process.
</Callout>

### 1.2 Configure Page Visit Parameters

Replace the placeholder values with your actual data:

| Parameter          | Description                                                                                                                                                             | Required   |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| `enterpriseId`     | Your CJ Enterprise ID                                                                                                                                                   | ✅ Yes      |
| `pageType`         | Type of page (see Page Types table below)                                                                                                                               | ⚪Optional* |
| `referringChannel` | Marketing channel source                                                                                                                                                | ⚪Optional* |
| `cartSubtotal`     | Cart subtotal (cart pages only)                                                                                                                                         | ⚪ Optional |
| `items`            | Include all items in the shopping cart. Should only be populated when the user is on a shopping cart page. Should not include taxes or shipping costs (cart pages only) | ⚪ Optional |

***Required for Cross Channel Journey insights**

_ADD Cross Channel Journey Information_

### 1.3 Page Types Reference

Use these values for the `pageType` parameter:

| Page Type                | When to Use               | Business Vertical                 |
| ------------------------ | ------------------------- | --------------------------------- |
| `homepage`               | Homepage/landing page     | All                               |
| `category`               | Category listing pages    | Retail, Network Services, Finance |
| `subCategory`            | Subcategory pages         | Retail, Network Services, Finance |
| `department`             | Department pages          | Retail, Network Services, Finance |
| `productDetail`          | Individual product pages  | Retail, Network Services, Finance |
| `cart`                   | Shopping cart page        | Retail, Network Services, Travel  |
| `searchResults`          | Search results page       | All                               |
| `accountCenter`          | Account/profile pages     | All                               |
| `accountSignup`          | Registration/signup pages | All                               |
| `applicationStart`       | Application start pages   | Finance Only                      |
| `branchLocator`          | Branch/location finder    | Finance Only                      |
| `storeLocator`           | Store location finder     | Retail, Network Services Only     |
| `information`            | Information/content pages | Travel Only                       |
| `propertyDetail`         | Individual property pages | Travel Only                       |
| `propertyResults`        | Property search results   | Travel Only                       |
| `conversionConfirmation` | Order/conversion complete | All                               |

### 1.4 Referring Channel Values

For Cross Channel Journey tracking, use these exact values:

* `Affiliate`
* `Display`
* `Social`
* `Search`
* `Email`
* `Direct_Navigation`

## Implementation Examples

```html Home Page
<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: '1564227',
    pageType: 'homepage',
    referringChannel: 'Affiliate'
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
```
```html Product Page
<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: '1564227',
    pageType: 'productDetail',
    referringChannel: 'Search'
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
```
```html Cart Page
<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: '1564227',
    pageType: 'cart',
    referringChannel: 'Affiliate',
    cartSubtotal: 89.97,
    items: [
        {
            itemId: 'PROD-001',
            unitPrice: 29.99,
            quantity: 2
        },
        {
            itemId: 'PROD-002',
            unitPrice: 29.99,
            quantity: 1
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
```

## Step 2: Implement Conversion Tracking

### 2.1 Add Conversion Tag to Confirmation Pages

Place this code **only** on order confirmation, thank you, or conversion complete pages:

```html Advanced (Item Level)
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
    amount: ORDER_AMOUNT,
    discount: DISCOUNT_AMOUNT,
    coupon: 'COUPON_CODE',
    items: [
        { itemId: 'PRODUCT_SKU_1', unitPrice: 29.99, quantity: 2, discount: 5.00},
        { itemId: 'PRODUCT_SKU_2', unitPrice: 15.50, quantity: 1, discount: 0}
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
```html Simple (Order Subtotal Only)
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

<Callout icon="📋" theme="default">
  ### The `TAG_ID` value required in the script URL will be provided by your Client Integration Engineer during the setup process.
</Callout>

> ⚠️ **Note**
>
> The above code is an example template. You must replace all placeholder values (shown in ALL_CAPS) with your actual dynamic values before implementing on your website. See the parameter configuration table below for specific requirements.

### 2.2 Conversion Parameters

| Parameter         | Description                                     | Required   |
| ----------------- | ----------------------------------------------- | ---------- |
| `enterpriseId`    | Your CJ Enterprise ID (provided by CJ)          | ✅ Yes      |
| `pageType`        | Always `'conversionConfirmation'`               | ✅ Yes      |
| `orderId`         | Unique order identifier (no PII)                | ✅ Yes      |
| `actionTrackerId` | Conversion action ID (provided by CJ)           | ✅ Yes      |
| `currency`        | ISO currency code (e.g., 'USD')                 | ✅ Yes      |
| `amount`          | Order total (excluding tax/shipping)            | ✅ Yes      |
| `cjeventOrder`    | Value from 'cje' cookie                         | ✅ Yes      |
| `discount`        | Cart-Level discount (e.g. 50% off entire order) | ⚪ Optional |
| `coupon`          | Coupon/promo code used                          | ⚪ Optional |

### 2.3 Item Parameters

| Parameter   | Type    | Description                                                         | Required   |
| ----------- | ------- | ------------------------------------------------------------------- | ---------- |
| `itemId`    | String  | Product SKU/ID (≤100 chars, alphanumeric + dashes/underscores only) | ✅ Yes      |
| `unitPrice` | Number  | Price per individual item                                           | ✅ Yes      |
| `quantity`  | Integer | Number of items (no decimals)                                       | ✅ Yes      |
| `discount`  | Number  | Item-Level discount (e.g. 20% off PRODUCT_SKU_1)                    | ⚪ Optional |

***

### Order Total Calculation

When using item-level tracking, the order subtotal is automatically calculated from the individual item data using the following formula:

**For each item:** `Item Subtotal = ((unitPrice × quantity) - itemDiscount)`

**For the complete order:** `Order Total = ((Sum of all Item Subtotals) - cartDiscount)`

#### Calculation Example

```javascript Only Item-Level Discount
cj.order = {
    ...
    discount: 0,
    items: [
        { itemId: 'PRODUCT_SKU_1', unitPrice: 29.99, quantity: 2, discount: 5.00},
        { itemId: 'PRODUCT_SKU_2', unitPrice: 15.50, quantity: 1, discount: 0}
    ]
};

//Item 1 Calculation:
//Base total: $29.99 × 2 = $59.98
//With discount: $59.98 - $5.00 = $54.98

//Item 2 Calculation:
//Base total: $15.50 × 1 = $15.50
//With discount: $15.50 - $0 = $15.50

Final Commissionable Subtotal: $54.98 + $15.50 = $70.48
```
```javascript Only Cart-Level Discount
cj.order = {
    ...
    discount: 50,
    items: [
        { itemId: 'PRODUCT_SKU_1', unitPrice: 29.99, quantity: 2, discount: 0},
        { itemId: 'PRODUCT_SKU_2', unitPrice: 15.50, quantity: 1, discount: 0}
    ]
};

//Item 1 Calculation:
//Base total: $29.99 × 2 = $59.98
//With discount: $59.98 - $0 = $59.98

//Item 2 Calculation:
//Base total: $15.50 × 1 = $15.50
//With discount: $15.50 - $0 = $15.50

Order Total: $59.98 + $15.50 = $75.48
Final Commissionable Subtotal: $75.48 - $50 = $25.48
```
```javascript Both Item-Level & Cart-Level Discounts
cj.order = {
    ...
    discount: 50,
    items: [
        { itemId: 'PRODUCT_SKU_1', unitPrice: 29.99, quantity: 2, discount: 5.00},
        { itemId: 'PRODUCT_SKU_2', unitPrice: 15.50, quantity: 1, discount: 0}
    ]
};

//Item 1 Calculation:
//Base total: $29.99 × 2 = $59.98
//With discount: $59.98 - $5 = $54.98

//Item 2 Calculation:
//Base total: $15.50 × 1 = $15.50
//With discount: $15.50 - $0 = $15.50

Order Total: $54.98 + $15.50 = $70.48
Final Commissionable Subtotal: $70.48 - $50 = $20.48
```

<Callout icon="💡" theme="default">
  ### **Important Notes**

  * The `discount` field **in the items array** represents the total discount amount applied to that specific item (not per-unit discount)
  * The `discount` field **outside the items array** represents the total discount amount applied to the total order amount
  * The final commissionable subtotal takes into consideration **both discount fields** so please ensure you are returning the discount values to each respective field to ensure the final commissionable subtotal is accurate
</Callout>

***

### Example: Conversion Page Implementation

```html Advanced (Item Level)
<script type="text/javascript">
if (!window.cj) window.cj = {};
cj.order = {
    enterpriseId: '1588519',
    pageType: 'conversionConfirmation',
    userId: 'user123',
    orderId: 'ORD-2024-001234',
    actionTrackerId: '494152',
    currency: 'USD',
    amount: '89.97',
    discount: '10.00',
    coupon: 'SAVE10',
    cjeventOrder: getCookieValue('cje'),
    items: [
        { itemId: 'cj-sku1', unitPrice: 29.99, quantity: 2, discount: 5.00},
        { itemId: 'cj-sku2', unitPrice: 15.50, quantity: 1, discount: 0}
    ]
};
</script>
<!-- CJ script tag here -->
```
```html Simple (Order Subtotal Only)
<script type="text/javascript">
if (!window.cj) window.cj = {};
cj.order = {
    enterpriseId: '1588519',
    pageType: 'conversionConfirmation',
    userId: 'user123',
    orderId: 'ORD-2024-001234',
    actionTrackerId: '494152',
    currency: 'USD',
    amount: '89.97',
    discount: '10.00',
    coupon: 'SAVE10',
    cjeventOrder: getCookieValue('cje')
};
</script>
<!-- CJ script tag here -->
```
