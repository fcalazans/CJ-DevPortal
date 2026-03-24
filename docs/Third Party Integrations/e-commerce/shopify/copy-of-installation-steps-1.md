---
title: Copy of Installation Steps
excerpt: >-
  Install and configure the CJ Network App on Shopify to enable affiliate
  tracking via a custom pixel — no code required.
deprecated: false
hidden: true
metadata:
  robots: index
---
# Installation Steps

import { useState } from "react";

export const FeatureGrid = ({ children }) => (
  <div style={{
    display: "grid",
    gridTemplateColumns: "repeat(auto-fit, minmax(280px, 1fr))",
    gap: "12px",
  }}>
    {children}
  </div>
);

export const FeatureWhite = ({ icon, title, description }) => {
  const [hovered, setHovered] = useState(false);
  return (
    <div
      onMouseEnter={() => setHovered(true)}
      onMouseLeave={() => setHovered(false)}
      style={{
        background: hovered ? "#ffffff" : "#f8fafc",
        borderRadius: "12px",
        padding: "24px",
        border: "1px solid",
        borderColor: hovered ? "#cbd5e1" : "#e2e8f0",
        transition: "all 0.2s ease",
        boxShadow: hovered ? "0 4px 12px rgba(0,0,0,0.05)" : "none",
        cursor: "pointer",
      }}
    >
      <div style={{ fontSize: "24px", marginBottom: "12px" }}>{icon}</div>
      <div style={{
        fontSize: "15px",
        fontWeight: 600,
        color: "#0f172a",
        marginBottom: "8px",
        fontFamily: "'IBM Plex Sans', sans-serif",
      }}>{title}</div>
      <div style={{
        fontSize: "13px",
        color: "#475569",
        lineHeight: 1.6,
        fontFamily: "'IBM Plex Sans', sans-serif",
      }}>{description}</div>
    </div>
  );
};

export const StepList = ({ steps, color = "#92400e" }) => (
  <div className="step-list">
    {steps.map(({ n, body }, i, arr) => (
      <div key={n} className="step-list__item">
        <div className="step-list__indicator">
          <div className="step-list__circle" style={{
            background: `${color}14`,
            border: `1px solid ${color}33`
          }}>
            <span className="step-list__number" style={{ color: color }}>{n}</span>
          </div>
          {i < arr.length - 1 && <div className="step-list__connector" style={{ background: `${color}14` }} />}
        </div>
        <div className="step-list__body">{body}</div>
      </div>
    ))}
  </div>
);

