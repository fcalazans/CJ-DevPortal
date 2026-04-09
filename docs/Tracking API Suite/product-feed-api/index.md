---
title: Product Feed API Reference
deprecated: false
hidden: true
icon: far fa-box
metadata:
  title: Product Feed API Implementation Guide | CJ Developer Portal
  description: >-
    Learn how to use CJ's GraphQL Product Feed API to import and manage
    products, search product catalog data, and subscribe to full product feed
    streams across Shopping, Travel, and Finance verticals.
  keywords:
    - CJ Product Feed API
    - GraphQL product feed CJ
    - affiliate product catalog API
    - CJ product import API
    - product feed subscription CJ
    - CJ advertiser product feed
    - product search API CJ
    - shopping feed GraphQL CJ
    - CJ Developer Portal API
    - affiliate product data feed
  robots: index
---
# Overview

This documentation provides technical specifications for CJ's GraphQL Product API, that enables you to access specific product information from an advertiser's product feed (catalog).

This API has 3 parts – Mutations, Query & Subscription.

<br />

<br />

<br />

<br />

<br />

<br />

<br />

<br />

<br />

<br />

<br />

<br />

<br />

# Product Feed API

**Base URL:** `https://ads.api.cj.com/query`

CJ's GraphQL Product Feed API gives advertisers and publishers programmatic access to product catalog data. Use it to import and manage products, search for product details, and subscribe to full product feed streams.

***

## API Overview

The API is organized into three capabilities:

<IntegrationSteps title="API Capabilities at a Glance">
  <Step title="Product Import (Mutation)" description="Advertisers create, update, and delete products in their CJ product feed. Available for Shopping and Finance feeds only." badge="Advertiser Only" badgeColor="#34d399" href="#product-import" />

  <Step title="Product Search (Query)" description="Advertisers and publishers query product feed summaries and product details across Shopping, Travel, and Finance verticals." badge="All Users" badgeColor="#60a5fa" href="#product-search" />

  <Step title="Product Feed (Subscription)" description="Publishers stream an entire product feed in a single HTTP response. One feed at a time." badge="Publisher" badgeColor="#fbbf24" href="#product-feed-subscription" />
</IntegrationSteps>

> **Note:** Product feeds designated as private in CJ Account Manager are not accessible through the Product Search API.

***

# Authentication

All requests require a Personal Access Token issued from the <Anchor label="CJ Developer Portal" target="_blank" href="https://developers.cj.com/account/personal-access-tokens">CJ Developer Portal</Anchor>.

Pass the token in the `Authorization` header on every request:

```http API Token
Authorization: Bearer <your-personal-access-token>
```

***

# Product Import

Allows advertisers to create, update, and delete products in their CJ product feed without sending full batch files. Available for **Shopping** and **Finance** feeds only.

## Prerequisites

<ExpandableParamTable
  params={[
    {
      name: "Personal Access Token",
      description: "Required for authentication. Obtain from the CJ Developer Portal. If you already have a token, a new one is not needed.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Ad ID (adId)",
      description: "The identifier for your CJ product feed. Found in CJ Account Manager under Campaigns > Ad Assets > Product Feeds.",
      required: "Required",
      expandable: false,
    },
  ]}
/>

## Shopping Products

### Create

```graphql
mutation {
  createShoppingProducts(
    adId: "12345678"
    shoppingProducts: [
      {
        id: "P11"
        title: "New Earpods"
        description: "Noise cancellation enabled earpods"
        price: {
          amount: "111.5"
          currency: "USD"
        }
        availability: "in stock"
        condition: "Used"
        link: "https://test.cj.com"
      }
    ]
  ) {
    response {
      id
      title
      price { amount }
    }
    errors {
      id
      field
      messages
      warnings
      originalValue
    }
  }
}
```
```curl cURL
curl 'https://ads.api.cj.com/query' \
  -X POST \
  -H 'Authorization: Bearer <your-personal-access-token>' \
  -d '{"query":"mutation { createShoppingProducts(adId: \"12345678\", shoppingProducts: [{id: \"P11\", title: \"New Earpods\", description: \"Noise cancellation enabled earpods\", price: {amount: \"111.5\", currency: \"USD\"}, availability: \"in stock\", condition: \"Used\", link: \"http://test.cj.com\"}]) { response { id title price{ amount } } errors { id field messages warnings originalValue } } } "}'
```

