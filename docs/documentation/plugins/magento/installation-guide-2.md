---
title: Installation Guide
deprecated: false
hidden: false
metadata:
  robots: index
---
## Installation Process

### Step 1: Access Magento Marketplace

1. Navigate to [Magento Marketplace](https://marketplace.magento.com/)
2. Log in to your Marketplace account
3. Search for "CJ Affiliate" in the search bar
4. Select the appropriate edition for your store version
5. Click **Add to Cart** and complete the purchase

### Step 2: Download the Extension

1. After purchase confirmation, click **Download**
2. Save the extension file to your local machine

### Step 3: Create Directory Structure

Create the following folder structure in your Magento installation:

```bash
# Navigate to your Magento installation directory
cd /path/to/magento

# Create directory structure
mkdir -p app/code/CjPublicis/UniversalTag
```

### Step 4: Extract and Install Files

1. Extract the downloaded zip file contents
2. Copy all files to: `<Magento_Installation_Folder>/app/code/CjPublicis/UniversalTag`

### Step 5: Execute Installation Commands

Run these commands in your Magento root directory:

```bash
# Upgrade Magento setup
bin/magento setup:upgrade

# Clear cache
bin/magento cache:flush

# Restart your server
```

### Step 6: Verify Installation

1. Log in to your Magento Admin panel
2. Navigate to **System** → **Web Setup Wizard** → **Module Manager**
3. Confirm the CJ Affiliate module appears in the list

## Configuration

### Access Configuration Settings

1. Log in to your Magento 2.x admin panel
2. Navigate to **Stores** → **Configuration**
3. Locate and click **CJ UNIVERSAL TAG** in the settings list

### Configure Tracking Parameters

Your CJ Client Integration Engineer will provide these specific values:

| Field             | Description                          | Example Value |
| ----------------- | ------------------------------------ | ------------- |
| **Enterprise ID** | Your unique CJ enterprise identifier | 1575319       |
| **Action ID**     | Conversion action identifier         | 461934        |
| **Tag ID**        | Tracking tag identifier              | 791968609509  |

### Customer Tracking Settings

Choose whether to track:

* **New Customers**: First-time purchasers
* **Existing Customers**: Returning customers

> **Note**: Customer status is determined by the email address entered at checkout.

### Save Configuration

1. Enter the provided tracking parameters
2. Select your customer tracking preferences
3. Click **Save Config** at the top of the page
4. Optionally configure specific website or store views by changing the **Scope**

## Testing Your Integration

### Important Limitations

Before testing, be aware of these Magento-specific constraints:

* **Cart-based discounts**: Cannot be attributed to specific parameters due to Magento restrictions
* **Item-level discounts**: May cause commission calculation discrepancies
* **Whole order discounts**: Function normally (e.g., "5% off entire order")

Contact your CJ Client Integration Engineer if you need item-level discount tracking.

### Pre-Testing Setup

1. **Notify your CJ Client Integration Engineer** that you're ready to test
2. **Clear browser data**: Delete all cookies and cache, or use incognito mode
3. **Use the test link**: Navigate to the provided testing URL