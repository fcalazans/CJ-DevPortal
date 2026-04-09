---
title: FAQ
deprecated: false
hidden: true
icon: far fa-box
metadata:
  robots: index
---
* I have never sent a shopping feed file to CJ. Can I use the API to start sending the product feed for the first time
  * Yes. If you have not registered a shopping feed before, then you need to register a new feed with an API delivery option and use the newly created Ad Id in the API. To register a new feed go to Campaigns> Ad Assets> Product Feeds in CJ Account Manager.
* Is it mandatory to switch to this API from product feed files?
  * No. CJ Product Import API provides a faster & modernized way to send product feed data and it is optional for advertisers to utilize this benefit to send product feeds.
* What do I need to start using the API to send products?
  * Personal Access Token and Ad ID
* Should I register a new feed to use the API?
  * If you have been previously sending in a file and want to either switch to the API or use both file and API, then you don't need to register a new feed to use the API. You can use the existing Ad ID of the CJ Shopping Feed.
* Where can I see my existing feed Ad ID?
  * CJ Account Campaigns> Ad Assets> Product Feeds
* Will my Shopping Product API updates be visible in my product feed within CJ Account Manager?
  * Updates to your Shopping Products will be visible in CJ Account Manager under Campaigns > Ad Assets >Products within few seconds after you receive a successful API response.
* Will my Finance Product API updates be visible in my product feed within CJ Account Manager?
  * The information on your Finance Product Feeds will not be visible in the CJ Account Manager.
* When should I use Product feed file versus Product Import via API?
  * APIs and Product feed files are both effective ways to send the product data to CJ depending on your product feed volume.
  * If you have a low volume product feed, you can use the API for the first time import as well as subsequent imports with delta.
  * If you have a high-volume product feed updated frequently, we recommend you import the full product file first time through batch. Subsequent updates for the feed can be sent only via API.
* Will my publishers be able to see the newly added products or updates to existing products?
  * Today, CJ Publishers can view the product feed information through multiple channels. Changes made to a Product Feed are visible on the CJ Account Manager , CJ Product Search API as well as Publisher Product Export feeds.  
* Can I use the API for building custom applications?
  * Yes, integrating systems across businesses is a key benefit of any API. You can use the API to integrate with your internal product systems and automate the feed transfer process.
* What happens if I use both Batch files and APIs?
  * We do not recommend using both the methods simultaneously as it may overwrite the feed data.
* How many products can I send in one API request?
  * Please refer to section - Mutation Usage Caps/Limits to get the fastest API response.
