---
title: '--- Installation Steps (2)'
excerpt: >-
  Install and configure the CJ Network App on Magento to enable affiliate
  tracking via a custom pixel — no code required.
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
# Installation

<PreflightNote
  items={[
    "Have your CJ-specific IDs ready before you begin: Enterprise ID, Action ID, and Tag ID. These are provided by your CJ Client Integration Engineering (CIE) team.",
    "Ensure you have admin-level access to your Shopify store before starting.",
    "Your unique tracking script must be copied directly from the CJ Network App within your Shopify Admin — do not use example code from screenshots.",
    "CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements before configuring privacy settings.",
  ]}
/>

## Step 1: Access Magento Marketplace

<StepList
  color="#025440"
  steps={[
    { n: "1", body: <>Navigate to <a href="https://marketplace.magento.com/" target="_blank" rel="noopener noreferrer"><strong>Magento Marketplace</strong></a>.</> },
    { n: "2", body: <>Log in to your <strong>Marketplace account</strong>.</> },
    { n: "3", body: <>Search for <strong>"CJ Affiliate"</strong> in the search bar.</> },
    { n: "4", body: <>Select the appropriate edition for your store version.</> },
    { n: "5", body: <>Click <strong>Add to Cart</strong> and complete the purchase.</> },
  ]}
/>

## &#x20;Step 2: Download the Extension

<StepList
  color="#025490"
  steps={[
    { n: "1", body: <>After purchase confirmation, click <strong>Download</strong>.</> },
    { n: "2", body: <>Save the extension file to your local machine.</> },
  ]}
/>

## Step 3: Create Directory Structure

<SectionWhite>
  Create the following folder structure in your Magento installation:

  ```bash
  # Navigate to your Magento installation directory
  cd /path/to/magento

  # Create directory structure
  mkdir -p app/code/CjPublicis/UniversalTag
  ```
</SectionWhite>

## Step 4: Extract and Install Files

<StepList
  color="#007bff"
  steps={[
    { n: "1", body: <>Extract the downloaded zip file contents.</> },
    { n: "2", body: <>Copy all files to: <code>&lt;Magento_Installation_Folder&gt;/app/code/CjPublicis/UniversalTag</code></> },
  ]}
/>

## Step 5: Execute Installation Commands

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

## Step 6: Verify Installation

<StepList
  color="#6f42c1"
  steps={[
    { n: "1", body: <>Log in to your <strong>Magento Admin panel</strong>.</> },
    { n: "2", body: <>Navigate to <strong>System</strong> → <strong>Web Setup Wizard</strong> → <strong>Module Manager</strong>.</> },
    { n: "3", body: <>Confirm the <strong>CJ Affiliate module</strong> appears in the list.</> },
  ]}
/>

# Configuration

## Access Configuration Settings

<SectionWhite>
  1. Log in to your Magento 2.x admin panel
  2. Navigate to **Stores** → **Configuration**
  3. Locate and click **CJ UNIVERSAL TAG** in the settings list
</SectionWhite>

<Image align="center" width="60% " src="https://files.readme.io/04fad4998016eb91cbb185baaa913e0292df43f0291ec7bdb35b203dfe795f55-image.png" />

<br />

## Configure Tracking Parameters

<SectionWhite>
  Your CJ Client Integration Engineer will provide these specific values:

  | Field             | Description                          | Example Value |
  | ----------------- | ------------------------------------ | ------------- |
  | **Enterprise ID** | Your unique CJ enterprise identifier | 1575319       |
  | **Action ID**     | Conversion action identifier         | 461934        |
  | **Tag ID**        | Tracking tag identifier              | 791968609509  |

  > ❗️ **Important**
  >
  > Never share your Enterprise ID, Action ID, or Tag ID publicly. These values are unique to your account and should be kept confidential.
</SectionWhite>

<br />

![](https://files.readme.io/16e2f93ac306637896c20443a0fba181a9aa9225299bc10a4cb95eaf97f460b6-image.png)

<br />

## Customer Tracking Settings

<SectionWhite>
  Choose whether to track:

  * **New Customers**: First-time purchasers
  * **Existing Customers**: Returning customers

  **Note**: Customer status is determined by the email address entered at checkout.
</SectionWhite>

## Save Configuration

<SectionWhite>
  1. Enter the provided tracking parameters
  2. Select your customer tracking preferences
  3. Click **Save Config** at the top of the page
  4. Optionally configure specific website or store views by changing the **Scope**
</SectionWhite>

<br />

# Uninstalling The Extension

<br />

<IntegrationSteps title="Removal Steps">
  <Step title="Remove Files" description="Delete the CjPublicis extension directory from your Magento installation." />

  <Step title="Clean Database" description="Remove all CJ Universal Tag configuration entries from your database." />

  <Step title="Finalize Removal" description="Run Magento's setup upgrade command and restart your server." />
</IntegrationSteps>

## Step 1: Remove Files

<SectionWhite anchor="plugin">
  Delete the extension directory:

  ```bash
  rm -rf <Magento_Installation_Folder>/app/code/CjPublicis
  ```
</SectionWhite>

## Step 2: Clean Database

<SectionWhite>
  Execute these SQL statements in your database:

  ```sql
  DELETE FROM core_config_data WHERE path='universaltag/general/enterprise_id';
  DELETE FROM core_config_data WHERE path='universaltag/general/action_id';
  DELETE FROM core_config_data WHERE path='universaltag/general/tag_id';
  DELETE FROM core_config_data WHERE path='universaltag/general/customer_status';
  ```

  > ❗️ **Warning**
  >
  > Back up your database before executing SQL statements. These changes cannot be undone.
</SectionWhite>

## Step 3: Finalize Removal

<SectionWhite>
  ```bash
  bin/magento setup:upgrade
  # Restart your server
  ```
</SectionWhite>

<SectionWhite>
  ```bash
  bin/magento setup:upgrade

  # Restart your server
  ```
</SectionWhite>

<br />
