---
title: Test Product Feed Page
deprecated: false
hidden: true
icon: far fa-box
metadata:
  robots: index
---
<br />

# Product Feeds

Product feeds let you import your product catalog into CJ so publishers can discover, promote, and link to your products. CJ accepts the **Shopping (Google Format)** feed for retail advertisers — ideal for physical products with unique SKUs such as apparel, electronics, housewares, cosmetics, and software.

If you already submit a product feed to Google Merchant Center, you can use the same feed in CJ with minor modifications.

***

## How to Format a Feed File (Google Shopping)

Your feed must be a **plain text (TSV) or XML file** containing only the column names listed below. Column order does not matter, but column names must match exactly. Unlike older CJ feed versions, the Shopping feed does not include a separate header block with account information.

<Callout icon="📸" theme="default">
  ### **[Screenshot recommended]**: Show a sample TSV file open in a text editor alongside the same data in an XML structure — helps developers visualize both formats side by side.
</Callout>

### Required Fields

| Field         | Description                                                                                                                                                                                                                                                         |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`          | A unique identifier for each product (SKU recommended). Must be alphanumeric; special characters allowed: `- . # _ /`. Products with duplicate IDs within a single feed will be removed on import.                                                                  |
| `title`       | Your product's name. Be specific — include variation details (e.g., `Men's Shirt - Blue - Medium`).                                                                                                                                                                 |
| `description` | A detailed description of the product's features, specs, and qualities.                                                                                                                                                                                             |
| `link`        | The product's landing page URL.                                                                                                                                                                                                                                     |
| `image_link`  | URL to a product image. The image must accurately depict the product variant being listed.                                                                                                                                                                          |
| `price`       | The product's price. You may pass the amount alone (`15.00`) and the feed-level currency applies, or include the currency code (`15.00 USD`). Prices are truncated to 2 decimal places. Do not use commas as thousands separators — `1,500` will be read as `1.50`. |

> ⚠️ Products missing any required field will be **rejected** on import.

### Key Optional Fields

| Field                       | Description                                                                                                                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sale_price`                | A discounted price for the product. Same currency rules as `price`.                                                                                                                             |
| `sale_price_effective_date` | The date range during which the sale price is valid.                                                                                                                                            |
| `availability`              | Stock status. Accepted values: `in stock`, `out of stock`, `preorder`.                                                                                                                          |
| `condition`                 | Product condition: `new`, `used`, or `refurbished`.                                                                                                                                             |
| `brand`                     | The product's brand name.                                                                                                                                                                       |
| `gtin`                      | Global Trade Item Number (barcode).                                                                                                                                                             |
| `mpn`                       | Manufacturer Part Number.                                                                                                                                                                       |
| `google_product_category`   | Google's product taxonomy category. Use standardized values for better publisher matching.                                                                                                      |
| `product_type`              | Your own category taxonomy for the product.                                                                                                                                                     |
| `shipping`                  | Shipping details with sub-attributes: `country` (required), `region`, `service`, `price`, and min/max handling and transit times. Use two-letter country codes and three-letter currency codes. |

<Callout icon="💡" theme="default">
  ### **Tip**: Although optional fields are not required for a feed to process, they significantly improve publisher adoption and match quality. Fields like `brand`, `gtin`, and `google_product_category` also enable item-level commissioning.
</Callout>

### Currency Behavior

You can set a default currency at the feed level and override it for individual products. However, all price-related fields for a single product (`price`, `sale_price`, `shipping price`, `tax`) must use the **same currency**. Mixed currencies within a single product record are not supported.

### ID and SKU Matching

If your CJ integration passes SKUs in transaction data (item-based pixel or batch), the `id` field in your feed **must exactly match** the SKU passed in your pixel — including case. `ABC123` and `abc123` are treated as different values.

***

## How to Upload the Feed File

Before uploading, register your feed in the CJ Account Manager: **Campaigns > AD ASSETS > Product Feeds > Register Feed**. All fields in the registration form are required except non-registered user emails. Some fields cannot be edited after the feed is created.

<Callout icon="📸" theme="default">
  ### **[Screenshot recommended]**: The Register Feed form with all fields visible and annotated.
</Callout>

### Delivery Methods

CJ supports four methods for delivering your feed file. Choose the method that best fits your infrastructure.

***

#### HTTP / HTTPS Fetch

CJ fetches your feed file from a URL you provide.

* Enter your feed file URL in the **Fetch URL** field during registration.
* CJ pulls the file on your configured schedule.
* The URL must be publicly accessible or secured with Basic Auth credentials you provide.

**Best for**: Advertisers who host their feed on a web server or CDN and prefer CJ to pull on a schedule.

<Callout icon="📸" theme="default">
  ### **[Screenshot recommended]**: The Fetch URL field in the feed registration form.
</Callout>

***

#### CJ SFTP

Upload your feed file to CJ's managed SFTP server.

* CJ provides SFTP credentials (host, username, password) after feed registration.
* Credentials are emailed to all registered users on your SFTP subscriptions.
* To reset your SFTP password, click **Reset Password** on the Feeds page.

