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

- **Accuracy**: Ensure parameter values are accurate and consistent
- **Completeness**: Include all relevant parameters for each transaction
- **Format Compliance**: Follow specified data formats (ISO standards, numeric values, etc.)
- **Encoding**: Use proper character encoding for international characters

> ⚠️ **Important**: Vertical parameters are only available at the **Order Level**. Item-level vertical parameters are not currently supported.

## All Verticals Parameters

All parameters listed below can be utilized regardless of your account's vertical classification. There are no restrictions on cross-vertical usage.

| Parameter | Description | Value Type | Situational Commissioning | Common Integration |
|-----------|-------------|------------|---------------------------|-------------------|
| **ancillarySpend** | Ancillary spend at time of transaction, but not commissionable<br/>*Example: Insurance fees, extended warranties, shipping costs* | Numeric | ❌ | Standard |
| **brand** | Brand of items purchased. If multiple items with different brands, designate one primary brand<br/>*Example: "Nike", "Apple", "Samsung"* | Alphanumeric | ✅ | Yes |
| **brandId** | Unique identifier for the brand of items purchased<br/>*Example: "BRAND_001", "NIKE_ID", "APPLE_INC"* | Alphanumeric | ✅ | Yes |
| **businessUnit** | Identifies the business unit through which the customer purchased<br/>*Example: "Electronics", "Apparel", "Home_Garden"* | Alphanumeric | ✅ | Yes |
| **campaignId** | Marketing campaign identifier<br/>*Example: "SUMMER2024", "CAMP_12345", "BLACK_FRIDAY"* | Alphanumeric | ✅ | Standard |
| **campaignName** | Marketing campaign name<br/>*Example: "Summer Sale 2024", "Back to School", "Holiday Promotion"* | Alphanumeric | ✅ | Standard |
| **category** | Product category. If multiple items with different categories, designate one primary category<br/>*Example: "Electronics", "Clothing", "Home & Garden"* | Alphanumeric | ✅ | Standard |
| **class** | Product class or tier<br/>*Example: "Premium", "Standard", "Economy", "Luxury"* | Alphanumeric | ✅ | Yes |
| **confirmationNumber** | Order confirmation number<br/>*Example: "ORD123456", "CONF_789012"* | Numeric | ✅ | Standard |
| **couponDiscount** | The discount amount applied from coupon usage<br/>*Examples:*<br/>• 20% off: `couponDiscount=20&couponType=percent`<br/>• $10 off: `couponDiscount=10&couponType=dollars`<br/>• Free gift worth $25: `couponDiscount=25&couponType=added_value` | Alphanumeric | ✅ | Standard |
| **couponType** | Type of coupon discount applied<br/>**Accepted values:** `percent`, `dollars`, `added_value` | Enum | ✅ | Standard |
| **customerCountry** | Customer's country using ISO 3166-1 alpha-2 codes<br/>*Example: "US", "CA", "GB", "FR", "AU"* | ISO 3166-1 alpha-2 | ✅ | Standard |
| **customerSegment** | Advertiser-defined customer segment<br/>*Example: "VIP", "Premium", "Standard", "Student"* | Alphanumeric | ❌ | Standard |
| **customerStatus** | Customer status based on purchase history<br/>**Accepted values:** `New`, `Lapsed`, `Return`<br/>*Note: Powers CJ's New, Lapsed, Return report* | Enum | ✅ | Yes |
| **customerType** | Type of customer making the purchase<br/>*Example: "Individual", "Business", "Government", "Student"* | Alphanumeric | ✅ | Yes |
| **delivery** | Method of product delivery<br/>**Accepted values:** `IN_STORE`, `PICK_UP`, `RECURRING`, `STANDARD`, `NEXT_DAY`, `DIGITAL`, `EXPRESS` | Enum | ✅ | Standard |
| **description** | Product description<br/>*Example: "Wireless Bluetooth Headphones", "Cotton T-Shirt Size M"* | Alphanumeric | ✅ | Standard |
| **duration** | Service or product duration in days<br/>*Example: "30" (30-day trial), "365" (annual subscription)* | Numeric | ✅ | Standard |
| **endDateTime** | End date/time for service or product<br/>*Format: ISO 8601 - Example: "2024-12-31T23:59:59.000Z"* | ISO 8601 Timestamp | ✅ | Standard |
| **genre** | Product genre or style<br/>*Example: "Rock", "Comedy", "Drama", "Action"* | Alphanumeric | ✅ | Standard |
| **itemId** | Unique identifier for specific item (Simple Actions only)<br/>*Example: "ITEM_12345", "SKU_ABC123"* | Alphanumeric | ✅ | Standard |
| **itemName** | Name of the specific item<br/>*Example: "iPhone 15 Pro", "Levi's 501 Jeans"* | Alphanumeric | ✅ | Standard |
| **itemType** | Type or classification of item<br/>*Example: "Physical", "Digital", "Service", "Subscription"* | Alphanumeric | ✅ | Standard |
| **lifestage** | Customer demographic/lifestage<br/>*Example: "Young_Adult", "Family", "Senior", "Student"* | Alphanumeric | ✅ | Standard |
| **location** | Customer location if different from customerCountry<br/>*Example: "New_York", "London", "Tokyo"* | Alphanumeric | ✅ | Yes |
| **loyaltyEarned** | Loyalty points earned from this transaction<br/>*Example: "150", "500", "1000"* | Numeric | ✅ | Yes |
| **loyaltyFirstTimeSignup** | Whether customer joined loyalty program with this order<br/>**Accepted values:** `Yes`, `No` | Enum | ✅ | Standard |
| **loyaltyLevel** | Customer's loyalty program tier<br/>*Example: "Bronze", "Silver", "Gold", "Platinum"* | Alphanumeric | ✅ | Standard |
| **loyaltyRedeemed** | Loyalty points used in this transaction<br/>*Example: "200", "750", "1500"* | Numeric | ✅ | Standard |
| **loyaltyStatus** | Whether customer is a loyalty program member<br/>**Accepted values:** `Yes`, `No` | Enum | ✅ | Yes |
| **margin** | Profit margin indicator for the order<br/>*Examples: "high", "medium", "low" or "$150.00"* | Alphanumeric | ❌ | Standard |
| **marketingChannel** | Additional marketing channel attribution<br/>**Accepted values:** `affiliate`, `display`, `social`, `search`, `email`, `direct navigation` | Enum | ❌ | Standard |
| **noCancellation** | Whether purchase has no-cancellation policy<br/>**Accepted values:** `Yes`, `No` | Enum | ✅ | Standard |
| **orderSubtotal** | Subtotal amount before taxes and fees<br/>*Example: "199.99", "1250.00"* | Numeric | ❌ | Standard |
| **paymentMethod** | Method used for payment<br/>**Accepted values:** `credit_debit_card`, `direct_debit`, `EFTPOS`, `online_payments`, `cash`, `check`, `money_order`, `gift_card_voucher`, `digital_currency` | Enum | ✅ | Standard |
| **paymentModel** | Advertiser-specific payment model<br/>*Example: "Subscription", "One_Time", "Installment"* | Alphanumeric | ✅ | Standard |
| **platformId** | Device or platform identifier<br/>*Example: "iOS", "Android", "Web", "Mobile_App"* | Alphanumeric | ✅ | Standard |
| **pointOfSale** | Where the transaction took place<br/>**Accepted values:** `AMAZON`, `CALL_CENTER`, `CAR_RENTAL`, `CATALOG`, `HOTEL_LOCATION`, `INTERNET`, `IN_APP`, `OUTLET`, `RETAIL_STORE` | Enum | ✅ | Standard |
| **preorder** | Whether purchase was made before item availability<br/>**Accepted values:** `Yes`, `No` | Enum | ✅ | Standard |
| **prepaid** | Whether payment was made in advance<br/>**Accepted values:** `Yes`, `No` | Enum | ✅ | Standard |
| **promotion** | Promotion codes applied (comma-separated if multiple)<br/>*Example: "SAVE20", "FREESHIP,EXTRA10"* | Alphanumeric | ✅ | Yes |
| **promotionAmount** | Numeric value of the promotion discount<br/>*Example: "25.00", "50.00"* | Numeric | ✅ | Yes |
| **promotionConditionThreshold** | Minimum threshold to qualify for promotion<br/>*Example: "100.00" (spend $100 to qualify)* | Numeric | ✅ | Yes |
| **promotionConditionType** | Type of promotion condition required<br/>**Accepted values:** `BRAND_CARD_SIGNUP_SPECIFIC`, `BRAND_CARD_SPECIFIC`, `LOCATION_SPECIFIC`, `MEMBERSHIP_REQUIRED`, `LOYALTY_REQUIRED`, `EMAIL_SIGNUP_REQUIRED`, `NEW_CUSTOMER_SPECIFIC`, `PRODUCT_SPECIFIC`, `POINT_OF_SALE_SPECIFIC` | Enum | ✅ | Yes |
| **promotionEnds** | Promotion end date<br/>*Format: ISO 8601 - Example: "2024-12-31T23:59:59.000Z"* | ISO 8601 Timestamp | ✅ | Yes |
| **promotionStarts** | Promotion start date<br/>*Format: ISO 8601 - Example: "2024-01-01T00:00:00.000Z"* | ISO 8601 Timestamp | ✅ | Yes |
| **promotionType** | Category of promotion<br/>**Accepted values:** `BOGO`, `AMOUNT_OFF`, `FREE_GIFT`, `FREE_SHIP`, `INTRODUCTORY_OFFER`, `PERCENT_OFF`, `COUPON` | Enum | ✅ | Yes |
| **quantity** | Item quantity (Simple Actions only)<br/>*Example: "1", "2", "5"* | Integer | ✅ | Standard |
| **rating** | Product rating or review score<br/>*Example: "4.5", "5_stars", "A+"* | Alphanumeric | ✅ | Standard |
| **serviceType** | Classification of service offered<br/>**Accepted values:** `cable`, `checking_internet`, `credit_card`, `identity`, `insurance`, `investment`, `loan`, `payment`, `phone`, `prepaid_debit`, `savings`, `tax`, `tv_sat`, `tv_stream`, `wireless`, `wireless_bus`, `wireless_fam`, `wireless_ind` | Enum | ✅ | Standard |
| **startDateTime** | Start date/time for service or product<br/>*Format: ISO 8601 - Example: "2024-01-01T00:00:00.000Z"* | ISO 8601 Timestamp | ✅ | Standard |
| **subscriptionFee** | Cost of subscription service<br/>*Example: "9.99", "29.99", "99.00"* | Numeric | ✅ | Standard |
| **subscriptionLength** | Duration of subscription<br/>*Example: "1_month", "6_months", "annual"* | Alphanumeric | ✅ | Standard |
| **taxAmount** | Total tax amount for the order<br/>*Example: "8.50", "125.75"* | Numeric | ✅ | Standard |
| **taxType** | Type of tax assessed<br/>**Accepted values:** `ADMINISTRATIVE`, `CARRIER`, `DELIVERY`, `FEDERAL_UNIVERSAL_SERVICE`, `LOCAL`, `REGULATORY_COST_RECOVERY`, `ROOM`, `SEGMENT`, `STATE`, `TOURIST`, `V911_SERVICE` | Enum | ✅ | Standard |
| **upsell** | Whether customer upgraded from trial to paid<br/>**Accepted values:** `Yes`, `No` | Enum | ✅ | Standard |

---

## Legend

- ✅ = Available for Situational Commissioning
- ❌ = Not available for Situational Commissioning
- **Enum** = Predefined list of accepted values
- **Standard** = Commonly integrated parameter
- **Yes** = Frequently used for both reporting and Situational Commissioning

## Next Steps

- Review parameters relevant to your business model
- Consult with your CJ team about implementation
- Review tracking method documentation for parameter integration
- Test parameters in your development environment before production deployment

## Support

Questions about implementing vertical parameters? Contact your CJ account team or submit a case via the [CJ Support Center](https://support.cj.com).