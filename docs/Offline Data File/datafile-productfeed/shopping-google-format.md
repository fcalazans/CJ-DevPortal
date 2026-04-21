---
title: Shopping Feed (Google Format)
deprecated: false
hidden: true
metadata:
  robots: index
---
# Product Feed Specifications: Shopping (Google Format)

The Shopping (Google Format) feed follows the feed specification used by the Google Merchant Center. If you are already submitting a product feed to Google Merchant Center, you should be able to use the same feed in your CJ account with a few modifications.

Your feed should be a plain text or XML document containing only the column names listed below. Column order does not matter, but column names must match exactly. Unlike previous CJ feed formats, the Shopping feed does not include a separate header block with account information.

***

## Field Reference

Use the table below to scan all available fields. Click any row to expand full requirements and error details.

<ExpandableParamTable
  params={[
    {
      name: "id",
      description: "Your product's unique identifier. Use SKU where possible.",
      required: "Required",
      expandable: true,
      details: {
        type: "Alphanumeric",
        format: "Max 50 characters. Allowed special characters: - . # _ /",
        note: "Must be unique within the feed. Products with duplicate IDs will be removed on import. Case-sensitive — ABC123 and abc123 are treated as distinct values. If using item-based pixel or batch, the ID must exactly match the SKU passed in your transaction data.",
        examples: [{ value: "SKU-001" }, { value: "PROD_ABC123" }],
      },
    },
    {
      name: "title",
      description: "Your product's name.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Max 150 characters",
        note: "Make the name relevant, clear and specific. Include variation details such as color, size, or model — e.g. 'Men's Shirt – Blue – Medium.'",
      },
    },
    {
      name: "description",
      description: "Your product's description.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Max 5000 characters",
        note: "Describe your product's features, specifications, and qualities. The more detail you provide, the more useful it is to publishers and customers.",
      },
    },
    {
      name: "link",
      description: "Your product's landing page.",
      required: "Required",
      expandable: true,
      details: {
        type: "URL",
        format: "Max 2000 characters. Must be a valid URL including http:// or https://",
        note: "Links with invalid formatting will be rejected. Products with no valid link will be rejected.",
      },
    },
    {
      name: "image_link",
      description: "A link to an image of your product.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "URL",
        format: "Max 2000 characters. Must be a valid URL including http:// or https://",
        note: "Image should accurately depict the product variant. Provide the largest, highest-quality image possible — publishers may resize for various formats. Products with an invalid image link will be accepted without this value.",
      },
    },
    {
      name: "mobile_link",
      description: "Your product's mobile-optimized landing page.",
      required: "No",
      expandable: true,
      details: {
        type: "URL",
        format: "Max 2000 characters. Must be a valid URL including http:// or https://",
        note: "Use when you have a different URL for mobile and desktop traffic. Products with an invalid mobile link will be accepted without this value.",
      },
    },
    {
      name: "additional_image_link",
      description: "Up to 10 additional product images. Separate multiple values with a comma.",
      required: "No",
      expandable: true,
      details: {
        type: "URL",
        format: "Max 2000 characters. Comma separated. Must be valid URLs.",
        note: "Show your product from different angles or in use. Products with invalid image links will be accepted without this value.",
      },
    },
    {
      name: "availability",
      description: "Your product's availability status.",
      required: "Required",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "in stock" },
          { value: "out of stock" },
          { value: "preorder" },
          { value: "backorder" },
        ],
        note: "Marking a product as 'out of stock' does not prevent it from being available to publishers via search or export. Products without a valid availability will be rejected.",
      },
    },
    {
      name: "availability_date",
      description: "The date a preordered or backordered item becomes available.",
      required: "No",
      expandable: true,
      details: {
        type: "DateTime",
        format: "ISO 8601 — YYYY-MM-DD, YYYY-MM-DDThh:mm:ss, or YYYY-MM-DDThh:mm:ssZ. Max 25 characters.",
        note: "Use when availability is 'preorder'. Does not affect when your product is visible to publishers. Products with an invalid availability date will be accepted without this value.",
      },
    },
    {
      name: "cost_of_goods_sold",
      description: "The costs associated with the sale of this product (material, labor, freight, overhead).",
      required: "No",
      expandable: true,
      details: {
        type: "Numeric",
        format: "ISO 4217 format. Use '.' as the decimal separator (e.g. 23.00 USD).",
        note: "Used to gain insights about gross margin and revenue generated by listings.",
      },
    },
    {
      name: "expiration_date",
      description: "The date your product stops being available.",
      required: "No",
      expandable: true,
      details: {
        type: "DateTime",
        format: "ISO 8601 — YYYY-MM-DD, YYYY-MM-DDThh:mm:ss, or YYYY-MM-DDThh:mm:ssZ. Max 25 characters.",
        note: "Does not affect when your product is visible to publishers. Products with an invalid date will be accepted without this value.",
      },
    },
    {
      name: "price",
      description: "Your product's price.",
      required: "Required",
      expandable: true,
      details: {
        type: "Numeric",
        format: "ISO 4217. Pass amount only (15.00) and the feed-level currency applies, or include the currency code (15.00 USD).",
        note: "Must not include taxes or shipping. Prices are rounded to 2 decimal places. Any comma in a price is interpreted as a period — 1,500 becomes 1.50. Products with no valid price will be rejected.",
        examples: [{ value: "15.00" }, { value: "15.00 USD" }],
      },
    },
    {
      name: "sale_price",
      description: "Your product's discounted/sale price.",
      required: "No",
      expandable: true,
      details: {
        type: "Numeric",
        format: "ISO 4217. Same formatting rules as price.",
        note: "Prices are truncated to 2 decimal places. Products with an invalid sale price will be accepted without this value.",
      },
    },
    {
      name: "sale_price_effective_date",
      description: "The date range during which the sale price applies.",
      required: "No",
      expandable: true,
      details: {
        type: "ISO 8601 Date Range",
        format: "Max 51 characters. Start and end date separated by slash ( / ).",
        examples: [{ value: "2016-02-24T13:00-0800/2016-02-29T15:30-0800" }],
        note: "Products with an invalid sale price effective date will be accepted without this value.",
      },
    },
    {
      name: "unit_pricing_measure",
      description: "The measure and dimension of your product as it is sold.",
      required: "No",
      expandable: true,
      details: {
        type: "Numeric + unit",
        format: "e.g. 1.5kg, 30sqft",
        note: "Supported units — Weight: oz, lb, mg, g, kg. Volume (US): floz, pt, qt, gal. Volume (metric): ml, cl, l, cbm. Length: in, ft, yd, cm, m. Area: sqft, sqm. Per unit: ct.",
        examples: [{ value: "1.5kg" }, { value: "100ml" }],
      },
    },
    {
      name: "unit_pricing_base_measure",
      description: "The product's base measure for pricing.",
      required: "No",
      expandable: true,
      details: {
        type: "Integer + unit",
        note: "Optional when you submit unit_pricing_measure. Supported units same as unit_pricing_measure.",
        examples: [{ value: "100ml" }, { value: "10oz" }],
      },
    },
    {
      name: "installment",
      description: "Details of an installment payment plan. Brazil and Mexico only.",
      required: "No",
      expandable: true,
      details: {
        type: "Compound",
        note: "Uses 2 sub-attributes: months (required, integer — number of installments); amount (optional, ISO 4217 — amount per month). Example: 5:10 MXN (5 months, MXN 10/month).",
      },
    },
    {
      name: "subscription_cost",
      description: "Details a monthly or annual payment plan bundled with a communications service contract.",
      required: "No",
      expandable: true,
      details: {
        type: "Compound",
        note: "Uses 3 sub-attributes: period (required — 'month' or 'year'); period_length (required, integer — number of periods); amount (required, ISO 4217).",
      },
    },
    {
      name: "loyalty_points",
      description: "The number and type of loyalty points a customer receives when buying the product. Japan only.",
      required: "No",
      expandable: true,
      details: {
        type: "Compound",
        note: "Uses 3 sub-attributes: points_value (required — number of points); name (optional — loyalty program name, max 12 full-width or 24 roman chars); ratio (optional — conversion ratio to currency).",
      },
    },
    {
      name: "google_product_category",
      description: "Google-defined product category for your product.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String or Integer",
        format: "Use the numerical category ID or the full category path.",
        note: "Required if you want to view product reporting in Insights. Must be an exact value from the Google product taxonomy. CJ supports categories in: en-US, es-ES, zh-CN, ja-JP, da-DK, de-DE, fr-FR, it-IT, nl-NL, no-NO, pl-PL, pt-BR, sv-SE, tr-TR, cs-CZ, ru-RU.",
        examples: [
          { value: "371" },
          { value: "Apparel & Accessories > Clothing > Outerwear > Coats & Jackets" },
        ],
      },
    },
    {
      name: "product_type",
      description: "Product category that you define for your product.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 750 alphanumeric characters. Separate multiple values with a comma or slash.",
      },
    },
    {
      name: "condition",
      description: "Your product's condition.",
      required: "Required",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [{ value: "new" }, { value: "refurbished" }, { value: "used" }],
        note: "If condition is 'new', you need either: brand + gtin + identifier_exists='yes', or brand + mpn + identifier_exists='yes', or brand + identifier_exists='no'. If 'refurbished' or 'used', set identifier_exists='no'. Products without a valid condition will be rejected.",
      },
    },
    {
      name: "brand",
      description: "Your product's brand or manufacturer name.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "String",
        format: "Max 70 characters. Alphanumeric.",
        note: "Required if identifier_exists is not 'no'. May repeat up to 10 times. Products with an invalid brand will be accepted without this value.",
      },
    },
    {
      name: "gtin",
      description: "Your product's Global Trade Item Number.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "Numeric",
        format: "8, 10, 11, 12, 13, or 14 digit code. Separate multiple GTINs with commas or slashes.",
        note: "Required if condition is 'new' and the product has a manufacturer-assigned GTIN. Accepted formats: UPC (North America, 12 digits), EAN (Europe, 13 digits), JAN (Japan, 8 or 13 digits), ISBN (media, 13 digits), ITF-14 (books, 14 digits). Products without a valid GTIN (who don't have identifier_exists='no') will be rejected.",
      },
    },
    {
      name: "mpn",
      description: "Your product's manufacturer part number.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "Alphanumeric",
        format: "Max 70 characters.",
        note: "Required if condition is 'new' and the product does not have a manufacturer-assigned GTIN. Not required if GTIN is provided, or if the product has no assigned MPN. Products with no GTIN and no valid MPN will be rejected.",
      },
    },
    {
      name: "identifier_exists",
      description: "Indicates whether your new product has unique product identifiers (GTIN, MPN, brand).",
      required: "Conditional",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [{ value: "yes" }, { value: "no" }, { value: "(blank — defaults to yes)" }],
        note: "Required for products that are missing GTIN and brand, or MPN and brand. If your product doesn't have GTIN+brand or MPN+brand, set to 'no'. Products missing both identifiers without identifier_exists='no' will be rejected.",
      },
    },
    {
      name: "adult",
      description: "Indicates a product includes sexually suggestive content.",
      required: "No",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [{ value: "yes" }, { value: "no" }],
        note: "Blank defaults to 'no'. Do not use for age group — use the age_group field for adult-sized products that are not sexual in nature.",
      },
    },
    {
      name: "multipack",
      description: "The number of identical products sold together as a multipack.",
      required: "No",
      expandable: true,
      details: {
        type: "Integer",
        format: "Must be 2 or greater — multipacks cannot contain 1 product.",
      },
    },
    {
      name: "is_bundle",
      description: "Indicates a product is a custom group of different products featuring one main product.",
      required: "No",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [{ value: "yes" }, { value: "no" }],
      },
    },
    {
      name: "energy_efficiency_class",
      description: "Your product's energy label. EU and CH only.",
      required: "No",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [{ value: "G" }, { value: "F" }, { value: "E" }, { value: "D" }, { value: "C" }, { value: "B" }, { value: "A" }, { value: "A+" }, { value: "A++" }, { value: "A+++" }],
      },
    },
    {
      name: "min_energy_efficiency_class",
      description: "The minimum energy efficiency class in your product's energy label range. EU and CH only.",
      required: "No",
      expandable: false,
    },
    {
      name: "max_energy_efficiency_class",
      description: "The maximum energy efficiency class in your product's energy label range. EU and CH only.",
      required: "No",
      expandable: false,
    },
    {
      name: "age_group",
      description: "Your product's targeted demographic. Recommended for apparel products.",
      required: "No",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "newborn" }, { value: "infant" }, { value: "toddler" }, { value: "kids" }, { value: "adult" },
        ],
      },
    },
    {
      name: "color",
      description: "Your product's color(s). Recommended for apparel products.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 100 characters (max 40 per color). Separate multiple colors with a comma or slash.",
        note: "Use common color names (e.g. 'pink' instead of 'flamingo') for better search results. May repeat up to 10 times. Values over 100 characters will be truncated.",
        examples: [{ value: "Red/Green/Black" }],
      },
    },
    {
      name: "gender",
      description: "Your product's targeted gender. Recommended for apparel products.",
      required: "No",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [{ value: "male" }, { value: "female" }, { value: "unisex" }],
      },
    },
    {
      name: "material",
      description: "Your product's fabric or material. Recommended for apparel products.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 200 alphanumeric characters. Values over 200 characters will be truncated.",
        examples: [{ value: "cotton" }, { value: "polyester" }],
      },
    },
    {
      name: "pattern",
      description: "Your product's pattern or graphic print. Recommended for apparel products.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 100 alphanumeric characters. Values over 100 characters will be truncated.",
        examples: [{ value: "plaid" }, { value: "floral" }],
      },
    },
    {
      name: "size",
      description: "Your product's size. Recommended for apparel products.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 100 alphanumeric characters.",
      },
    },
    {
      name: "size_type",
      description: "Your apparel product's cut.",
      required: "No",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "regular" }, { value: "petite" }, { value: "plus" }, { value: "big and tall" }, { value: "maternity" },
        ],
      },
    },
    {
      name: "size_system",
      description: "The country of the size system your product is sized in.",
      required: "No",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "US" }, { value: "UK" }, { value: "EU" }, { value: "DE" }, { value: "FR" },
          { value: "JP" }, { value: "CN" }, { value: "IT" }, { value: "BR" }, { value: "MEX" }, { value: "AU" },
        ],
      },
    },
    {
      name: "item_group_id",
      description: "Your product's parent-level ID. Use when a product comes in different variants (e.g. same shirt in multiple sizes and colors). Recommended for apparel.",
      required: "No",
      expandable: true,
      details: {
        type: "Alphanumeric",
        format: "Max 50 characters.",
      },
    },
    {
      name: "product_length",
      description: "Your product's length.",
      required: "No",
      expandable: true,
      details: {
        type: "Number + unit",
        format: "Supported units: cm, in. Range: 1–3000.",
        examples: [{ value: "20 in" }, { value: "50 cm" }],
      },
    },
    {
      name: "product_width",
      description: "Your product's width.",
      required: "No",
      expandable: true,
      details: {
        type: "Number + unit",
        format: "Supported units: cm, in. Range: 1–3000.",
      },
    },
    {
      name: "product_height",
      description: "Your product's height.",
      required: "No",
      expandable: true,
      details: {
        type: "Number + unit",
        format: "Supported units: cm, in. Range: 1–3000.",
      },
    },
    {
      name: "product_weight",
      description: "Your product's weight.",
      required: "No",
      expandable: true,
      details: {
        type: "Number + unit",
        format: "Supported units: lb, oz, g, kg. Range: 0–2000.",
        examples: [{ value: "3.5 lb" }],
      },
    },
    {
      name: "product_detail",
      description: "Technical specifications or additional details of your product.",
      required: "No",
      expandable: true,
      details: {
        type: "Compound",
        note: "Uses 3 sub-attributes: section_name (optional, max 140 chars); attribute_name (required, max 140 chars); attribute_value (required, max 1000 chars). Example: General:Product Type:Digital player",
      },
    },
    {
      name: "product_highlight",
      description: "The most relevant highlights of your product.",
      required: "No",
      expandable: true,
      details: {
        type: "List of Strings",
        format: "Max 150 characters.",
      },
    },
    {
      name: "ads_redirect",
      description: "A URL used to specify additional parameters for your product page. Customers are sent to this URL instead of the link or mobile_link.",
      required: "No",
      expandable: true,
      details: {
        type: "URL",
        format: "Max 2000 characters.",
      },
    },
    {
      name: "custom_label_0–4",
      description: "Custom fields for data that doesn't fit in another field.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 100 characters per label (custom_label_0 through custom_label_4).",
        note: "Products with invalid custom field values will be accepted without those values.",
      },
    },
    {
      name: "shipping",
      description: "Your product's shipping cost.",
      required: "No",
      expandable: true,
      details: {
        type: "Compound",
        note: "Uses up to 9 sub-attributes: country (required, ISO 3166), region (optional), postal_code (optional), location_id (optional), location_group_name (optional), service (optional), price (optional, include currency code or feed default applies), min_handling_time/max_handling_time (optional), min_transit_time/max_transit_time (optional). For delimited files, indicate sub-attributes in the header with colon separators. Example header: shipping(country:postal_code:service:price). Example value: US:93103:flat rate ground:5 USD",
      },
    },
    {
      name: "shipping_weight",
      description: "The weight of the product used to calculate shipping costs.",
      required: "No",
      expandable: true,
      details: {
        type: "Integer + unit",
        format: "Supported units: lb, oz, g, kg. Imperial: 1–2000 lbs. Metric: 1–1000 kg.",
      },
    },
    {
      name: "shipping_length / shipping_width / shipping_height",
      description: "The dimensions of the product used to calculate shipping costs by dimensional weight.",
      required: "No",
      expandable: true,
      details: {
        type: "Integer + unit",
        format: "Value: 1–1000. Supported units: in, cm.",
      },
    },
    {
      name: "ships_from_country",
      description: "The country from which your product will typically ship.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "2-character ISO 3166-1 alpha-2 country code.",
        examples: [{ value: "US" }, { value: "GB" }],
      },
    },
    {
      name: "min_handling_time / max_handling_time",
      description: "The shortest and longest number of days between when an order is placed and when the product ships.",
      required: "No",
      expandable: true,
      details: {
        type: "Integer",
        format: "Must be greater than 1.",
      },
    },
    {
      name: "transit_time_label",
      description: "Label assigned to a product to help assign different transit times in Merchant Center account settings.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 100 characters.",
      },
    },
    {
      name: "tax",
      description: "Your product's sales tax rate in percent.",
      required: "No",
      expandable: true,
      details: {
        type: "Compound",
        note: "Uses 4 sub-attributes: rate (required, percentage without % sign e.g. 8.75), country (optional, ISO 3166), region/postal_code/location_id (optional), tax_ship (optional, yes or no). For delimited files: tax(rate:country:tax_ship:postal_code) / 8.75:US:no:93103",
      },
    },
    {
      name: "certification",
      description: "Certifications required by local regulations (e.g. EU energy efficiency ratings).",
      required: "Conditional",
      expandable: true,
      details: {
        type: "Compound",
        note: "Required for certain classes of electronics sold in certain European countries. Uses 4 sub-attributes: certification_authority (required), certification_name (required), certification_code (conditionally required — required for EU EPREL energy labels), certification_value (conditionally required). At any given time, only one of certification_code or certification_value should be present. Example: certification(certification_authority:certification_name:certification_code) / EC:EPREL:123456",
      },
    },
    {
      name: "shipping_label / adwords_redirect / promotion_id / included_destination / excluded_destination / tax_category",
      description: "AdWords/Google Merchant Center management fields. CJ will accept a feed with these fields but will not store them or display them to publishers.",
      required: "No",
      expandable: false,
    },
  ]}
