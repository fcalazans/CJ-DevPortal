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

<Image align="center" className="border" border={true} width="500px" src="https://files.readme.io/37524eac0aa828d978de32c0b469637b89938bca8e2b6b57467a3bda72a521d1-sc-3.png" />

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

<Image align="center" className="border" border={true} width="600px" src="https://files.readme.io/3e6956d8d467cafe2a4b73b07368f5f3480383cdb9ebbce208c100242ee8ad07-sc-4.png" />

### 2.4. Copy Tracking Code

1. Click **"Copy To Clipboard"** in the CJ Tracking code snippet section

<Image align="center" className="border" border={true} width="700px" src="https://files.readme.io/ab111ba198082c1c546a0d823e287b69757847f3463b80744665b4f85ba217cf-sc-5.png" />

1. Keep this code ready for the next steps

> **Note:** If you need custom tracking code modifications, use the script provided by your CJ CIE team instead.

## Step 3: Create Custom Pixel

1. Navigate to **Settings > Customer events**
2. Click **"Add custom pixel"** (or use the link provided in 'Next Steps')

<Image align="center" className="border" border={true} width="600px" src="https://files.readme.io/da7da73c97fa9a7d5dbd18195d3226075eb029e2e85db7c93ab63ecb966b1d3c-sc-6.png" />

1. Click **"Add custom pixel"** button

<Image align="center" className="border" border={true} width="600px" src="https://files.readme.io/1866a43ac1f6c1b3eff80d1295b7cc7d794fc25db7fe7a10f9e4e7b424acce04-sc-7.png" />

1. Create a pixel named: `cj-network-integration-pixel`
2. Click **"Add Pixel"**

## Step 4: Configure Privacy Settings

Shopify requires privacy setting selections for Custom Pixels. Consider these CJ-specific points:

**CJ's Data Practices:**

* Uses only pseudonymized personal data for purchase attribution
* Does not use cookies or customer information for ad customization
* Transparent data collection practices outlined in CJ's privacy policies

You can review the data CJ collects, the method for collection, the purpose of data collection, and other relevant information in our Services Privacy Policies:

* [Global Privacy Policy](https://www.cj.com/legal/privacy-policy-services)
* [Europe and UK-specific Privacy Policy](https://www.cj.com/legal/privacy-policy-services-uk)

<Image align="center" className="border" border={true} width="600px" src="https://files.readme.io/82498d36fe4cd8323910d9649ac73179559b0a7e155776ef3a734f68d3fdb944-sc-8.png" />

> **Important:** CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements.

## Step 5: Add Tracking Code

1. Delete any pre-populated instructions in the **"Code"** input field
2. Paste the custom script copied in Step 5

<Image align="center" className="border" border={true} width="500px" src="https://files.readme.io/8ac6bf2b2fae3f93c24c83cb66d7a9569bf185f50f1889434ad21685a5fdf8f4-sc-9.png" />

> ❗️ Important
>
> The code snippet shown in the screenshot above is for **visual reference only**. It shows you **where to find your script** in the Shopify App interface. **DO NOT copy the example code from this document.** Your actual tracking script is **uniquely generated for your store** and will be different. Using the example script will cause your tracking to fail. You **must** copy the script provided to you directly from the `CJ Tracking` section within the CJ Network App in your Shopify Admin, as instructed in Step 5.

<Accordion title="My Accordion Title" icon="fa-info-circle">
  > ❗️ The code snippet shown in the screenshot above is for **visual reference only**. It shows you **where to find your script** in the Shopify App interface. **DO NOT copy the example code from this document.** Your actual tracking script is **uniquely generated for your store** and will be different. Using the example script will cause your tracking to fail. You **must** copy the script provided to you directly from the `CJ Tracking` section within the CJ Network App in your Shopify Admin, as instructed in Step 5.
</Accordion>