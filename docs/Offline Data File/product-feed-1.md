---
title: Product Feed
deprecated: false
hidden: true
icon: far fa-box
metadata:
  robots: index
---
<br />

# Overview

<SectionWhite anchor="overview">Product feeds are essential data files that contain information about your products, enabling CJ's affiliate partners to promote your inventory effectively. This guide walks you through creating, submitting, and managing product feeds in the CJ platform.</SectionWhite>

<SectionWhite anchor="what">
  ## What You'll Accomplish:

  After completing this guide, you will:
  Build a compliant product feed file in the correct format for your vertical
  Upload your feed to CJ using SFTP or another supported transfer method
  Configure automated feed subscriptions with the correct permanent settings
  Set up Item-Level Commissioning to drive publisher performance
  Diagnose and resolve common feed errors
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
  Using SFTP
  Select CJ SFTP as your delivery method during feed registration
  Receive SFTP credentials via email after your first setup
  Upload feed files to the root directory (`/`)
  Maintain a consistent file name across all uploads
</SectionWhite>

<SectionWhite anchor="automation">
  ### Automation and Import Frequency

  To keep your product data accurate for publishers, follow these practices:
  Automate your process. Generate and upload your feed automatically to avoid delays and errors from manual uploads.
  Match frequency to catalog change rate. If prices or inventory update multiple times per day, schedule imports accordingly.
  Use the Product API for real-time changes. For individual product updates such as flash sales or low-stock alerts, the API is more efficient than re-uploading a full feed.

  > 📘 **Note**
  >
  > \[Link to the Product API documentation here]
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
> _[Link to the Product API documentation here]_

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
  Vertical	Feed Type	Includes
  Retail	Shopping Feed	Standard e-commerce, physical/digital goods, subscriptions
  Travel & Hospitality	Travel and Experiences Feed	Hotels, tours, transportation, event tickets

  > 📘 **Best Practice**
  >
  > Download example files from the CJ Developer Portal to understand the exact format requirements before building your feed.
</SectionWhite>

<br />

# Required, Recommended, and Category-Specific Fields

<SectionWhite anchor="required-fields">
  ### Level 1: Fields Required for a Successful Import

  These fields are the minimum required for a product to be accepted by the CJ system. If any are missing or invalid, the product will be rejected.
  Field	Notes
  `id`	Unique product identifier
  `price`	Current product price
  `link`	URL to the product page
  `title`	Product name
  `description`	Product description
  `availability`	Current stock status
  `condition`	New, used, or refurbished
  `identifier_exists`	Set to `no` or `false` if the product lacks both a brand and a `gtin` or `mpn`. Default is `yes`.
</SectionWhite>

<SectionWhite anchor="recommended-fields">
  ### Level 2: Fields Recommended for Effective Promotion

  While optional for import, these fields are critical for publishers to discover, categorize, and promote your products. Feeds missing these fields are significantly less valuable to partners.
  `item_group_id`
  Groups product variants (e.g., the same shirt in different sizes and colors).
  `google_product_category`
  Uses Google's standardized taxonomy. You can provide either the category ID or the full category path. CJ provides both the ID and name to publishers.
  `product_type`
  Your internal store category (e.g., `Home > Kitchen > Cookware`).
  `gtin`
  The product's Global Trade Item Number (EAN in Europe, UPC in the US, ISBN for books). Include whenever it exists.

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
  > `image_link`
  > Direct URL to the main product image.
  > `shipping`
  > Cost of shipping.
</SectionWhite>

<SectionWhite anchor="category-fields">
  ### Key Fields by Product Category

  Certain fields carry extra weight for specific verticals.
  Furniture
  Field	Notes
  `color`	Product color
  `size`	Represents dimensions. Use slashes to separate values, e.g. `<g:size>15/50/190</g:size>` for 15×50×190 cm
  `material`	Material composition
  `min_handling_time` / `max_handling_time`	Required if items are not shipped immediately. Critical for furniture where availability may be weeks out despite showing "in stock".
  Fashion
  Field	Notes
  `gender`	Target gender
  `color`	Product color
  `material`	Fabric or material
  `size`	Product size
  `size_system`	Sizing standard used (e.g., US, EU)
  `size_type`	Regular, petite, plus, etc.
  `age_group`	Target age group
</SectionWhite>

