---
title: Conversion Page Tag
deprecated: false
hidden: false
metadata:
  robots: index
---
## Conversion Page Tag

This section contains example code for your Conversion tag that will report transactions that occur on your website. This section also contains the list of required and optional parameters you can send in your Conversion tag.Important notes for configuring the Conversion tag:

* Place the cj.order data layer near the top of the confirmation page following the order/application process, within the opening and closing tags with no visible line breaks.
  * The cj.order data layer should only be placed on the conversion page.
    * The cj.order data layer must be placed **before** the Universal Tag script.
      * The *tagId*, *enterpriseId*, and *actionTrackerId* values will be provided to you by a member of CJ’s Client Integration team.
        * Please ensure no directly identifiable information (DII) is passed in the conversion tag (including URL).
          * Please reference the \[Universal Tag validation] (../advertiser-site-tracking/validating-universal-tag) page for instructions on how to validate the Conversion tag.

### Universal Tag (Order) example

```html
<!-- BEGIN CJ CONVERSION TAG  -->
```

\<script type="text/javascript">
&#x20;   if (!window\.cj) window\.cj = \{};
&#x20;  &#x20;
&#x20;   cj.order = \{
&#x9;	enterpriseId: \<enterpriseId>,
&#x9;	pageType: 'conversionConfirmation',
&#x9;	orderId: '\<orderId>',
&#x9;	actionTrackerId: '\<actionTrackerId>',
&#x9;	currency: '\<currency>',
&#x9;	amount: '\<amount>',
&#x9;	discount: '\<cartDiscount>',
&#x9;	coupon: '\<coupon>',
&#x9;	cjeventOrder: '\<cjeCookieValue>',
&#x9;	customerStatus: '\<customerStatus>',
&#x9;	items: \[
&#x9;		\{ 'unitPrice': 9.99, 'itemId': 'M223-02', 'quantity': 20, 'discount': 0 },&#x20;
&#x9;		\{ 'unitPrice': 24.99, 'itemId': 'B00138C', 'quantity': 4, 'discount': 1.00 },&#x20;
&#x9;		\{ 'unitPrice': 1449.00, 'itemId': 'MWHA', 'quantity': 1, 'discount': 50.00 }
&#x9;		]
&#x20;   	};
\</script>

