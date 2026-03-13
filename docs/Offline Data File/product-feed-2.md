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

# Overview

<SectionWhite anchor="overview">Product feeds are essential data files that contain information about your products, enabling CJ's affiliate partners to promote your inventory effectively. This guide walks you through creating, submitting, and managing product feeds in the CJ platform.</SectionWhite>

## What You'll Accomplish

<SectionWhite anchor="what">
  After completing this guide, you will:

  * Build a compliant product feed file in the correct format for your vertical
  * Upload your feed to CJ using SFTP or another supported transfer method
  * Configure automated feed subscriptions with the correct permanent settings
  * Set up Item-Level Commissioning to drive publisher performance
  * Diagnose and resolve common feed errors
</SectionWhite>

# Prerequisites

<SectionWhite anchor="prerequisites">
  <FeatureGrid>
    <FeatureWhite icon="✅" title="CJ Account Manager Access" description="Administrator login to your CJ account" />

    <FeatureWhite icon="✅" title="Product Catalog Data" description="Your product data ready for export" />

    <FeatureWhite icon="✅" title="Vertical Identified" description="Know whether you're a retail or travel advertiser" />

    <FeatureWhite icon="✅" title="SFTP Client" description="Required for the file transfer method covered in this guide" />
  </FeatureGrid>
</SectionWhite>

<br />

# File Transfer Methods

<SectionWhite anchor="transfer-methods">
  CJ supports multiple secure methods for uploading your product feeds. You can review all available options in the Product Feeds Overview section of Account Manager. This guide covers setup using **SFTP**, the most common method.

  <b>Using SFTP</b>

  * Select CJ SFTP as your delivery method during feed registration
  * Receive SFTP credentials via email after your first setup
  * Upload feed files to the root directory (`/`)
  * Maintain a consistent file name across all uploads
</SectionWhite>

