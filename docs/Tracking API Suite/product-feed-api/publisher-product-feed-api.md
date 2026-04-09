---
title: Product Feed Seach (Query)
deprecated: false
hidden: true
metadata:
  robots: index
---
This feature is allowed for Product feeds of all Advertiser verticals (Shopping/ Travel/ Finance). It can be used by both Advertisers & Publishers. Publishers can especially benefit by using this API endpoint to access Product Feed Summary as well as Product details. See the Code samples for separate methods for Feed Summary & Product Search.

## Product Feed Summary Search (productFeeds)

This query provides a summary view of feed information consisting of advertiser adId, Feed Name, productCount, lastUpdated etc. GraphQL functionality can be utilized to get the exact set of fields you want from the API. For an Advertiser, this query feature allows you to access all your product feeds summary information. For a Publisher, it allows to access all the product feed summary information for one or more advertisers (Joined and non-joined). This is recommended when you want to search for specific feeds before searching for specific products.

## Product Detail Search (products, shoppingProducts, travelExperienceProducts)

These queries allow you to access specific product information from an advertiser’s product feed. This is recommended when you want to search low volumes of products on a near real-time basis. They allow you to search for all common fields for all products including advertiser id, keywords, name, category, etc. GraphQL functionality can be utilized to get the exact set of fields you want from the API.

<PreflightNote
  items={[
    "Personal Access Token: You need to get Personal Access Token from CJ Developer Portal. If you already use a CJ personal access token for authentication, a new token need not be created.",
		"companyId: You need CJ generated CompanyId. This will ensure you have the permission to query on behalf of that company.",
		"partnerIds: As a publisher you need CJ generated CompanyId of the advertiser whose feeds you are interested in. You can specify multiple advertiser company Ids. If you do not specify then all the feeds of all the advertisers is fetched. For an advertiser, this argument is ignored."
  ]}
/>
