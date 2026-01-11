---
title: Product Feed
deprecated: false
hidden: false
metadata:
  robots: index
---
# CJ Product Feed API Documentation

## Overview

The CJ Product Feed API is a comprehensive GraphQL-based solution that enables programmatic management and access to product catalog data. The API provides two main capabilities:

1. **Product Import (Mutations)** - For advertisers to create, update, and delete products in real-time
2. **Product Search (Queries)** - For both advertisers and publishers to search and retrieve product information

This API supports Shopping, Travel & Experiences, and Finance product feeds, making it ideal for businesses requiring frequent updates and real-time synchronization with their product catalogs.

## Key Benefits

* **Real-time Updates**: Make immediate changes to your product catalog without waiting for batch file processing
* **Flexible Integration**: Integrate directly with your internal product systems to automate feed transfers
* **Granular Control**: Update specific products without affecting others
* **Faster Processing**: Get responses in 1-2 seconds for requests up to 1,000 products
* **Comprehensive Search**: Publishers can search across multiple advertiser catalogs
* **Multi-vertical Support**: Manage Shopping, Travel, and Finance products through one API

## Prerequisites

Before using the Product Feed API, you'll need:

1. **Personal Access Token**: Generate this from the [CJ Developer Portal](https://developers.cj.com/account/personal-access-tokens)
2. **Company ID (CID)**: Your CJ-generated company identifier
3. **Ad ID**: The identifier for your product feed (found in CJ Account Manager under Campaigns > Product Feeds)
4. **For Publishers**: Partner IDs of advertisers whose feeds you want to access

## Getting Started

### Step 1: Obtain Your Credentials

1. Log into the [CJ Developer Portal](https://developers.cj.com)
2. Navigate to Authentication > Personal Access Tokens
3. Generate a Personal Access Token
4. Note your Company ID (CID) for your user login

### Step 2: Find Your Ad ID

**For Advertisers (updating your own product feed):**

1. Log into CJ Account Manager
2. Navigate to **Campaigns > Product Feeds**
3. Locate your feed and note the Ad ID

> **💡 First-Time Setup**: If you haven't registered a shopping feed before, create a new feed with the API delivery option in CJ Account Manager.

**For Publishers (searching advertiser products):**

1. Log into CJ Account Manager
2. Navigate to **Advertisers** to find your partner advertisers
3. Note the Advertiser IDs (Partner IDs) you want to query
4. Ad IDs can be discovered through the `productFeeds` query (see Product Search section)

## API Endpoints

**Base URL**: `https://ads.api.cj.com/query`

**Authentication**: Include your Personal Access Token in the Authorization header:

```
Authorization: Bearer <your-personal-access-token>
```

## Product Import (Mutations)

> **Note**: Currently available for Shopping and Finance feeds only. Travel feeds support queries but not mutations.

### Shopping Products

#### Create/Update/Delete Shopping Products

Create / Update / Delete products to your shopping feed:

```graphql Create Products
mutation {
    createShoppingProducts(
        adId: "12345678",
        shoppingProducts: [
            {
                # Required fields
                id: "P11",
                title: "Wireless Earbuds",
                description: "Noise cancellation enabled earbuds",
                price: {
                    amount: "111.5",
                    currency: "USD"
                },
                availability: "in stock",
                condition: "new",
                link: "https://example.com/product",
                
                # Common optional fields
                imageLink: "https://example.com/product-image.jpg",
                brand: "TechBrand",
                gtin: "1234567890123",
                mpn: "TB-WE-001"
            }
        ]
    ) {
        response {
            id
            title
            price {
                amount
            }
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
```graphql Update Products
mutation {
    updateShoppingProducts(
        adId: "12345678",
        shoppingProducts: [
            {
                id: "P12",
                title: "Updated Product Title",
                price: {
                    amount: "99.99",
                    currency: "USD"
                },
                salePrice: {
                    amount: "79.99",
                    currency: "USD"
                },
                availability: "in stock"
            }
        ]
    ) {
        response {
            id
            title
            price {
                amount
                currency
            }
            salePrice {
                amount
                currency
            }
        }
        errors {
            id
            field
            messages
            warnings
        }
    }
}
```
```graphql Delete Products
mutation {
    deleteProducts(
        adId: "12345678",
        ids: ["20245", "20192"]
    ) {
        deleteProductsResponse {
            id
            messages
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

**cURL Example**:

```bash
curl 'https://ads.api.cj.com/query' \
  -X POST \
  -H 'Authorization: Bearer <your-personal-access-token>' \
  -d '{"query":"mutation { createShoppingProducts(adId: \"12345678\", shoppingProducts: [{id: \"P11\", title: \"Wireless Earbuds\", description: \"Noise cancellation enabled earbuds\", price: {amount: \"111.5\", currency: \"USD\"}, availability: \"in stock\", condition: \"new\", link: \"http://test.cj.com\"}]) { response { id title price{ amount } } errors { id field messages warnings originalValue } } } " }'
```

### Finance Products

#### Create / Update / Delete Credit Card Products

```graphql Create
mutation {
    createCreditCardProducts(
        adId: "12345678"
        creditCardProducts: [
            {
                id: "A1"
                title: "CJ® Rate Advantage Master Platinum® Card"
                imageLink: "https://cj.com/card-image.jpg"
                description: "CJ Rate Advantage Master Platinum® Card©"
                destinationUrl: "https://cj.com/apply"
                creditRating: "Good - Excellent"
                processingNetwork: "Visa"
                marketingCopy: "• Enjoy CJ's lowest rate card • No annual fee, no penalty APR • CJ membership available to military families©"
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
        response {
            id
            title
        }
        errors {
            id
            field
            warnings
            messages
        }
    }
}
```
```graphql Update
mutation {
    updateCreditCardProducts(
        adId: "12345678"
        creditCardProducts: [
            {
                id: "A1"
                nonIntroPurchAPR: {
                    aprValue: ["13.40"]
                    aprType: FIXED
                    aprDescription: "13.40% Fixed"
                }
                nonIntroTransAPR: {
                    aprValue: ["10", "20"]
                    aprType: VARIABLE
                    aprDescription: "10% - 20% Variable"
                }
            }
        ]
    ) {
        response {
            id
            nonIntroTransAPR {
                aprValue
            }
            nonIntroPurchAPR {
                aprValue
            }
        }
        errors {
            id
            field
            warnings
            messages
        }
    }
}
```
```graphql Delete
```

#### Update Credit Card Products

```graphql
mutation {
    updateCreditCardProducts(
        adId: "12345678"
        creditCardProducts: [
            {
                id: "A1"
                nonIntroPurchAPR: {
                    aprValue: ["13.40"]
                    aprType: FIXED
                    aprDescription: "13.40% Fixed"
                }
                nonIntroTransAPR: {
                    aprValue: ["10", "20"]
                    aprType: VARIABLE
                    aprDescription: "10% - 20% Variable"
                }
            }
        ]
    ) {
        response {
            id
            nonIntroTransAPR {
                aprValue
            }
            nonIntroPurchAPR {
                aprValue
            }
        }
        errors {
            id
            field
            warnings
            messages
        }
    }
}
```

## Product Search (Queries)

The API provides comprehensive search capabilities for all product types.

### Product Detail Search

Search for specific products across all verticals:

```graphql
{
    products(
        companyId: "999",
        keywords: ["wireless", "earbuds"],
        lowPrice: 50.0,
        highPrice: 200.0,
        partnerIds: ["111", "222"],
        limit: 100,
        offset: 0
    ) {
        totalCount
        count
        resultList {
            advertiserId
            catalogId
            id
            title
            description
            price {
                amount
                currency
            }
            salePrice {
                amount
                currency
            }
            link
            imageLink
            availability
            brand
            linkCode(pid: "9999999") {
                clickUrl
                html {
                    text
                    image
                    form
                }
            }
        }
    }
}
```

### Shopping-Specific Search

```graphql
{
    shoppingProducts(
        companyId: "999",
        adIds: ["12345678"],
        availability: "in stock",
        googleProductCategoryIds: ["1234"],
        gtin: "1234567890123"
    ) {
        resultList {
            id
            title
            brand
            gtin
            mpn
            condition
            googleProductCategory {
                id
                name
            }
            shipping {
                country
                price {
                    amount
                    currency
                }
                service
            }
        }
    }
}
```

### Finance Products Search

```graphql
{
    financeProducts(
        companyId: "999",
        adIds: ["12345678"],
        cardType: "Rewards"
    ) {
        resultList {
            id
            title
            creditRating
            marketingCopy
            linkCode(pid: "9999999") {
                clickUrl
            }
            ... on CreditCard {
                processingNetwork
                annualMemFee {
                    feeDescription
                    feeValueAmount {
                        amount
                        currency
                    }
                }
            }
        }
    }
}
```

### Product Feed Subscription

Stream an entire product feed:

```graphql
subscription {
    shoppingProductCatalog(companyId: "999", adId: "12345678") {
        id
        adId
        title
        description
        price {
            amount
            currency
        }
        availability
        link
    }
}
```

## Best Practices

### Performance Optimization

* **Batch Size**: Limit requests to 1,000 products maximum for optimal response times (1-2 seconds)
* **Rate Limiting**: Maximum 500 API calls per 5 minutes
* **Chunking**: For larger catalogs, break updates into multiple requests of 1,000 products each

## Error Handling

### Common Error Responses

```json
{
  "errors": [
    {
      "id": "P123",
      "field": "price",
      "messages": ["Price amount is required"],
      "warnings": [],
      "originalValue": null
    }
  ]
}
```

### Authentication Errors

* Verify your Personal Access Token is valid
* Ensure the Ad ID belongs to your account
* Check that your token has the necessary permissions

### Validation Errors

* All required fields must be present
* Data types must match the schema
* Values must meet format requirements (e.g., currency codes, availability values)

## Important Notes

### Shopping Feed Visibility

* **CJ Account Manager**: Updates visible under Campaigns > Product Feeds within seconds
* **Publisher Access**: Changes available through:
  * CJ Account Manager
  * CJ Product Search API
  * Publisher Product Export feeds

### Finance Feed Visibility

> **Important**: Finance Product API updates are NOT visible in the CJ Account Manager. The information is only accessible through the API.

### Publisher Considerations

* **Private Feeds**: Feeds designated as private in CJ Account Manager are not available through the API. Feeds for demo advertiser accounts designed as public are not accessible to publisher accounts.
* **Link Codes**: Use your valid Publisher ID (PID) when requesting link codes
* **Partner Filtering**: Use `partnerIds` to filter results to specific advertisers

## Troubleshooting

### Products Not Appearing

1. Check the import status in your API response
2. Verify all required fields are included
3. Ensure no validation errors in the response
4. Allow 2-3 minutes for changes to reflect in CJ Account Manager

### API Connection Issues

1. Verify the endpoint URL: `https://ads.api.cj.com/query`
2. Check your authorization header format
3. Ensure your request body is valid JSON
4. Test with a simple query first

### Rate Limit Exceeded

* Implement exponential backoff
* Batch operations efficiently
* Monitor your API usage

## Testing Your Integration

### Using GraphQL

1. Navigate to [https://ads.api.cj.com/](https://ads.api.cj.com/) in your browser
2. Enter your Personal Access Token in the top left corner
3. Test your queries interactively before implementing

### Sample Test Flow

1. Create a test product with minimal required fields
2. Query to verify creation
3. Update a field
4. Delete the test product

## Migration Guide

### Switching from File Upload to API

1. **Assess your catalog size**: If under 10,000 products, API is ideal
2. **Plan your migration**: Start with a subset of products
3. **Test thoroughly**: Use test Ad IDs before production
4. **Monitor performance**: Track API response times and error rates
5. **Gradual rollout**: Migrate in phases to ensure stability

## Complete Field Reference

### Common Query Parameters

| Parameter       | Type     | Description                                            | Example                 |
| --------------- | -------- | ------------------------------------------------------ | ----------------------- |
| `companyId`     | String!  | Your company ID (required)                             | "999"                   |
| `adIds`         | [String] | Filter by specific feed IDs                            | ["12345678"]            |
| `currency`      | String   | Filter by currency                                     | "USD"                   |
| `itemListIds`   | [String] | Filter by item lists                                   | ["favorites"]           |
| `keywords`      | [String] | Search keywords across all alphanumeric product fields | ["wireless", "earbuds"] |
| `limit`         | Int      | Results per page (max 10,000)                          | 1000                    |
| `offset`        | Int      | Starting position                                      | 0                       |
| `partnerIds`    | [String] | Filter by advertiser IDs (publishers)                  | ["111", "222"]          |
| `partnerStatus` | String   | Relationship status                                    | "joined"                |
| `productIds`    | [String] | Specific product IDs                                   | ["P11", "P12"]          |

### Price Range Parameters

| Parameter   | Type  | Description   | Example |
| ----------- | ----- | ------------- | ------- |
| `lowPrice`  | Float | Minimum price | 50.0    |
| `highPrice` | Float | Maximum price | 200.0   |

### Shopping-Specific Query Parameters

| Parameter                  | Type     | Description                                       | Example         |
| -------------------------- | -------- | ------------------------------------------------- | --------------- |
| `availability`             | String   | Stock status                                      | "in stock"      |
| `brand`                    | String   | Product brand                                     | "TechBrand"     |
| `condition`                | String   | Product condition                                 | "new"           |
| `googleProductCategoryIds` | [String] | Google category IDs                               | ["1234"]        |
| `gtin`                     | String   | Global Trade Item Number                          | "1234567890123" |
| `ageGroup`                 | String   | Age demographic                                   | "adult"         |
| `gender`                   | String   | Gender targeting                                  | "unisex"        |
| `customLabel0`             | String   | Custom label filter                               | "Best Seller"   |
| `customLabel1`             | String   | Custom label filter                               | "Premium"       |
| `customLabel2`             | String   | Custom label filter                               | "Electronics"   |
| `customLabel3`             | String   | Custom label filter                               | "2025 Model"    |
| `customLabel4`             | String   | Custom label filter                               | "Wireless"      |
| `productType`              | String   | Product category that you define for your product | "Electronics"   |

### Travel-Specific Query Parameters

| Parameter            | Type   | Description                | Example      |
| -------------------- | ------ | -------------------------- | ------------ |
| `travelType`         | String | Type of travel product     | "hotel"      |
| `destinationCity`    | String | Travel destination city    | "Paris"      |
| `destinationCountry` | String | Travel destination country | "France"     |
| `travelStartDate`    | String | Travel start date          | "2025-07-01" |
| `travelEndDate`      | String | Travel end date            | "2025-07-15" |

### Finance-Specific Query Parameters

| Parameter           | Type   | Description           | Example     |
| ------------------- | ------ | --------------------- | ----------- |
| `cardType`          | String | Type of credit card   | "Rewards"   |
| `creditRating`      | String | Required credit score | "Excellent" |
| `annualMemFee`      | String | Annual fee preference | "no"        |
| `processingNetwork` | String | Card network          | "Visa"      |

### Shopping Product Fields

#### Required Fields

| Field          | Type    | Description                                                       | Max Length |
| -------------- | ------- | ----------------------------------------------------------------- | ---------- |
| `id`           | String! | Unique product identifier                                         | 50         |
| `title`        | String! | Product name                                                      | 150        |
| `description`  | String! | Product description                                               | 5000       |
| `link`         | String! | Product URL                                                       | 2000       |
| `price`        | Price!  | Product price (amount + currency)                                 | -          |
| `availability` | String! | Stock status: "in stock", "out of stock", "preorder", "backorder" | -          |
| `condition`    | String! | Product condition: "new", "refurbished", "used"                   | -          |

#### Image Fields

| Field                 | Type     | Description                | Max Length |
| --------------------- | -------- | -------------------------- | ---------- |
| `imageLink`           | String   | Main product image URL     | 2000       |
| `additionalImageLink` | [String] | Additional images (max 24) | 2000 each  |

#### Product Identifiers

| Field              | Type   | Description                                        | Max Length |
| ------------------ | ------ | -------------------------------------------------- | ---------- |
| `brand`            | String | Brand name                                         | 70         |
| `gtin`             | String | Global Trade Item Number (8, 12, 13, or 14 digits) | 14         |
| `mpn`              | String | Manufacturer Part Number                           | 70         |
| `identifierExists` | String | "yes" or "no"                                      | -          |
| `itemGroupId`      | String | ID for product variants                            | 50         |

#### Pricing & Promotions

| Field                         | Type     | Description                |
| ----------------------------- | -------- | -------------------------- |
| `salePrice`                   | Price    | Discounted price           |
| `salePriceEffectiveDateStart` | DateTime | Sale start date (ISO 8601) |
| `salePriceEffectiveDateEnd`   | DateTime | Sale end date (ISO 8601)   |
| `costOfGoodsSold`             | Price    | Product cost               |

#### Categories

| Field                   | Type                  | Description                                       |
| ----------------------- | --------------------- | ------------------------------------------------- |
| `googleProductCategory` | GoogleProductCategory | Google category with ID and name                  |
| `productType`           | [String]              | Custom categories (max 10 levels, 750 chars each) |

#### Apparel & Accessories

| Field        | Type   | Description      | Values                                                            |
| ------------ | ------ | ---------------- | ----------------------------------------------------------------- |
| `ageGroup`   | String | Age demographic  | "newborn", "infant", "toddler", "kids", "adult"                   |
| `gender`     | String | Gender targeting | "male", "female", "unisex"                                        |
| `size`       | String | Product size     | Max 100 chars                                                     |
| `sizeType`   | String | Size category    | "regular", "petite", "plus", "tall", "big", "maternity"           |
| `sizeSystem` | String | Size standard    | "US", "UK", "EU", "DE", "FR", "JP", "CN", "IT", "BR", "MEX", "AU" |
| `color`      | String | Product color    | Max 100 chars                                                     |
| `material`   | String | Product material | Max 200 chars                                                     |
| `pattern`    | String | Product pattern  | Max 100 chars                                                     |

#### Shipping

| Field                 | Type       | Description                        |
| --------------------- | ---------- | ---------------------------------- |
| `shipping`            | [Shipping] | Array of shipping options          |
| `country`             | String     | ISO 3166 country code              |
| `locationId`          | String     | Numeric location ID                |
| `postalCode`          | String     | Postal code                        |
| `price`               | Price      | Shipping cost                      |
| `service`             | String     | Service level (max 100)            |
| `region`              | String     | Region code                        |
| `maximumHandlingTime` | Int        | Max business days to ship          |
| `minimumHandlingTime` | Int        | Min business days to ship          |
| `maximumTransitTime`  | Int        | Max business days in transit       |
| `minimumTransitTime`  | Int        | Min business days in transit       |
| `shippingWeight`      | Measure    | Product shipping weight            |
| `shippingLength`      | Measure    | Package length                     |
| `shippingWidth`       | Measure    | Package width                      |
| `shippingHeight`      | Measure    | Package height                     |
| `transitTimeLabel`    | String     | Transit time description (max 100) |

#### Tax

| Field        | Type   | Description              |
| ------------ | ------ | ------------------------ |
| `tax`        | [Tax]  | Array of tax information |
| `country`    | String | ISO 3166 country code    |
| `locationId` | String | Numeric location ID      |
| `postalCode` | String | Postal code              |
| `rate`       | Float  | Tax rate percentage      |
| `region`     | String | Region code              |
| `taxShip`    | String | "yes" or "no"            |

#### Additional Attributes

| Field                      | Type   | Description                   |
| -------------------------- | ------ | ----------------------------- |
| `adult`                    | String | Adult content: "yes" or "no"  |
| `multipack`                | Int    | Number of items in pack       |
| `isBundle`                 | String | Bundle product: "yes" or "no" |
| `energyEfficiencyClass`    | String | EU energy label               |
| `energyEfficiencyClassMin` | String | Minimum energy class          |
| `energyEfficiencyClassMax` | String | Maximum energy class          |

#### Regional Pricing

| Field                    | Type             | Description              |
| ------------------------ | ---------------- | ------------------------ |
| `loyaltyPoints`          | LoyaltyPoints    | Points program (Japan)   |
| `installment`            | Installment      | Payment plan (Brazil)    |
| `unitPricingMeasure`     | Measure          | Product measurement      |
| `unitPricingBaseMeasure` | Measure          | Base unit for comparison |
| `subscriptionCost`       | SubscriptionCost | Recurring pricing        |

#### Product Details

| Field              | Type            | Description                                 |
| ------------------ | --------------- | ------------------------------------------- |
| `productDetail`    | [ProductDetail] | Array of product attributes                 |
| `productHighlight` | [String]        | Product highlights (max 10, 150 chars each) |

#### Dates & Availability

| Field              | Type     | Description                    |
| ------------------ | -------- | ------------------------------ |
| `availabilityDate` | DateTime | When product becomes available |
| `expirationDate`   | DateTime | When listing expires           |

#### Mobile & Tracking

| Field         | Type   | Description                     |
| ------------- | ------ | ------------------------------- |
| `mobileLink`  | String | Mobile-optimized URL (max 2000) |
| `adsRedirect` | String | Tracking URL (max 2000)         |

#### Certifications

| Field                    | Type            | Description            |
| ------------------------ | --------------- | ---------------------- |
| `certification`          | [Certification] | Product certifications |
| `certificationAuthority` | String          | Certifying body        |
| `certificationCode`      | String          | Certification code     |
| `certificationName`      | String          | Certification name     |

### Finance Product Fields (Credit Cards)

#### Required Fields

| Field                   | Type    | Description           |
| ----------------------- | ------- | --------------------- |
| `id`                    | String! | Unique identifier     |
| `title`                 | String! | Card name             |
| `imageLink`             | String! | Card image URL        |
| `description`           | String! | Card description      |
| `destinationUrl`        | String! | Application URL       |
| `creditRating`          | String! | Required credit score |
| `processingNetwork`     | String! | Card network          |
| `marketingCopy`         | String! | Marketing text        |
| `availableApplications` | String! | Application methods   |
| `nonIntroPurchAPR`      | APR!    | Purchase APR          |
| `nonIntroTransAPR`      | APR!    | Transfer APR          |
| `balanceTransFee`       | Fee!    | Balance transfer fee  |

#### APR Fields

| Field            | Type | Description               |
| ---------------- | ---- | ------------------------- |
| `introPurchAPR`  | APR  | Introductory purchase APR |
| `introTransAPR`  | APR  | Introductory transfer APR |
| `cashAdvanceAPR` | APR  | Cash advance APR          |
| `penaltyAPR`     | APR  | Penalty APR               |

#### Fee Fields

| Field              | Type | Description             |
| ------------------ | ---- | ----------------------- |
| `annualMemFee`     | Fee  | Annual membership fee   |
| `foreignTransFee`  | Fee  | Foreign transaction fee |
| `latePaymentFee`   | Fee  | Late payment fee        |
| `overLimitFee`     | Fee  | Over limit fee          |
| `returnPaymentFee` | Fee  | Returned payment fee    |

## Metadata Description

**Meta Description**: Learn how to use the CJ Product Feed API to programmatically create, update, and delete products in your shopping and finance feeds. Real-time updates with GraphQL.

**Keywords**: CJ Product Feed API, GraphQL product management, real-time product updates, shopping feed API, finance feed API, programmatic product catalog, CJ API integration, product feed automation
