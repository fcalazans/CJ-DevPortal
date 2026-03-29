---
title: Installation Steps
excerpt: >-
  Install and configure the CJ Network App on Shopify to enable affiliate
  tracking via a custom pixel — no code required.
deprecated: false
hidden: true
link:
  new_tab: false
metadata:
  title: >-
    CJ Shopify App Installation Guide: Step-by-Step Affiliate Tracking Setup
    with Custom Pixels
  description: >-
    Complete 7-step guide to installing the CJ Network App on Shopify and
    configuring Custom Pixel affiliate tracking—no coding required, with privacy
    compliance and testing validation
  keywords:
    - Shopify affiliate tracking
    - CJ Network App installation
    - Custom Pixel setup Shopify
    - Shopify plugin affiliate program
    - How to install CJ on Shopify
    - Shopify conversion tracking
    - Affiliate tracking plugin Shopify
    - CJ Shopify integration
    - Shopify Custom Pixel guide
    - Shopify affiliate network affiliate network
  robots: index
---
# Installation Steps

Install and configure the CJ Network App on Shopify to enable affiliate tracking via a custom pixel — no code required.

<PreflightNote
  items={[
    "Have your CJ-specific IDs ready before you begin: Enterprise ID, Action ID, and Tag ID. These are provided by your CJ Client Integration Engineering (CIE) team.",
    "Ensure you have admin-level access to your Shopify store before starting.",
    "Your unique tracking script must be copied directly from the CJ Network App within your Shopify Admin — do not use example code from screenshots.",
    "CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements before configuring privacy settings.",
  ]}
/>

***

## Steps at a Glance

<IntegrationSteps title="Plugin Installation">
  <Step number="01" title="Install the CJ Network App" description="Log into Shopify Admin and install the CJ Network App from the App Store." badge="Step 1" />

  <Step number="02" title="Configure Plugin Settings" description="Enter your Enterprise ID, Action ID, and Tag ID, configure tax settings, and copy your tracking code." badge="Step 2" />

  <Step number="03" title="Create Custom Pixel" description="Navigate to Settings → Customer events and create the cj-network-integration-pixel." badge="Step 3" />

  <Step number="04" title="Configure Privacy Settings" description="Review CJ's data practices and select the appropriate privacy settings for your jurisdiction." badge="Step 4" />

  <Step number="05" title="Add Tracking Code" description="Paste your unique CJ tracking script into the custom pixel's code field and save." badge="Step 5" />

  <Step number="06" title="Activate Custom Pixel" description="Click Connect to initialize the pixel and confirm it shows an Active status." badge="Step 6" />

  <Step number="07" title="Test Integration" description="Verify the pixel is loading and work with your CJ CIE team to validate the full data flow." badge="Step 7" />
</IntegrationSteps>

***

## Prerequisite

Please ensure you have the correct permissions before starting.

If you are a Shopify Partner or Collaborator, an admin can grant the required permissions by navigating to **Settings → Users and Permissions**, selecting the collaborator, and enabling **View customer events** and **Manage and add custom pixels** under Store permissions.

<Image align="center" alt="Manage Custom Pixels permission screen" width="60% " src="https://developers.cj.com/images/ShopifyPlugin-Prerequisite-ManageCustomPixels.png" />

Also update your browser settings to allow the Shopify Admin page to send pop-ups and use redirects. We recommend using Google Chrome.

<Image align="center" alt="Allow pop-ups and redirects in browser" width="100% " src="https://developers.cj.com/images/ShopifyPlugin-Prerequisite-AllowRedirects.png" />

***

## Step 1 — Install the CJ Network App

Install the CJ Network App directly from the Shopify App Store to add affiliate tracking to your store.

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Log into your <strong>Shopify Admin</strong> panel.</> },
    { n: "2", body: <>Click the installation link provided by your CJ CIE team, or find the <strong>CJ Network App</strong> in the Shopify App Store.</> },
    { n: "3", body: <>On the app listing page, click <strong>Install</strong>.</> },
    { n: "4", body: <>On the "Install app" confirmation screen, click <strong>Install</strong> again to authorize.</> },
  ]}
/>

<Image align="center" alt="Install app confirmation screen" width="60% " src="https://developers.cj.com/images/ShopifyPlugin-InstallApp-New-to-Network-Scope.png" />

