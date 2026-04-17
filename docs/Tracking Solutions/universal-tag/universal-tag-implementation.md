---
title: Implementation
deprecated: false
hidden: true
metadata:
  title: Site Page Tag & Conversion Tag Implementation | CJ Integration Guide
  description: >-
    Complete reference for implementing the CJ Site Page Tag and Conversion Tag.
    Covers code examples, required parameters, pageType values, and item-level
    tracking.
  keywords:
    - site page tag
    - conversion tag
    - CJ universal tag
    - enterpriseId
    - actionTrackerId
    - cjevent
    - pageType
    - cart tracking
    - order tracking
    - item-level tracking
  robots: index
next:
  pages:
    - slug: universal-tag-testing-and-validation
      title: Universal Tag - Testing & Validation
      type: basic
---
# Site Page Tag

This section covers the Site Page Tag implementation for all pages on your site, excluding transaction and purchase confirmation pages. It includes code examples and a reference for the available parameters.

<PreflightNote
  items={[
    "Place the cj.sitePage and cj.order object before the CJ script on the respective pages. Both scripts should be placed as high on the page as possible,",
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
    pageType: '{pageType}',
    referringChannel: '{referringChannel}',
    cartSubtotal: {cartSubtotal}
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

## Site Page Tag Parameters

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
          { value: "homepage" },
          { value: "product" },
          { value: "category" },
          { value: "cart" },
          { value: "confirmation" },
          { value: "other" },
        ],
        note: "See the PageType reference table for the full list of accepted values. Mismatched values will skew funnel attribution reporting.",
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
          { value: "Affiliate" },
          { value: "Display" },
          { value: "Social" },
          { value: "Search" },
          { value: "Email" },
          { value: "Direct_Navigation" },
        ],
        note: "This field only needs to be populated on the page where the user first arrives. For Cross Channel Journey tracking, use the exact values shown above",
      },
    },
    {
      name: "cartSubtotal",
      description: "The subtotal of the shopping cart. Only populate this parameter on cart pages.",
      required: "Optional",
      expandable: false,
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

## Accepted values for `pageType`

<FilterableParamTable
  description="All values are supported across verticals. The list below reflects the most common usage per vertical."
  columns={[
    { key: "value", label: "Page Type", isCode: true },
    { key: "verticals", label: "Advertiser Vertical" },
    { key: "notes", label: "Notes" },
  ]}
  filters={[
    {
      key: "verticals",
      label: "Vertical",
      options: ["Retail", "Finance", "Travel", "Network Services"],
    },
  ]}
  searchKeys={["value", "notes"]}
  rows={[
    { value: "homepage", verticals: "Retail, Network Services, Finance, Travel", notes: "The main landing page and homepage of your site." },
    { value: "department", verticals: "Retail, Network Services, Finance", notes: "Department-level pages sitting above category pages in the site hierarchy." },
    { value: "category", verticals: "Retail, Network Services, Finance", notes: "Category listing pages showing a group of products or services." },
    { value: "subCategory", verticals: "Retail, Network Services, Finance", notes: "" },
    { value: "productDetail", verticals: "Retail, Network Services, Finance", notes: "Individual product detail pages." },
    { value: "cart", verticals: "Retail, Network Services, Finance, Travel", notes: "Pass all items in the cart, if possible. Follow the format outlined in the Site Tag code example" },
    { value: "searchResults", verticals: "Retail, Network Services, Finance, Travel", notes: "Search results pages." },
    { value: "storeLocator", verticals: "Retail, Network Services", notes: "" },
    { value: "accountSignup", verticals: "Retail, Network Services, Finance, Travel", notes: "Account registration and signup pages." },
    { value: "accountCenter", verticals: "Retail, Network Services, Finance, Travel", notes: "Any pages within the account center after the user has logged in" },
    { value: "conversionConfirmation", verticals: "Retail, Network Services, Finance, Travel", notes: "The conversion confirmation page." },
    { value: "information", verticals: "Travel", notes: "" },
    { value: "propertyResults", verticals: "Travel", notes: "" },
    { value: "propertyDetail", verticals: "Travel", notes: "" },
    { value: "applicationStart", verticals: "Finance", notes: "The beginning of an application flow." },
    { value: "branchLocator", verticals: "Finance", notes: "Pages that help users find a physical branch location." },
  ]}
/>

## Examples

```javascript Home Page
cj.sitePage = {
    enterpriseId: 00000000,
    pageType: 'homepage',
    referringChannel: 'Affiliate'
};
```
```javascript Product Page
cj.sitePage = {
    enterpriseId: 00000000,
    pageType: 'productDetail',
    referringChannel: 'Search'
}
```
```javascript Cart Page
cj.sitePage = {
    enterpriseId: 00000000,
    pageType: 'cart',
    referringChannel: 'Affiliate',
    cartSubtotal: 89.97,
    items: [
        {itemId: 'PROD-001',unitPrice: 29.99, quantity: 2},
        {itemId: 'PROD-002', unitPrice: 10.45, quantity: 1}
    ]
};
```

# Conversion Page Tag

Place this code **only** on order confirmation, thank you, or conversion complete pages:

<DynamicCodeBlock
  label="Conversion Tag"
  snippet={`<script type="text/javascript">
if (!window.cj) window.cj = {};
cj.order = {
    enterpriseId: {{enterpriseId}},
    actionTrackerId: {{actionTrackerId}},
    orderId: {oid},
    cjeventOrder: {cjevent},
    pageType: 'conversionConfirmation',
    currency: {currency},
    amount: {amount},
    discount: {cartDiscount},
    coupon: {coupon},
    items: [
        { itemId: 'sku1', unitPrice: 29.99, quantity: 2, discount: 5.00},
        { itemId: 'sku2', unitPrice: 15.50, quantity: 1, discount: 0}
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
  params={[{ key: "tagId", fallback: "{tagId}" },{key:"enterpriseId", fallback: "{enterpriseId}"},{key:"actionTrackerId", fallback: "{actionTrackerId}"}]}
/>

## Conversion Tag Parameters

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
      },
    },
		{
      name: "actionTrackerId",
      description: "A static value provided by CJ. Each account may have multiple actions, each referenced by a different actionTrackerId.",
      required: "Required",
      expandable: false,
      details: {
        type: "ID",
      },
    },
    {
      name: "orderId",
      description: "A unique identifier for the order, such as an order number or invoice ID. Used to reconcile orders between your system and CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "ID",
        format: "Alphanumeric, dashes, and underscores only",
        examples: [
          { value: "ORDER-00123" },
          { value: "INV_987654" },
        ],
        note: "Truncated after 96 characters. Do not include PII such as email addresses. Spaces and special characters are not permitted.",
      },
    },
		{
      name: "cjeventOrder",
      description: "The CJ Event ID from the cje cookie stored on the advertiser's site. Used to attribute the order to the correct CJ event.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        note: "Read this value directly from the cje cookie. If the cookie is not present, do not pass an empty string — omit the parameter entirely.",
      },
    },
    {
      name: "amount",
      description: "The order total in the currency specified by the currency parameter. Do not include shipping or tax.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: "89.99" },
          { value: "124.50" },
        ],
        note: "Do not include shipping or tax. If a currency other than your functional currency is specified, CJ converts the amount automatically using current exchange rates.",
      },
    },
    {
      name: "currency",
      description: "Three-letter currency code identifying the currency of the order amount. Defaults to the advertiser's functional currency if omitted.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-letter currency code",
        examples: [
          { value: "USD" },
          { value: "GBP" },
          { value: "EUR" },
        ],
        note: "If a currency value is not returned, the transaction will default to your account's functional currency.",
      },
    },
    {
      name: "discount",
      description: "Discount amount applied to the whole order.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: 10.00 },
          { value: 5.50 },
        ],
        note: "Total discount applied to the order as a whole. Use this for cart-level promotions such as a percentage off the entire order or a flat order discount. For item-level discounts, use the discount field within each item in the items array.",
      },
    },
    {
      name: "coupon",
      description: "The coupon or voucher code used in the transaction.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: "SAVE20" },
          { value: "WELCOME10" },
        ],
        note: "Leave empty or omit if no coupon was used.",
      },
    },
  ]}
/>

## Item-Level Parameters

<ExpandableParamTable
  params={[
    {
      name: "itemId",
      description: "The identifier for the individual item purchased, such as a SKU or product ID.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, dashes, and underscores only",
        examples: [
          { value: "SKU-001" },
          { value: "PROD_4521" },
        ],
        note: "Maximum 100 items per order. SKU values must be 100 characters or fewer. Spaces and special characters are not permitted.",
      },
    },
    {
      name: "unitPrice",
      description: "The price of a single unit of the item. Do not multiply by quantity.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric only, no currency symbols or commas",
        examples: [
          { value: "13.49" },
          { value: "3.00" },
        ],
        note: "Pass the price of one item regardless of quantity. For example, pass 3.00 for two items at 3.00 each — not 6.00. Maximum 100 items per order.",
      },
    },
    {
      name: "quantity",
      description: "The number of units purchased for this item. Multiplied by unitPrice to calculate the item total.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        format: "Whole numbers only",
        examples: [
          { value: "1" },
          { value: "3" },
        ],
        note: "Decimal quantities are not supported. For example, quantity=1.0 is read as quantity=10. Maximum 100 items per order.",
      },
    },
 {
  name: "discount",
  description: "Discount applied to this specific item in the transaction. Use this for product-level promotions such as a sale price on an individual SKU. For order-wide discounts, use the top-level discount parameter.",
  required: "Optional",
  expandable: true,
  details: {
    type: "Decimal",
    format: "Numeric, max 2 decimal places",
    examples: [
      { value: "5.00" },
    ],
    note: "The discount is divided evenly across all units. For example, a 5.00 discount on 2 units at 10.00 each reduces each unit to 7.50, giving a subtotal of 15.00.",
  },
},
  ]}
/>

## Examples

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

Write some examples here and it'll show up on the page.

<FilterableParamTable
  description="All values are supported across verticals. The list below reflects the most common usage per vertical."
	columns={[
    { key: "Parameters", label: "Parameters", isCode: true },
    { key: "whenToUse", label: "When to Use" },
    { key: "verticals", label: "Business Vertical" },
    { key: "test", label: "test"},
  ]}
  filters={[
    {
      key: "verticals",
      label: "Vertical",
      options: ["Retail", "Finance", "Travel", "Network Services"],
    },
  ]}
  searchKeys={["parameters", "whenToUse"]}
  rows={[
    { Parameters: "homepage", whenToUse: "Homepage and main landing pages", verticals: "All" },
    { Parameters: "confirmation", whenToUse: "Order and booking confirmation page", verticals: "All" },
  ]}
/>
