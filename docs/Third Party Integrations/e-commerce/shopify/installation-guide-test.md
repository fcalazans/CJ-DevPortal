---
title: Installation Guide - TEST
excerpt: >-
  A step-by-step guide to integrating the CJ Network Plugin with your Shopify
  store — enabling full Universal Tag support and order tracking within minutes.
deprecated: false
hidden: true
metadata:
  robots: index
---
<PreflightNote
  items={[
    "Reach out to your CJ CIE team before beginning. They will provide your Enterprise ID, Action ID, and Tag ID.",
    "Do not remove any existing CJ tracking while setting up this integration unless explicitly instructed by a CJ team member.",
    "Use Google Chrome and ensure pop-ups and redirects are allowed for Shopify Admin.",
    "Neither the plugin nor CJ Network stores personal customer data (address, phone, etc.). Only order count is used to determine new vs. returning customer status."
  ]}
/>

***

## Overview

CJ's turnkey plugins make it easy for global advertisers with ecommerce stores — on platforms like Magento, WordPress, Shoplazza, and more — to integrate with the CJ Network. The **Shopify–CJ Network Integration Plugin** (launched October 2020) allows advertisers to tap into the full spectrum of benefits offered by CJ's Universal Tag and seamlessly join the CJ Network within minutes.

<FeatureGrid>
  <FeatureWhite icon="⚡" title="Fast Setup" description="Go live in minutes with a guided installation flow — no custom development required." />

  <FeatureWhite icon="🛒" title="Order Tracking" description="Capture conversions and item-level purchase data via Shopify's Custom Pixel sandbox." />

  <FeatureWhite icon="🌐" title="Universal Tag" description="Unlocks the full CJ Universal Tag feature set including cross-channel journey tracking." />

  <FeatureWhite icon="🔒" title="Privacy Safe" description="Only pseudonymised data used. No PII such as address or phone numbers is stored." />
</FeatureGrid>

***

## Shopify's Custom Pixel

**Custom Pixels** are JavaScript code snippets that run in a secured, sandboxed environment within Shopify. They are used to track customer events — such as completed orders — without accessing the broader store context.

CJ's latest plugin version leverages Shopify Custom Pixels to track orders and unlock conversions and item-level tracking data, providing a robust and privacy-compliant integration path.

> 📘 **Required for all new installations:** Any new installations of the CJ plugin must use Shopify's Custom Pixels. There is no legacy path for new stores.

