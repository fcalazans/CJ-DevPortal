---
title: Product Feed
deprecated: false
hidden: true
icon: far fa-box
metadata:
  title: Product Feed
  description: >-

    Meta Description: Complete step-by-step guide for setting up CJ product
    feeds. Learn file formats, upload methods, troubleshooting, and best
    practices for affiliate marketing success.
  keywords:
    - CJ product feed
    - Commission Junction product feed
    - CJ feed setup
    - affiliate product feed
    - CJ SFTP upload
    - product feed troubleshooting
    - Google Shopping feed format
    - product feed errors
    - feed subscription setup
    - CJ Developer Portal
  robots: index
---
<br />

Product feeds let you import your product catalog into CJ so publishers can discover, promote, and link directly to your products. CJ accepts the **Shopping (Google Format)** feed for retail advertisers — ideal for physical products with unique SKUs such as apparel, electronics, housewares, cosmetics, and software.

If you already submit a product feed to Google Merchant Center, you can reuse that same file in CJ with minor modifications.

***

## How to Format a Feed File (Google Shopping)

Your feed must be a **plain-text TSV or XML file** containing only the column names listed below. Column order does not matter, but column names must match exactly. Unlike older CJ feed formats, the Shopping feed does not include a separate header block with account information.

<PreflightNote
  items={[
    "Your feed file must be UTF-8 encoded. Files with non-UTF-8 characters may fail to process or produce garbled product titles.",
    "Column names in your TSV or XML file must match the field names below exactly — they are case-sensitive.",
    "If your integration passes SKUs in transaction data (item-based pixel or batch), the `id` field in your feed must exactly match the SKU passed in your pixel — including case. `ABC123` and `abc123` are treated as different values."
  ]}
/>

### Required Fields

All products must include every required field. Products missing any required field will be **rejected** on import.

<ExpandableParamTable
  params={[
    {
      name: "id",
      description: "A unique identifier for each product. SKUs are recommended. Products with duplicate IDs within a single feed are removed on import.",
      required: "Required",
      expandable: true,
      details: {
        type: "Alphanumeric",
        format: "Allowed special characters: - . # _ /",
        note: "IDs are case-sensitive. `ABC123` and `abc123` are treated as distinct values. Ensure your feed ID exactly matches the SKU passed in your pixel or batch transaction data."
      }
    },
    {
      name: "title",
      description: "Your product's name. Be specific — include variation details where applicable.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: "Men's Shirt - Blue - Medium" },
          { value: "Sony WH-1000XM5 Wireless Headphones - Black" }
        ],
        note: "Variation details in the title (color, size, model) help publishers match products to relevant content."
      }
    },
    {
      name: "description",
      description: "A detailed description of the product's features, specifications, and qualities.",
      required: "Required",
      expandable: false,
    },
    {
      name: "link",
      description: "The product's landing page URL.",
      required: "Required",
      expandable: false,
    },
    {
      name: "image_link",
      description: "URL to a product image. The image must accurately depict the product variant being listed.",
      required: "Required",
      expandable: false,
    },
    {
      name: "price",
      description: "The product's price. Prices are truncated to 2 decimal places.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [
          { value: "15.00" },
          { value: "15.00 USD" }
        ],
        note: "You may pass the amount alone (`15.00`) and the feed-level default currency applies, or include the ISO currency code inline (`15.00 USD`). Do not use commas as thousands separators — `1,500` will be read as `1.50`."
      }
    }
  ]}
/>

### Optional Fields

Optional fields are not required for a feed to process, but they significantly improve publisher adoption, match quality, and enable item-level commissioning.

<ExpandableParamTable
  params={[
    {
      name: "sale_price",
      description: "A discounted price for the product. Follows the same formatting rules as price.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [{ value: "9.99" }, { value: "9.99 USD" }],
        note: "Use sale_price_effective_date to control the date range during which the sale price is active."
      }
    },
    {
      name: "sale_price_effective_date",
      description: "The date range during which the sale price is valid.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "availability",
      description: "Current stock status of the product.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "in stock" },
          { value: "out of stock" },
          { value: "preorder" }
        ],
        note: "Publishers may filter or suppress products marked out of stock. Keeping availability current improves link accuracy."
      }
    },
    {
      name: "condition",
      description: "The product's condition.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "new" },
          { value: "used" },
          { value: "refurbished" }
        ]
      }
    },
    {
      name: "brand",
      description: "The product's brand name.",
      required: "Recommended",
      expandable: false,
    },
    {
      name: "gtin",
      description: "Global Trade Item Number (barcode). Enables item-level commissioning and improves publisher matching.",
      required: "Recommended",
      expandable: false,
    },
    {
      name: "mpn",
      description: "Manufacturer Part Number.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "google_product_category",
      description: "Google's standardized product taxonomy category. Use standardized values for better publisher matching.",
      required: "Recommended",
      expandable: false,
    },
    {
      name: "product_type",
      description: "Your own internal category taxonomy for the product.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "shipping",
      description: "Shipping details for the product. Includes sub-attributes for country, region, service, price, and transit times.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Composite",
        note: "The `country` sub-attribute is required when including shipping. Use two-letter country codes (e.g., US) and three-letter ISO currency codes for shipping price (e.g., USD)."
      }
    }
  ]}
