---
title: Test of Filterable Table
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

<FilterableParamTable
  description="54 optional parameters available for situational commissioning and reporting."
  columns={[
    { key: "Parameter",             label: "Parameter",                  isCode: true },
    { key: "Description",           label: "Description" },
    { key: "ValueType",             label: "Value Type" },
    { key: "SituationalCommissioning", label: "Situational Commissioning" },
    { key: "CommonlyIntegrated",    label: "Commonly Integrated" },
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
  ]}
/>
