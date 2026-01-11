---
title: All Verticals Parameters
deprecated: false
hidden: false
metadata:
  title: >-
    vertical parameters situational commissioning CJ affiliate marketing
    transaction-level attributes commission structures affiliate tracking
    parameters performance marketing analytics CJ commission junction
  description: |-
    - "how to implement vertical parameters CJ"
    - "situational commissioning setup guide"
    - "affiliate marketing transaction attributes"
    - "CJ vertical parameters best practices"
    - "commission junction flexible rates"
    - "travel affiliate tracking parameters"
    - "finance vertical commission setup"
    - "customer status affiliate tracking"
    - "promotional campaign affiliate tracking"
    - "loyalty program affiliate integration"
  robots: index
---
# Vertical Parameters Reference

Vertical parameters are transaction-level attributes that provide deeper insights into customer behavior, purchase patterns, and business performance. These optional parameters enhance analytics, enable flexible commission structures through Situational Commissioning, and improve reporting capabilities.

## Quick Reference

Use the search functionality below to quickly find the parameter you need. You can filter by parameter name, use case, or whether it's available for Situational Commissioning.

> 📘 **Before You Begin**
>
> Consult with your CJ team before implementing new vertical parameters to ensure compatibility with your tracking methods and proper configuration.

## Key Concepts

### Situational Commissioning

Situational Commissioning leverages vertical parameters to enable flexible, attribute-based commission structures. Instead of a single commission rate, you can vary rates based on specific purchase characteristics.

**How it works:**

1. Define commission rules with different rates for specific parameter values
2. Pass relevant vertical parameters with each transaction
3. CJ automatically applies the appropriate commission rate
4. Full transparency in reporting for both advertisers and publishers