[Learn More About Shopify Custom Pixels ↗](https://help.shopify.com/en/manual/promoting-marketing/pixels/custom-pixels)

***

## Recommendation

> ⚠️ **Important:** Do not remove or modify any existing CJ tracking solution while integrating this new plugin unless explicitly instructed to by a CJ team member. Changes to an existing tracking solution in production can negatively impact your affiliate marketing program and require additional effort to restore tracking and recover missed conversion data.

Please reach out to a **CJ team member** before beginning your integration. They will guide you through the process, verify your configuration, and confirm successful order tracking once setup is complete.

***

## Prerequisites

Before installing the plugin, confirm the following are in place.

### Required Permissions

Ensure your account has the following Shopify permissions:

| Permission                     | Required For                                          |
| ------------------------------ | ----------------------------------------------------- |
| `View customer events`         | Read order and event data from the Shopify storefront |
| `Manage and add custom pixels` | Install and configure the CJ tracking pixel           |
| `Install apps`                 | Install the CJ Network Integration app                |

### Granting Permissions (Shopify Partners & Collaborators)

If you are a Shopify Partner or Collaborator, the store admin can grant the required permissions by following these steps:

1. In the Shopify Admin, go to **Settings › Users and Permissions**.
2. Locate the collaborator account and scroll down to **Store settings** under _Store permissions_.
3. Toggle on **View customer events** and **Manage and add custom pixels**.

### Browser Configuration

<Callout icon="📘" theme="info">
  #### Update your browser settings to **allow pop-ups and redirects** from the Shopify Admin page. We recommend using **Google Chrome**. If the plugin fails to load, look for a pop-up blocker indicator in the address/URL bar and select _Always allow pop-ups and redirects_.
</Callout>

***

## Installation Steps

### Part 1 — Install the App

**Step 1: Log into Shopify Admin**

Navigate to your [Shopify Admin panel](https://admin.shopify.com) and ensure you are signed in with an account that has app installation permissions.

**Step 2: Open the CJ Plugin Link**

Click the installation link provided by your CJ CIE team, or find the **CJ Network Integration** app in the Shopify App Store.

**Step 3: Select "Install"**

On the app page, click **Install**. On the following _"Install app"_ confirmation screen, click **Install** again to confirm.

<Image align="center" border={true} width="500px" src="https://files.readme.io/37524eac0aa828d978de32c0b469637b89938bca8e2b6b57467a3bda72a521d1-sc-3.png" className="border" />

<Callout icon="📘" theme="info">
  #### If the plugin is not loading, look for a pop-up blocker in the address bar. Click it and choose **Always allow pop-ups and redirects** from Shopify.
</Callout>

***

### Part 2 — Configure the Plugin

**Step 4: Open the Configuration Screen**

On the next screen after installation, scroll to the bottom of the page and click **Edit**.

**Step 5: Enter Your CJ Credentials**

Enter the **Enterprise ID**, **Action ID**, and **Tag ID** provided by your CJ CIE team into the corresponding fields.

**Step 6: Save Your Configuration**

Scroll to the bottom of the screen and click **Save**.

<Image align="center" border={true} width="600px" src="https://files.readme.io/3e6956d8d467cafe2a4b73b07368f5f3480383cdb9ebbce208c100242ee8ad07-sc-4.png" className="border" />

**Step 7: Copy the CJ Tracking Code Snippet**

Click **Copy To Clipboard** on the CJ Tracking code snippet shown on screen.

<Image align="center" border={true} width="700px" src="https://files.readme.io/ab111ba198082c1c546a0d823e287b69757847f3463b80744665b4f85ba217cf-sc-5.png" className="border" />

<Callout icon="⚠️" theme="warn">
  #### If your integration requires customizations, use the script provided directly by your CJ CIE team instead of the auto-generated snippet.
</Callout>

***

### Part 3 — Add the Custom Pixel

**Step 8: Navigate to Customer Events**

Go to **Settings › Customer events › Add custom pixel**, or click the link provided in the _Next Steps_ section within the plugin.

<Image align="center" border={true} width="600px" src="https://files.readme.io/da7da73c97fa9a7d5dbd18195d3226075eb029e2e85db7c93ab63ecb966b1d3c-sc-6.png" className="border" />

**Step 9: Click "Add custom pixel"**

Select **Add custom pixel** on the Customer events screen.

<Image align="center" border={true} width="600px" src="https://files.readme.io/1866a43ac1f6c1b3eff80d1295b7cc7d794fc25db7fe7a10f9e4e7b424acce04-sc-7.png" className="border" />

**Step 10: Name the Pixel**

Create a pixel using the exact name below, then click **Add Pixel**:

```
cj-network-integration-pixel
```

**Step 11: Configure Privacy Settings**

Shopify will prompt you to make three selections regarding customer privacy:

* **Data Collection Permission** — Whether customer permission is required before collecting data.
* **Data Purpose** — The purpose of the information collected (e.g., analytics, marketing attribution).
* **Data Sale** — Whether the collected information constitutes a "sale" of data under applicable law.

> 📘 CJ cannot provide legal guidance on privacy compliance. Consult your legal team or privacy officer when making these selections. See the [Privacy & Data](#privacy--data) section below for relevant information about CJ's data practices.

**Step 12: Paste the Tracking Script**

Delete the pre-populated placeholder instructions in the **Code** input field. Then paste the tracking script you copied in Step 7.

<Image align="center" border={true} width="500px" src="https://files.readme.io/6c13ca70eb0e717ffdd2e5c76298e07e0dbaf9f6d2763b81079c9e979c873e72-sc-9.png" className="border" />

<Callout icon="❗️" theme="error">
  #### Important

  The above screenshot is for visual reference only; DO NOT copy the example code, as your unique tracking script must be copied directly from the CJ Tracking section in the CJ Network App within your Shopify Admin.
</Callout>

**Step 13: Save and Connect**

Click **Save** in the top-right corner. 

<Image align="center" border={true} width="700px" src="https://files.readme.io/36bc092e73683f3dbdf88b09046584d4a28b81002ebdb7ee2468b6d65e336069-sc-10.png" className="border" />

Once saved, click **Connect** to initialize and activate the Custom Pixel.

<Image align="center" border={true} width="700px" src="https://files.readme.io/715f6e18d8845595885706909924a0071d4df64b8f0de4c45a2d8baa4baaf23f-sc-11.png" className="border" />

Click **"Connect"** again

<Image align="center" border={true} width="600px" src="https://files.readme.io/632d14be7a2fc3df1fc9a1e05fdc518fa62a8d42c39b3f71f924aa23edafcb66-sc-12.png" className="border" />

Your integration is now active.

<Image align="center" border={true} width="600px" src="https://files.readme.io/7b97282035feae0c066cd9ecafd9df18397dbbab8e6e4a679d5eee918d23cfc8-sc-13.png" className="border" />

## Privacy & Data

CJ is transparent about the data collected, how it's used, and how it's shared. The following applies to CJ's tracking technology used in this integration:

|                                | Detail                                                                                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 👤 **Pseudonymised Data Only** | CJ uses only pseudonymised personal data to attribute a customer purchase to a publisher partner click. No PII (name, address, phone number) is stored. |
| 🚫 **No Ad Customization**     | CJ does not use cookies, customer information, or ad technology to customize ad content based on a customer's browsing history.                         |
| 📊 **Order Count Only**        | The plugin only uses a customer's order count to determine customer status (new vs. returning). No other personal data is accessed.                     |

For full details, review CJ's Services Privacy Policies:

* [Global Privacy Policy](https://www.cj.com/legal/privacy)
* [Europe & UK-Specific Privacy Policy](https://www.cj.com/legal/privacy-eu)

<Image align="center" border={true} width="600px" src="https://files.readme.io/82498d36fe4cd8323910d9649ac73179559b0a7e155776ef3a734f68d3fdb944-sc-8.png" className="border" />

> **Important:** CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements.

***

## Testing & Verification

Once the plugin is installed and the Custom Pixel is connected, work with your CJ CIE team to verify the integration:

1. **Place Test Orders** — Work with the CJ CIE team to place test orders through your Shopify storefront to simulate real customer purchase events.
2. **Confirm Conversion Tracking** — The CJ team will verify that order data is being received correctly in the CJ platform, including item-level details.
3. **Reach Out for Support** — For any questions during or after installation, contact your CJ CIE representative directly.