/>

<div
  style={{
    background: "rgba(2,84,80,0.06)", border: "1px solid rgba(2,84,80,0.2)",
    borderLeft: "3px solid #025450", borderRadius: "6px",
    padding: "14px 16px", margin: "16px 0 32px",
    display: "flex", gap: "12px", alignItems: "flex-start"
  }}
>
  <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>💡</span>

  <div>
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#025450", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      Currency Rules
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
      All price-related fields for a single product — <strong>price</strong>, <strong>sale\_price</strong>, and <strong>shipping price</strong> — must use the <strong>same currency</strong>. Mixed currencies within a single product record are not supported. Set a default at the feed level and override per-product as needed.
    </p>
  </div>
</div>

***

## How to Upload the Feed File

Before uploading, register your feed in the CJ Account Manager.

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Navigate to <strong>Campaigns &gt; AD ASSETS &gt; Product Feeds</strong>.</> },
    { n: "2", body: <>Click <strong>Register Feed</strong>.</> },
    { n: "3", body: <>Complete all required fields. Note that <strong>Feed Format</strong> and <strong>Delivery Method</strong> cannot be changed after the feed is created — choose carefully.</> },
    { n: "4", body: <>Select your delivery method (see options below) and complete the method-specific fields.</> },
    { n: "5", body: <>Click <strong>Save</strong> to register the feed and activate delivery.</> }
  ]}
/>

<Image align="center" border={true} width="100%" src="https://files.readme.io/placeholder-register-feed-form.png" className="border" />

CJ supports four methods for delivering your feed file. Choose the method that best fits your infrastructure.

***

### HTTP / HTTPS Fetch

CJ fetches your feed file from a URL you provide on your configured schedule.

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>In the <strong>Delivery Method</strong> field, select <strong>HTTP</strong>.</> },
    { n: "2", body: <>Enter your feed file URL in the <strong>Fetch URL</strong> field.</> },
    { n: "3", body: <>If your URL is protected, provide <strong>Basic Auth</strong> credentials. The URL must be publicly accessible or secured only with Basic Auth.</> },
    { n: "4", body: <>Set your <strong>Delivery Schedule</strong> and click <strong>Save</strong>.</> }
  ]}
/>

<div
  style={{
    background: "rgba(41,57,144,0.05)", border: "1px solid rgba(41,57,144,0.15)",
    borderLeft: "3px solid #293990", borderRadius: "6px",
    padding: "12px 16px", margin: "8px 0 32px",
    fontSize: "13px", color: "#0f172a", lineHeight: 1.65
  }}
>
  <strong>Best for:</strong> Advertisers who host their feed on a web server or CDN and prefer CJ to pull on a schedule.
</div>

***

### CJ SFTP

Upload your feed file to CJ's managed SFTP server.

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>In the <strong>Delivery Method</strong> field, select <strong>CJ SFTP</strong>.</> },
    { n: "2", body: <>Save the feed registration. CJ will email SFTP credentials — host, username, and password — to all registered users on your SFTP subscriptions.</> },
    { n: "3", body: <>Connect to the CJ SFTP server using the provided credentials and upload your feed file.</> }
  ]}
/>

<div
  style={{
    background: "rgba(220,38,38,0.05)", border: "1px solid rgba(220,38,38,0.2)",
    borderLeft: "3px solid #dc2626", borderRadius: "6px",
    padding: "14px 16px", margin: "8px 0 16px",
    display: "flex", gap: "12px", alignItems: "flex-start"
  }}