\<script type='text/javascript'>
(function(a,b,c,d)\{
&#x20;   a='https\://www\.mczbf.com/tags/\<tagId>/tag.js';
&#x20;   b=document;c='script';d=b.createElement(c);d.src=a;
&#x20;   d.type='text/java'+c;d.async=true;
&#x20;   d.id='cjapitag';
&#x20;   a=b.getElementsByTagName(c)\[0];a.parentNode.insertBefore(d,a)
})();
\</script>
\<!-- END CJ CONVERSION TAG -->
\`\`\`

\`These coding examples are provided as a courtesy and for your reference only. These examples may not work for your specific shopping cart or web site. CJ does not guarantee the accuracy of these coding examples.\`

\*\*Important Notes\*\*


* Third-party checkout processes on a separate domain may require custom coding. If your site uses one of these services or changes domains during customer navigation, please contact the Third-party platform for assistance with implementation.

## Conversion Tag Parameters

&#x20;&#x20;

\| Parameter  | Description & Examples  | Expected Format | Requisite    |
\|:------------|:-----------------------|----------------|------------|
\| enterpriseId      | This value is set to your CJ Enterprise ID, which is a static value provided by CJ.     | Numeric      | Mandatory |
\| pageType          | Will always be \`pageType: 'conversionConfirmation'\` on conversion pages.   | Alphanumeric | Mandatory |
\| orderId           | The orderId is a unique identifier, such as an order identifier or invoice number, which must be populated for each action. It is used to reconcile orders in the your system with CJ in order to validate each sale or lead.\<br>\<br>\<li>This value will be truncated after the 96th character.\</li>\<li>Only alphanumeric characters, dashes, and underscores can be included in the orderId field.\</li>\<li>CJ prohibits the submission of directly identifiable information in the orderId field, such as a full or partial email address.\</li> | Alphanumeric | Mandatory |&#x20;
\| actionTrackerId   | This is a static value provided by CJ - each event will have a unique actionTrackerId.   | Numeric | Mandatory |
\| currency          | Identifies the currency used to determine the amount value for the order. If a code is not specified, product prices display in your functional currency.\<br>For a list of supported currencies and codes, please visit CJ's Support Center. | ISO Currency Code | Mandatory |
\| amount            | The final subtotal of the order - please do not include shipping or tax.\<br>\<br>CJ assumes the amount value is in the currency specified in the currency parameter. If you specify a currency other than your functional currency, the system converts the amount value to an amount in your functional currency using a current conversion rate. | Numeric | Mandatory |
\| discount          | The whole order discount value (e.g. 50% entire order).\<br>\<br> \*\*CJ uses both the whole order discount value and item level discount value when calculating the final commissionable subtotal\*\*. If you are returning both discount parameters, ensure that each discount type is accurately represented in the corresponding parameter. | Optional |&#x20;
\| coupon            | The coupon/voucher code used in the transaction. | String | Recommended where applicable |&#x20;
\| cjeventOrder      | Contains the click ID (cjevent) value stored in the \[HTTP Response] (../cj's-click-id-(cjevent)/http-response-cookie) cookie. This is required for CJ to attribute the conversion back to affiliate partners. | Alphanumeric | Required |


## Item Level Parameters

&#x20;&#x20;

\| Parameter  | Description & Examples  | Expected Format | Requisite    |
\|:------------|:-----------------------|----------------|------------|
\| itemId      | A unique identifier for the item (such as a product code or SKU).\<br>\<br>\<li>A maximum of 100 sets of item-based values is supported for each order.\</li>\<li>itemId values must be less than or equal to 100 characters.\</li>    | Alphanumeric      | Mandatory |
\| unitPrice   |  The price per single unit of the item.\<br>\<br>\<li>The corresponding value must be in the format of numbers, and may have a decimal point. No other characters, such as dollar signs ("$") or commas (","), are supported by the CJ system.\</li>\<li>A maximum of 100 sets of item-based values is supported for each order.\</li>\<li>If the currency parameter is omitted from the tag or if the value is empty, products default to the program's functional currency.\</li>\<li>The system assumes the unitPrice value is in the currency specified in the currency parameter. If the tag specifies a currency other than the functional currency, the system converts the unitPrice value to an amount in the functional currency using a current conversion rate.\</li>\<li>Do not adjust the amount when the quantity is greater than one (e.g. do not provide \`'unitPrice': 5.98\` for two items at 2.99 each — see quantity below).   | Numeric      | Mandatory |
\| quantity      | The number of units of the item being purchased.\<br>\<br>The quantity value is multiplied by the unitPrice value to determine the total for a given item (e.g. \`'quantity': 2\`, \`'unitPrice': 2.99\` would result in 5.98 being recorded in our system).\<br>\<li>A maximum of 100 sets of item-based values is supported for each order.\</li>\<li>The quantity field does not recognize decimal amounts. For example, quantity=1.0 is read by the system as quantity=10.\</li>  | Numeric      | Mandatory |
\| discount     | The discount applied per unit for that item. \<br>\<br>The discount value represents the discount applied for the associated item. The item level discount amount is spread across all items in the series, which gives you the new individual item amount. \<br>\<br>That new amount is then multiplied by the quantity to get the subtotal for that item: \`((unitPrice - (discount/quantity)) \* quantity)\`\<br>For example, if \`'unitPrice': 10\`, \`'quantity': 2\` and \`'discount': 5\` the new amount for each item is 7.50 and the subtotal for the item would be 15.00.    | Numeric      | Mandatory |


## Vertical Parameters

CJ offers a variety of vertical attributes that you can pass to CJ at the time of transaction. Please review the list of available \[vertical attributes] (../advertiser-site-tracking/vertical-parameters) to select the attributes that you would like to pass through.All parameter values need to be available at the time of transaction and passed back when conversion data is sent back to CJ's tracking servers.As best practice, values passed in each parameter should adhere to CJ's standardized Expected Values (outlined in the parameter list), where applicable. Passing values in CJ's recommended format enables standardized reporting and allows publishers to better interpret transaction-level reporting.