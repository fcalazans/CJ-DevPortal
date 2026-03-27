---
title: Installation Guide
deprecated: false
hidden: true
link:
  new_tab: false
metadata:
  title: 'CJ Affiliate WooCommerce Plugin Installation Guide: Step-by-Step Setup'
  description: >-
    Install the CJ Affiliate Network Integration plugin on WordPress in under 10
    minutes — no code required. Complete setup guide with credentials
    configuration and testing validation
  keywords:
    - WooCommerce CJ Affiliate plugin installation
    - CJ Affiliate Network Integration WordPress
    - How to install CJ plugin WooCommerce
    - WordPress affiliate plugin setup
    - CJ Affiliate WooCommerce configuration
    - CJ plugin credentials setup
    - WooCommerce conversion tracking plugin
    - CJ Affiliate plugin activation
    - Action ID Tag ID Enterprise ID configuration
    - WordPress admin plugin installation
    - WooCommerce affiliate tracking setup
    - CJ plugin validation testing
  robots: index
---
# Installation Guide

Install and configure the CJ Affiliate plugin directly from your WordPress admin. No file uploads or custom code are required. The plugin activates conversion tracking automatically once your CJ credentials are entered.

<PreflightNote
  items={[
    "You will need your Action ID, Tag ID, and Enterprise ID before starting. These are provided by your CJ Client Integration Engineer and are also available under Account Settings → Tracking Setup in your CJ account.",
    "You must be logged into WordPress as an Administrator — the Editor and Shop Manager roles cannot install plugins.",
    "Do not remove or modify any existing CJ tracking solution while integrating this plugin unless explicitly instructed by your CJ team.",
  ]}
/>

***

## Steps at a Glance

<IntegrationSteps title="Plugin Installation">
  <Step number="01" title="Access WordPress Admin" description="Navigate to /wp-admin/ and log in with administrator credentials." badge="Step 1" />

  <Step number="02" title="Navigate to Plugins" description="Click Plugins in the sidebar, then select Add New." badge="Step 2" />

  <Step number="03" title="Search & Install the Plugin" description="Search for CJ Affiliate and install CJ Affiliate Network Integration." badge="Step 3" />

  <Step number="04" title="Activate & Configure" description="Activate the plugin, then enter your Action ID, Tag ID, and Enterprise ID." badge="Step 4" />
</IntegrationSteps>

***

## Installation Steps

### Step 1 — Access WordPress Admin

Open your web browser and navigate to your store's WordPress admin panel. You must be logged in as an Administrator to install plugins.

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Open your browser and navigate to your WordPress admin panel at <code>https://[yourstore.com]/wp-admin/</code>.</> },
    { n: "2", body: <>Log in using your <strong>Administrator</strong> credentials.</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔔</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Admin Access Required</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Only the Administrator role can install and activate plugins. Editor and Shop Manager roles do not have this permission by default.</div>
</div>

***

### Step 2 — Navigate to Plugins

From the WordPress admin sidebar, open the plugin installation screen.

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>In the left sidebar, click <strong>Plugins</strong>.</> },
    { n: "2", body: <>Select <strong>Add New</strong> from the submenu.</> },
  ]}
/>

***

### Step 3 — Search & Install the Plugin