<SectionWhite anchor="nice-to-have-fields">
  ### Additional "Nice-to-Have" Fields

  These fields are not required but can meaningfully improve product listings and publisher performance.
  `pattern` — Useful for apparel, furniture, and patterned items
  `additional_image_link` — Provide multiple product images from different angles
  `shipping_weight` — Important for large/heavy items where weight affects shipping cost
  `shipping_length`, `shipping_width`, `shipping_height` — Clarifies whether furniture ships assembled or flat-packed
  `sale_price_effective_date` — Specifies the date range during which a `sale_price` applies
  `mpn` — Manufacturer Part Number
  `availability_date` — Required when `availability` is set to `preorder`
</SectionWhite>

## Setting Up Feed Subscriptions

> ❗️ **Warning: Some Feed Settings Are Permanent**
>
> Before you begin, please be aware that several settings for your feed subscription are permanent and cannot be changed after you save it for the first time.
>
> Please double-check the following fields for accuracy before saving:
>
> * Product Feed Name
> * Product Search Results and API
> * Format (e.g., Shopping vs. Travel)
> * Target Country
> * Currency
> * Content Language
>
> If you make a mistake in any of these permanent fields, the only solution is to delete the entire feed subscription and create a new one.
>
> For a live program with active publishers, this is a highly disruptive action. Publishers who have already integrated your old feed will need to manually update their tools to use the new feed, which can lead to a temporary loss of promotion and sales. For example, if you initially disable the 'Product Search Results and API' option, enabling it later requires creating an entirely new feed.

### Step 1: Register Your Product Feed

1. Log into CJ Account Manager
2. Navigate: **Campaigns → Product Feeds**
   [INSERT IMAGE HERE]
3. Click "Register Product Feed"
   [INSERT IMAGE HERE]

### Step 2: Configure Feed Details

**Feed Information:**

* **Product Feed Name:** Use descriptive naming (We recommend the following convention: `{Brand}{COUNTRY}_{feed-type}_{if-all-or-just-some-items}` e.g. "NotinoCZ_google_all")
* **Email(s) For Notifications – Registered Users:** Address for import status updates
* **Send Notifications When Imports Not Received:** Alert frequency recommended "After 1 day" for new setups
* **Archive URL:** Input your website URL
  [INSERT IMAGE HERE]

### Step 3: Set Search and Export Options

**Publisher Access Controls:**

* **Product Search Results and API:** Enable product discovery by affiliates both manually in CJ's UI and via the Product Feed API
* **Publisher Group with Access to Feed Export:** Configure which publisher groups should be able to export the full product feed contents.
  [INSERT IMAGE HERE]

### Step 4: Configure File Transfer Settings

**Delivery Methods:** Select SFTP
**File Name:** Input the name of your file (including the correct extension .csv, .txt, .xml, etc)

> 👍 **Tip: Use Compression for Large Files**
>
> For large product feeds, we strongly recommend compressing your file to reduce its size and improve upload times. When using the SFTP transfer method, we support files compressed in both .zip and .gz formats.
>
> When you register the filename in this step, be sure to include the compression extension. For example, if your feed file is example.xml and you compress it using zip, the filename might look like example.xml.zip.
> [INSERT IMAGE HERE]

### Step 5: Define Feed Content Parameters

* **Format:** Shopping Feed (retail products) or Travel and Experiences Feed (travel vertical)
* **Field to Use for Item Level Commissioning:** If using Item Level Commissioning, select the field you wish to use. Please see the _Using Product Lists for Commissioning_ section for details.
* **Target Country:** Geographic market focus
* **Currency:** Pricing currency (USD, EUR, GBP, etc.)
* **Content Language:** Language for the Product Feed
* **Data Format:** CSV, XML, or tab-delimited
* **Do you use quoted fields?:** select "Yes" or "No". Applicable to CSV, TAB and Pipe delimited formats only.
* **Price Field Currency Format:** What kind of digit separators you use
  [INSERT IMAGE HERE]

### Step 6: Receive Access Credentials

**First-Time Setup:**

* SFTP credentials emailed to specified recipients
* Credentials apply to all future feed subscriptions
* Store credentials securely for automated processes

**Additional Subscriptions:**

* Reuse existing credentials
* Reset available anytime (affects all subscriptions). SFTP password reset can be done by navigating to the Account > Subscriptions section of your CJ account and clicking on the "Reset SFTP Password button in the top right corner.
  [INSERT IMAGE HERE]