<SectionWhite anchor="automation">
  ### Automation and Import Frequency

  To keep your product data accurate for publishers, follow these practices:

  * <b>Automate your process.</b> Generate and upload your feed automatically to avoid delays and errors from manual uploads.
  * <b>Match frequency to catalog change rate.</b> If prices or inventory update multiple times per day, schedule imports accordingly.
  * <b>Use the Product API for real-time changes.</b> For individual product updates such as flash sales or low-stock alerts, the API is more efficient than re-uploading a full feed.

  > 📘 **Note**
  >
  > [Product Feed Documentation](https://developers.cj.com/docs/data-imports/product-feeds)
</SectionWhite>

> ❗️ **Important: Impact on Publisher Campaigns**
>
> Keeping your feed data accurate is critical for your partners, especially Comparison Shopping Services (CSS) and other paid search publishers. These partners' advertising platforms (like Google Shopping) automatically check that the price and availability in your feed match the data on your landing page.
>
> If there are frequent mismatches, a publisher's product ads can be disapproved and their campaigns suspended, which directly harms your program's performance and damages partner relationships.

> 👍 **Tip: For Real-Time Updates, Use the API**
>
> While scheduled file imports are excellent for batch updates, the Product API is the recommended solution for real-time inventory or price changes. If you need to update individual products instantly (e.g., for flash sales or low-stock alerts), using the API is far more efficient than uploading a full feed file for minor changes.
>
> [Product Feed Documentation](https://developers.cj.com/docs/data-imports/product-feeds)

<br />

# Building Your Product Feed File

<SectionWhite anchor="starting-point">
  ### Choose Your Starting Point

  <FeatureGrid>
    <FeatureWhite icon="🛒" title="Option 1: Use an Existing Google Shopping Feed" description="CJ natively supports Google Shopping feed format. If you already have one, you can use it directly." />

    <FeatureWhite icon="🔄" title="Option 2: Convert an Existing Feed" description="Convert feeds from platforms like Shopify to Google Shopping format using available conversion tools." />

    <FeatureWhite icon="🔧" title="Option 3: Build from Scratch" description="Create a new feed using CJ's required field specifications and example templates from the CJ Developer Portal." />
  </FeatureGrid>
</SectionWhite>

<SectionWhite anchor="feed-format">
  ### Select the Correct Feed Format

  Choose the format that matches your product vertical:

  | Vertical             | Feed Type                   | Includes                                                   |
  | -------------------- | --------------------------- | ---------------------------------------------------------- |
  | Retail               | Shopping Feed               | Standard e-commerce, physical/digital goods, subscriptions |
  | Travel & Hospitality | Travel and Experiences Feed | Hotels, tours, transportation, event tickets               |

  ***

  > 📘 **Best Practice**
  >
  > Download example files from the CJ Developer Portal to understand the exact format requirements before building your feed.
</SectionWhite>

<br />

# Required, Recommended, and Category-Specific Fields

<SectionWhite anchor="required-fields">
  ### Level 1: Fields Required for a Successful Import

  These fields are the minimum required for a product to be accepted by the CJ system. If any are missing or invalid, the product will be rejected.

  | Field               | Notes                                                                                             |
  | ------------------- | ------------------------------------------------------------------------------------------------- |
  | `id`                | Unique product identifier                                                                         |
  | `price`             | Current product price                                                                             |
  | `link`              | URL to the product page                                                                           |
  | `title`             | Product name                                                                                      |
  | `description`       | Product description                                                                               |
  | `availability`      | Current stock status                                                                              |
  | `condition`         | New, used, or refurbished                                                                         |
  | `identifier_exists` | Set to `no` or `false` if the product lacks both a brand and a `gtin` or `mpn`. Default is `yes`. |
</SectionWhite>

<SectionWhite anchor="recommended-fields">
  ### Level 2: Fields Recommended for Effective Promotion

  While optional for import, these fields are critical for publishers to discover, categorize, and promote your products. Feeds missing these fields are significantly less valuable to partners.

  * `item_group_id` - Groups product variants (e.g., the same shirt in different sizes and colors).
  * `google_product_category` - Uses Google's standardized taxonomy. You can provide either the category ID or the full category path. CJ provides both the ID and name to publishers.
  * `product_type` - Your internal store category (e.g., `Home > Kitchen > Cookware`).
* `gtin` - The product's Global Trade Item Number (EAN in Europe, UPC in the US, ISBN for books). Include whenever it exists.

      > ❗️ **Important: GTIN and CSS Partners**
      >
      > Providing an accurate `gtin` is critical for Comparison Shopping Service (CSS) partners. They rely on this universal identifier to match your products across their platforms. Omitting it can significantly limit their ability to promote your items.
      > `brand`
      > The manufacturer or brand name.
      > `sale_price`
      > The discounted price. When a product is on sale, `sale_price` must hold the new lower price and `price` must hold the original price.
      > 📘 **Best Practice: Sale Pricing**
      >
      > Always provide both `price` and `sale_price` for sale items. If you only update the `price` field, publishers have no way of knowing the item is discounted. Correctly using both fields allows partners to display promotions like "$100 → $75", which is critical for deal-focused placements.
</SectionWhite>

<SectionWhite anchor="category-fields">
  ### Key Fields by Product Category

  Certain fields carry extra weight for specific verticals.
  **Furniture**

  | Field                                     | Notes                                                                                                                                 |
  | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
  | `color`                                   | Product color                                                                                                                         |
  | `size`                                    | Represents dimensions. Use slashes to separate values, e.g. `<g:size>15/50/190</g:size>` for 15×50×190 cm                             |
  | `material`	Material composition           |                                                                                                                                       |
  | `min_handling_time` / `max_handling_time` | Required if items are not shipped immediately. Critical for furniture where availability may be weeks out despite showing "in stock". |

  ***

  | Fashion       | Field	Notes                         |
  | ------------- | ----------------------------------- |
  | `gender`      | Target gender                       |
  | `color`       | Product color                       |
  | `material`    | Fabric or material                  |
  | `size`        | Product size                        |
  | `size_system` | Sizing standard used (e.g., US, EU) |
  | `size_type`   | Regular, petite, plus, etc.         |
  | `age_group`   | Target age group                    |
</SectionWhite>

<SectionWhite anchor="nice-to-have-fields">
  ### Additional "Nice-to-Have" Fields

  These fields are not required but can meaningfully improve product listings and publisher performance.

  * `pattern` — Useful for apparel, furniture, and patterned items
  * `additional_image_link` — Provide multiple product images from different angles
  * `shipping_weight` — Important for large/heavy items where weight affects shipping cost
  * `shipping_length`, `shipping_width`, `shipping_height` — Clarifies whether furniture ships assembled or flat-packed
  * `sale_price_effective_date` — Specifies the date range during which a `sale_price` applies
  * `mpn` — Manufacturer Part Number
  * `availability_date` — Required when `availability` is set to `preorder`
</SectionWhite>

<br />

# Setting Up Feed Subscriptions

> ❗️ **Warning: Some Feed Settings Are Permanent**
>
> Several settings cannot be changed after you save a feed subscription for the first time. If you make a mistake in any of these fields, you must delete the feed and create a new one — a highly disruptive action for live programs with active publishers.
>
> Double-check these fields before saving:
>
> * Product Feed Name
> * Product Search Results and API
> * Format (Shopping vs. Travel)
> * Target Country
> * Currency
> * Content Language

<SectionWhite anchor="step1">
  ### Step 1: Register Your Product Feed

  * Log into CJ Account Manager
  * Navigate to Campaigns → Product Feeds
  * Click <b>Register Product Feed</b>
</SectionWhite>

<SectionWhite anchor="step2">
  ### Step 2: Configure Feed Details

  | Field                                        | Guidance                                                           |
  | -------------------------------------------- | ------------------------------------------------------------------ |
  | Product Feed Name                            | Use a descriptive naming convention, e.g. `BrandNameCZ_google_all` |
  | Email(s) for Notifications                   | Address for import status updates                                  |
  | Send Notifications When Imports Not Received | Recommended: After 1 day for new setups                            |
  | Archive URL                                  | Your website URL                                                   |
</SectionWhite>

<SectionWhite anchor="step3">
  ### Step 3: Set Search and Export Options

  | Setting                                    | Description                                                                                     |
  | ------------------------------------------ | ----------------------------------------------------------------------------------------------- |
  | Product Search Results                     | Enables affiliate discovery of your products manually in the CJ UI and via the Product Feed API |
  | Publisher Group with Access to Feed Export | Configures which publisher groups can export your full feed contents                            |
</SectionWhite>

<SectionWhite anchor="step4">
  ### Step 4: Configure File Transfer Settings

  1. Select SFTP as your delivery method
  2. Enter your file name, including the correct extension (`.csv`, `.txt`, `.xml`, etc.)

  > 📘 **Tip: Use Compression for Large Files**
  >
  > For large feeds, compress your file to reduce size and improve upload times. CJ SFTP supports `.zip` and `.gz` formats. When registering your filename, include the compression extension. For example: `example.xml.zip`.
</SectionWhite>

<SectionWhite anchor="step5">
  ### Step 5: Define Feed Content Parameters

  | Field                                     | Options / Notes                                                                                    |
  | ----------------------------------------- | -------------------------------------------------------------------------------------------------- |
  | Format                                    | Shopping Feed (retail) or Travel and Experiences Feed (travel)                                     |
  | Field to Use for Item Level Commissioning | Select the feed field used for commissioning; see the Item-Level Commissioning section for details |
  | Target Country                            | Geographic market focus                                                                            |
  | Currency                                  | USD, EUR, GBP, etc.                                                                                |
  | Content Language                          | Language for the product feed                                                                      |
  | Data Format                               | CSV, XML, or tab-delimited                                                                         |
  | Do you use quoted fields?                 | Yes or No — applicable to CSV, TAB, and Pipe delimited formats only                                |
  | Price Field Currency Format               | Specify your digit separator format                                                                |
</SectionWhite>

<SectionWhite anchor="step6">
  ### Step 6: Receive Access Credentials

  <b>First-Time Setup:</b>
  SFTP credentials are emailed to the specified recipients after your first setup. These credentials apply to all future feed subscriptions — store them securely for use in automated processes.

  <b>Additional Subscriptions:</b>
  Reuse your existing credentials. If needed, reset your SFTP password at any time by navigating to Account → Subscriptions and clicking Reset SFTP Password in the top right corner. Note that a password reset affects all feed subscriptions.
</SectionWhite>

<br />

# Understanding Import Results and Errors

<SectionWhite anchor="notifications">
  ### Import Notification Emails

  After each upload, you will receive two emails:

  | Email         | When Sent                                    | Contents                                             |
  | ------------- | -------------------------------------------- | ---------------------------------------------------- |
  | Receipt Email | Immediately after upload                     | Confirms file was received; includes basic file info |
  | Results Email | After processing (typically within 24 hours) | Import statistics, error reports, processing status  |

  ***

  > ⚠️ **Troubleshooting**
  >
  > No receipt email within 24 hours usually indicates a transfer problem. Check file naming and upload method.
</SectionWhite>

<SectionWhite anchor="results-report">
  ### Import Results Report Structure

  <b>Success Metrics:</b>

  * Total products processed
  * Successfully imported items
  * Updated existing products
  * New products added

  ***

  <b>Error Summary:</b>

  * Critical errors preventing import
  * Warnings about data quality
  * Field-specific issues
  * Validation failures
  * Detailed Error Breakdown:
  * Line numbers with issues
  * Specific field problems
  * Recommended corrections
  * Impact on product visibility
</SectionWhite>

<br />

# Troubleshooting Common Issues

<SectionWhite anchor="transfer-problems">
  ### File Transfer Problems

  **Symptom:** File sent but not received
  Diagnostic Steps:

  * Verify file name — Must exactly match the registered name, including the file extension
  * Check notification email — Confirm the address in your subscription settings is correct
  * Confirm SFTP directory — File must be uploaded to the root directory (`/`)
  * Compare upload timing — Check your upload date against the last recorded import date
  * Verify transfer method — Confirm the method selected during registration matches how you're actually uploading

  ***

  **Resolution Actions:**

  * Correct any file naming inconsistencies
  * Update the notification email in subscription settings
  * Verify your SFTP connection and directory path
  * Contact CJ support if discrepancies persist
</SectionWhite>

<SectionWhite anchor="feed-errors">
  ### Feed Processing Errors

  **Missing Required Field Error**
  *Cause: Required fields are empty or incorrectly formatted.*
  Solution:

  * Review CJ's required field list
  * Validate data completeness in your source system
  * Check field mapping in your feed generation process
  * Test using a minimal required-fields template

  ***

  "Expected X but got Y fields" Error
  *Cause: Column count mismatch in CSV format.*

  **Common causes:**

  * Missing or extra commas in data
  * Incorrect use of quoted fields
  * Header row mismatch with data rows
    **Solution:**
  * Verify CSV formatting consistency
  * Check quoted field usage
  * Validate header row structure
  * Test with a small sample file

  ***

  \*\* \`identifier\_exists \*\* **Validation Errors**

  | Product Type                  | Valid Combinations                                      |
  | ----------------------------- | ------------------------------------------------------- |
  | New products                  | `brand` + `gtin` + `identifier_exists = yes` (or blank) |
  | New products                  | `brand` + `mpn` + `identifier_exists = yes` (or blank)  |
  | New products (no identifiers) | `brand` + `identifier_exists = no`                      |
  | Used / Refurbished            | `identifier_exists = no` (required)                     |

  **Resolution:**

  * Review product condition settings
  * Verify brand information accuracy
  * Check GTIN/MPN data quality
  * Update `identifier_exists` values accordingly

  ***

  **XML "Head of Empty List" Error**
  *Cause: Incorrect XML header structure.*
  **Correct format:**

  ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <feed>
      <item>
  ```

  **Solution:**

  * Validate XML header syntax
  * Ensure proper `<feed>` and `<item>` element structure
  * Check the encoding specification
  * Test XML validation before upload

  ***

  **Missing Results Email**

  1. Wait the full 24 hours for processing to complete
  2. Check spam/junk folders
  3. Verify the email address in subscription settings
  4. Contact CJ support with your receipt email and feed file
</SectionWhite>

# Best Practices and Feed Optimization

<SectionWhite anchor="feed-quality">
  ### Feed Quality Guidelines

  **Data Accuracy:**

  * Maintain current pricing and availability at all times
  * Use high-quality, descriptive product content
  * Validate all product URLs and links regularly
  * Ensure product categorization is accurate

  **Update Frequency:**

  * Daily updates recommended for dynamic inventory
  * Weekly minimum for stable catalogs
  * Real-time API updates for flash sales and promotions
  * Consistent scheduling for automated feed uploads

  **Performance:**

  * Keep file sizes under 1GB where possible
  * Use CSV format for large feeds
  * Monitor import processing times
</SectionWhite>

<br />

# Using Product Lists for Item-Level Commissioning

<SectionWhite anchor="ilc-overview">
  Item-Level Commissioning lets you assign different commission rates to specific groups of products. By creating **Product Lists**, you can incentivize publishers to promote high-margin items, private label brands, or strategic product categories.

  **How It Works** :
  The feature maps products from your feed to Product Lists you create in Account Manager. You then assign commission rates to those lists in your program terms. When a conversion occurs, the system checks whether the purchased product belongs to a commissioned list and applies the appropriate rate.
</SectionWhite>

<SectionWhite anchor="ilc-setup">
  ### Step-by-Step Setup

  **Step 1:** Define Your Commissioning Categories
  Decide which product groups should have unique commission rates. Common strategies include grouping by specific brands, product types (e.g., "Footwear"), or high-margin categories.

  **Step 2:** Populate Your Product Feed
  Choose one supported field (see Best Practices below) and populate it with your category names from Step 1. For example, for all products of a private brand "Evergreen," add the value `Evergreen` to the `custom_label_0` field for each of those products.

  **Step 3:** Create Product Lists in CJ Account Manager
  Navigate to Products → Product Lists and create lists whose names exactly match the values in your feed (e.g., a list named `Evergreen`).

  > 📘 **Note**
  >
  > Steps 2 and 3 can be completed in any order, as long as the names match before the feed is processed.
  > Step 4: Assign Commissions in Program Terms
  > Add your Product Lists to your program terms and assign the desired commission rate to each one.
  > Step 5: Configure Your Feed Subscription
  > During feed subscription setup, select your chosen field from the "Field to Use for Item Level Commissioning" dropdown.
  > Step 6: Verify the Import
  > After your next feed import, the system assigns the correct product IDs to their Product Lists automatically. From that point, transactions for those products trigger the associated commission rate.
</SectionWhite>

<SectionWhite anchor="ilc-best-practices">
  ### Best Practices for Item-Level Commissioning

  **Choosing the Right Field**
  The field you use to define commissioning categories is a one-time, subscription-level choice — all category values must live in a single field.

  > ❗️ **Important: The`brand` Field Workaround for Google Shopping Feeds**
  >
  > The standard `brand` field is not supported for Item-Level Commissioning in Google Shopping feeds. To commission by brand, copy brand names into a supported field such as `custom_label_0`.
  > \| Feed Type	| Supported Fields |
  > \|---------------|------------------|
  > \| Shopping (Google Format) |	`google_product_category`, `product_type`, `custom_label_0–4` (recommended) |
  > \| Travel and Experiences |	`brand`, `brand_id`, `category_name`, `city`, `country`, `province_state`, `travel_type`, `custom_identifier_1–2`, `custom_label_0–4` |

  ***

  **Future-Proof Your Feed**
  Even if you only plan to commission a few categories today, populate your chosen commissioning field for all products. If you later add new categories, the data will already be in place — you'll only need to create the Product List and update program terms, with no changes to your feed generation.

  > 📘 **Note**
  >
  > If a value in your feed has no matching Product List, the system generates a non-critical warning during import. Products are still processed successfully.

  ***

  **Naming Your Product Lists**

  * Use clear, human-readable names (e.g., `High_Margin_Products`, `Private_Brand_Apparel`)
  * Avoid using numbers-only names (e.g., `9`) — publishers may confuse this with a commission percentage

  ***

  **Maintain Field Consistency**
  Your feed subscription can only use a single field for all commissioning values. All category labels must be placed within that one chosen column across your entire feed.
</SectionWhite>