> ⚠️ **Important**: Resetting your SFTP password resets credentials for **all** subscriptions using SFTP — not just product feeds. Review all subscriptions under **Account > ADMIN > Subscriptions** before resetting. Passwords cannot be retrieved by CJ; if lost, you must request a new one.

**Best for**: Advertisers who want CJ to manage the server infrastructure.

***

#### Manual Upload

Upload a feed file directly through the CJ Account Manager interface.

* Navigate to **Campaigns > AD ASSETS > Product Feeds** and select your feed.
* Use the **Upload** option to submit a file from your local machine.
* Suitable for one-time imports or testing purposes.

**Best for**: Initial setup, testing, or low-frequency updates.

<Callout icon="📸" theme="default">
  ### **[Screenshot recommended]**: The manual upload button on the feed detail page.
</Callout>

***

#### Client SFTP

CJ delivers or fetches the feed from your own SFTP server.

* Provide your SFTP server credentials during feed registration.
* CJ connects to your server on the configured delivery schedule.
* Your server must allow inbound connections from CJ's IP range.

**Best for**: Advertisers with existing SFTP infrastructure who want to control the server environment.

***

## Feed Parameters

The following parameters are set at the **feed registration level** and apply to the entire feed. Some cannot be changed after the feed is created.

| Parameter                      | Editable After Creation | Description                                                                                 |
| ------------------------------ | ----------------------- | ------------------------------------------------------------------------------------------- |
| **Feed Name**                  | No                      | A label to identify this feed in the CJ Account Manager.                                    |
| **Feed Format**                | No                      | The feed specification. Select **Shopping (Google Format)** for retail products.            |
| **Currency**                   | Yes                     | The default currency for all product prices in this feed (ISO 4217 code, e.g., `USD`).      |
| **Delivery Method**            | No                      | How the feed file is delivered to CJ (HTTP, CJ SFTP, Manual, Client SFTP).                  |
| **Fetch URL**                  | Yes                     | The URL CJ fetches your file from (HTTP/HTTPS delivery only).                               |
| **Delivery Schedule**          | Yes                     | How often CJ processes your feed (e.g., daily, on update).                                  |
| **Archive URL**                | Yes                     | A fallback landing page URL used if the feed is deleted and publishers still use its links. |
| **Private Feed**               | Yes                     | When enabled, the feed is not discoverable through publisher-facing product search.         |
| **Non-Registered User Emails** | Yes                     | Optional email addresses to notify on feed events (registration is not required).           |

<Callout icon="💡" theme="default">
  ### **Tip**: Plan your delivery method and feed format carefully before registering — these fields lock after creation.
</Callout>

***

## Processing Results and Status

After CJ receives and processes your feed file, you can review import results from the Feeds page in your account.

<Callout icon="📸" theme="default">
  ### **[Screenshot recommended]**: The Feeds page showing the status column, last processed timestamp, and the processing results summary panel.
</Callout>

### Feed Status Indicators

| Status         | Meaning                                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Processing** | CJ has received the file and is currently importing products. Large feeds may take up to several hours.          |
| **Complete**   | The feed was processed successfully. Review the results summary for accepted and rejected product counts.        |
| **Error**      | The feed file could not be processed. Common causes: malformed file, invalid encoding, or unreachable fetch URL. |
| **Pending**    | The feed is queued for processing.                                                                               |

### Processing Results Summary

After a successful import, the results summary shows:

* **Products Accepted**: Number of products that passed validation and are now active in your catalog.
* **Products Rejected**: Number of products that failed validation and were not imported. Each rejection includes a reason code.
* **Last Updated**: Timestamp of the most recent successful import.

### Common Rejection Reasons

| Reason                       | Fix                                                                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| No valid `id`                | Add a unique, non-empty SKU. Check for special characters outside the allowed set (`- . # _ /`).                                                  |
| No `title`                   | All products must have a title.                                                                                                                   |
| No valid `price`             | Ensure price is a valid number. Remove currency symbols (`$`, `€`). Do not use commas as thousands separators.                                    |
| Duplicate `id`               | Each product `id` must be unique within a single feed. Duplicates are removed.                                                                    |
| Invalid certification fields | If the `certification` field is present, both the mandatory sub-attribute and at least one conditionally required sub-attribute must be included. |

### Managing Your Feed

From the Feeds page, you can:

* **Edit**: Update editable feed parameters (currency, schedule, fetch URL, archive URL).
* **Delete**: Removes all products from the feed from search results and archives the feed. Publishers retaining old links will be redirected to the archive URL. Full removal from search results may take up to 24 hours.
* **View Performance**: Opens a performance report for the feed's link ID.
* **Reset SFTP Password**: Generates new CJ SFTP credentials for all SFTP subscriptions.

<Callout icon="💡" theme="default">
  ### **Tip**: Use the **View Performance** report to track clicks and conversions attributed to specific product feeds — useful for measuring publisher engagement with your catalog.
</Callout>