/>

***

## Field Quick Reference

Use the filter below to view fields by required status, or search by field name or description.

<FilterableParamTable
  columns={[
    { key: "field", label: "Field", isCode: true },
    { key: "explanation", label: "Explanation" },
    { key: "format", label: "Format / Constraints" },
    { key: "required", label: "Required" },
  ]}
  filters={[
    {
      key: "required",
      label: "Required",
      options: ["Required", "Conditional", "Recommended", "No"],
    },
  ]}
  searchKeys={["field", "explanation"]}
  rows={[
    { field: "id", explanation: "Unique product identifier. Use SKU where possible.", format: "Max 50 chars. Alphanumeric + - . # _ /", required: "Required" },
    { field: "title", explanation: "Your product's name.", format: "Max 150 chars", required: "Required" },
    { field: "description", explanation: "Your product's description.", format: "Max 5000 chars", required: "Required" },
    { field: "link", explanation: "Your product's landing page.", format: "Max 2000 chars. Valid URL.", required: "Required" },
    { field: "availability", explanation: "Your product's availability status.", format: "in stock, out of stock, preorder, backorder", required: "Required" },
    { field: "price", explanation: "Your product's price.", format: "Numeric ISO 4217. e.g. 15.00 or 15.00 USD", required: "Required" },
    { field: "condition", explanation: "Your product's condition.", format: "new, refurbished, used", required: "Required" },
    { field: "brand", explanation: "Your product's brand or manufacturer name.", format: "Max 70 chars", required: "Conditional" },
    { field: "gtin", explanation: "Global Trade Item Number (UPC, EAN, JAN, ISBN, ITF-14).", format: "8, 10, 11, 12, 13, or 14 digit code", required: "Conditional" },
    { field: "mpn", explanation: "Manufacturer part number.", format: "Max 70 alphanumeric chars", required: "Conditional" },
    { field: "identifier_exists", explanation: "Indicates whether product has GTIN, MPN, and brand.", format: "yes, no. Blank defaults to yes.", required: "Conditional" },
    { field: "certification", explanation: "Certifications required by local regulations (e.g. EU energy labels).", format: "Compound — authority, name, code, value", required: "Conditional" },
    { field: "image_link", explanation: "A link to an image of your product.", format: "Max 2000 chars. Valid URL.", required: "Recommended" },
    { field: "google_product_category", explanation: "Google-defined product category. Required for Insights reporting.", format: "Category ID or full path string", required: "Recommended" },
    { field: "age_group", explanation: "Targeted demographic. Recommended for apparel.", format: "newborn, infant, toddler, kids, adult", required: "Recommended" },
    { field: "color", explanation: "Product color(s). Recommended for apparel.", format: "Max 100 chars. Comma or slash separated.", required: "Recommended" },
    { field: "gender", explanation: "Targeted gender. Recommended for apparel.", format: "male, female, unisex", required: "Recommended" },
    { field: "material", explanation: "Fabric or material. Recommended for apparel.", format: "Max 200 chars", required: "Recommended" },
    { field: "pattern", explanation: "Pattern or graphic print. Recommended for apparel.", format: "Max 100 chars", required: "Recommended" },
    { field: "size", explanation: "Product size. Recommended for apparel.", format: "Max 100 chars", required: "Recommended" },
    { field: "item_group_id", explanation: "Parent-level ID for product variants. Recommended for apparel.", format: "Max 50 alphanumeric chars", required: "Recommended" },
    { field: "mobile_link", explanation: "Mobile-optimized landing page.", format: "Max 2000 chars. Valid URL.", required: "No" },
    { field: "additional_image_link", explanation: "Up to 10 additional product images.", format: "Max 2000 chars. Comma separated.", required: "No" },
    { field: "availability_date", explanation: "Date a preordered item becomes available.", format: "ISO 8601. Max 25 chars.", required: "No" },
    { field: "cost_of_goods_sold", explanation: "Costs associated with the sale of the product.", format: "Numeric ISO 4217. e.g. 23.00 USD", required: "No" },
    { field: "expiration_date", explanation: "Date product stops being available.", format: "ISO 8601. Max 25 chars.", required: "No" },
    { field: "sale_price", explanation: "Discounted or sale price.", format: "Numeric ISO 4217", required: "No" },
    { field: "sale_price_effective_date", explanation: "Date range during which the sale price applies.", format: "ISO 8601 range. Max 51 chars. Start/end separated by /", required: "No" },
    { field: "unit_pricing_measure", explanation: "Measure and dimension of your product as sold.", format: "Numeric + unit (e.g. 1.5kg)", required: "No" },
    { field: "unit_pricing_base_measure", explanation: "Base measure for pricing.", format: "Integer + unit", required: "No" },
    { field: "installment", explanation: "Installment payment plan details. Brazil/Mexico only.", format: "Compound — months (int), amount (ISO 4217)", required: "No" },
    { field: "subscription_cost", explanation: "Monthly or annual payment plan bundled with a service contract.", format: "Compound — period, period_length, amount", required: "No" },
    { field: "loyalty_points", explanation: "Loyalty points earned on purchase. Japan only.", format: "Compound — points_value, name, ratio", required: "No" },
    { field: "product_type", explanation: "Merchant-defined product category.", format: "Max 750 chars. Comma or slash separated.", required: "No" },
    { field: "adult", explanation: "Indicates sexually suggestive content.", format: "yes, no. Blank defaults to no.", required: "No" },
    { field: "multipack", explanation: "Number of identical products sold together.", format: "Integer ≥ 2", required: "No" },
    { field: "is_bundle", explanation: "Indicates a group of different products sold together.", format: "yes, no", required: "No" },
    { field: "energy_efficiency_class", explanation: "Energy label. EU and CH only.", format: "G, F, E, D, C, B, A, A+, A++, A+++", required: "No" },
    { field: "min_energy_efficiency_class", explanation: "Minimum energy label in range. EU and CH only.", format: "G, F, E, D, C, B, A, A+, A++, A+++", required: "No" },
    { field: "max_energy_efficiency_class", explanation: "Maximum energy label in range. EU and CH only.", format: "G, F, E, D, C, B, A, A+, A++, A+++", required: "No" },
    { field: "size_type", explanation: "Apparel product cut.", format: "regular, petite, plus, big and tall, maternity", required: "No" },
    { field: "size_system", explanation: "Size system country.", format: "US, UK, EU, DE, FR, JP, CN, IT, BR, MEX, AU", required: "No" },
    { field: "product_length", explanation: "Product length.", format: "Number + unit (cm or in). Range 1–3000.", required: "No" },
    { field: "product_width", explanation: "Product width.", format: "Number + unit (cm or in). Range 1–3000.", required: "No" },
    { field: "product_height", explanation: "Product height.", format: "Number + unit (cm or in). Range 1–3000.", required: "No" },
    { field: "product_weight", explanation: "Product weight.", format: "Number + unit (lb, oz, g, kg). Range 0–2000.", required: "No" },
    { field: "product_detail", explanation: "Technical specifications.", format: "Compound — section_name, attribute_name, attribute_value", required: "No" },
    { field: "product_highlight", explanation: "Most relevant product highlights.", format: "List of strings. Max 150 chars each.", required: "No" },
    { field: "ads_redirect", explanation: "Additional parameter URL for product page.", format: "Max 2000 chars.", required: "No" },
    { field: "custom_label_0", explanation: "Custom field for additional data.", format: "Max 100 chars", required: "No" },
    { field: "custom_label_1", explanation: "Custom field for additional data.", format: "Max 100 chars", required: "No" },
    { field: "custom_label_2", explanation: "Custom field for additional data.", format: "Max 100 chars", required: "No" },
    { field: "custom_label_3", explanation: "Custom field for additional data.", format: "Max 100 chars", required: "No" },
    { field: "custom_label_4", explanation: "Custom field for additional data.", format: "Max 100 chars", required: "No" },
    { field: "shipping", explanation: "Product shipping cost.", format: "Compound — country, region, postal_code, service, price, handling/transit times", required: "No" },
    { field: "shipping_weight", explanation: "Product weight for shipping cost calculation.", format: "Integer + unit (lb, oz, g, kg). 1–2000 lbs / 1–1000 kg.", required: "No" },
    { field: "shipping_length", explanation: "Product length for dimensional weight calculation.", format: "Integer + unit (in, cm). Range 1–1000.", required: "No" },
    { field: "shipping_width", explanation: "Product width for dimensional weight calculation.", format: "Integer + unit (in, cm). Range 1–1000.", required: "No" },
    { field: "shipping_height", explanation: "Product height for dimensional weight calculation.", format: "Integer + unit (in, cm). Range 1–1000.", required: "No" },
    { field: "ships_from_country", explanation: "Country from which product will ship.", format: "2-char ISO 3166-1 alpha-2 code", required: "No" },
    { field: "min_handling_time", explanation: "Shortest number of days between order and shipment.", format: "Integer > 1", required: "No" },
    { field: "max_handling_time", explanation: "Longest number of days between order and shipment.", format: "Integer > 1", required: "No" },
    { field: "transit_time_label", explanation: "Label for assigning transit times in Merchant Center.", format: "Max 100 chars", required: "No" },
    { field: "tax", explanation: "Product sales tax rate in percent.", format: "Compound — rate (required), country, region/postal_code/location_id, tax_ship", required: "No" },
    { field: "shipping_label", explanation: "Google Merchant Center setting. CJ accepts but does not store or display.", format: "—", required: "No" },
    { field: "adwords_redirect", explanation: "Google Merchant Center setting. CJ accepts but does not store or display.", format: "—", required: "No" },
    { field: "promotion_id", explanation: "Google Merchant Center setting. CJ accepts but does not store or display.", format: "—", required: "No" },
    { field: "included_destination", explanation: "Google Merchant Center setting. CJ accepts but does not store or display.", format: "—", required: "No" },
    { field: "excluded_destination", explanation: "Google Merchant Center setting. CJ accepts but does not store or display.", format: "—", required: "No" },
    { field: "tax_category", explanation: "Google Merchant Center setting. CJ accepts but does not store or display.", format: "—", required: "No" },
  ]}
