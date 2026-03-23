---
title: Copy of Installation Steps
deprecated: false
hidden: true
metadata:
  description: How to Install the Magento Plugin
  keywords:
    - magento
    - install
    - magento marketplace
    - download
    - extension
    - files
  robots: index
---
# Step 1: Access Magento Marketplace

<SectionWhite>
  1. Navigate to [Magento Marketplace](https://marketplace.magento.com/)
  2. Log in to your Marketplace account
  3. Search for "CJ Affiliate" in the search bar
  4. Select the appropriate edition for your store version
  5. Click **Add to Cart** and complete the purchase
</SectionWhite>

# Step 2: Download the Extension

<SectionWhite>
  1. After purchase confirmation, click **Download**
  2. Save the extension file to your local machine
</SectionWhite>

# Step 3: Create Directory Structure

<SectionWhite>
  Create the following folder structure in your Magento installation:

  ```bash
  # Navigate to your Magento installation directory
  cd /path/to/magento

  # Create directory structure
  mkdir -p app/code/CjPublicis/UniversalTag
  ```
</SectionWhite>

# Step 4: Extract and Install Files

<SectionWhite>
  1. Extract the downloaded zip file contents
  2. Copy all files to: `<Magento_Installation_Folder>/app/code/CjPublicis/UniversalTag`
</SectionWhite>

# Step 5: Execute Installation Commands

<SectionWhite>
  Run these commands in your Magento root directory:

  ```bash
  # Upgrade Magento setup
  bin/magento setup:upgrade

  # Clear cache
  bin/magento cache:flush

  # Restart your server
  ```
</SectionWhite>

# Step 6: Verify Installation

<SectionWhite>
  1. Log in to your Magento Admin panel
  2. Navigate to **System** → **Web Setup Wizard** → **Module Manager**
  3. Confirm the CJ Affiliate module appears in the list
</SectionWhite>

<br />

<br />

<br />

<br />