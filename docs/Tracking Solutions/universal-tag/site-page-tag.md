---
title: Site Page Tag
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: conversion-page-tag
      title: Conversion Page Tag
      type: basic
---
<HeroWhite
  subtitle="Tracking Solution"
  title="Universal Tag - Site Page Tag"
  description="The Site Page Tag is intended to be placed on all pages of a website (excluding transaction confirmation pages) to facilitate accurate affiliate tracking and cross-channel insights. On this page, developers will integrate the tag script, configure necessary parameters, and ensure proper tracking implementation across their site"
/>

## Step 1: Implement Page Visit Tracking

### 1.1 Add the CJ Script to All Pages

Place this script on **every page** of your website, including homepage, product pages, category pages, and cart pages (but **not** on conversion confirmation pages).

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
