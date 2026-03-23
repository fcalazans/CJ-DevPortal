---
title: Installation Steps
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

---
title: "Shopify Installation Guide"
excerpt: "Install and configure the CJ Network App on Shopify to enable affiliate tracking via a custom pixel — no code required."
category: "E-Commerce Platforms"
slug: "shopify-installation-guide"
hidden: false
---

<PreflightNote
  items={[
    "Have your CJ-specific IDs ready before you begin: Enterprise ID, Action ID, and Tag ID. These are provided by your CJ Client Integration Engineering (CIE) team.",
    "Ensure you have admin access to your Shopify store before starting installation.",
    "Code examples and screenshots are provided for reference only. Your unique tracking script must be copied directly from the CJ Network App within your Shopify Admin.",
    "CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements before configuring privacy settings.",
  ]}
/>

***

# Step 1: Install the CJ Network App

<SectionWhite anchor="step-1-install">
  Install the CJ Network App directly from the Shopify App Store to add affiliate tracking to your store.

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>Log into your <strong>Shopify Admin</strong> panel.</>,
    },
    {
      n: "2",
      body: <>Click on the <strong>installation link</strong> provided by your CJ CIE team, or find the CJ Network App in the Shopify App Store.</>,
    },
    {
      n: "3",
      body: <>On the app listing page, click <code>Install</code>.</>,
    },
    {
      n: "4",
      body: <>On the <strong>"Install app"</strong> confirmation screen, click <code>Install</code> again to authorize the app.</>,
    },
  ]}
  />

  <Callout icon="💡" theme="default">
    ### **Troubleshooting:** If the app page doesn't load, check for pop-up blockers in your browser's address bar and ensure pop-ups and redirects are allowed for `apps.shopify.com`.
  </Callout>
</SectionWhite>

***

# Step 2: Configure Plugin Settings

<SectionWhite anchor="step-2-configure">
  After installation, configure your CJ credentials and tax settings before copying the tracking code.

  ## 2.1 — Add Your Account IDs

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>After installation completes, scroll to the bottom of the CJ Network App page and click <code>Edit</code>.</>,
    },
    {
      n: "2",
      body: (
        <>
          Enter the credentials provided by your CJ CIE team:
          <ul style={{ marginTop: "8px", paddingLeft: "20px", lineHeight: "1.8" }}>
            <li><strong>Enterprise ID</strong></li>
            <li><strong>Action ID</strong></li>
            <li><strong>Tag ID</strong></li>
          </ul>
        </>
      ),
    },
  ]}
  />

  <Callout icon="📷" theme="default">
    ### &#xNAN;**\[Screenshot: CJ Network App credentials form]** — *Recommended: Insert screenshot of the Edit screen showing the Enterprise ID, Action ID, and Tag ID fields.*
  </Callout>

  ## 2.2 — Configure Tax Settings

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>Determine the correct tax setting based on how Shopify prices are configured in your store.</>,
    },
    {
      n: "2",
      body: (
        <>
          <strong>Check</strong> the tax exclusion box if your Shopify product prices <em>include</em> taxes.<br />
          <strong>Leave unchecked</strong> if your product prices <em>exclude</em> taxes.
        </>
      ),
    },
  ]}
  />

  > ⚠️ **Important:** CJ calculates commissions based on pre-tax amounts. The tax exclusion setting ensures accurate commission calculations. If configured incorrectly, publishers may receive incorrect commissions.

  ## 2.3 — Save Configuration

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>Scroll to the bottom of the screen.</>,
    },
    {
      n: "2",
      body: <>Click <code>Save</code> to apply your changes.</>,
    },
  ]}
  />

  <Callout icon="📷" theme="default">
    ### &#xNAN;**\[Screenshot: Save button and completed configuration screen]** — *Recommended: Insert screenshot confirming the Save action.*
  </Callout>

  ## 2.4 — Copy Tracking Code

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>Locate the <strong>CJ Tracking code snippet</strong> section within the CJ Network App.</>,
    },
    {
      n: "2",
      body: <>Click <code>Copy To Clipboard</code>.</>,
    },
    {
      n: "3",
      body: <>Keep this code readily available — you will paste it in <strong>Step 5</strong>.</>,
    },
  ]}
  />

  <Callout icon="📷" theme="default">
    ### &#xNAN;**\[Screenshot: Copy To Clipboard button in tracking code section]** — *Recommended: Insert screenshot highlighting the Copy To Clipboard action.*
  </Callout>

  <Callout icon="🔔" theme="default">
    ### **Note:** If you need custom tracking code modifications, use the script provided directly by your CJ CIE team instead of the default snippet.
  </Callout>