## Understanding Import Results and Errors

### Import Notification Emails

After each feed upload, you'll receive email notifications about the import status:

**Receipt Email:**

* Confirms file was received
* Includes basic file information
* Sent immediately after upload

**Results Email:**

* Detailed import statistics
* Error reports and warnings
* Processing completion status
* Sent after feed processing (typically within 24 hours)
  [INSERT IMAGE HERE]

> ⚠️ **Troubleshooting:** No receipt email within 24 hours usually indicates a transfer problem. Check file naming and upload method.

### Import Results Report Structure

**Success Metrics:**

* Total products processed
* Successfully imported items
* Updated existing products
* New products added

**Error Summary:**

* Critical errors preventing import
* Warnings about data quality
* Field-specific issues
* Validation failures

**Detailed Error Breakdown:**

* Line numbers with issues
* Specific field problems
* Recommended corrections
* Impact on product visibility
  [INSERT IMAGE HERE]

## Troubleshooting Common Issues

### File Transfer Problems

**Symptom:** File sent but not received

**Diagnostic Steps:**

* **Verify File Name:** Must exactly match registered name including file extension
* **Check Email Address:** Confirm notification email is correct
* **SFTP Directory:** Ensure file uploaded to root directory ("/")
* **Upload Timing:** Compare upload date with last import date
* **Method Verification:** Confirm selected transfer method matches actual upload

**Resolution Actions:**

* Correct file naming inconsistencies
* Update notification email in subscription settings
* Verify SFTP connection and directory path
* Contact CJ support if discrepancies persist

### Feed Processing Errors

#### Missing Required Field Error

**Cause:** Required fields are empty or incorrectly formatted

**Solution:**

* Review CJ's required field list [INSERT LINK HERE TO FIELD LIST]
* Validate data completeness in source system
* Check field mapping in feed generation process
* Test with minimal required fields template

#### Expected X but got Y fields Error

**Cause:** Column count mismatch in CSV format

**Common Issues:**

* Missing or extra commas in data
* Incorrect use of quoted fields
* Header row mismatch with data rows

**Solution:**

* Verify CSV formatting consistency
* Check quoted field usage
* Validate header row structure
* Test with small sample file

#### Identifier_exists Validation Errors

**New Product Requirements:**

* `brand` + `gtin` + `identifier_exists` = 'yes' (or blank)
* OR `brand` + `mpn` + `identifier_exists` = 'yes' (or blank)
* OR `brand` + `identifier_exists` = 'no'

**Used/Refurbished Product Requirements:**

* `identifier_exists` = 'no' (required)

**Resolution Process:**

* Review product condition settings
* Verify brand information accuracy
* Check GTIN/MPN data quality
* Update identifier_exists values appropriately

### XML Feed Specific Issues

#### "Head of Empty List" Error

**Cause:** Incorrect XML header structure

**Correct Format:**

```xml
<?xml version="1.0" encoding="utf-8"?>
<feed>
<item>
```

**Solution:**

* Validate XML header syntax
* Ensure proper feed and item element structure
* Check encoding specification
* Test XML validation before upload

### Missing Results Email

**Troubleshooting Steps:**

* Wait full 24 hours for processing completion
* Check spam/junk folders
* Verify email address in subscription settings
* Contact support with receipt email copy and feed file

## Best Practices and Optimization

### Feed Quality Guidelines

**Data Accuracy:**

* Maintain current pricing and availability
* Use high-quality product descriptions
* Include accurate product categorization
* Validate URLs and links regularly

**Update Frequency:**

* Daily updates recommended for dynamic inventory
* Weekly minimum for stable catalogs
* Real-time updates for flash sales and promotions
* Consistent scheduling for automated feeds

**Performance Optimization:**

* Keep file sizes manageable (under 1GB when possible)
* Use efficient data formats (CSV for large feeds)
* Implement incremental updates when available
* Monitor import processing times

## Using Product Lists for Commissioning

Item-Level Commissioning is a powerful feature that allows you to set different commission rates for specific groups of products. By creating Product Lists, you can incentivize publishers to promote items with higher margins or strategic importance, such as private label brands or specific product categories.

This guide will walk you through the setup process and provide key best practices to ensure your commissioning strategy is successful.

### How It Works: A Conceptual Overview