**Sample Response**

```json
{
  "data": {
    "createShoppingProducts": {
      "response": [
        { "id": "P11", "title": "New Earpods", "price": { "amount": "111.5" } }
      ],
      "errors": []
    }
  }
}
```

### Update

```graphql
mutation {
  updateShoppingProducts(
    adId: "12345678"
    shoppingProducts: [
      {
        id: "P12"
        title: "Green earpods"
        description: "Noise cancellation enabled"
        price: {
          amount: "100"
          currency: "USD"
        }
      }
    ]
  ) {
    response {
      id
      title
      description
      price { amount currency }
    }
    errors { id field messages warnings }
  }
}
```
```curl cURL
curl 'https://ads.api.cj.com/query' \
  -X POST \
  -H 'Authorization: Bearer <your-personal-access-token>' \
  -d '{"query":"mutation {updateShoppingProducts ( adId: \"12345678\", shoppingProducts:[{id: \"P12\", title:\"Green earpods\", description:\"Noise cancellation enabled\" price: { amount:\"100\", currency:\"USD\" }}]) { response { price { amount currency } id description title } errors { id field messages warnings }}}"}'
```

## Finance Products (Credit Card)

```graphql GraphQL - Create
mutation {
  createCreditCardProducts(
    adId: "12345678"
    creditCardProducts: [
      {
        id: "A1"
        title: "CJ Rate Advantage Master Platinum Card"
        imageLink: "https://cj.com"
        description: "CJ Rate Advantage Master Platinum Card"
        destinationUrl: "https://cj.com"
        creditRating: "Good - Excellent"
        processingNetwork: "Visa"
        availableApplications: "Internet, Mobile"
        nonIntroPurchAPR: {
          aprValue: ["25.40"]
          aprType: FIXED
          aprDescription: "25.40% Fixed"
        }
        nonIntroTransAPR: {
          aprValue: ["9.40", "22.40"]
          aprType: VARIABLE
          aprDescription: "9.40% - 22.40% Variable"
        }
        balanceTransFee: {
          feeValueAmount: { amount: "10.0", currency: "USD" }
          feeDescription: "$10 balance transfers and cash advances"
        }
      }
    ]
  ) {
    response { id title }
    errors { id field warnings messages }
  }
}
```
```graphql GraphQL - Update
mutation {
  updateCreditCardProducts(
    adId: "12345678"
    creditCardProducts: [
      {
        id: "A1"
        nonIntroPurchAPR: {
          aprValue: ["13.40"]
          aprType: FIXED
          aprDescription: "26.40% Fixed"
        }
        nonIntroTransAPR: {
          aprValue: ["10", "20"]
          aprType: VARIABLE
          aprDescription: "9.40% - 22.40% Variable"
        }
      }
    ]
  ) {
    response {
      id
      nonIntroPurchAPR { aprValue }
      nonIntroTransAPR { aprValue }
    }
    errors { id field warnings messages }
  }
}
```
```graphql GraphQL - Delete
mutation {
  deleteProducts(
    adId: 12345678
    ids: ["20245", "20192"]
  ) {
    deleteProductsResponse { id messages }
    errors { id field messages warnings originalValue }
  }
}
```
```curl cURL - Delete
curl 'https://ads.api.cj.com/query' \
  -X POST \
  -H 'Authorization: Bearer <your-personal-access-token>' \
  -d '{"query":"mutation { deleteProducts(adId:12345678,ids:[\"20245\",\"20192\"]){ deleteProductsResponse{ id messages } errors{ id field messages warnings originalValue }}}"}'
```

**Sample Response**

```json
{
  "data": {
    "deleteProducts": {
      "deleteProductsResponse": [
        { "id": ["20245"], "messages": ["Successfully deleted"] },
        { "id": ["20192"], "messages": ["Successfully deleted"] }
      ],
      "errors": []
    }
  }
}
```

## Usage Limits