</SectionWhite>

***

# Step 3: Create Custom Pixel

<SectionWhite anchor="step-3-pixel">
  Shopify uses a Custom Pixel to execute the CJ tracking code at the browser level. Create the pixel container before adding the tracking code.

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>In your Shopify Admin, navigate to <strong>Settings → Customer events</strong>.</>,
    },
    {
      n: "2",
      body: <>Click <code>Add custom pixel</code> (or use the direct link provided in the CJ Network App's "Next Steps" section).</>,
    },
    {
      n: "3",
      body: <>On the next screen, click the <code>Add custom pixel</code> button to confirm.</>,
    },
    {
      n: "4",
      body: <>Name the pixel exactly: <code>cj-network-integration-pixel</code></>,
    },
    {
      n: "5",
      body: <>Click <code>Add Pixel</code> to create the container.</>,
    },
  ]}
  />

  <Callout icon="📷" theme="default">
    ### &#xNAN;**\[Screenshot: Customer events → Add custom pixel flow]** — *Recommended: Insert two screenshots — the Customer events page and the naming screen.*
  </Callout>
</SectionWhite>

***

# Step 4: Configure Privacy Settings

<SectionWhite anchor="step-4-privacy">
  Shopify requires privacy setting selections for all Custom Pixels. Review CJ's data practices before selecting your settings.

  <FeatureGrid>
    <FeatureWhite icon="🔒" title="Pseudonymized Data Only" description="CJ uses only pseudonymized personal data for purchase attribution — no raw personally identifiable information is stored." />

    <FeatureWhite icon="🚫" title="No Ad Customization" description="CJ does not use cookies or customer information for ad customization or behavioral targeting." />

    <FeatureWhite icon="📄" title="Transparent Policies" description="CJ's data collection practices are outlined in the Global Privacy Policy and Europe/UK-specific Privacy Policy." />
  </FeatureGrid>

  > ⚠️ **Important:** CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements before selecting your privacy settings.

  <Callout icon="📷" theme="default">
    ### &#xNAN;**\[Screenshot: Privacy settings selection screen for Custom Pixel]** — *Recommended: Insert screenshot of the privacy settings options within the custom pixel configuration.*
  </Callout>
</SectionWhite>

***

# Step 5: Add Tracking Code

<SectionWhite anchor="step-5-code">
  Paste the CJ tracking script you copied in Step 2.4 into the custom pixel's code field.

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>Within the <code>cj-network-integration-pixel</code> editor, locate the <strong>Code</strong> input field.</>,
    },
    {
      n: "2",
      body: <>Delete any pre-populated placeholder instructions from the code field.</>,
    },
    {
      n: "3",
      body: <>Paste the custom script you copied from the <strong>CJ Tracking code snippet</strong> section in Step 2.4.</>,
    },
    {
      n: "4",
      body: <>Click <code>Save</code> in the top-right corner of the menu bar.</>,
    },
  ]}
  />

  <Callout icon="📷" theme="default">
    ### &#xNAN;**\[Screenshot: Code input field with pasted tracking script]** — *Recommended: Insert screenshot of the code field after the script has been pasted, prior to saving.*
  </Callout>

  > ❗ **Do NOT copy the example code shown in any screenshots.** Your unique tracking script must be copied directly from the **CJ Tracking** section in the CJ Network App within your Shopify Admin. Using a generic or example script will result in failed tracking.
</SectionWhite>

***