<div style={{ borderRadius: "12px", border: "1px solid #64748b33", borderLeft: "4px solid #64748b", background: "#64748b0d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔧</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#64748b", textTransform: "uppercase", letterSpacing: "0.08em" }}>Troubleshooting</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>If the app page doesn't load, check for pop-up blockers in your browser's address bar and ensure pop-ups and redirects are allowed for <code>apps.shopify.com</code>.</div>
</div>

***

## Step 2 — Configure Plugin Settings

After installation, configure your CJ credentials and tax settings before copying the tracking code.

### 2.1 — Add Your Account IDs

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>After installation completes, scroll to the bottom of the CJ Network App page and click <strong>Edit</strong>.</> },
    { n: "2", body: <>Enter the credentials provided by your CJ CIE team: <strong>Enterprise ID</strong>, <strong>Action ID</strong>, and <strong>Tag ID</strong>.</> },
  ]}
/>

<Image align="center" alt="Click Edit on the CJ Network App page" border={true} width="100% " src="https://developers.cj.com/images/ShopifyPlugin-InstallApp-New-to-Network-Edit-NoTaxBox.png" className="border" />

![Enter Enterprise ID, Action ID, and Tag ID](https://developers.cj.com/images/ShopifyPlugin-InstallApp-New-to-Network-ProvideIDs-NoTaxBox.png)

### 2.2 — Configure Tax Settings

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Determine the correct tax setting based on how your Shopify product prices are configured.</> },
    { n: "2", body: <>Check the <strong>tax exclusion box</strong> if your Shopify product prices <em>include</em> taxes. Leave unchecked if your product prices <em>exclude</em> taxes.</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #d9770633", borderLeft: "4px solid #d97706", background: "#d977060d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>⚠️</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#d97706", textTransform: "uppercase", letterSpacing: "0.08em" }}>Important</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>CJ calculates commissions based on pre-tax amounts. Incorrect tax settings will cause inaccurate commission calculations for your publishers.</div>
</div>

### 2.3 — Save Configuration

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Scroll to the bottom of the screen and click <strong>Save</strong> to apply your settings.</> },
  ]}
/>

<Image align="center" alt="Save your configuration" width="80% " src="https://developers.cj.com/images/ShopifyPlugin-InstallApp-New-to-Network-SaveID.png" />

### 2.4 — Copy Tracking Code

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Locate the <strong>CJ Tracking code snippet</strong> section within the CJ Network App.</> },
    { n: "2", body: <>Click <strong>Copy To Clipboard</strong>.</> },
    { n: "3", body: <>Keep this code available — you will paste it in <strong>Step 5</strong>.</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔔</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Note</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>If you need custom tracking code modifications, use the script provided directly by your CJ CIE team instead of the default snippet.</div>
</div>

***

## Step 3 — Create Custom Pixel

Shopify uses a Custom Pixel to execute the CJ tracking code at the browser level. Create the pixel container before adding the tracking code.

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>In your Shopify Admin, navigate to <strong>Settings → Customer events</strong>.</> },
    { n: "2", body: <>Click <strong>Add custom pixel</strong> (or use the direct link provided in the CJ Network App's "Next Steps" section).</> },
    { n: "3", body: <>On the next screen, click <strong>Add custom pixel</strong> to confirm.</> },
    { n: "4", body: <>Name the pixel exactly: <code>cj-network-integration-pixel</code>. The pixel name must match exactly — it is referenced during testing.</> },
    { n: "5", body: <>Click <strong>Add Pixel</strong> to create the container.</> },
  ]}
/>

<Image align="center" alt="Add custom pixel in Customer events" width="80% " src="https://developers.cj.com/images/ShopifyPlugin-InstallApp-New-to-Network-Addcustompixel.png" />

<Image align="center" alt="Name and create the pixel" width="80% " src="https://developers.cj.com/images/ShopifyPlugin-InstallApp-New-to-Network-Addpixel.png" />

***

## Step 4 — Configure Privacy Settings

Shopify requires privacy setting selections for all Custom Pixels. Review CJ's data practices before making your selections.

<StepList
  color="#7c3aed"
  steps={[
    { n: "1", body: <>Within the <code>cj-network-integration-pixel</code> setup screen, review the privacy settings options presented by Shopify.</> },
    { n: "2", body: <>Select the appropriate settings for your jurisdiction. CJ uses only pseudonymized personal data for purchase attribution and does not use cookies or customer information for ad customization.</> },
  ]}