[Learn more about Situational Commissioning Best Practices →](https://members.cj.com/member/contactSupport.cj?id=Advertiser-Situational-Commissioning-Best-Practices)

### Data Quality Requirements

* **Accuracy**: Ensure parameter values are accurate and consistent
* **Completeness**: Include all relevant parameters for each transaction
* **Format Compliance**: Follow specified data formats (ISO standards, numeric values, etc.)
* **Encoding**: Use proper character encoding for international characters

> ⚠️ **Important**: Vertical parameters are only available at the **Order Level**. Item-level vertical parameters are not currently supported.

## All Verticals Parameters

All parameters listed below can be utilized regardless of your account's vertical classification. There are no restrictions on cross-vertical usage.

| Parameter                       | Description                                                                                                                                                                                                                                                                                      | Value Type         | Situational Commissioning | Commonly Integrated |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------ | ------------------------- | ------------------- |
| **ancillarySpend**              | Ancillary spend at time of transaction, but not commissionable<br />_Example: Insurance fees, extended warranties, shipping costs_                                                                                                                                                               | Numeric            | ❌                         | Standard            |
| **brand**                       | Brand of items purchased. If multiple items with different brands, designate one primary brand<br />_Example: "Nike", "Apple", "Samsung"_                                                                                                                                                        | Alphanumeric       | ✅                         | Yes                 |
| **brandId**                     | Unique identifier for the brand of items purchased<br />_Example: "BRAND_001", "NIKE_ID", "APPLE_INC"_                                                                                                                                                                                           | Alphanumeric       | ✅                         | Yes                 |
| **businessUnit**                | Identifies the business unit through which the customer purchased<br />_Example: "Electronics", "Apparel", "Home_Garden"_                                                                                                                                                                        | Alphanumeric       | ✅                         | Yes                 |
| **campaignId**                  | Marketing campaign identifier<br />_Example: "SUMMER2024", "CAMP_12345", "BLACK_FRIDAY"_                                                                                                                                                                                                         | Alphanumeric       | ✅                         | Standard            |
| **campaignName**                | Marketing campaign name<br />_Example: "Summer Sale 2024", "Back to School", "Holiday Promotion"_                                                                                                                                                                                                | Alphanumeric       | ✅                         | Standard            |
| **category**                    | Product category. If multiple items with different categories, designate one primary category<br />_Example: "Electronics", "Clothing", "Home & Garden"_                                                                                                                                         | Alphanumeric       | ✅                         | Standard            |
| **class**                       | Product class or tier<br />_Example: "Premium", "Standard", "Economy", "Luxury"_                                                                                                                                                                                                                 | Alphanumeric       | ✅                         | Yes                 |
| **confirmationNumber**          | Order confirmation number<br />_Example: "ORD123456", "CONF_789012"_                                                                                                                                                                                                                             | Numeric            | ✅                         | Standard            |
| **couponDiscount**              | The discount amount applied from coupon usage<br />_Examples:_<br />• 20% off: `couponDiscount=20&couponType=percent`<br />• $10 off: `couponDiscount=10&couponType=dollars`<br />• Free gift worth $25: `couponDiscount=25&couponType=added_value`                                              | Alphanumeric       | ✅                         | Standard            |
| **couponType**                  | Type of coupon discount applied<br />**Accepted values:** `percent`, `dollars`, `added_value`                                                                                                                                                                                                    | Enum               | ✅                         | Standard            |
| **customerCountry**             | Customer's country using ISO 3166-1 alpha-2 codes<br />_Example: "US", "CA", "GB", "FR", "AU"_                                                                                                                                                                                                   | ISO 3166-1 alpha-2 | ✅                         | Standard            |
| **customerSegment**             | Advertiser-defined customer segment<br />_Example: "VIP", "Premium", "Standard", "Student"_                                                                                                                                                                                                      | Alphanumeric       | ❌                         | Standard            |
| **customerStatus**              | Customer status based on purchase history<br />**Accepted values:** `New`, `Lapsed`, `Return`<br />_Note: Powers CJ's New, Lapsed, Return report_                                                                                                                                                | Enum               | ✅                         | Yes                 |
| **customerType**                | Type of customer making the purchase<br />_Example: "Individual", "Business", "Government", "Student"_                                                                                                                                                                                           | Alphanumeric       | ✅                         | Yes                 |
| **delivery**                    | Method of product delivery<br />**Accepted values:** `IN_STORE`, `PICK_UP`, `RECURRING`, `STANDARD`, `NEXT_DAY`, `DIGITAL`, `EXPRESS`                                                                                                                                                            | Enum               | ✅                         | Standard            |
| **description**                 | Product description<br />_Example: "Wireless Bluetooth Headphones", "Cotton T-Shirt Size M"_                                                                                                                                                                                                     | Alphanumeric       | ✅                         | Standard            |
| **duration**                    | Service or product duration in days<br />_Example: "30" (30-day trial), "365" (annual subscription)_                                                                                                                                                                                             | Numeric            | ✅                         | Standard            |
| **endDateTime**                 | End date/time for service or product<br />_Format: ISO 8601 - Example: "2024-12-31T23:59:59.000Z"_                                                                                                                                                                                               | ISO 8601 Timestamp | ✅                         | Standard            |
| **genre**                       | Product genre or style<br />_Example: "Rock", "Comedy", "Drama", "Action"_                                                                                                                                                                                                                       | Alphanumeric       | ✅                         | Standard            |
| **itemId**                      | Unique identifier for specific item (Simple Actions only)<br />_Example: "ITEM_12345", "SKU_ABC123"_                                                                                                                                                                                             | Alphanumeric       | ✅                         | Standard            |
| **itemName**                    | Name of the specific item<br />_Example: "iPhone 15 Pro", "Levi's 501 Jeans"_                                                                                                                                                                                                                    | Alphanumeric       | ✅                         | Standard            |
| **itemType**                    | Type or classification of item<br />_Example: "Physical", "Digital", "Service", "Subscription"_                                                                                                                                                                                                  | Alphanumeric       | ✅                         | Standard            |
| **lifestage**                   | Customer demographic/lifestage<br />_Example: "Young_Adult", "Family", "Senior", "Student"_                                                                                                                                                                                                      | Alphanumeric       | ✅                         | Standard            |
| **location**                    | Customer location if different from customerCountry<br />_Example: "New_York", "London", "Tokyo"_                                                                                                                                                                                                | Alphanumeric       | ✅                         | Yes                 |
| **loyaltyEarned**               | Loyalty points earned from this transaction<br />_Example: "150", "500", "1000"_                                                                                                                                                                                                                 | Numeric            | ✅                         | Yes                 |
| **loyaltyFirstTimeSignup**      | Whether customer joined loyalty program with this order<br />**Accepted values:** `Yes`, `No`                                                                                                                                                                                                    | Enum               | ✅                         | Standard            |
| **loyaltyLevel**                | Customer's loyalty program tier<br />_Example: "Bronze", "Silver", "Gold", "Platinum"_                                                                                                                                                                                                           | Alphanumeric       | ✅                         | Standard            |
| **loyaltyRedeemed**             | Loyalty points used in this transaction<br />_Example: "200", "750", "1500"_                                                                                                                                                                                                                     | Numeric            | ✅                         | Standard            |
| **loyaltyStatus**               | Whether customer is a loyalty program member<br />**Accepted values:** `Yes`, `No`                                                                                                                                                                                                               | Enum               | ✅                         | Yes                 |
| **margin**                      | Profit margin indicator for the order<br />_Examples: "high", "medium", "low" or "$150.00"_                                                                                                                                                                                                      | Alphanumeric       | ❌                         | Standard            |
| **marketingChannel**            | Additional marketing channel attribution<br />**Accepted values:** `affiliate`, `display`, `social`, `search`, `email`, `direct navigation`                                                                                                                                                      | Enum               | ❌                         | Standard            |
| **noCancellation**              | Whether purchase has no-cancellation policy<br />**Accepted values:** `Yes`, `No`                                                                                                                                                                                                                | Enum               | ✅                         | Standard            |
| **orderSubtotal**               | Subtotal amount before taxes and fees<br />_Example: "199.99", "1250.00"_                                                                                                                                                                                                                        | Numeric            | ❌                         | Standard            |
| **paymentMethod**               | Method used for payment<br />**Accepted values:** `credit_debit_card`, `direct_debit`, `EFTPOS`, `online_payments`, `cash`, `check`, `money_order`, `gift_card_voucher`, `digital_currency`                                                                                                      | Enum               | ✅                         | Standard            |
| **paymentModel**                | Advertiser-specific payment model<br />_Example: "Subscription", "One_Time", "Installment"_                                                                                                                                                                                                      | Alphanumeric       | ✅                         | Standard            |
| **platformId**                  | Device or platform identifier<br />_Example: "iOS", "Android", "Web", "Mobile_App"_                                                                                                                                                                                                              | Alphanumeric       | ✅                         | Standard            |
| **pointOfSale**                 | Where the transaction took place<br />**Accepted values:** `AMAZON`, `CALL_CENTER`, `CAR_RENTAL`, `CATALOG`, `HOTEL_LOCATION`, `INTERNET`, `IN_APP`, `OUTLET`, `RETAIL_STORE`                                                                                                                    | Enum               | ✅                         | Standard            |
| **preorder**                    | Whether purchase was made before item availability<br />**Accepted values:** `Yes`, `No`                                                                                                                                                                                                         | Enum               | ✅                         | Standard            |
| **prepaid**                     | Whether payment was made in advance<br />**Accepted values:** `Yes`, `No`                                                                                                                                                                                                                        | Enum               | ✅                         | Standard            |
| **promotion**                   | Promotion codes applied (comma-separated if multiple)<br />_Example: "SAVE20", "FREESHIP,EXTRA10"_                                                                                                                                                                                               | Alphanumeric       | ✅                         | Yes                 |
| **promotionAmount**             | Numeric value of the promotion discount<br />_Example: "25.00", "50.00"_                                                                                                                                                                                                                         | Numeric            | ✅                         | Yes                 |
| **promotionConditionThreshold** | Minimum threshold to qualify for promotion<br />_Example: "100.00" (spend $100 to qualify)_                                                                                                                                                                                                      | Numeric            | ✅                         | Yes                 |
| **promotionConditionType**      | Type of promotion condition required<br />**Accepted values:** `BRAND_CARD_SIGNUP_SPECIFIC`, `BRAND_CARD_SPECIFIC`, `LOCATION_SPECIFIC`, `MEMBERSHIP_REQUIRED`, `LOYALTY_REQUIRED`, `EMAIL_SIGNUP_REQUIRED`, `NEW_CUSTOMER_SPECIFIC`, `PRODUCT_SPECIFIC`, `POINT_OF_SALE_SPECIFIC`               | Enum               | ✅                         | Yes                 |
| **promotionEnds**               | Promotion end date<br />_Format: ISO 8601 - Example: "2024-12-31T23:59:59.000Z"_                                                                                                                                                                                                                 | ISO 8601 Timestamp | ✅                         | Yes                 |
| **promotionStarts**             | Promotion start date<br />_Format: ISO 8601 - Example: "2024-01-01T00:00:00.000Z"_                                                                                                                                                                                                               | ISO 8601 Timestamp | ✅                         | Yes                 |
| **promotionType**               | Category of promotion<br />**Accepted values:** `BOGO`, `AMOUNT_OFF`, `FREE_GIFT`, `FREE_SHIP`, `INTRODUCTORY_OFFER`, `PERCENT_OFF`, `COUPON`                                                                                                                                                    | Enum               | ✅                         | Yes                 |
| **quantity**                    | Item quantity (Simple Actions only)<br />_Example: "1", "2", "5"_                                                                                                                                                                                                                                | Integer            | ✅                         | Standard            |
| **rating**                      | Product rating or review score<br />_Example: "4.5", "5_stars", "A+"_                                                                                                                                                                                                                            | Alphanumeric       | ✅                         | Standard            |
| **serviceType**                 | Classification of service offered<br />**Accepted values:** `cable`, `checking_internet`, `credit_card`, `identity`, `insurance`, `investment`, `loan`, `payment`, `phone`, `prepaid_debit`, `savings`, `tax`, `tv_sat`, `tv_stream`, `wireless`, `wireless_bus`, `wireless_fam`, `wireless_ind` | Enum               | ✅                         | Standard            |
| **startDateTime**               | Start date/time for service or product<br />_Format: ISO 8601 - Example: "2024-01-01T00:00:00.000Z"_                                                                                                                                                                                             | ISO 8601 Timestamp | ✅                         | Standard            |
| **subscriptionFee**             | Cost of subscription service<br />_Example: "9.99", "29.99", "99.00"_                                                                                                                                                                                                                            | Numeric            | ✅                         | Standard            |
| **subscriptionLength**          | Duration of subscription<br />_Example: "1_month", "6_months", "annual"_                                                                                                                                                                                                                         | Alphanumeric       | ✅                         | Standard            |
| **taxAmount**                   | Total tax amount for the order<br />_Example: "8.50", "125.75"_                                                                                                                                                                                                                                  | Numeric            | ✅                         | Standard            |
| **taxType**                     | Type of tax assessed<br />**Accepted values:** `ADMINISTRATIVE`, `CARRIER`, `DELIVERY`, `FEDERAL_UNIVERSAL_SERVICE`, `LOCAL`, `REGULATORY_COST_RECOVERY`, `ROOM`, `SEGMENT`, `STATE`, `TOURIST`, `V911_SERVICE`                                                                                  | Enum               | ✅                         | Standard            |
| **upsell**                      | Whether customer upgraded from trial to paid<br />**Accepted values:** `Yes`, `No`                                                                                                                                                                                                               | Enum               | ✅                         | Standard            |

***

## Legend

* ✅ = Available for Situational Commissioning
* ❌ = Not available for Situational Commissioning
* **Enum** = Predefined list of accepted values
* **Standard** = Commonly integrated parameter
* **Yes** = Frequently used for both reporting and Situational Commissioning

## Next Steps

* Review parameters relevant to your business model
* Consult with your CJ team about implementation
* Review tracking method documentation for parameter integration
* Test parameters in your development environment before production deployment

## Support

Questions about implementing vertical parameters? Contact your CJ account team or submit a case via the [CJ Support Center](https://support.cj.com).