<ExpandableParamTable
  params={[
    {
      name: "Products per request",
      description: "Maximum number of products per API request for optimal response times of 1–2 seconds.",
      required: "Limit",
      expandable: true,
      details: {
        type: "Integer",
        note: "Requests exceeding 1,000 products should be broken into chunks of 1,000 sent as separate API requests.",
        examples: [{ value: "1,000 products max per request" }],
      },
    },
    {
      name: "Call rate limit",
      description: "Maximum number of API calls allowed within a 5-minute window.",
      required: "Limit",
      expandable: false,
      details: {
        note: "500 calls per 5 minutes.",
      },
    },
  ]}
/>

***

# Product Search

Query product feed summaries and product details. Available to both advertisers and publishers across Shopping, Travel, and Finance verticals.

## Prerequisites

<ExpandableParamTable
  params={[
    {
      name: "Personal Access Token",
      description: "Required for authentication. Obtain from the CJ Developer Portal.",
      required: "Required",
      expandable: false,
    },
    {
      name: "companyId",
      description: "Your CJ-generated Company ID. Required to query on behalf of your company.",
      required: "Required",
      expandable: false,
    },
    {
      name: "partnerIds",
      description: "Publishers only. The Company IDs of advertisers whose feeds you want to access. If omitted, all advertiser feeds are returned. Ignored for advertisers.",
      required: "Publisher Only",
      expandable: false,
    },
  ]}
/>

## Query Arguments

Use the table below to explore query arguments by query type.

<FilterableParamTable
  columns={[
    { key: "argument", label: "Argument", isCode: true },
    { key: "type", label: "Type" },
    { key: "description", label: "Description" },
    { key: "queries", label: "Available On" },
  ]}
  filters={[
    {
      key: "queries",
      label: "Query",
      options: ["products", "shoppingProducts", "financeProducts", "productFeeds", "shoppingProductFeeds"],
    },
  ]}
  searchKeys={["argument", "description"]}
  rows={[
    { argument: "companyId", type: "ID!", description: "Required. Your CJ Company ID.", queries: "products, shoppingProducts, financeProducts, productFeeds, shoppingProductFeeds" },
    { argument: "adIds", type: "[ID!]", description: "Restrict results to specific Ad IDs.", queries: "products, shoppingProducts, financeProducts" },
    { argument: "keywords", type: "[String!]", description: "Restrict results based on keywords.", queries: "products, shoppingProducts, financeProducts" },
    { argument: "limit", type: "Int", description: "Max records to return. Default 1,000. Max 10,000.", queries: "products, shoppingProducts, financeProducts, productFeeds, shoppingProductFeeds" },
    { argument: "offset", type: "Int", description: "Record number to start from. Use with limit for pagination.", queries: "products, shoppingProducts, financeProducts, productFeeds, shoppingProductFeeds" },
    { argument: "page", type: "String", description: "Page token from previous response. Use for paginating beyond 10,000 records.", queries: "products, shoppingProducts" },
    { argument: "partnerIds", type: "[ID!]", description: "Publishers only. Filter by advertiser Company IDs.", queries: "products, shoppingProducts, financeProducts, productFeeds, shoppingProductFeeds" },
    { argument: "partnerStatus", type: "PartnerStatus", description: "Publishers only. Filter by relationship status: 'joined' or 'not-joined'.", queries: "products, shoppingProducts, financeProducts" },
    { argument: "productIds", type: "[ID!]", description: "Filter by specific product identifiers.", queries: "products, shoppingProducts, financeProducts" },
    { argument: "availability", type: "Availability", description: "Publishers only. Filter by product availability.", queries: "products, shoppingProducts" },
    { argument: "currency", type: "String", description: "Filter by currency type.", queries: "products, shoppingProducts" },
    { argument: "lowPrice", type: "Float", description: "Filter results to products above this price.", queries: "products, shoppingProducts" },
    { argument: "highPrice", type: "Float", description: "Filter results to products below this price.", queries: "products, shoppingProducts" },
    { argument: "sortBy", type: "SortBy", description: "Field by which to sort results.", queries: "products" },
    { argument: "sortOrder", type: "SortOrder", description: "Sort direction: ASC or DESC.", queries: "products" },
    { argument: "advertiserCountries", type: "[String!]", description: "Publishers only. Filter by advertiser country.", queries: "products, shoppingProducts, productFeeds" },
    { argument: "googleProductCategoryIds", type: "[ID!]", description: "Filter by Google-defined product category IDs.", queries: "shoppingProducts" },
    { argument: "googleProductCategoryNames", type: "[String!]", description: "Filter by Google-defined product category names.", queries: "shoppingProducts" },
    { argument: "gtin", type: "String", description: "Filter by Global Trade Item Number.", queries: "shoppingProducts" },
    { argument: "includeDeletedProducts", type: "Boolean", description: "Include deleted products in results when set to true.", queries: "products, shoppingProducts" },
    { argument: "itemListId", type: "ID", description: "Filter by a single item list ID.", queries: "products, shoppingProducts" },
    { argument: "itemListIds", type: "[ID!]", description: "Filter by multiple item list IDs.", queries: "products, shoppingProducts, financeProducts" },
    { argument: "cardType", type: "String", description: "Finance only. Filter by card type: CoBrand, Lending, Mileage, Rewards, etc.", queries: "financeProducts" },
    { argument: "categories", type: "String", description: "Finance only. Filter by relevant card categories.", queries: "financeProducts" },
    { argument: "usageType", type: "String", description: "Finance only. Filter by usage type: Consumer, Business, etc.", queries: "financeProducts" },
    { argument: "promotionType", type: "String", description: "Finance only. Filter by promotion type: Coupons, Sale/Discount, Free Shipping, etc.", queries: "financeProducts" },
    { argument: "sinceLastUpdated", type: "String", description: "Fetch products updated since this date.", queries: "financeProducts" },
    { argument: "beforeLastUpdated", type: "String", description: "Fetch products updated before this date.", queries: "financeProducts" },
    { argument: "feedType", type: "FeedType", description: "Publishers only. Filter by feed type.", queries: "productFeeds" },
  ]}