>
  <span style={{ fontSize: "18px", flexShrink: 0, marginTop: "1px" }}>⚠️</span>

  <div style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65 }}>
    <strong>Password Reset Warning:</strong> Resetting your SFTP password resets credentials for <strong>all</strong> subscriptions using SFTP — not just product feeds. Review all your SFTP subscriptions under <strong>Account > ADMIN > Subscriptions</strong> before resetting. Passwords cannot be retrieved by CJ; if lost, you must request a new one via <strong>Reset Password</strong> on the Feeds page.
  </div>
</div>

<div
  style={{
    background: "rgba(41,57,144,0.05)", border: "1px solid rgba(41,57,144,0.15)",
    borderLeft: "3px solid #293990", borderRadius: "6px",
    padding: "12px 16px", margin: "8px 0 32px",
    fontSize: "13px", color: "#0f172a", lineHeight: 1.65
  }}
>
  <strong>Best for:</strong> Advertisers who want CJ to manage the server infrastructure.
</div>

***

### Manual Upload

Upload a feed file directly through the CJ Account Manager UI — no server or credentials required.

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Navigate to <strong>Campaigns &gt; AD ASSETS &gt; Product Feeds</strong> and select your feed.</> },
    { n: "2", body: <>Click the <strong>Upload</strong> button.</> },
    { n: "3", body: <>Select your feed file from your local machine and confirm.</> }
  ]}
/>

<Image align="center" border={true} width="100%" src="https://files.readme.io/placeholder-manual-upload-button.png" className="border" />

<div
  style={{
    background: "rgba(41,57,144,0.05)", border: "1px solid rgba(41,57,144,0.15)",
    borderLeft: "3px solid #293990", borderRadius: "6px",
    padding: "12px 16px", margin: "8px 0 32px",
    fontSize: "13px", color: "#0f172a", lineHeight: 1.65
  }}
>
  <strong>Best for:</strong> Initial setup, testing, or low-frequency catalog updates.
</div>

***

### Client SFTP

CJ connects to your own SFTP server to fetch the feed on your configured schedule.

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>In the <strong>Delivery Method</strong> field, select <strong>Client SFTP</strong>.</> },
    { n: "2", body: <>Provide your SFTP server credentials: host, username, password, and the file path to your feed file.</> },
    { n: "3", body: <>Ensure your SFTP server allows inbound connections from <strong>CJ's IP range</strong>. Contact your CJ integration team if you need the IP allowlist.</> },
    { n: "4", body: <>Set your <strong>Delivery Schedule</strong> and click <strong>Save</strong>.</> }
  ]}
/>

<div
  style={{
    background: "rgba(41,57,144,0.05)", border: "1px solid rgba(41,57,144,0.15)",
    borderLeft: "3px solid #293990", borderRadius: "6px",
    padding: "12px 16px", margin: "8px 0 32px",
    fontSize: "13px", color: "#0f172a", lineHeight: 1.65
  }}
>
  <strong>Best for:</strong> Advertisers with existing SFTP infrastructure who want to control the server environment.
</div>

***

## Feed Parameters

The following parameters are set at feed registration and apply to the entire feed. Fields marked **No** in the Editable column cannot be changed after the feed is created.

<ExpandableParamTable
  params={[
    {
      name: "Feed Name",
      description: "A label to identify this feed in the CJ Account Manager.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        note: "Cannot be changed after the feed is created. Choose a name that clearly identifies the catalog and delivery method (e.g., 'US Retail Catalog - HTTP Daily')."
      }
    },
    {
      name: "Feed Format",
      description: "The feed specification. Select Shopping (Google Format) for retail products with unique SKUs.",
      required: "Required",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "Shopping (Google Format)" }
        ],
        note: "Cannot be changed after the feed is created."
      }
    },
    {
      name: "Currency",
      description: "The default currency for all product prices in this feed.",
      required: "Required",
      expandable: true,
      details: {
        type: "ISO Currency Code",
        examples: [
          { value: "USD" },
          { value: "EUR" },
          { value: "GBP" }
        ],
        note: "Can be edited after creation. Individual products can override the default by including a currency code inline with their price field (e.g., `15.00 GBP`)."
      }
    },
    {
      name: "Delivery Method",
      description: "How the feed file is delivered to CJ: HTTP fetch, CJ SFTP, Manual Upload, or Client SFTP.",
      required: "Required",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "HTTP" },
          { value: "CJ SFTP" },
          { value: "Manual Upload" },
          { value: "Client SFTP" }
        ],
        note: "Cannot be changed after the feed is created."
      }
    },
    {
      name: "Fetch URL",
      description: "The URL CJ fetches your feed file from. Required for HTTP delivery only.",
      required: "Conditional",
      expandable: true,
      details: {
        type: "URL",
        note: "Can be edited after creation. Must be publicly accessible or secured with Basic Auth."
      }
    },
    {
      name: "Delivery Schedule",
      description: "How often CJ processes your feed file.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Archive URL",
      description: "A fallback landing page URL used if the feed is deleted and publishers still use its links.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "URL",
        note: "Can be edited after creation. If not set, broken links may send users to an error page after feed deletion."
      }
    },
    {
      name: "Private Feed",
      description: "When enabled, this feed is not discoverable through publisher-facing product search.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "Non-Registered User Emails",
      description: "Optional email addresses to notify on feed events. Registration in CJ is not required for these recipients.",
      required: "Optional",
      expandable: false,
    }
  ]}
