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

<br />

<br />

<br />

<br />
