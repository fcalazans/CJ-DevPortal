---
title: Additional Vertical Parameters
excerpt: >-
  CJ’s Situational Commissioning solution leverages our extensive vertical
  attributes which can be passed at the time of each transaction for flexible
  commissioning.
deprecated: false
hidden: true
link:
  new_tab: false
metadata:
  robots: index
---
To improve your data analysis, budget management and optimization, we recommend enhancing your integration by adding more vertical parameters. Before you proceed, please consult with the CJ team. This will help ensure that the new parameters are compatible with your existing tracking method and are in line with your business goals.

# Vertical-Specific Parameters

Vertical conversion parameters allow you to pass industry-specific metadata to CJ. This data enriches your reporting and allows for more granular commissioning strategies.

### Jump to Your Industry

* [Travel Verticals](#travel-verticals)
* [Finance Verticals](#finance-verticals)
* [Network Service Verticals](#network-service-verticals)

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

<br />

<FilterableParamTable
  description="54 optional parameters available for situational commissioning and reporting."
  columns={[
    { key: "Parameter",             label: "Parameter",                  isCode: true },
    { key: "Description",           label: "Description" },
    { key: "ValueType",             label: "Value Type" },
    { key: "SituationalCommissioning", label: "Situational Commissioning" },
    { key: "CommonlyIntegrated",    label: "Commonly Integrated" },
 		{ key: "Vertical",                    label: "Vertical" },
  ]}
  filters={[
    {
      key: "SituationalCommissioning",
      label: "Situational Commissioning",
      options: ["Yes", "No"],
    },
    {
      key: "CommonlyIntegrated",
      label: "Commonly Integrated",
      options: ["Yes", "No"],
    },
		{
      key: "Vertical",
      label: "Vertical",
      options: ["Travel","Finance","Network Service"],
    },
    {
      key: "ValueType",
      label: "Value Type",
      options: ["Alphanumeric", "Numeric", "Enum", "Integer", "ISO 8601 Timestamp", "ISO 3166-1 alpha-2"],
    },
  ]}
  searchKeys={["Parameter", "Description"]}
  rows={[
    { Parameter: 'ancillarySpend',        Description: 'Ancillary spend at time of transaction, but not commissionable. Example: Insurance fees, extended warranties, shipping costs', ValueType: 'Numeric',              SituationalCommissioning: 'No',  CommonlyIntegrated: ''    },
    { Parameter: 'brand',                 Description: 'Brand of items purchased. If multiple items with different brands, designate one primary brand. Example: "Nike", "Apple", "Samsung"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'brandId',               Description: 'Unique identifier for the brand of items purchased. Example: "BRAND_001", "NIKE_ID", "APPLE_INC"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'businessUnit',          Description: 'Identifies the business unit through which the customer purchased. Example: "Electronics", "Apparel", "Home_Garden"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'campaignId',            Description: 'Marketing campaign identifier. Example: "SUMMER2024", "CAMP_12345", "BLACK_FRIDAY"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'campaignName',          Description: 'Marketing campaign name. Example: "Summer Sale 2024", "Back to School", "Holiday Promotion"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'category',              Description: 'Product category. If multiple items with different categories, designate one primary category. Example: "Electronics", "Clothing", "Home & Garden"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'class',                 Description: 'Product class or tier. Example: "Premium", "Standard", "Economy", "Luxury"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'confirmationNumber',    Description: 'Order confirmation number. Example: "ORD123456", "CONF_789012"', ValueType: 'Numeric',              SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'couponDiscount',        Description: 'The discount amount applied from coupon usage. Examples: 20% off: couponDiscount=20&couponType=percent, $10 off: couponDiscount=10&couponType=dollars', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'couponType',            Description: 'Type of coupon discount applied. Accepted values: percent, dollars, added_value', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'customerCountry',       Description: 'Customer\'s country using ISO 3166-1 alpha-2 codes. Example: "US", "CA", "GB", "FR", "AU"', ValueType: 'ISO 3166-1 alpha-2',    SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'customerSegment',       Description: 'Advertiser-defined customer segment. Example: "VIP", "Premium", "Standard", "Student"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'No',  CommonlyIntegrated: ''    },
    { Parameter: 'customerStatus',        Description: 'Customer status based on purchase history. Accepted values: New, Lapsed, Return. Powers CJ\'s New, Lapsed, Return report.', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'customerType',          Description: 'Type of customer making the purchase. Example: "Individual", "Business", "Government", "Student"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'delivery',              Description: 'Method of product delivery. Accepted values: IN_STORE, PICK_UP, RECURRING, STANDARD, NEXT_DAY, DIGITAL, EXPRESS', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'description',           Description: 'Product description. Example: "Wireless Bluetooth Headphones", "Cotton T-Shirt Size M"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'duration',              Description: 'Service or product duration in days. Example: "30" (30-day trial), "365" (annual subscription)', ValueType: 'Numeric',              SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'endDateTime',           Description: 'End date/time for service or product. Format: ISO 8601 — Example: "2024-12-31T23:59:59.000Z"', ValueType: 'ISO 8601 Timestamp',   SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'genre',                 Description: 'Product genre or style. Example: "Rock", "Comedy", "Drama", "Action"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'itemId',                Description: 'Unique identifier for specific item (Simple Actions only). Example: "ITEM_12345", "SKU_ABC123"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'itemName',              Description: 'Name of the specific item. Example: "iPhone 15 Pro", "Levi\'s 501 Jeans"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'itemType',              Description: 'Type or classification of item. Example: "Physical", "Digital", "Service", "Subscription"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'lifestage',             Description: 'Customer demographic/lifestage. Example: "Young_Adult", "Family", "Senior", "Student"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'location',              Description: 'Customer location if different from customerCountry. Example: "New_York", "London", "Tokyo"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'loyaltyEarned',         Description: 'Loyalty points earned from this transaction. Example: "150", "500", "1000"', ValueType: 'Numeric',              SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'loyaltyFirstTimeSignup',Description: 'Whether customer joined loyalty program with this order. Accepted values: Yes, No', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'loyaltyLevel',          Description: 'Customer\'s loyalty program tier. Example: "Bronze", "Silver", "Gold", "Platinum"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'loyaltyRedeemed',       Description: 'Loyalty points used in this transaction. Example: "200", "750", "1500"', ValueType: 'Numeric',              SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'loyaltyStatus',         Description: 'Whether customer is a loyalty program member. Accepted values: Yes, No', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'margin',                Description: 'Profit margin indicator for the order. Examples: "high", "medium", "low" or "$150.00"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'No',  CommonlyIntegrated: ''    },
    { Parameter: 'marketingChannel',      Description: 'Additional marketing channel attribution. Accepted values: affiliate, display, social, search, email, direct navigation', ValueType: 'Enum',                SituationalCommissioning: 'No',  CommonlyIntegrated: ''    },
    { Parameter: 'noCancellation',        Description: 'Whether purchase has no-cancellation policy. Accepted values: Yes, No', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'orderSubtotal',         Description: 'Subtotal amount before taxes and fees. Example: "199.99", "1250.00"', ValueType: 'Numeric',              SituationalCommissioning: 'No',  CommonlyIntegrated: ''    },
    { Parameter: 'paymentMethod',         Description: 'Method used for payment. Accepted values: credit_debit_card, direct_debit, EFTPOS, online_payments, cash, check, money_order, gift_card_voucher, digital_currency', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'paymentModel',          Description: 'Advertiser-specific payment model. Example: "Subscription", "One_Time", "Installment"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'platformId',            Description: 'Device or platform identifier. Example: "iOS", "Android", "Web", "Mobile_App"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'pointOfSale',           Description: 'Where the transaction took place. Accepted values: AMAZON, CALL_CENTER, CAR_RENTAL, CATALOG, HOTEL_LOCATION, INTERNET, IN_APP, OUTLET, RETAIL_STORE', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'preorder',              Description: 'Whether purchase was made before item availability. Accepted values: Yes, No', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'prepaid',               Description: 'Whether payment was made in advance. Accepted values: Yes, No', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'promotion',             Description: 'Promotion codes applied (comma-separated if multiple). Example: "SAVE20", "FREESHIP,EXTRA10"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'promotionAmount',       Description: 'Numeric value of the promotion discount. Example: "25.00", "50.00"', ValueType: 'Numeric',              SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'promotionConditionThreshold', Description: 'Minimum threshold to qualify for promotion. Example: "100.00" (spend $100 to qualify)', ValueType: 'Numeric',              SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'promotionConditionType',Description: 'Type of promotion condition required. Accepted values: BRAND_CARD_SIGNUP_SPECIFIC, BRAND_CARD_SPECIFIC, LOCATION_SPECIFIC, MEMBERSHIP_REQUIRED, LOYALTY_REQUIRED, EMAIL_SIGNUP_REQUIRED, NEW_CUSTOMER_SPECIFIC, PRODUCT_SPECIFIC, POINT_OF_SALE_SPECIFIC', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'promotionEnds',         Description: 'Promotion end date. Format: ISO 8601 — Example: "2024-12-31T23:59:59.000Z"', ValueType: 'ISO 8601 Timestamp',   SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'promotionStarts',       Description: 'Promotion start date. Format: ISO 8601 — Example: "2024-01-01T00:00:00.000Z"', ValueType: 'ISO 8601 Timestamp',   SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'promotionType',         Description: 'Category of promotion. Accepted values: BOGO, AMOUNT_OFF, FREE_GIFT, FREE_SHIP, INTRODUCTORY_OFFER, PERCENT_OFF, COUPON', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes' },
    { Parameter: 'quantity',              Description: 'Item quantity (Simple Actions only). Example: "1", "2", "5"', ValueType: 'Integer',             SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'rating',                Description: 'Product rating or review score. Example: "4.5", "5_stars", "A+"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'serviceType',           Description: 'Classification of service offered. Accepted values: cable, checking_internet, credit_card, identity, insurance, investment, loan, payment, phone, prepaid_debit, savings, tax, tv_sat, tv_stream, wireless, wireless_bus, wireless_fam, wireless_ind', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'startDateTime',         Description: 'Start date/time for service or product. Format: ISO 8601 — Example: "2024-01-01T00:00:00.000Z"', ValueType: 'ISO 8601 Timestamp',   SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'subscriptionFee',       Description: 'Cost of subscription service. Example: "9.99", "29.99", "99.00"', ValueType: 'Numeric',              SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'subscriptionLength',    Description: 'Duration of subscription. Example: "1_month", "6_months", "annual"', ValueType: 'Alphanumeric',         SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'taxAmount',             Description: 'Total tax amount for the order. Example: "8.50", "125.75"', ValueType: 'Numeric',              SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'taxType',               Description: 'Type of tax assessed. Accepted values: ADMINISTRATIVE, CARRIER, DELIVERY, FEDERAL_UNIVERSAL_SERVICE, LOCAL, REGULATORY_COST_RECOVERY, ROOM, SEGMENT, STATE, TOURIST, V911_SERVICE', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'upsell',                Description: 'Whether customer upgraded from trial to paid. Accepted values: Yes, No', ValueType: 'Enum',                SituationalCommissioning: 'Yes', CommonlyIntegrated: ''    },
    { Parameter: 'annualFee',         Description: 'Annual service fee. Example: "120.00", "0.00", "99.99"',                                                                                       ValueType: 'Numeric',                                                                                                    SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Standard', Vertical: 'Network Service' },
    { Parameter: 'applicationStatus', Description: 'Service application status. Example: "instant_approved", "pended", "approved"',                                                               ValueType: 'instant_approved, instant_declined, pended, approved, declined, declined_counter',                           SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Standard', Vertical: 'Network Service' },
    { Parameter: 'contractLength',    Description: 'Service contract duration in months. Example: "12", "24", "36"',                                                                               ValueType: 'Numeric',                                                                                                    SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes',      Vertical: 'Network Service' },
    { Parameter: 'contractType',      Description: 'Service contract type. Example: "Individual_Plan", "Family_Plan", "Business_Plan"',                                                            ValueType: 'Alphanumeric',                                                                                               SituationalCommissioning: 'Yes', CommonlyIntegrated: 'Yes',      Vertical: 'Network Service' },
  ]}
/>

<br />

<br />

<br />

## Travel Verticals

| Parameter                | Description & Examples                                                                                                                                                                                                                               | Expected Value                                                                                           | Available for Situational Commissioning | Commonly Integrated for Reporting/Situational Commissioning |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------- | ----------------------------------------------------------- |
| **bookingDate**          | Date when the booking was made (ISO 8601 format).<br />_Example: "2024-03-15T14:30:00.000Z"_                                                                                                                                                         | ISO 8601 Timestamp                                                                                       | Yes                                     | Standard                                                    |
| **bookingStatus**        | Current status of the booking.<br />_Example: "Confirmed", "Pending", "Cancelled"_                                                                                                                                                                   | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **bookingValuePostTax**  | Total booking value including taxes.<br />_Example: "1250.75", "599.99"_                                                                                                                                                                             | Numeric                                                                                                  | Yes                                     | Standard                                                    |
| **bookingValuePreTax**   | Booking value before taxes applied.<br />_Example: "1150.00", "549.99"_                                                                                                                                                                              | Numeric                                                                                                  | Yes                                     | Standard                                                    |
| **carOptions**           | Additional services added to car rental.<br />_Example: "GPS,Insurance,Child_Seat"_                                                                                                                                                                  | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **class**                | Service class for different travel types.<br />Flight Examples: "first", "business", "economy"<br />Hotel Examples: "standard", "deluxe", "suite"<br />Car Examples: "economy", "luxury", "SUV"<br />Cruise Examples: "interior", "balcony", "suite" | Standardized values by travel type                                                                       | Yes                                     | Standard                                                    |
| **cruiseType**           | Type of cruise vacation.<br />_Example: "Caribbean", "Mediterranean", "Alaska"_                                                                                                                                                                      | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **destinationCity**      | Destination city name.<br />_Example: "New York City", "London", "Tokyo"_                                                                                                                                                                            | Alphanumeric                                                                                             | Yes                                     | Yes                                                         |
| **destinationCountry**   | Destination country (ISO 3166-1 alpha-3).<br />_Example: "USA", "GBR", "JPN"_                                                                                                                                                                        | ISO 3166-1 alpha-3                                                                                       | Yes                                     | Yes                                                         |
| **destinationState**     | Destination state/province (ISO 3166-2).<br />_Example: "US-NY", "CA-ON", "GB-ENG"_                                                                                                                                                                  | ISO 3166-2                                                                                               | Yes                                     | Yes                                                         |
| **domestic**             | Whether travel is domestic or international.<br />_Example: "Yes" (domestic), "No" (international)_                                                                                                                                                  | Yes, No                                                                                                  | Yes                                     | Standard                                                    |
| **dropoffIata**          | Destination airport IATA code.<br />_Example: "JFK", "LHR", "NRT"_                                                                                                                                                                                   | 3-letter IATA code                                                                                       | Yes                                     | Standard                                                    |
| **dropoffId**            | Advertiser ID for destination location.<br />_Example: "LOC_12345", "DEST_NYC"_                                                                                                                                                                      | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **flightFareType**       | Type of flight fare purchased.<br />_Example: "Basic Economy", "Flexible", "Premium"_                                                                                                                                                                | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **flightOptions**        | Additional flight services purchased.<br />_Example: "WiFi,Priority_Boarding,Extra_Legroom"_                                                                                                                                                         | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **flightType**           | Flight booking type.<br />_Example: "ROUND_TRIP", "ONE_WAY", "MULTI_CITY"_                                                                                                                                                                           | MULTI_CITY, ONE_WAY, ROUND_TRIP                                                                          | Yes                                     | Standard                                                    |
| **flyerMiles**           | Frequent flyer miles earned.<br />_Example: "2500", "5000", "7500"_                                                                                                                                                                                  | Numeric                                                                                                  | Yes                                     | Standard                                                    |
| **guests**               | Number of guests/travelers.<br />_Example: "1", "2", "4"_                                                                                                                                                                                            | Integer                                                                                                  | Yes                                     | Standard                                                    |
| **iata**                 | IATA airport codes (comma-separated for multi-stop).<br />_Example: "LAX,JFK" (multi-stop), "ORD" (single)_                                                                                                                                          | 3-letter IATA code                                                                                       | Yes                                     | Standard                                                    |
| **itineraryId**          | Unique booking itinerary identifier.<br />_Example: "ITIN_789012", "TRV_ABC123"_                                                                                                                                                                     | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **minimumStayDuration**  | Minimum required stay in days.<br />_Example: "2", "7", "14"_                                                                                                                                                                                        | Numeric                                                                                                  | Yes                                     | Standard                                                    |
| **originCity**           | Origin city name.<br />_Example: "Los Angeles", "Chicago", "Miami"_                                                                                                                                                                                  | Alphanumeric                                                                                             | Yes                                     | Yes                                                         |
| **originCountry**        | Origin country (ISO 3166-1 alpha-3).<br />_Example: "USA", "CAN", "MEX"_                                                                                                                                                                             | ISO 3166-1 alpha-3                                                                                       | Yes                                     | Standard                                                    |
| **originState**          | Origin state/province (ISO 3166-2).<br />_Example: "US-CA", "US-IL", "US-FL"_                                                                                                                                                                        | ISO 3166-2                                                                                               | Yes                                     | Standard                                                    |
| **paidAtBookingPostTax** | Amount paid at booking including taxes.<br />_Example: "500.00", "1200.75"_                                                                                                                                                                          | Numeric                                                                                                  | Yes                                     | Standard                                                    |
| **paidAtBookingPreTax**  | Amount paid at booking before taxes.<br />_Example: "450.00", "1100.00"_                                                                                                                                                                             | Numeric                                                                                                  | Yes                                     | Standard                                                    |
| **pickupIata**           | Origin airport IATA code.<br />_Example: "LAX", "ORD", "MIA"_                                                                                                                                                                                        | 3-letter IATA code                                                                                       | Yes                                     | Standard                                                    |
| **pickupId**             | Advertiser ID for origin location.<br />_Example: "LOC_54321", "ORIG_LAX"_                                                                                                                                                                           | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **port**                 | Departure port city for cruises.<br />_Example: "Miami", "Barcelona", "Vancouver"_                                                                                                                                                                   | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **roomType**             | Specific room type booked.<br />_Example: "Ocean View", "City View", "Executive Suite"_                                                                                                                                                              | Alphanumeric                                                                                             | Yes                                     | Standard                                                    |
| **rooms**                | Number of rooms booked.<br />_Example: "1", "2", "3"_                                                                                                                                                                                                | Integer                                                                                                  | Yes                                     | Standard                                                    |
| **shipName**             | Name of cruise ship.<br />_Example: "Symphony of the Seas", "Norwegian Escape"_                                                                                                                                                                      | Alphanumeric                                                                                             | Standard                                | Standard                                                    |
| **travelType**           | Type of travel service.<br />_Example: "AIR" (flights), "HOTEL" (accommodation), "CAR" (rental)_                                                                                                                                                     | ACTIVITIES, AIR, CAR, CRUISE, EVENTS, HOTEL, OTHER, PACKAGE, RESTAURANTS, TRAVEL_GUIDES, VACATION_RENTAL | Yes                                     | Standard                                                    |

## Finance Verticals

| Parameter               | Description & Examples                                                                                          | Expected Value                                                                                                                                                                                                  | Available for Situational Commissioning | Commonly Integrated for Reporting/Situational Commissioning |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | ----------------------------------------------------------- |
| **annualFee**           | Annual fee amount for financial product.<br />_Example: "95.00", "450.00", "0.00"_                              | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **applicationStatus**   | Application status at transaction time.<br />_Example: "instant_approved", "pended", "declined"_                | instant_approved, instant_declined, pended, approved, declined, declined_counter                                                                                                                                | Yes                                     | Standard                                                    |
| **apr**                 | Annual Percentage Rate at approval.<br />_Example: "15.99", "22.99", "0.00"_                                    | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **aprTransfer**         | APR for balance transfers.<br />_Example: "0.00", "12.99", "18.99"_                                             | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **aprTransferTime**     | Duration of transfer APR in months.<br />_Example: "12", "18", "24"_                                            | Integer                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **cardCategory**        | Credit card category type.<br />_Example: "TRAVEL_REWARD_CARDS", "CASH_BACK_REWARD_CARDS"_                      | BALANCE_TRANSFER_CARDS, CASH_BACK_REWARD_CARDS, CHARGE_CARDS, CLICKS, MILITARY_AFFILIATE, OTHER, REWARD_POINTS_CARDS, CREDIT_BUILDING_CARDS, STUDENT_CARDS, TRAVEL_REWARD_CARDS, UNKNOWN_PRODUCT, LOW_APR_CARDS | Yes                                     | Standard                                                    |
| **cashAdvanceFee**      | Fee for cash advance transactions.<br />_Example: "5.00", "10.00", "25.00"_                                     | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **contractLength**      | Contract duration in months.<br />_Example: "12", "24", "36"_                                                   | Numeric                                                                                                                                                                                                         | Yes                                     | Yes                                                         |
| **contractType**        | Advertiser-specific contract description.<br />_Example: "Standard_Loan", "Premium_Card", "Basic_Account"_      | Alphanumeric                                                                                                                                                                                                    | Yes                                     | Yes                                                         |
| **creditReport**        | Credit report provision type.<br />_Example: "free" (complimentary), "purchase" (paid), "trial" (trial period)_ | purchase, free, trial                                                                                                                                                                                           | Yes                                     | Standard                                                    |
| **creditLine**          | Credit limit amount extended.<br />_Example: "5000.00", "15000.00", "25000.00"_                                 | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **creditQuality**       | Required credit tier for approval.<br />_Example: "Good" (670-739), "Very Good" (740-799)_                      | Very Poor, Fair, Good, Very Good, Exceptional                                                                                                                                                                   | Yes                                     | Standard                                                    |
| **fundedAmount**        | Initial funding amount added to account.<br />_Example: "1000.00", "5000.00", "10000.00"_                       | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **fundedCurrency**      | Currency of account funding.<br />_Example: "USD", "EUR", "GBP"_                                                | Alphanumeric                                                                                                                                                                                                    | Yes                                     | Standard                                                    |
| **introductoryApr**     | Promotional APR rate.<br />_Example: "0.00", "1.99", "5.99"_                                                    | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **introductoryAprTime** | Duration of promotional APR in months.<br />_Example: "6", "12", "18"_                                          | Integer                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **minimumBalance**      | Required minimum account balance.<br />_Example: "500.00", "1000.00", "2500.00"_                                | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **minimumDeposit**      | Required minimum initial deposit.<br />_Example: "100.00", "500.00", "1000.00"_                                 | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **prequalify**          | Whether applicant was pre-qualified.<br />_Example: "Yes" (pre-qualified), "No" (standard application)_         | Yes, No                                                                                                                                                                                                         | Yes                                     | Standard                                                    |
| **transferFee**         | Fee for balance transfers.<br />_Example: "0.00", "5.00", "25.00"_                                              | Numeric                                                                                                                                                                                                         | Yes                                     | Standard                                                    |

## Network Service Verticals

| Parameter             | Description & Examples                                                                   | Expected Value                                                                   | Available for Situational Commissioning | Commonly Integrated for Reporting/Situational Commissioning |
| --------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------- | ----------------------------------------------------------- |
| **annualFee**         | Annual service fee.<br />_Example: "120.00", "0.00", "99.99"_                            | Numeric                                                                          | Yes                                     | Standard                                                    |
| **applicationStatus** | Service application status.<br />_Example: "instant_approved", "pended", "approved"_     | instant_approved, instant_declined, pended, approved, declined, declined_counter | Yes                                     | Standard                                                    |
| **contractLength**    | Service contract duration in months.<br />_Example: "12", "24", "36"_                    | Numeric                                                                          | Yes                                     | Yes                                                         |
| **contractType**      | Service contract type.<br />_Example: "Individual_Plan", "Family_Plan", "Business_Plan"_ | Alphanumeric                                                                     | Yes                                     | Yes                                                         |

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