The feature works by mapping products from your feed to designated Product Lists that you create in your CJ Account Manager. You then assign unique commission rates to these lists in your program terms. When a conversion occurs, our system checks if the purchased item belongs to a commissioned Product List and applies the specific rate you've set.

### Step-by-Step Setup Guide

Follow these steps to set up Item-Level Commissioning:

1. **Define Your Commissioning Categories:** First, decide which groups of products you want to commission differently. Common strategies include grouping by:
   * Specific brands
   * Product types (e.g., "Footwear", "Electronics")
   * High-margin categories

2. **Populate Your Product Feed:** Choose one of the supported fields (see Best Practices below) and populate it with the exact category names you defined in Step 1. For example, for all products of your private brand "Evergreen," you would place the value `Evergreen` into the `custom_label_0` field for each of those products.

3. **Create Product Lists in Your CJ Account:** In the CJ Account Manager, navigate to the **Products > Product Lists** section and create new lists. The names of these lists must exactly match the values you used in your feed file (e.g., create a list named `Evergreen`).

   > **Note:** Steps 2 and 3 can be done in any order, as long as the names match perfectly before the feed is processed.

4. **Assign Commissions in Program Terms:** Add the Product Lists you created to your program terms and assign the desired commission rate to each one.

5. **Configure Your Feed Subscription:** During the feed subscription setup, select the specific feed field you populated in Step 2 from the "Field to Use for Item Level Commissioning" dropdown menu.

6. **Verify the Import:** After your next feed import, the system will use the values in your chosen field to automatically assign the corresponding product IDs to the correct Product Lists. When a transaction is reported for one of those product IDs, the special commission rate will be applied.

### Best Practices for Success

Following these best practices from the start will prevent common issues and future rework.

#### Choosing the Right Field (Especially for Google Shopping Feeds)

The field you use to define your commissioning categories is critical. Supported fields vary by feed type.

> ❗️ **Important: The brand Field Workaround for Google Shopping Feeds**
>
> The standard `brand` field is not supported for Item-Level Commissioning in Google Shopping feeds. If you want to set commissions by brand, you must copy the brand names into a supported field, such as `custom_label_0`.

**For Shopping (Google Format) Feeds, you can use:**

* `google_product_category`
* `product_type`
* `custom_label_0`, `custom_label_1`, `custom_label_2`, `custom_label_3`, `custom_label_4` (Recommended for flexibility)

**For Travel and Experiences Feeds, you can use:**

* `brand` and `brand_id`
* `category_name`
* `city`, `country`, `province_state`
* `travel_type`
* `custom_identifier_1`, `custom_identifier_2`
* `custom_label_0-4`

#### Future-Proof Your Feed: Populate for All Products

Even if you only plan to set special commissions for a few categories today, we recommend populating your chosen commissioning field (e.g., `custom_label_0`) for all products in your feed.

This approach makes your feed future-proof. If you later decide to offer a special commission for a new brand or category, the data will already be in place. You will only need to create the corresponding Product List in the CJ UI and update your program terms, with no changes required to your feed generation process.

> **Note:** You do not need to create Product Lists for every value immediately. If a value appears in your feed that does not match an existing Product List, the system will generate a non-critical warning during the import, but the products will still be processed successfully.

#### Naming Your Product Lists

* **Use Descriptive Names:** Always use clear, human-readable names for your product lists (e.g., `High_Margin_Products`, `Private_Brand_Apparel`).
* **Avoid Using Only Numbers:** Naming a list "9" can be highly misleading for publishers, who might confuse it with a 9% commission rate. If you must use internal codes, be prepared to provide a clear mapping for your publishers so they understand what they are promoting.

#### Maintain Consistency

Your feed subscription can only use a single field to populate all of your product lists. You choose this field in the "Field to Use for Item Level Commissioning" setting. Therefore, you must be consistent and place all of your commissioning category values within that one chosen column in your feed.

***

## Meta Description

Complete step-by-step guide for setting up CJ product feeds. Learn file formats, upload methods, troubleshooting, and best practices for affiliate marketing success.

## Keywords

* CJ product feed
* Commission Junction product feed
* CJ feed setup
* Product feed guide
* Affiliate product feed
* CJ SFTP upload
* Product feed troubleshooting
* Google Shopping feed format
* Product feed errors
* Feed subscription setup
* CJ Developer Portal
