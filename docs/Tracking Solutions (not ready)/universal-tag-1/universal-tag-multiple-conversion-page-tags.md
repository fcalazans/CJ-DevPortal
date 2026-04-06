---
title: Multiple Conversion Page Tags
deprecated: false
hidden: true
metadata:
  robots: index
---
KEEP HIDDEN

## Overview

This section contains example code for your CJ Conversion Tag (Orders) that will report multiple events on a single page.

Important notes for configuring your CJ Conversion Tag (Orders)

* The cj.orders data object should be used for any advertiser that needs to fire multiple actions for the same transaction.
* The cj.orders accepts an array of orders than can include different enterpriseId and actionTrackerId.

```html
<!-- BEGIN CJ CONVERSION TAG  -->
<script type="text/javascript">
    if (!window.cj) window.cj = {};
    
    cj.orders = {
		enterpriseId: <enterpriseId-1>,
		pageType: 'conversionConfirmation',
		orderId: '<orderId>',
		actionTrackerId: '<actionTrackerId>',
		currency: '<currency>',
		amount: '<amount>',
		discount: '<cartDiscount>',
		coupon: '<coupon>',
		cjeventOrder: '<cjeCookieValue>',
		customerStatus: '<customerStatus>',
		items: [
			{ 'unitPrice': 9.99, 'itemId': 'M223-02', 'quantity': 20, 'discount': 0 }, 
			{ 'unitPrice': 24.99, 'itemId': 'B00138C', 'quantity': 4, 'discount': 1.00 }, 
			{ 'unitPrice': 1449.00, 'itemId': 'MWHA', 'quantity': 1, 'discount': 50.00 }
			]
    	},

    cj.orders = {
		enterpriseId: <enterpriseId-2>,
		pageType: 'conversionConfirmation',
		orderId: '<orderId>',
		actionTrackerId: '<actionTrackerId>',
		currency: '<currency>',
		amount: '<amount>',
		discount: '<cartDiscount>',
		coupon: '<coupon>',
		cjeventOrder: '<cjeCookieValue>',
		customerStatus: '<customerStatus>',
		items: [
			{ 'unitPrice': 0, 'itemId': 'lead-submission', 'quantity': 1, 'discount': 0 },
			]
    	},
	
</script>

<script type='text/javascript'>
(function(a,b,c,d){
    a='https://www.mczbf.com/tags/<tagId>/tag.js';
    b=document;c='script';d=b.createElement(c);d.src=a;
    d.type='text/java'+c;d.async=true;
    d.id='cjapitag';
    a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
})();
</script>
<!-- END CJ CONVERSION TAG -->
```
