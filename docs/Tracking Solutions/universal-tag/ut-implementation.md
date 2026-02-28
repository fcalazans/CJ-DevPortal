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

This section covers the Site Page Tag implementation for all pages on your site, excluding transaction and purchase confirmation pages. It includes code examples and a reference for the available parameters.

<PreflightNote
  items={[
    "Place the cj.sitePage object before the CJ script on the page. Both scripts should be placed as high on the page as possible,",
    "Replace all placeholder values with your actual data. Brackets are for illustration only and should not appear in your final code.",
    "Code examples are provided for reference only and may not be compatible with all shopping carts or platforms. CJ does not guarantee their accuracy for your specific setup."
  ]}
/>

<DynamicCodeBlock
  label="Site Page Tag"
  snippet={`<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: {{enterpriseId}},
    pageType: {pageType},
    referringChannel: {referringChannel},
    cartSubtotal: {cartSubtotal},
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
  params={[{ key: "tagId", fallback: "{tagId}" },{key:"enterpriseId", fallback: "{enterpriseId}"}]}
/>

<Callout icon="📋" theme="default">
  If there are any questions regarding required parameters, please contact a Client Integration Engineer
</Callout>

## Site Page Parameters

<ExpandableParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID. A static value provided by CJ and unique to your account.",
      required: "Required",
      expandable: false,
      details: {
        type: "ID",
        format: "Numeric string",
        examples: [
          { label: "Example", value: "1234567" },
        ],
        note: "This value never changes. Locate it under Account > Settings in your CJ Account Manager dashboard.",
      },
    },
    {
      name: "pageType",
      description: "The type of page where the tag is deployed. Drives page-level segmentation and cross-channel journey tracking.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "PageType",
        allowedValues: [
          { label: "Homepage", value: "homepage" },
          { label: "Product Detail", value: "product" },
          { label: "Category", value: "category" },
          { label: "Cart", value: "cart" },
          { label: "Order Confirmation", value: "confirmation" },
          { label: "Other", value: "other" },
        ],
        note: "See the PageType reference table for the full list of accepted values. Mismatched values will skew funnel attribution reporting.",
      },
    },
    {
      name: "userId",
      description: "A unique ID you have assigned to the customer, such as a membership ID or customer ID.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric string",
        examples: [
          { label: "Membership ID", value: "member_00123" },
          { label: "Customer ID", value: "cust_987654" },
        ],
        note: "Do not include any Personally Identifiable Information (PII) in this field. Use an internal, anonymized identifier only.",
      },
    },
    {
      name: "emailHash",
      description: "A SHA-256 hash of the customer's email address used for identity resolution.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        format: "SHA-256 hex string",
        examples: [
          { label: "Hashed Email", value: "b94d27b9934d3e08a52e52d7da7dabfac484efe04294e576407f7b3f81a7a8a3" },
        ],
        note: "Before hashing: remove all leading and trailing whitespace, then convert the email address to lowercase. Pass the resulting SHA-256 hex digest.",
      },
    },
    {
      name: "referringChannel",
      description: "The marketing channel that referred the user before they arrived at your site. Only populate this on the landing page of the session.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { label: "Affiliate", value: "Affiliate" },
          { label: "Display", value: "Display" },
          { label: "Social", value: "Social" },
          { label: "Search", value: "Search" },
          { label: "Email", value: "Email" },
          { label: "Direct Navigation", value: "Direct_Navigation" },
        ],
        note: "This field only needs to be populated on the page where the user first arrives. Pass the value dynamically from your UTM parameters or session attribution data.",
      },
    },
    {
      name: "cartSubtotal",
      description: "The subtotal of the shopping cart. Only populate this parameter on cart pages.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Decimal number, max 2 decimal places",
        examples: [
          { label: "Example", value: "89.99" },
          { label: "Example", value: "124.50" },
        ],
        note: "Do not include taxes, shipping costs, or fees. Pass the pre-tax, pre-shipping subtotal only to ensure consistent cross-session data.",
      },
    },
  ]}
  />

<ParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID.",
      required: "Required"
    },
    {
      name: "pageType",
      description: <span>Type of page. See <a href="#accepted-values-for-pagetype">pageType table</a> below.</span>,
      required: "Cross-Channel"
    },
    {
      name: "referringChannel",
      description: <span>Marketing channel source. See <a href="#accepted-values-for-referringchannel">referringChannel table</a> below. </span>,
      required: "Cross-Channel"
    },
    {
      name: "cartSubtotal",
      description: "Cart subtotal. Applicable on cart pages only.",
      required: "Optional"
    },
    {
      name: "items",
      description: "All items in the shopping cart. Only populate when the user is on a cart page. Do not include taxes or shipping costs.",
      required: "Optional"
    }
  ]}
/>

### Accepted values for `pageType`

| Page Type          | When to Use               | Business Vertical                 |
| ------------------ | ------------------------- | --------------------------------- |
| `homepage`         | Homepage/landing page     | All                               |
| `category`         | Category listing pages    | Retail, Network Services, Finance |
| `subCategory`      | Subcategory pages         | Retail, Network Services, Finance |
| `department`       | Department pages          | Retail, Network Services, Finance |
| `productDetail`    | Individual product pages  | Retail, Network Services, Finance |
| `cart`             | Shopping cart page        | Retail, Network Services, Travel  |
| `searchResults`    | Search results page       | All                               |
| `accountCenter`    | Account/profile pages     | All                               |
| `accountSignup`    | Registration/signup pages | All                               |
| `applicationStart` | Application start pages   | Finance                           |
| `branchLocator`    | Branch/location finder    | Finance                           |
| `storeLocator`     | Store location finder     | Retail, Network Services          |
| `information`      | Information/content pages | Travel                            |
| `propertyDetail`   | Individual property pages | Travel                            |
| `propertyResults`  | Property search results   | Travel                            |

### Accepted values for `referringChannel`

For Cross Channel Journey tracking, use these exact values:

* `Affiliate`
* `Display`
* `Social`
* `Search`
* `Email`
* `Direct_Navigation`

#### Site Page Examples

```html Home Page
<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: '00000000',
    pageType: 'homepage',
    referringChannel: 'Affiliate'
};
</script>
```
```html Product Page
<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: '00000000',
    pageType: 'productDetail',
    referringChannel: 'Search'
};
</script>
```
```html Cart Page
<script type='text/javascript'>
if (!window.cj) window.cj = {};
cj.sitePage = {
    enterpriseId: '00000000',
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