/>

## Languages

The CJ Shopping (Google Format) feed is supported in the following languages. Use the **Content Language** field in the feed setup to indicate the language of the content in your feed. For example, if your product descriptions are written in French, set your feed language to French.

| Language                |
| ----------------------- |
| Chinese (Simplified)    |
| Chinese (Traditional)   |
| Czech                   |
| Danish                  |
| Dutch                   |
| English (GB)            |
| English (US)            |
| French                  |
| German                  |
| Indonesian              |
| Italian                 |
| Japanese                |
| Norwegian               |
| Polish                  |
| Portuguese (Brazil)     |
| Russian                 |
| Spanish                 |
| Spanish (Latin America) |
| Swedish                 |
| Ukrainian               |

You may pass header values and enumerated field values in your feed in any of the supported languages. Fields with enumerated values include:

* Availability
* Unit pricing measure
* Google product category
* Identifier exists
* Condition
* Adult
* Is bundle
* Age group
* Shipping
* Shipping label
* Shipping weight, length, width and height
* Tax

Regardless of the language you import in, all enumerated values will be displayed and exported to publishers in English. This ensures consistency for publishers subscribed to multiple advertiser feeds.

> **Note:** The CJ Travel and Experiences feed is only supported in English. All header values and enumerated values must be in English. Product names and descriptions may be in any language.