/>

<Image align="center" alt="Customer privacy settings screen" width="80% " src="https://developers.cj.com/images/ShopifyPlugin-InstallApp-CustomerPrivacy.png" />

<div style={{ borderRadius: "12px", border: "1px solid #d9770633", borderLeft: "4px solid #d97706", background: "#d977060d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>⚠️</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#d97706", textTransform: "uppercase", letterSpacing: "0.08em" }}>Important</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements before confirming your settings.</div>
</div>

***

## Step 5 — Add Tracking Code

Paste the CJ tracking script copied in Step 2.4 into the custom pixel's code field.

<StepList
  color="#0369a1"
  steps={[
    { n: "1", body: <>Within the <code>cj-network-integration-pixel</code> editor, locate the <strong>Code</strong> input field.</> },
    { n: "2", body: <>Delete any pre-populated placeholder instructions from the code field.</> },
    { n: "3", body: <>Paste the custom script you copied from the <strong>CJ Tracking code snippet</strong> section in Step 2.4.</> },
    { n: "4", body: <>Click <strong>Save</strong> in the top-right corner of the menu bar.</> },
  ]}
/>

<Image align="center" alt="Paste tracking code and save" width="80% " src="https://developers.cj.com/images/ShopifyPlugin-InstallApp-New-to-Network-Savepixel.png" />

<div style={{ borderRadius: "12px", border: "1px solid #dc262633", borderLeft: "4px solid #dc2626", background: "#dc26260d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>❗️</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#dc2626", textTransform: "uppercase", letterSpacing: "0.08em" }}>Warning</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Do <strong>NOT</strong> copy example code shown in any screenshot. Your unique tracking script must be copied directly from the CJ Tracking section in the CJ Network App within your Shopify Admin. Using a generic or example script will result in failed tracking.</div>
</div>

***

## Step 6 — Activate Custom Pixel

After saving your tracking code, connect the pixel to make it active on your storefront.

<StepList
  color="#be123c"
  steps={[
    { n: "1", body: <>After saving, click <strong>Connect</strong> to initialize the Custom Pixel.</> },
    { n: "2", body: <>On the confirmation dialog, click <strong>Connect</strong> again to confirm.</> },
    { n: "3", body: <>Confirm the pixel status now displays as <strong>Active</strong>.</> },
  ]}
/>

<Image align="center" alt="Connect the custom pixel" width="80% " src="https://developers.cj.com/images/ShopifyPlugin-InstallApp-New-to-Network-ConnectPixel.png" />

***

## Step 7 — Test Integration

After connecting your pixel, verify it is loading correctly before proceeding to full end-to-end testing with your CJ team.

### 7.1 — Verify Pixel Installation

Use Shopify's built-in Pixel Helper to confirm the pixel container is active on your storefront.

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>In your Shopify Admin, navigate to <strong>Settings → Customer events</strong> and open <code>cj-network-integration-pixel</code>.</> },
    { n: "2", body: <>Click the <strong>Test</strong> button.</> },
    { n: "3", body: <>A new browser tab opens with your live storefront. The Pixel Helper window will appear in the corner of the page.</> },
    { n: "4", body: <>Confirm that the helper shows <code>cj-network-integration-pixel</code> with a green <strong>"Loaded"</strong> status on all pages.</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔔</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Note</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>This test only confirms the pixel container is loading. It does not validate conversion event data or end-to-end tracking accuracy.</div>
</div>

### 7.2 — End-to-End Testing with Your CJ Team

Once you've confirmed the pixel is loading, work with your CJ CIE team to validate the full data flow.

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>Work with your CJ CIE team to place test orders through your Shopify storefront using CJ affiliate links.</> },
    { n: "2", body: <>Verify that conversion events appear correctly in <strong>CJ's reporting dashboard</strong> after test orders are placed.</> },
    { n: "3", body: <>Confirm that order values, product data, and attribution all match between your <strong>Shopify Admin</strong> and CJ's records.</> },
  ]}
/>

***

<div style={{ borderRadius: "12px", border: "1px solid #02545033", borderLeft: "4px solid #025450", background: "#0254500d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔧</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#025450", textTransform: "uppercase", letterSpacing: "0.08em" }}>Need Help?</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Contact your <strong>CJ Client Integration Engineer</strong> for assistance with installation, configuration, or credential questions. You can also submit a support request via the developer portal.</div>
</div>