# Step 6: Activate Custom Pixel

<SectionWhite anchor="step-6-activate">
  After saving your tracking code, connect the pixel to activate it on your storefront.

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>After saving, click <code>Connect</code> to initialize the Custom Pixel.</>,
    },
    {
      n: "2",
      body: <>On the confirmation dialog, click <code>Connect</code> again to confirm activation.</>,
    },
    {
      n: "3",
      body: <>Confirm that the pixel status displays as <strong>Active</strong>.</>,
    },
  ]}
  />

  <Callout icon="📷" theme="default">
    ### &#xNAN;**\[Screenshot: Active pixel status confirmation]** — *Recommended: Insert two screenshots — the Connect dialog and the resulting Active status.*
  </Callout>
</SectionWhite>

***

# Step 7: Test Integration

<SectionWhite anchor="step-7-test">
  After connecting your pixel, verify it is loading correctly on your storefront before proceeding to full end-to-end testing with your CJ team.

  ## 7.1 — Verify Pixel Installation

  Use Shopify's built-in Pixel Helper to confirm the pixel container is active on your site.

  <StepList
    color="#025450"
    steps={[
    {
      n: "1",
      body: <>In your Shopify Admin, navigate to <strong>Settings → Customer events</strong> and open <code>cj-network-integration-pixel</code>.</>,
    },
    {
      n: "2",
      body: <>Click the <code>Test</code> button.</>,
    },
    {
      n: "3",
      body: <>A new browser tab opens with your live storefront, and the <strong>Pixel Helper</strong> window appears in the corner.</>,
    },
    {
      n: "4",
      body: <>Confirm that the helper shows <code>cj-network-integration-pixel</code> with a green <strong>"Loaded"</strong> status on all pages.</>,
    },
  ]}
  />

  <Callout icon="📷" theme="default">
    ### &#xNAN;**\[Screenshot: Pixel Helper showing green "Loaded" status]** — *Recommended: Insert screenshot of the Pixel Helper overlay on a storefront page showing the green Loaded indicator.*
  </Callout>

  <Callout icon="🔔" theme="default">
    ### **Note:** This test only confirms that the pixel container is loading on your site. It does not validate conversion event data or end-to-end tracking accuracy.
  </Callout>

  ## 7.2 — End-to-End Testing with Your CJ Team

  Once you've confirmed the pixel is loading, work with your CJ CIE team to validate the full data flow.

  <IntegrationSteps title="End-to-End Testing Checklist">
    <Step title="Place Test Orders" description="Work with your CJ CIE team to place test orders through your Shopify storefront using CJ affiliate links." badge="Required" badgeColor="#34d399" />

    <Step title="Confirm Successful Tracking" description="Verify that conversion events are appearing correctly in CJ's reporting dashboard after test orders are placed." badge="Required" badgeColor="#34d399" />

    <Step title="Verify Data Accuracy" description="Confirm that order values, product data, and attribution data match between your Shopify Admin and CJ's records." badge="Required" badgeColor="#34d399" />
  </IntegrationSteps>
</SectionWhite>

<br />

## Step 1: Install the CJ Network App