/>

## Product Feed Summary

Returns a summary of available product feeds including feed name, product count, and last updated date.

### Advertiser

```graphql
{
  shoppingProductFeeds(companyId: 999) {
    totalCount
    count
    resultList {
      adId
      feedName
      advertiserId
      productCount
      advertiserCountry
      lastUpdated
      advertiserName
      language
      currency
      sourceFeedType
    }
  }
}
```

### Publisher

```graphql
{
  productFeeds(companyId: 999, partnerIds: [111, 222]) {
    totalCount
    count
    resultList {
      adId
      feedName
      advertiserId
      productCount
      advertiserCountry
      lastUpdated
      advertiserName
      language
      currency
      sourceFeedType
    }
  }
}
```

**Sample Response**

```json
{
  "data": {
    "productFeeds": {
      "totalCount": 2,
      "count": 2,
      "resultList": [
        {
          "sourceFeedType": "GOOGLE",
          "productCount": 10,
          "advertiserCountry": "US",
          "lastUpdated": "2022-05-10T10:32:41.437Z",
          "advertiserName": "CJDemo",
          "feedName": "Product Test Feed",
          "adId": "12345678",
          "advertiserId": "111"
        }
      ]
    }
  }
}
```

## Product Detail Search

### Shopping & Travel Products

```graphql GraphQL - Shopping & Travel Products
{
  products(companyId: "999") {
    resultList {
      advertiserId
      catalogId
      id
      title
      description
      price { amount currency }
      linkCode(pid: "9999999") { clickUrl }
    }
  }
}
```
```graphql GraphQL - Finance Products
query {
  financeProducts(companyId: 999, adIds: [12345678]) {
    resultList {
      id
      title
      linkCode(pid: "9999999") { clickUrl }
      ...creditCard
    }
  }
}

fragment creditCard on CreditCard {
  creditRating
  marketingCopy
}
```

<br />

## Pagination