export default function ShopifyInstallationSteps() {
  return (
    <div>

      {/* ─── Page title ───────────────────────────────────────────────────── */}

      <h1>Installation Steps</h1>

      <p>Install and configure the CJ Network App on Shopify to enable affiliate tracking via a custom pixel — no code required.</p>

      {/* ─── Before You Implement ─────────────────────────────────────────── */}

      <div className="readme-tailwind">
        <div className="preflight">
          <div className="preflight__header">
            <span className="preflight__icon">📋</span>
            <span className="preflight__title">Before You Implement</span>
          </div>
          <ul className="preflight__list">
            <li className="preflight__item">Have your CJ-specific IDs ready before you begin: <strong>Enterprise ID</strong>, <strong>Action ID</strong>, and <strong>Tag ID</strong>. These are provided by your CJ Client Integration Engineering (CIE) team.</li>
            <li className="preflight__item">Ensure you have <strong>admin-level access</strong> to your Shopify store before starting.</li>
            <li className="preflight__item">Your unique tracking script must be copied directly from the CJ Network App within your Shopify Admin — do not use example code from screenshots.</li>
            <li className="preflight__item">CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements before configuring privacy settings.</li>
          </ul>
        </div>
      </div>

      {/* ─── Overview ─────────────────────────────────────────────────────── */}

      <h2>Overview</h2>

      <p>CJ's turnkey plugins make it easy for global advertisers with ecommerce stores — on platforms like Magento, WordPress, Shoplazza, and more — to integrate with the CJ Network. The Shopify–CJ Network Integration Plugin (launched October 2020) allows advertisers to tap into the full spectrum of benefits offered by CJ's Universal Tag and seamlessly join the CJ Network within minutes.</p>

      <div className="readme-tailwind">
        <FeatureGrid>
          <FeatureWhite icon="⚡" title="Fast Setup"     description="Go live in minutes with a guided installation flow — no custom development required." />
          <FeatureWhite icon="🛒" title="Order Tracking" description="Capture conversions and item-level purchase data via Shopify's Custom Pixel sandbox." />
          <FeatureWhite icon="🌐" title="Universal Tag"  description="Unlocks the full CJ Universal Tag feature set including cross-channel journey tracking." />
          <FeatureWhite icon="🔒" title="Privacy Safe"   description="Only pseudonymised data used. No PII such as address or phone numbers is stored." />
        </FeatureGrid>
      </div>

      {/* ─── Step 1 ───────────────────────────────────────────────────────── */}

      <h2>Step 1 — Install the CJ Network App</h2>

      <p>Install the CJ Network App directly from the Shopify App Store to add affiliate tracking to your store.</p>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Log into your <strong>Shopify Admin</strong> panel.</> },
            { n: "2", body: <>Click the installation link provided by your CJ CIE team, or find the <strong>CJ Network App</strong> in the Shopify App Store.</> },
            { n: "3", body: <>On the app listing page, click <strong>Install</strong>.</> },
            { n: "4", body: <>On the "Install app" confirmation screen, click <strong>Install</strong> again to authorize.</> },
          ]}
        />
      </div>

      <div className="readme-tailwind">
        <div className="callout callout--warning">
          <strong>Troubleshooting:</strong> If the app page doesn't load, check for pop-up blockers in your browser's address bar and ensure pop-ups and redirects are allowed for <code className="step-list__code">apps.shopify.com</code>.
        </div>
      </div>

      {/* ─── Step 2 ───────────────────────────────────────────────────────── */}

      <h2>Step 2 — Configure Plugin Settings</h2>

      <p>After installation, configure your CJ credentials and tax settings before copying the tracking code.</p>

      <h3>2.1 — Add Your Account IDs</h3>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>After installation completes, scroll to the bottom of the CJ Network App page and click <strong>Edit</strong>.</> },
            { n: "2", body: <>Enter the credentials provided by your CJ CIE team: <strong>Enterprise ID</strong>, <strong>Action ID</strong>, and <strong>Tag ID</strong>.</> },
          ]}
        />
      </div>

      <h3>2.2 — Configure Tax Settings</h3>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Determine the correct tax setting based on how your Shopify product prices are configured.</> },
            { n: "2", body: <>Check the <strong>tax exclusion box</strong> if your Shopify product prices <em>include</em> taxes. Leave unchecked if your product prices <em>exclude</em> taxes.</> },
          ]}
        />
      </div>

      <div className="readme-tailwind">
        <div className="callout callout--warning">
          <strong>⚠️ Important:</strong> CJ calculates commissions based on pre-tax amounts. Incorrect tax settings will cause inaccurate commission calculations for your publishers.
        </div>
      </div>

      <h3>2.3 — Save Configuration</h3>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Scroll to the bottom of the screen and click <strong>Save</strong> to apply your settings.</> },
          ]}
        />
      </div>

      <h3>2.4 — Copy Tracking Code</h3>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Locate the <strong>CJ Tracking code snippet</strong> section within the CJ Network App.</> },
            { n: "2", body: <>Click <strong>Copy To Clipboard</strong>.</> },
            { n: "3", body: <>Keep this code available — you will paste it in <strong>Step 5</strong>.</> },
          ]}
        />
      </div>

      <div className="readme-tailwind">
        <div className="callout callout--note">
          🔔 If you need custom tracking code modifications, use the script provided directly by your CJ CIE team instead of the default snippet.
        </div>
      </div>

      {/* ─── Step 3 ───────────────────────────────────────────────────────── */}

      <h2>Step 3 — Create Custom Pixel</h2>

      <p>Shopify uses a Custom Pixel to execute the CJ tracking code at the browser level. Create the pixel container before adding the tracking code.</p>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>In your Shopify Admin, navigate to <strong>Settings → Customer events</strong>.</> },
            { n: "2", body: <>Click <strong>Add custom pixel</strong> (or use the direct link provided in the CJ Network App's "Next Steps" section).</> },
            { n: "3", body: <>On the next screen, click <strong>Add custom pixel</strong> to confirm.</> },
            { n: "4", body: <>Name the pixel exactly: <code className="step-list__code">cj-network-integration-pixel</code>. The pixel name must match exactly — it is referenced during testing.</> },
            { n: "5", body: <>Click <strong>Add Pixel</strong> to create the container.</> },
          ]}
        />
      </div>

      {/* ─── Step 4 ───────────────────────────────────────────────────────── */}

      <h2>Step 4 — Configure Privacy Settings</h2>

      <p>Shopify requires privacy setting selections for all Custom Pixels. Review CJ's data practices before making your selections.</p>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Within the <code className="step-list__code">cj-network-integration-pixel</code> setup screen, review the privacy settings options presented by Shopify.</> },
            { n: "2", body: <>Select the appropriate settings for your jurisdiction. CJ uses only pseudonymized personal data for purchase attribution and does not use cookies or customer information for ad customization.</> },
          ]}
        />
      </div>

      <div className="readme-tailwind">
        <div className="callout callout--warning">
          <strong>⚠️ Important:</strong> CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements before confirming your settings.
        </div>
      </div>

      {/* ─── Step 5 ───────────────────────────────────────────────────────── */}

      <h2>Step 5 — Add Tracking Code</h2>

      <p>Paste the CJ tracking script copied in Step 2.4 into the custom pixel's code field.</p>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Within the <code className="step-list__code">cj-network-integration-pixel</code> editor, locate the <strong>Code</strong> input field.</> },
            { n: "2", body: <>Delete any pre-populated placeholder instructions from the code field.</> },
            { n: "3", body: <>Paste the custom script you copied from the <strong>CJ Tracking code snippet</strong> section in Step 2.4.</> },
            { n: "4", body: <>Click <strong>Save</strong> in the top-right corner of the menu bar.</> },
          ]}
        />
      </div>

      <div className="readme-tailwind">
        <div className="callout callout--danger">
          <strong>❗️ Do NOT</strong> copy example code shown in any screenshot. Your unique tracking script must be copied directly from the CJ Tracking section in the CJ Network App within your Shopify Admin. Using a generic or example script will result in failed tracking.
        </div>
      </div>

      {/* ─── Step 6 ───────────────────────────────────────────────────────── */}

      <h2>Step 6 — Activate Custom Pixel</h2>

      <p>After saving your tracking code, connect the pixel to make it active on your storefront.</p>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>After saving, click <strong>Connect</strong> to initialize the Custom Pixel.</> },
            { n: "2", body: <>On the confirmation dialog, click <strong>Connect</strong> again to confirm.</> },
            { n: "3", body: <>Confirm the pixel status now displays as <strong>Active</strong>.</> },
          ]}
        />
      </div>

      {/* ─── Step 7 ───────────────────────────────────────────────────────── */}

      <h2>Step 7 — Test Integration</h2>

      <p>After connecting your pixel, verify it is loading correctly before proceeding to full end-to-end testing with your CJ team.</p>

      <h3>7.1 — Verify Pixel Installation</h3>

      <p>Use Shopify's built-in Pixel Helper to confirm the pixel container is active on your storefront.</p>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>In your Shopify Admin, navigate to <strong>Settings → Customer events</strong> and open <code className="step-list__code">cj-network-integration-pixel</code>.</> },
            { n: "2", body: <>Click the <strong>Test</strong> button.</> },
            { n: "3", body: <>A new browser tab opens with your live storefront. The Pixel Helper window will appear in the corner of the page.</> },
            { n: "4", body: <>Confirm that the helper shows <code className="step-list__code">cj-network-integration-pixel</code> with a green <strong>"Loaded"</strong> status on all pages.</> },
          ]}
        />
      </div>

      <div className="readme-tailwind">
        <div className="callout callout--note">
          🔔 This test only confirms the pixel container is loading. It does not validate conversion event data or end-to-end tracking accuracy.
        </div>
      </div>

      <h3>7.2 — End-to-End Testing with Your CJ Team</h3>

      <p>Once you've confirmed the pixel is loading, work with your CJ CIE team to validate the full data flow.</p>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Work with your CJ CIE team to place test orders through your Shopify storefront using CJ affiliate links.</> },
            { n: "2", body: <>Verify that conversion events appear correctly in <strong>CJ's reporting dashboard</strong> after test orders are placed.</> },
            { n: "3", body: <>Confirm that order values, product data, and attribution all match between your <strong>Shopify Admin</strong> and CJ's records.</> },
          ]}
        />
      </div>

      {/* ─── Need Help ────────────────────────────────────────────────────── */}

      <div className="readme-tailwind">
        <div className="callout callout--info">
          🔧 <strong>Need Help?</strong> Contact your CJ Client Integration Engineer for assistance with installation, configuration, or credential questions. You can also submit a support request via the developer portal.
        </div>
      </div>

    </div>
  );
}