1. Log into your **Shopify Admin panel**
2. Click on [this installation link](https://apps.shopify.com/cj-network-integration)
3. Select **"Install"**
4. On the "Install app" screen, click **"Install"** again

<Image align="center" border={true} width="500px" src="https://files.readme.io/37524eac0aa828d978de32c0b469637b89938bca8e2b6b57467a3bda72a521d1-sc-3.png" className="border" />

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

<Image align="center" border={true} width="600px" src="https://files.readme.io/3e6956d8d467cafe2a4b73b07368f5f3480383cdb9ebbce208c100242ee8ad07-sc-4.png" className="border" />

### 2.4. Copy Tracking Code

1. Click **"Copy To Clipboard"** in the CJ Tracking code snippet section

<Image align="center" border={true} width="700px" src="https://files.readme.io/ab111ba198082c1c546a0d823e287b69757847f3463b80744665b4f85ba217cf-sc-5.png" className="border" />

1. Keep this code ready for the next steps

> **Note:** If you need custom tracking code modifications, use the script provided by your CJ CIE team instead.

## Step 3: Create Custom Pixel

1. Navigate to **Settings > Customer events**
2. Click **"Add custom pixel"** (or use the link provided in 'Next Steps')

<Image align="center" border={true} width="600px" src="https://files.readme.io/da7da73c97fa9a7d5dbd18195d3226075eb029e2e85db7c93ab63ecb966b1d3c-sc-6.png" className="border" />

1. Click **"Add custom pixel"** button

<Image align="center" border={true} width="600px" src="https://files.readme.io/1866a43ac1f6c1b3eff80d1295b7cc7d794fc25db7fe7a10f9e4e7b424acce04-sc-7.png" className="border" />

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

<Image align="center" border={true} width="600px" src="https://files.readme.io/82498d36fe4cd8323910d9649ac73179559b0a7e155776ef3a734f68d3fdb944-sc-8.png" className="border" />

> **Important:** CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements.

## Step 5: Add Tracking Code

1. Delete any pre-populated instructions in the **"Code"** input field
2. Paste the custom script copied in Step 5

<Image align="center" border={true} width="500px" src="https://files.readme.io/6c13ca70eb0e717ffdd2e5c76298e07e0dbaf9f6d2763b81079c9e979c873e72-sc-9.png" className="border" />

> ❗️ Important
>
> The above screenshot is for visual reference only; DO NOT copy the example code, as your unique tracking script must be copied directly from the CJ Tracking section in the CJ Network App within your Shopify Admin.

3. Click **"Save"** in the top right corner of the menu bar at the top of the page.

<Image align="center" border={true} width="700px" src="https://files.readme.io/36bc092e73683f3dbdf88b09046584d4a28b81002ebdb7ee2468b6d65e336069-sc-10.png" className="border" />

## Step 6: Activate Custom Pixel

1. After saving, click **"Connect"** to initialize the Custom Pixel

<Image align="center" border={true} width="700px" src="https://files.readme.io/715f6e18d8845595885706909924a0071d4df64b8f0de4c45a2d8baa4baaf23f-sc-11.png" className="border" />

2. Click **"Connect"** again

<Image align="center" border={true} width="600px" src="https://files.readme.io/632d14be7a2fc3df1fc9a1e05fdc518fa62a8d42c39b3f71f924aa23edafcb66-sc-12.png" className="border" />

3. Your integration is now active

<Image align="center" border={true} width="600px" src="https://files.readme.io/7b97282035feae0c066cd9ecafd9df18397dbbab8e6e4a679d5eee918d23cfc8-sc-13.png" className="border" />

## Step 7: Test Integration

After connecting your pixel, it's important to verify that it's loading correctly on your storefront before proceeding to full end-to-end testing.

### 7.1. Verify Pixel Installation

You can perform a quick test using Shopify's built-in "Pixel helper" to confirm the pixel container is active on your site.

1. Navigate to the cj-network-integration-pixel in your Shopify Admin under Settings > Customer events.
2. Click the Test button.

<Image align="center" border={true} width="600px" src="https://files.readme.io/3145201ea926de4a12638d68d96a7819c54c47c013d5b96202f810b4d2223be0-sc-14.png" className="border" />

<br />

3. A new browser tab will open with your live store, and a "Pixel helper" window will appear in the corner.
4. Confirm that the helper shows the cj-network-integration-pixel with a green "Loaded" status on all pages. This means the pixel is firing correctly.

<Image align="center" border={true} width="300px" src="https://files.readme.io/753c17b37a4e14f3a13e1d474f17be7122a16d4548061c3467ddcdade9c1b11a-image.png" className="border" />

> **Note:** This test only confirms that the pixel container is loading on your site. It does not test for conversion event data.

### 7.2. End-to-End Testing with Your CJ Team

Once you've confirmed the pixel is loading, the next step is to test the full data flow.

**Critical**: Work with your CJ CIE team to:

* Place test orders
* Confirm successful tracking
* Verify data accuracy
