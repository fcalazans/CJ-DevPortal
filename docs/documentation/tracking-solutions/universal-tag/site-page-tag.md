---
title: Site Page Tag
deprecated: false
hidden: false
metadata:
  robots: index
---
The Site Page tag is a JavaScript-based tracking mechanism required for monitoring user activity across all pages of your website. This tag captures essential data, such as page type, cart details, and referring channels, to track customer behavior.

This section contains example code for your Site Page tag which will go on all pages of your site that are not transaction confirmation or purchase confirmation pages. This section also contains the list of required and optional parameters you can send in your Site Page tag.

Important notes for configuring your Site Page tag:

* Place the `cj.sitePage` data layer near the top of the page, within the opening and closing tags with no visible line breaks.
* The `cj.sitePage` data layer must be placed **before** the Universal Tag script.
* The `tagId` and `enterpriseId` values will be provided to you by a member of CJ’s Client Integration team.
* Please reference the [validating tracking solutions](/docs/validating-tracking-solutions#/) page for instructions on how to validate the Site Page tag.

## Cross Channel Journey

Cross Channel Journey (CCJ) is the full picture of a shopper’s journey measuring all the touchpoints a person has prior to making a purchase. Customer journey is not limited to consumers who made a purchase, but also includes those that had touchpoints but did not end up purchasing. Please ensure your integration meets the integration requirements noted below:

* Universal Tag Integration, including deploying our tracking solution for customers completing purchases through CJ and non-CJ channels.
* *referringChannel* parameter, passed upon a shopper arriving on your site.

## Example

```javascript
<!-- BEGIN CJ TRACKING CODE -->
<script type='text/javascript'>
if (!window.cj) window.cj = {};

cj.sitePage = {
    enterpriseId: <enterpriseId>,
    pageType: '<SEE PAGE TYPE TABLE BELOW>',
    referringChannel: '<referringChannel>', // required for Cross Channel Journey
    cartSubtotal: <cartSubtotal>,
    items: [
        { 'unitPrice': 9.99, 'itemId': 'M223-02-001', 'quantity': 20, 'discount': 0 },
        { 'unitPrice': 24.99, 'itemId': 'B00138CTNY', 'quantity': 4, 'discount': 1.00 },
        { 'unitPrice': 1449.00, 'itemId': 'MWHA2LLA', 'quantity': 1, 'discount': 350.00 },
    ]
};
</script>

<script type='text/javascript'>
(function(a,b,c,d){
    a='https://www.mczbf.com/tags/[tagId]/tag.js';
    b=document;c='script';d=b.createElement(c);d.src=a;
    d.type='text/java'+c;d.async=true;
    d.id='cjapitag';
    a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
})();
</script>
<!-- END CJ TRACKING CODE -->
```

> ⚠️ These coding examples are provided as a courtesy and for your reference only. These examples may not work for your specific shopping cart or website. CJ does not guarantee the accuracy of these coding examples.

### SITE PAGE TAG PARAMETERS

| Parameter        | Type                        | Description                                                                                                                                                                                                                                                                                                                              |
| ---------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| enterpriseId     | Id                          | This value is set to your CJ Enterprise ID, which is a static value provided by CJ.                                                                                                                                                                                                                                                      |
| pageType         | See 'Page Type' table       | See 'Page Type' table below for a list of accepted values.                                                                                                                                                                                                                                                                               |
| referringChannel | See list of expected values | Marketing channel the user was referred by before arriving at your site. This value only needs to be populated on the landing page where the user first arrives. This parameter must be passed in order to utilize CJ’s Cross Channel Journey insights. `Expected values: Affiliate, Display, Social, Search, Email, Direct_Navigation.` |
| cartSubtotal     | Decimal                     | Subtotal of the shopping cart. This should only be populated when the user is on a shopping cart page. It should not include taxes or shipping costs.                                                                                                                                                                                    |
| items            | Array                       | Include all items in the shopping cart. This should only be populate when the user is on a shopping cart page. This should not include taxes or shipping costs.                                                                                                                                                                          |

### PAGE TYPE ACCEPTED VALUES

This section contains the accepted values for the pageType parameter in the Site Page Tag. This list is organized by business vertical.

| Page Type        | Advertiser Vertical                        | Additional Notes                                                                                      |
| ---------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| accountCenter    | All Verticals                              | Any pages within the account center after the user has logged in                                      |
| accountSignup    | All Verticals                              |                                                                                                       |
| applicationStart | Finance Only                               |                                                                                                       |
| branchLocator    | Finance Only                               |                                                                                                       |
| cart             | Retail, Network Services, and Travel Only  | Pass all items in the cart, if possible. Follow the format outlined in the Site Page tag code example |
| category         | Retail, Network Services, and Finance Only |                                                                                                       |
| department       | Retail, Network Services, and Finance Only |                                                                                                       |
| homepage         | All Verticals                              |                                                                                                       |
| information      | Travel Only                                |                                                                                                       |
| productDetail    | Retail, Network Services, and Finance Only |                                                                                                       |
| propertyDetail   | Travel Only                                |                                                                                                       |
| propertyResults  | Travel Only                                |                                                                                                       |
| searchResults    | All Verticals                              |                                                                                                       |
| storeLocator     | Retail and Network Services Only           |                                                                                                       |
| subCategory      | Retail, Network Services, and Finance Only |                                                                                                       |