<ExpandableParamTable
  params={[
    {
      name: "Default record limit",
      description: "Number of records returned per request when no limit is specified.",
      required: "Default",
      expandable: false,
    },
    {
      name: "≤ 10,000 records",
      description: "Use offset and limit to paginate through results in chunks.",
      required: "Method",
      expandable: true,
      details: {
        type: "Int",
        note: "Increment offset by your limit value on each request. For example: first request offset=1, limit=50. Next request offset=51, limit=50.",
        examples: [
          { value: '{ "offset": 1, "limit": 50 }' },
          { value: '{ "offset": 51, "limit": 50 }' },
        ],
      },
    },
    {
      name: "> 10,000 records",
      description: "Use the page token returned in each response to retrieve the next batch. Do not use offset in this mode.",
      required: "Method",
      expandable: true,
      details: {
        type: "String",
        note: "Make the first request with limit=10000. Each response includes a page token — pass it in the next request to continue paginating.",
        examples: [
          { value: '{ "limit": 10000 }' },
          { value: '{ "limit": 10000, "page": "<nextPageToken>" }' },
        ],
      },
    },
  ]}
/>

**Response fields to monitor:**

| Field        | Description                                    |
| ------------ | ---------------------------------------------- |
| `totalCount` | Total records matching the query               |
| `limit`      | Number of records requested                    |
| `count`      | Number of records returned in the current page |

## Usage Limits

* **Call limit:** 500 calls per 5 minutes
* **Max records per query:** 10,000. Use pagination or the Subscription Query for larger datasets.

***

# Product Feed Subscription

Stream an entire product feed as a single HTTP response. Use this when you need all products from a feed without manually paginating through the API.

## Prerequisites

<ExpandableParamTable
  params={[
    {
      name: "Personal Access Token",
      description: "Required for authentication. Obtain from the CJ Developer Portal.",
      required: "Required",
      expandable: false,
    },
    {
      name: "companyId",
      description: "Your CJ-generated Company ID.",
      required: "Required",
      expandable: false,
    },
    {
      name: "adId",
      description: "The identifier for the specific product feed you want to subscribe to.",
      required: "Required",
      expandable: false,
    },
  ]}
/>

> Only one product feed can be extracted at a time.

## Code Sample

```graphql
subscription {
  shoppingProductCatalog(companyId: 999, adId: 12345678) {
    id
    adId
    description
  }
}
```
```curl cURL
curl 'https://ads.api.cj.com/query' \
  -X POST \
  -H 'Authorization: Bearer <your-personal-access-token>' \
  -d '{ subscription(companyId: "999") { id, adId, description } }'
```

**Sample Response**

```json
{
  "data": {
    "shoppingProductCatalog": [
      { "id": "123456", "adId": "12345678", "description": "The description of the product" }
    ]
  }
}
```

***

# Errors & Troubleshooting

## Authentication Errors

* Confirm your Personal Access Token is valid and included in the `Authorization` header.
* For mutations, confirm the `adId` belongs to your advertiser account.
* For queries, confirm your `companyId` is correct and you have permission to query on its behalf.
* Publishers searching for `linkCode` must use a valid PID owned by the company in `companyId`. Only one PID is allowed per request.

## Query Parsing Errors

Use the interactive [GraphiQL Explorer](https://ads.api.cj.com) to test and validate queries before integrating. Add your Personal Access Token in the top-left corner of the interface.

***

# FAQs

**I've never sent a shopping feed to CJ before. Can I use the API to start?**
Yes. Register a new feed with an API delivery option in CJ Account Manager under Campaigns > Ad Assets > Product Feeds, then use the newly created Ad ID.

**Do I have to switch from product feed files to the API?**
No. The Product Import API is optional. It's a faster and more modern option, but batch file delivery remains supported.

**Can I use both batch files and the API simultaneously?**
Not recommended. Using both methods at the same time may result in one overwriting the other.

**When should I use batch files versus the API?**
Use the API for low-volume feeds or for delta updates after an initial full import. For high-volume feeds updated frequently, send the full file as the first import, then use the API for subsequent updates.

**Will my publishers see newly added or updated products?**
Yes. Product changes are visible in CJ Account Manager, the CJ Product Search API, and Publisher Product Export feeds within seconds of a successful API response.

**Where do I find my feed Ad ID?**
In CJ Account Manager under Campaigns > Ad Assets > Product Feeds.

**Will Finance product updates appear in CJ Account Manager?**
No. Finance Product Feed information is not displayed in CJ Account Manager.
