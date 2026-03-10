---
title: Installation Guide
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

// ─────────────────────────────────────────────────────────────────────────────
// WooCommerce — Installation Guide
//
// Paste into: readme.io → WooCommerce → Installation Guide page → Edit → React/JSX block
//
// Components used on this page (all defined in your Custom Components editor):
//   IntegrationSteps, Step, ExpandableParamTable, PreflightNote
//
// No imports or exports — page content only.
// ─────────────────────────────────────────────────────────────────────────────

<div style={{ fontFamily: "'IBM Plex Sans', sans-serif", maxWidth: "820px" }}>
  {/* ── Lead paragraph ───────────────────────────────────────────────────── */}

  <p style={{ fontSize: "14px", color: "#374151", lineHeight: 1.75, margin: "0 0 20px" }}>
    Install and configure the CJ Affiliate plugin directly from your WordPress
    admin. No file uploads or custom code are required. The plugin activates
    conversion tracking automatically once your CJ credentials are entered.
  </p>

  {/* Metadata pills */}

  <div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginBottom: "32px" }}>
    {[
          { label: "~10 min",         color: "#047857" },
          { label: "WordPress Admin", color: "#0369a1" },
          { label: "CJ Credentials",  color: "#92400e" },
        ].map(({ label, color }) => (
          <span key={label} style={{
            fontFamily: "'IBM Plex Mono', monospace",
            fontSize: "11px", fontWeight: 500,
            color, background: `${color}18`, border: `1px solid ${color}30`,
            padding: "3px 10px", borderRadius: "4px", letterSpacing: "0.03em",
          }}>
            {label}
          </span>
        ))}
  </div>

  {/* ── Steps at a Glance ────────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 14px", letterSpacing: "-0.01em" }}>
    Steps at a Glance
  </h2>

  <IntegrationSteps title="Plugin Installation">
    <Step title="Access WordPress Admin" description="Navigate to /wp-admin/ and log in with administrator credentials." badge="Step 1" badgeColor="#6b7280" href="#step-1" />

    <Step title="Navigate to Plugins" description="Click &#x22;Plugins&#x22; in the sidebar, then select &#x22;Add New&#x22;." badge="Step 2" badgeColor="#6b7280" href="#step-2" />

    <Step title="Search & Install the Plugin" description="Search for &#x22;CJ Affiliate&#x22; and install &#x22;CJ Affiliate Network Integration&#x22;." badge="Step 3" badgeColor="#6b7280" href="#step-3" />

    <Step title="Activate & Configure" description="Activate the plugin, then enter your Action ID, Tag ID, and Enterprise ID." badge="Complete" badgeColor="#047857" href="#step-4" />
  </IntegrationSteps>

  {/* ── Detailed Steps ───────────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "32px 0 20px", letterSpacing: "-0.01em" }}>
    Installation Steps
  </h2>

  {/* ── Step 1 ─────────────────────────────────────────────────────────── */}

  <div id="step-1" style={{ display: "flex", gap: "16px", marginBottom: "32px", scrollMarginTop: "80px" }}>
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
      <div
        style={{
        width: "30px", height: "30px", borderRadius: "50%",
        background: "rgba(4,120,87,0.08)", border: "1px solid rgba(52,211,153,0.25)",
        display: "flex", alignItems: "center", justifyContent: "center",
      }}
      >
        <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#047857" }}>1</span>
      </div>

      <div style={{ width: "1px", flex: 1, background: "rgba(4,120,87,0.08)", marginTop: "6px" }} />
    </div>

    <div style={{ flex: 1, paddingTop: "5px" }}>
      <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#0f172a", margin: "0 0 4px" }}>
        Access WordPress Admin
      </h3>

      <p style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", color: "#6b7280", margin: "0 0 12px" }}>
        Step 1 of 4
      </p>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
        Open your web browser and navigate to your store's WordPress admin panel.
        You must be logged in as an Administrator to install plugins.
      </p>

      <div
        style={{
        background: "#f8fafc", border: "1px solid rgba(51,65,85,0.5)",
        borderLeft: "3px solid #047857", borderRadius: "6px", padding: "12px 16px", marginBottom: "14px",
      }}
      >
        <div style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 600, color: "#6b7280", textTransform: "uppercase", letterSpacing: "0.08em", marginBottom: "7px" }}>
          WordPress Admin URL
        </div>

        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "13px", color: "#065f46", display: "block", wordBreak: "break-all" }}>
          https\://\[yourstore.com]/wp-admin/
        </code>
      </div>

      <div
        style={{
        background: "rgba(3,105,161,0.06)", border: "1px solid rgba(56,189,248,0.2)",
        borderLeft: "3px solid #0369a1", borderRadius: "6px", padding: "12px 16px",
      }}
      >
        <div style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
          Admin Access Required
        </div>

        <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
          Only the <strong>Administrator</strong> role can install and activate
          plugins. Editor and Shop Manager roles do not have this permission by
          default.
        </p>
      </div>
    </div>
  </div>

  {/* ── Step 2 ─────────────────────────────────────────────────────────── */}

  {/* 📷 Visual Aid: Screenshot of the WordPress left sidebar with "Plugins" expanded and "Add New" highlighted */}

  <div id="step-2" style={{ display: "flex", gap: "16px", marginBottom: "32px", scrollMarginTop: "80px" }}>
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
      <div
        style={{
        width: "30px", height: "30px", borderRadius: "50%",
        background: "rgba(4,120,87,0.08)", border: "1px solid rgba(52,211,153,0.25)",
        display: "flex", alignItems: "center", justifyContent: "center",
      }}
      >
        <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#047857" }}>2</span>
      </div>

      <div style={{ width: "1px", flex: 1, background: "rgba(4,120,87,0.08)", marginTop: "6px" }} />
    </div>

    <div style={{ flex: 1, paddingTop: "5px" }}>
      <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#0f172a", margin: "0 0 4px" }}>
        Navigate to Plugins
      </h3>

      <p style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", color: "#6b7280", margin: "0 0 12px" }}>
        Step 2 of 4
      </p>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
        From the WordPress admin sidebar, open the plugin installation screen.
      </p>

      <ol style={{ margin: "0", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "8px" }}>
        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          In the left sidebar, click{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>Plugins</code>
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Select{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>Add New</code>{" "}
          from the submenu
        </li>
      </ol>
    </div>
  </div>

  {/* ── Step 3 ─────────────────────────────────────────────────────────── */}

  {/* 📷 Visual Aid: Screenshot of WordPress plugin search results showing the "CJ Affiliate Network Integration" card with Install Now button */}

  <div id="step-3" style={{ display: "flex", gap: "16px", marginBottom: "32px", scrollMarginTop: "80px" }}>
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
      <div
        style={{
        width: "30px", height: "30px", borderRadius: "50%",
        background: "rgba(4,120,87,0.08)", border: "1px solid rgba(52,211,153,0.25)",
        display: "flex", alignItems: "center", justifyContent: "center",
      }}
      >
        <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#047857" }}>3</span>
      </div>

      <div style={{ width: "1px", flex: 1, background: "rgba(4,120,87,0.08)", marginTop: "6px" }} />
    </div>

    <div style={{ flex: 1, paddingTop: "5px" }}>
      <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#0f172a", margin: "0 0 4px" }}>
        Search & Install the Plugin
      </h3>

      <p style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", color: "#6b7280", margin: "0 0 12px" }}>
        Step 3 of 4
      </p>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
        Use the WordPress plugin directory search bar to find the official CJ
        Affiliate plugin.
      </p>

      <ol style={{ margin: "0 0 14px", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "8px" }}>
        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          In the search bar, type{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>CJ Affiliate</code>
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Locate the plugin:{" "}
          <strong>CJ Affiliate Network Integration</strong>
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Click{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>Install Now</code>{" "}
          next to the correct plugin
        </li>
      </ol>

      <div
        style={{
        background: "rgba(146,64,14,0.06)", border: "1px solid rgba(251,191,36,0.25)",
        borderLeft: "3px solid #b45309", borderRadius: "6px", padding: "12px 16px",
      }}
      >
        <div style={{ fontSize: "11px", fontWeight: 700, color: "#92400e", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
          Verify the Publisher
        </div>

        <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
          Confirm the plugin publisher is <strong>CJ Affiliate</strong> before
          installing. Several third-party plugins use similar names. The official
          plugin slug is{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>cj-affiliate-network-integration</code>.
        </p>
      </div>
    </div>
  </div>

  {/* ── Step 4 ─────────────────────────────────────────────────────────── */}

  <div id="step-4" style={{ display: "flex", gap: "16px", marginBottom: "36px", scrollMarginTop: "80px" }}>
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
      <div
        style={{
        width: "30px", height: "30px", borderRadius: "50%",
        background: "rgba(4,120,87,0.10)", border: "1px solid rgba(52,211,153,0.4)",
        display: "flex", alignItems: "center", justifyContent: "center",
      }}
      >
        <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#047857" }}>4</span>
      </div>
    </div>

    <div style={{ flex: 1, paddingTop: "5px" }}>
      <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#0f172a", margin: "0 0 4px" }}>
        Activate the Plugin
      </h3>

      <p style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", color: "#6b7280", margin: "0 0 12px" }}>
        Step 4 of 4
      </p>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
        After installation completes, activate the plugin to enable it on your store.
      </p>

      <ol style={{ margin: "0 0 14px", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "8px" }}>
        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Click the{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>Activate</code>{" "}
          button
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          A CJ Affiliate menu item now appears in your WordPress admin sidebar
        </li>
      </ol>

      <div
        style={{
        background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)",
        borderLeft: "3px solid #047857", borderRadius: "6px", padding: "12px 16px",
      }}
      >
        <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
          Plugin Active
        </div>

        <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
          Go to{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>Plugins → Installed Plugins</code>{" "}
          and confirm the CJ Affiliate plugin status shows{" "}
          <strong>Active</strong> before proceeding to configuration.
        </p>
      </div>
    </div>
  </div>

  {/* ── Plugin Configuration ─────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 10px", letterSpacing: "-0.01em" }}>
    Plugin Configuration
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 14px" }}>
    After activating the plugin, enter your CJ credentials in the plugin settings
    screen. All three values are required — conversion tracking will not function
    without them.
  </p>

  <div
    style={{
    background: "rgba(91,33,182,0.06)", border: "1px solid rgba(167,139,250,0.2)",
    borderLeft: "3px solid #5b21b6", borderRadius: "6px", padding: "12px 16px", marginBottom: "16px",
  }}
  >
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#5b21b6", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      Where to Find Your Credentials
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
      Log in to <strong>cj.com</strong> and navigate to{" "}
      <strong>Account Settings → Tracking Setup</strong>. If you cannot locate
      these values, contact your <strong>CJ Client Integration Engineer</strong>.
    </p>
  </div>

  {/* 📷 Visual Aid: Annotated screenshot of the CJ Affiliate plugin settings screen in WordPress admin, with each field labelled */}

  <ExpandableParamTable
    params={[
      {
        name: "Action ID",
        description: "Your CJ purchase action ID. Identifies the conversion event reported to CJ for each completed WooCommerce order.",
        required: "Required",
        expandable: true,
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
        expandable: true,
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
        expandable: true,
        details: {
          type: "Integer",
          format: "Numeric",
          examples: [{ value: "2222" }],
          note: "Located in your CJ account under Account Settings → Tracking Setup.",
        },
      },
    ]}
  />

  {/* ── Testing ──────────────────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "32px 0 10px", letterSpacing: "-0.01em" }}>
    Testing Your Integration
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
    After installation and configuration, validate the setup before activating
    live affiliate traffic. Confirm that conversion tags fire correctly and all
    order values are captured accurately.
  </p>

  <h3 style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", margin: "0 0 10px" }}>
    Pre-Testing Checklist
  </h3>

  {/* 📷 Visual Aid: Annotated DevTools screenshot showing the CJ conversion tag firing on the WooCommerce order confirmation page */}

  <PreflightNote
    items={[
      "Plugin installed and showing Active status in WordPress.",
      "Action ID, Tag ID, and Enterprise ID entered and saved in plugin settings.",
      "CJ Client Integration Engineer notified and available to assist.",
      "Browser cookies and cache cleared — or testing in Incognito / Private mode.",
      "Test purchase completed end-to-end: affiliate link click → product → checkout → order confirmation.",
    ]}
  />

  <div
    style={{
    background: "rgba(3,105,161,0.06)", border: "1px solid rgba(56,189,248,0.2)",
    borderLeft: "3px solid #0369a1", borderRadius: "6px", padding: "12px 16px", marginBottom: "32px",
  }}
  >
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      Validation Support
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
      Work with your <strong>CJ Client Integration Engineer</strong> to verify
      that tags fire on the correct pages and that order values (revenue, item
      count, order ID) populate dynamically. See the{" "}

      <a href="/docs/how-to-validate-woocommerce-plugin-installation" style={{ color: "#0369a1", textDecoration: "none" }}>
        How to Validate WooCommerce Plugin Installation
      </a>

      {" "}

      guide for the full QA process.
    </p>
  </div>

  {/* ── Next Steps ───────────────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 14px", letterSpacing: "-0.01em" }}>
    Next Steps
  </h2>

  <IntegrationSteps title="After Installation">
    <Step title="How to Validate WooCommerce Plugin Installation" description="Step-by-step QA process to confirm tags are firing and order data is accurate." badge="Next" badgeColor="#0369a1" href="/docs/how-to-validate-woocommerce-plugin-installation" />

    <Step title="Troubleshooting & QA" description="Resolve common issues: missing cookies, duplicate conversion tags, or incorrect order values." badge="Reference" badgeColor="#374151" href="/docs/woocommerce-troubleshooting" />

    <Step title="Set Up Concurrent Tracking" description="Add a server-side method (S2S Postback or New Orders API) alongside the plugin for more resilient tracking." badge="Recommended" badgeColor="#92400e" href="/docs/concurrent-tracking" />
  </IntegrationSteps>

  {/* ── Need Help ────────────────────────────────────────────────────────── */}

  <div
    style={{
    background: "linear-gradient(135deg, rgba(52,211,153,0.06) 0%, rgba(56,189,248,0.04) 100%)",
    border: "1px solid rgba(52,211,153,0.25)",
    borderRadius: "10px", padding: "20px 24px",
    display: "flex", gap: "16px", alignItems: "flex-start",
  }}
  >
    <span style={{ fontSize: "22px" }}>🔧</span>

    <div>
      <div style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", marginBottom: "6px" }}>
        Need Help?
      </div>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.65, margin: 0 }}>
        Contact your{" "}
        <strong style={{ color: "#065f46" }}>CJ Client Integration Engineer</strong>{" "}
        for assistance with installation, configuration, or credential questions.
        You can also{" "}

        <a href="/docs/submitting-a-support-request" style={{ color: "#0369a1", textDecoration: "none" }}>
          submit a support request
        </a>

        {" "}

        via the developer portal.
      </p>
    </div>
  </div>
</div>