Use the WordPress plugin directory search bar to find the official CJ Affiliate plugin.

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>In the search bar, type <strong>CJ Affiliate</strong>.</> },
    { n: "2", body: <>Locate the plugin: <strong>CJ Affiliate Network Integration</strong>.</> },
    { n: "3", body: <>Click <strong>Install Now</strong> next to the correct plugin.</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #d9770633", borderLeft: "4px solid #d97706", background: "#d977060d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>⚠️</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#d97706", textTransform: "uppercase", letterSpacing: "0.08em" }}>Verify the Publisher</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Confirm the plugin publisher is <strong>CJ Affiliate</strong> before installing. Several third-party plugins use similar names. The official plugin slug is <code>cj-affiliate-network-integration</code>.</div>
</div>

***

### Step 4 — Activate the Plugin

After installation completes, activate the plugin to enable it on your store.

<StepList
  color="#7c3aed"
  steps={[
    { n: "1", body: <>Click the <strong>Activate</strong> button.</> },
    { n: "2", body: <>A <strong>CJ Affiliate</strong> menu item now appears in your WordPress admin sidebar.</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #04785733", borderLeft: "4px solid #047857", background: "#0478570d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>✅</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.08em" }}>Plugin Active</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Go to <strong>Plugins → Installed Plugins</strong> and confirm the CJ Affiliate plugin status shows <strong>Active</strong> before proceeding to configuration.</div>
</div>

***

## Plugin Configuration

After activating the plugin, enter your CJ credentials in the plugin settings screen. All three values are required — conversion tracking will not function without them.

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔔</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Where to Find Your Credentials</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Log in to <strong>cj.com</strong> and navigate to <strong>Account Settings → Tracking Setup</strong>. If you cannot locate these values, contact your <strong>CJ Client Integration Engineer</strong>.</div>
</div>

<ExpandableParamTable
  params={[
    {
      name: "Action ID",
      description: "Your CJ purchase action ID. Identifies the conversion event reported to CJ for each completed WooCommerce order.",
      required: "Required",
      details: {
        type: "Integer",
        format: "Numeric",
        examples: [{ value: "12345" }],
        note: "Located in your CJ account under Account Settings → Tracking Setup.",
      },
    },
    {
      name: "Tag ID",
      description: "Your CJ tracking tag ID. Used by the Universal Tag to attribute affiliate-driven traffic to your store.",
      required: "Required",
      details: {
        type: "Integer",
        format: "Numeric",
        examples: [{ value: "3333333" }],
        note: "Located in your CJ account under Account Settings → Tracking Setup.",
      },
    },
    {
      name: "Enterprise ID",
      description: "Your CJ advertiser enterprise ID. Links the plugin configuration to your CJ account.",
      required: "Required",
      details: {
        type: "Integer",
        format: "Numeric",
        examples: [{ value: "2222" }],
        note: "Located in your CJ account under Account Settings → Tracking Setup.",
      },
    },
  ]}
/>

***

## Testing Your Integration

After installation and configuration, validate the setup before activating live affiliate traffic. Confirm that conversion tags fire correctly and all order values are captured accurately.

<PreflightNote
  items={[
    "Plugin installed and showing Active status in WordPress.",
    "Action ID, Tag ID, and Enterprise ID entered and saved in plugin settings.",
    "CJ Client Integration Engineer notified and available to assist.",
    "Browser cookies and cache cleared — or testing in Incognito / Private mode.",
    "Test purchase completed end-to-end: affiliate link click → product → checkout → order confirmation.",
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #02545033", borderLeft: "4px solid #025450", background: "#0254500d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔧</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#025450", textTransform: "uppercase", letterSpacing: "0.08em" }}>Validation Support</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Work with your CJ Client Integration Engineer to verify that tags fire on the correct pages and that order values (revenue, item count, order ID) populate dynamically. See the <strong>How to Validate WooCommerce Plugin Installation</strong> guide for the full QA process.</div>
</div>

***

## Next Steps After Installation

Once your plugin is active and your credentials are saved, work with your CJ Client Integration Engineer to validate the integration and strengthen your tracking setup.

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>Follow the <strong>How to Validate WooCommerce Plugin Installation</strong> guide to confirm tags are firing correctly and order data is accurate.</> },
    { n: "2", body: <>Verify that conversion events appear correctly in <strong>CJ's reporting dashboard</strong> after completing a test purchase end-to-end.</> },
    { n: "3", body: <>Confirm that order values, product data, and attribution all match between your <strong>WordPress Admin</strong> and CJ's records.</> },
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