/>

***

## Processing Results and Status

After CJ receives and processes your feed file, review import results from the Feeds page.

<Image align="center" border={true} width="100%" src="https://files.readme.io/placeholder-feeds-status-page.png" className="border" />

### Feed Status

| Status         | Meaning                                                                                                     |
| -------------- | ----------------------------------------------------------------------------------------------------------- |
| **Processing** | CJ has received the file and is importing products. Large feeds may take several hours.                     |
| **Complete**   | The feed was processed successfully. Review the results summary for accepted and rejected counts.           |
| **Error**      | The feed could not be processed. Common causes: malformed file, invalid encoding, or unreachable fetch URL. |
| **Pending**    | The feed is queued and waiting to be processed.                                                             |

### Processing Results Summary

After a successful import, the results summary shows:

* **Products Accepted** — Products that passed validation and are now active in your catalog.
* **Products Rejected** — Products that failed validation and were not imported. Each rejection includes a reason code.
* **Last Updated** — Timestamp of the most recent successful import.

### Common Rejection Reasons

<ExpandableParamTable
  params={[
    {
      name: "Missing or empty `id`",
      description: "Every product must have a non-empty, unique ID.",
      required: "Fix Required",
      expandable: true,
      details: {
        type: "Validation Rule",
        note: "Check for blank values and for special characters outside the allowed set: - . # _ /. Duplicate IDs within the same feed file are also removed."
      }
    },
    {
      name: "Missing `title`",
      description: "All products must include a title.",
      required: "Fix Required",
      expandable: false,
    },
    {
      name: "Invalid `price`",
      description: "Price must be a valid number. Currency symbols and comma-separated thousands are not accepted.",
      required: "Fix Required",
      expandable: true,
      details: {
        type: "Validation Rule",
        examples: [
          { value: "15.00 ✅" },
          { value: "$15.00 ❌" },
          { value: "1,500 ❌ (read as 1.50)" }
        ],
        note: "Remove currency symbols. Use a period as the decimal separator. Do not use commas."
      }
    },
    {
      name: "Duplicate `id`",
      description: "Each product ID must be unique within a single feed file.",
      required: "Fix Required",
      expandable: true,
      details: {
        type: "Validation Rule",
        note: "Deduplicate before uploading. If the same ID appears more than once, only one instance will be kept — which one is not guaranteed."
      }
    },
    {
      name: "Invalid certification fields",
      description: "If the `certification` field is included, both the mandatory sub-attribute and at least one conditionally required sub-attribute must be present.",
      required: "Fix Required",
      expandable: false,
    }
  ]}
/>

### Managing Your Feed

From the Feeds page you can take the following actions on any registered feed.

| Action                  | Description                                                                                                                                                                                 |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Edit**                | Update editable parameters: currency, delivery schedule, fetch URL, archive URL, private feed toggle.                                                                                       |
| **Delete**              | Removes all products from search results and archives the feed. Publishers retaining old links are redirected to the Archive URL. Full removal from search results may take up to 24 hours. |
| **View Performance**    | Opens a performance report for the feed's link ID — track clicks and conversions attributed to specific product feeds.                                                                      |
| **Reset SFTP Password** | Generates new CJ SFTP credentials for all SFTP subscriptions on your account.                                                                                                               |

<div
  style={{
    background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)",
    borderLeft: "3px solid #047857", borderRadius: "6px",
    padding: "14px 16px", margin: "24px 0 8px",
    display: "flex", gap: "12px", alignItems: "flex-start"
  }}
>
  <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>🎉</span>

  <div>
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      Feed Live
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
      Once your feed shows a <strong>Complete</strong> status and products are accepted, your catalog is discoverable by publishers. Use the <strong>View Performance</strong> report to monitor publisher engagement and measure feed-driven conversions.
    </p>
  </div>
</div>
