---
title: Installation Guide
deprecated: false
hidden: false
metadata:
  robots: index
---
## Step 1: Install the CJ Network App

1. Log into your **Shopify Admin panel**

2. Click on [this installation link](https://apps.shopify.com/cj-network-integration)

3. Select **"Install"**

4. On the "Install app" screen, click **"Install"** again

<Image align="center" width="500px" src="https://files.readme.io/37524eac0aa828d978de32c0b469637b89938bca8e2b6b57467a3bda72a521d1-sc-3.png" />

> **Troubleshooting:** If the plugin doesn't load, check for pop-up blockers in your browser's address bar and ensure pop-ups and redirects are allowed.

## Step 2: Configure Plugin Settings

### 2.1. Add your account’s IDs

1. After installation, scroll to the bottom of the page

2. Click **"Edit"**

Enter the credentials provided by your CJ CIE team:

* **Enterprise ID**

* **Action ID**

* **Tag ID**

### 2.2. Configure Tax Settings

Determine the correct tax setting based on the guidance below:

* **Check the tax exclusion box** if your Shopify product prices include taxes

* **Leave unchecked** if your product prices exclude taxes

> **Important:** CJ calculates commissions based on pre-tax amounts. The tax exclusion setting ensures accurate commission calculations.

### 2.3. Save Configuration

1. Scroll to the bottom of the screen

2. Click **"Save"**

Picture 1317600059, Picture

### 2.4. Copy Tracking Code

1. Click **"Copy To Clipboard"** in the CJ Tracking code snippet section

Picture 1000392743, Picture

2. Keep this code ready for the next steps

> **Note:** If you need custom tracking code modifications, use the script provided by your CJ CIE team instead.

## Step 3: Create Custom Pixel

1. Navigate to **Settings > Customer events**

2. Click **"Add custom pixel"** (or use the link provided in 'Next Steps')

Picture 708761243, Picture

3. Click **"Add custom pixel"** button

Picture 1684558657, Picture

4. Create a pixel named: `cj-network-integration-pixel`

5. Click **"Add Pixel"**

## Step 4: Configure Privacy Settings

Shopify requires privacy setting selections for Custom Pixels. Consider these CJ-specific points:

**CJ's Data Practices:**

* Uses only pseudonymized personal data for purchase attribution

* Does not use cookies or customer information for ad customization

* Transparent data collection practices outlined in CJ's privacy policies

You can review the data CJ collects, the method for collection, the purpose of data collection, and other relevant information in our Services Privacy Policies:

* [Global Privacy Policy](https://www.cj.com/legal/privacy-policy-services)

* [Europe and UK-specific Privacy Policy](https://www.cj.com/legal/privacy-policy-services-uk)

Picture 1123391530, Picture

> **Important:** CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements.

## Step 5: Add Tracking Code

1. Delete any pre-populated instructions in the **"Code"** input field

2. Paste the custom script copied in Step 5