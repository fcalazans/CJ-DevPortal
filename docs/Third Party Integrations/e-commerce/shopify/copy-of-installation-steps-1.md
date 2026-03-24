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

      {/* ─── Step 1 — Install the CJ Network App ─────────────────────────── */}

      <h1>Step 1 — Install the CJ Network App</h1>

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

      {/* ─── Step 2 — Configure Plugin Settings ──────────────────────────── */}

      <h1>Step 2 — Configure Plugin Settings</h1>

      <h2>2.1 — Add Your Account IDs</h2>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>After installation completes, scroll to the bottom of the CJ Network App page and click <strong>Edit</strong>.</> },
            { n: "2", body: <>Enter the credentials provided by your CJ CIE team: <strong>Enterprise ID</strong>, <strong>Action ID</strong>, and <strong>Tag ID</strong>.</> },
          ]}
        />
      </div>

      <h2>2.2 — Configure Tax Settings</h2>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Determine the correct tax setting based on how your Shopify product prices are configured.</> },
            { n: "2", body: <>Check the <strong>tax exclusion box</strong> if your Shopify product prices <em>include</em> taxes. Leave unchecked if your product prices <em>exclude</em> taxes.</> },
          ]}
        />
      </div>

      <h2>2.3 — Save Configuration</h2>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Scroll to the bottom of the screen and click <strong>Save</strong> to apply your settings.</> },
          ]}
        />
      </div>

      <h2>2.4 — Copy Tracking Code</h2>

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

      {/* ─── Step 3 — Create Custom Pixel ────────────────────────────────── */}

      <h1>Step 3 — Create Custom Pixel</h1>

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

      {/* ─── Step 4 — Configure Privacy Settings ─────────────────────────── */}

      <h1>Step 4 — Configure Privacy Settings</h1>

      <div className="readme-tailwind">
        <StepList
          color="#025450"
          steps={[
            { n: "1", body: <>Within the <code className="step-list__code">cj-network-integration-pixel</code> setup screen, review the privacy settings options presented by Shopify.</> },
            { n: "2", body: <>Select the appropriate settings for your jurisdiction. CJ uses only pseudonymized personal data for purchase attribution and does not use cookies or customer information for ad customization.</> },
          ]}
        />
      </div>

      {/* ─── Step 5 — Add Tracking Code ──────────────────────────────────── */}

      <h1>Step 5 — Add Tracking Code</h1>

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

      {/* ─── Step 6 — Activate Custom Pixel ──────────────────────────────── */}

      <h1>Step 6 — Activate Custom Pixel</h1>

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

      {/* ─── Step 7 — Test Integration ───────────────────────────────────── */}

      <h1>Step 7 — Test Integration</h1>

      <h2>7.1 — Verify Pixel Installation</h2>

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

      <h2>7.2 — End-to-End Testing with Your CJ Team</h2>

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

    </div>
  );
}
