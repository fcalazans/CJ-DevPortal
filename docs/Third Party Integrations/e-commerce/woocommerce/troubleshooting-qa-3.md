---
title: Troubleshooting & QA
deprecated: false
hidden: true
metadata:
  robots: index
---
### Common Issues

<br />

// ─────────────────────────────────────────────────────────────────────────────
// WooCommerce — Troubleshooting & QA
//
// Paste into: readme.io → WooCommerce → Troubleshooting & QA page
//             → Edit → React/JSX block
//
// Components used on this page (all defined in your Custom Components editor):
//   FeatureGrid, FeatureWhite, SectionWhite, PreflightNote,
//   IntegrationSteps, Step
//
// No imports or exports — page content only.
// ─────────────────────────────────────────────────────────────────────────────

<div style={{ fontFamily: "'IBM Plex Sans', sans-serif", maxWidth: "820px" }}>
  {/* ── Lead paragraph ───────────────────────────────────────────────────── */}

  <p style={{ fontSize: "14px", color: "#374151", lineHeight: 1.75, margin: "0 0 20px" }}>
    Use this guide to diagnose and resolve common issues with the CJ Affiliate
    WooCommerce plugin. Each section describes the likely cause of a problem
    and the specific steps to fix it. If an issue persists after following the
    steps below, contact your CJ Client Integration Engineer.
  </p>

  {/* ── Metadata pills ───────────────────────────────────────────────────── */}

  <div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginBottom: "32px" }}>
    {[
          { label: "Plugin Active",        color: "#047857" },
          { label: "Admin Access",         color: "#0369a1" },
          { label: "3 Common Issues",      color: "#92400e" },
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

  {/* ── Issue categories overview ────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 10px", letterSpacing: "-0.01em" }}>
    Common Issues
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
    Jump to the section that matches your problem.
  </p>

  {/* 📷 Visual Aid: Annotated screenshot of the WordPress admin plugin list showing the
        plugin status column — Active vs Inactive — would help readers confirm state instantly */}

  <FeatureGrid>
    <FeatureWhite icon="🔍" title="Plugin Not in Search Results" description="The CJ Affiliate plugin does not appear when searching the WordPress plugin directory." />

    <FeatureWhite icon="📡" title="Tracking Not Working" description="The conversion tag is not firing, or order data is missing or inaccurate in CJ reporting." />

    <FeatureWhite icon="🔗" title="Test Links Not Working" description="Clicking a test link does not start a valid CJ session, or the test order is not being recorded." />
  </FeatureGrid>

  {/* ── Pre-Troubleshooting Checklist ────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "8px 0 10px", letterSpacing: "-0.01em" }}>
    Before You Troubleshoot
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 14px" }}>
    Confirm each of the following before working through the issue-specific
    sections. Most tracking problems are caused by one of these conditions.
  </p>

  <PreflightNote
    items={[
      "Plugin is installed and shows Active status under Plugins → Installed Plugins in WordPress admin.",
      "Action ID, Tag ID, and Enterprise ID are entered correctly and saved in the CJ Affiliate plugin settings screen.",
      "You are testing in a fresh Incognito or Private browser window — do not test in a logged-in session with cached cookies.",
      "Browser cache and cookies have been fully cleared before each test.",
      "You are clicking the CJ test link before navigating to any product or checkout page.",
      "Your site's Content Security Policy (CSP) allowlists all required CJ domains: mczbf.com, cj.dotomi.com, emjcd.com, and *.cj.com.",
      "All affiliate landing pages accept and pass through the cjdata URL parameter without stripping or redirecting it.",
    ]}
  />

  {/* ══════════════════════════════════════════════════════════════════════════
        ISSUE 1 — PLUGIN NOT IN SEARCH
    ══════════════════════════════════════════════════════════════════════════ */}

  <SectionWhite anchor="issue-plugin-search">
    <div style={{ display: "flex", alignItems: "center", gap: "10px", marginBottom: "14px" }}>
      <span style={{ fontSize: "20px" }}>🔍</span>

      <h2 style={{ fontSize: "16px", fontWeight: 700, color: "#0f172a", margin: 0, letterSpacing: "-0.01em" }}>
        Plugin Not Appearing in Search
      </h2>
    </div>

    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
      The CJ Affiliate plugin does not appear when searching "CJ Affiliate" in
      the WordPress Add Plugins screen.
    </p>

    {/* Cause */}

    <div
      style={{
      background: "rgba(146,64,14,0.06)", border: "1px solid rgba(146,64,14,0.2)",
      borderLeft: "3px solid #b45309", borderRadius: "6px",
      padding: "12px 16px", marginBottom: "16px",
    }}
    >
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#92400e", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        Likely Cause
      </div>

      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        The search query does not exactly match the plugin name, or you have
        located a third-party plugin with a similar name rather than the
        official CJ Affiliate plugin.
      </p>
    </div>

    {/* Fix */}

    <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "8px" }}>
      How to Fix
    </div>

    <ol style={{ margin: "0 0 16px", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "8px" }}>
      <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
        In the WordPress Add Plugins screen, search for{" "}
        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>CJ Affiliate</code>{" "}
        exactly — include the space between the two words.
      </li>

      <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
        In the results, look for the plugin titled{" "}
        <strong>CJ Affiliate Network Integration</strong>. Confirm the
        publisher is <strong>CJ Affiliate</strong> before installing.
      </li>

      <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
        If the plugin still does not appear, search by its slug directly:{" "}
        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>cj-affiliate-network-integration</code>.
      </li>

      <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
        Alternatively, download the plugin directly from{" "}

        <a href="https://wordpress.org/plugins/cj-affiliate-network-integration/" style={{ color: "#0369a1", textDecoration: "none" }}>
          wordpress.org/plugins
        </a>

        {" "}

        and install it manually via{" "}
        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>Plugins → Add New → Upload Plugin</code>.
      </li>
    </ol>

    <div
      style={{
      background: "rgba(91,33,182,0.06)", border: "1px solid rgba(91,33,182,0.2)",
      borderLeft: "3px solid #5b21b6", borderRadius: "6px", padding: "10px 14px",
    }}
    >
      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        💡 Several third-party plugins use names that closely resemble the
        official plugin. Always verify both the plugin title{" "}
        <strong>and</strong> the publisher before clicking Install.
      </p>
    </div>
  </SectionWhite>

  {/* ══════════════════════════════════════════════════════════════════════════
        ISSUE 2 — TRACKING NOT WORKING
    ══════════════════════════════════════════════════════════════════════════ */}

  <SectionWhite anchor="issue-tracking">
    <div style={{ display: "flex", alignItems: "center", gap: "10px", marginBottom: "14px" }}>
      <span style={{ fontSize: "20px" }}>📡</span>

      <h2 style={{ fontSize: "16px", fontWeight: 700, color: "#0f172a", margin: 0, letterSpacing: "-0.01em" }}>
        Tracking Not Working
      </h2>
    </div>

    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
      The CJ conversion tag is not firing on the order confirmation page, or
      orders are not appearing in CJ reporting after a completed purchase.
    </p>

    {/* Sub-issue: credentials */}

    <div style={{ marginBottom: "20px" }}>
      <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
        <div
          style={{
          width: "20px", height: "20px", borderRadius: "50%", flexShrink: 0,
          background: "rgba(4,120,87,0.1)", border: "1px solid rgba(4,120,87,0.25)",
          display: "flex", alignItems: "center", justifyContent: "center",
        }}
        >
          <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 700, color: "#047857" }}>A</span>
        </div>

        <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a" }}>Verify credentials are correct</div>
      </div>

      <div style={{ paddingLeft: "28px" }}>
        <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 10px" }}>
          Incorrect credentials are the most common cause of tracking failures.
          Even a single transposed digit will prevent conversions from
          reporting.
        </p>

        <ol style={{ margin: "0", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "6px" }}>
          <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
            Go to your WordPress admin and open the CJ Affiliate plugin
            settings screen.
          </li>

          <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
            Log in to{" "}
            <a href="https://www.cj.com" style={{ color: "#0369a1", textDecoration: "none" }}>cj.com</a>{" "}
            and navigate to{" "}
            <strong>Account Settings → Tracking Setup</strong>.
          </li>

          <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
            Carefully compare and re-enter your{" "}
            <strong>Action ID</strong>, <strong>Tag ID</strong>, and{" "}
            <strong>Enterprise ID</strong> — copying directly from CJAM to
            avoid transcription errors.
          </li>

          <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
            Save the settings and run a new test order.
          </li>
        </ol>
      </div>
    </div>

    {/* Divider */}

    <div style={{ borderTop: "1px solid #e2e8f0", margin: "4px 0 20px" }} />

    {/* Sub-issue: CSP */}

    <div style={{ marginBottom: "20px" }}>
      <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
        <div
          style={{
          width: "20px", height: "20px", borderRadius: "50%", flexShrink: 0,
          background: "rgba(3,105,161,0.08)", border: "1px solid rgba(3,105,161,0.2)",
          display: "flex", alignItems: "center", justifyContent: "center",
        }}
        >
          <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 700, color: "#0369a1" }}>B</span>
        </div>

        <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a" }}>Check CSP domain allowlist</div>
      </div>

      <div style={{ paddingLeft: "28px" }}>
        <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 10px" }}>
          If your site uses a Content Security Policy (CSP), CJ tracking scripts
          will be blocked unless all required CJ domains are explicitly
          allowlisted. Blocked scripts produce no error visible to the user —
          the tag simply does not fire.
        </p>

        {/* CSP domains table */}

        <div style={{ borderRadius: "6px", overflow: "hidden", border: "1px solid #e2e8f0", marginBottom: "12px" }}>
          <div
            style={{
            padding: "7px 14px", background: "#f1f5f9", borderBottom: "1px solid #e2e8f0",
            fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px",
            fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#6b7280",
          }}
          >
            Required CSP Domains
          </div>

          {["mczbf.com", "cj.dotomi.com", "emjcd.com", "*.cj.com"].map((domain, i, arr) => (
                      <div key={domain} style={{
                        padding: "8px 16px",
                        borderBottom: i < arr.length - 1 ? "1px solid #f1f5f9" : "none",
                        display: "flex", alignItems: "center", gap: "10px",
                      }}>
                        <span style={{ color: "#6b7280", fontSize: "10px", flexShrink: 0 }}>›</span>
                        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", color: "#047857" }}>
                          {domain}
                        </code>
                      </div>
                    ))}
        </div>

        <div
          style={{
          background: "rgba(3,105,161,0.06)", border: "1px solid rgba(3,105,161,0.2)",
          borderLeft: "3px solid #0369a1", borderRadius: "6px", padding: "10px 14px",
        }}
        >
          <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
            Add these domains to both{" "}
            <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "1px 5px", color: "#047857" }}>script-src</code>{" "}
            and{" "}
            <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "1px 5px", color: "#047857" }}>connect-src</code>{" "}
            in your CSP header. CSP is typically configured in your web server
            (Nginx / Apache), CDN (Cloudflare, Fastly), or a WordPress security
            plugin.
          </p>
        </div>
      </div>
    </div>

    {/* Divider */}

    <div style={{ borderTop: "1px solid #e2e8f0", margin: "4px 0 20px" }} />

    {/* Sub-issue: cjdata */}

    <div>
      <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
        <div
          style={{
          width: "20px", height: "20px", borderRadius: "50%", flexShrink: 0,
          background: "rgba(146,64,14,0.08)", border: "1px solid rgba(146,64,14,0.2)",
          display: "flex", alignItems: "center", justifyContent: "center",
        }}
        >
          <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 700, color: "#92400e" }}>C</span>
        </div>

        <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a" }}>Confirm cjdata parameter acceptance</div>
      </div>

      <div style={{ paddingLeft: "28px" }}>
        <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 10px" }}>
          CJ appends a{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>cjdata</code>{" "}
          parameter to affiliate links for GDPR compliance. If your landing
          pages strip or redirect URL parameters, this value will be lost and
          tracking will not function correctly.
        </p>

        <ol style={{ margin: "0 0 12px", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "6px" }}>
          <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
            Click a test link and inspect the URL on your landing page.
            Confirm{" "}
            <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>cjdata</code>{" "}
            is still present in the address bar after any redirects complete.
          </li>

          <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
            If the parameter is stripped, check your redirect rules, URL
            canonicalization settings, and any security or caching plugins that
            may filter query parameters.
          </li>
        </ol>

        <div style={{ borderRadius: "6px", border: "1px solid #e2e8f0", overflow: "hidden" }}>
          <div
            style={{
            padding: "7px 14px", background: "#f1f5f9", borderBottom: "1px solid #e2e8f0",
            fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px",
            fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#6b7280",
          }}
          >
            Expected URL Format
          </div>

          <div style={{ padding: "12px 16px", background: "#f8fafc" }}>
            <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", color: "#065f46", wordBreak: "break-all", lineHeight: 1.6, display: "block" }}>
              [https://www.yourstore.com/landing?cjdata=MXxOfDB8WXww](https://www.yourstore.com/landing?cjdata=MXxOfDB8WXww)
            </code>
          </div>
        </div>
      </div>
    </div>
  </SectionWhite>

  {/* ══════════════════════════════════════════════════════════════════════════
        ISSUE 3 — TEST LINKS NOT WORKING
    ══════════════════════════════════════════════════════════════════════════ */}

  <SectionWhite anchor="issue-test-links">
    <div style={{ display: "flex", alignItems: "center", gap: "10px", marginBottom: "14px" }}>
      <span style={{ fontSize: "20px" }}>🔗</span>

      <h2 style={{ fontSize: "16px", fontWeight: 700, color: "#0f172a", margin: 0, letterSpacing: "-0.01em" }}>
        Test Links Not Working
      </h2>
    </div>

    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
      Clicking a test link does not produce a valid CJ session, or test orders
      are not appearing in CJ reporting after checkout.
    </p>

    {/* Cause */}

    <div
      style={{
      background: "rgba(146,64,14,0.06)", border: "1px solid rgba(146,64,14,0.2)",
      borderLeft: "3px solid #b45309", borderRadius: "6px",
      padding: "12px 16px", marginBottom: "16px",
    }}
    >
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#92400e", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        Likely Causes
      </div>

      <ul style={{ margin: 0, paddingLeft: "16px", display: "flex", flexDirection: "column", gap: "5px" }}>
        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          An existing browser cookie or cached session from a previous visit is
          overriding the test link's CJ click ID.
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          You navigated directly to a product or checkout URL instead of
          starting by clicking the test link.
        </li>
      </ul>
    </div>

    {/* 📷 Visual Aid: Animated GIF or screenshot sequence showing the correct test flow:
            test link → landing page with cjdata param → product → cart → confirmation */}

    {/* Fix steps */}

    <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "8px" }}>
      How to Fix
    </div>

    <ol style={{ margin: "0 0 16px", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "8px" }}>
      <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
        <strong>Clear all browser cache and cookies completely</strong> before
        each test — including cookies from previous test sessions. Alternatively,
        open a brand new Incognito or Private browser window.
      </li>

      <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
        <strong>Always start each test by clicking the test link.</strong> Do
        not type your store's URL directly into the address bar. The test link
        must be the first URL you visit so that CJ's click ID is written into
        the session cookie.
      </li>

      <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
        After clicking the test link, verify{" "}
        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>cjdata</code>{" "}
        is visible in the landing page URL. If it is missing, revisit the{" "}
        <strong>cjdata parameter acceptance</strong> fix in the Tracking Not
        Working section above.
      </li>

      <li style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6 }}>
        Complete the purchase end-to-end — do not skip any steps between the
        test link click and the order confirmation page.
      </li>
    </ol>

    <div
      style={{
      background: "rgba(91,33,182,0.06)", border: "1px solid rgba(91,33,182,0.2)",
      borderLeft: "3px solid #5b21b6", borderRadius: "6px", padding: "10px 14px",
    }}
    >
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#5b21b6", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "4px" }}>
        Need a new test link?
      </div>

      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        Generate one using the <strong>Tag Testing Tool</strong> in CJ Account
        Manager (CJAM), or ask your{" "}
        <strong>CJ Client Integration Engineer</strong> to provide one. See the{" "}

        <a href="/docs/how-to-validate-woocommerce-plugin-installation" style={{ color: "#0369a1", textDecoration: "none" }}>
          How to Validate WooCommerce Plugin Installation
        </a>

        {" "}

        guide for full test order instructions.
      </p>
    </div>
  </SectionWhite>

  {/* ── Still Stuck ──────────────────────────────────────────────────────── */}

  <div
    style={{
    background: "rgba(146,64,14,0.06)", border: "1px solid rgba(146,64,14,0.2)",
    borderLeft: "3px solid #b45309", borderRadius: "6px",
    padding: "14px 16px", margin: "0 0 36px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}
  >
    <span style={{ fontSize: "18px", flexShrink: 0, marginTop: "1px" }}>⚠️</span>

    <div>
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#92400e", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        Issue Not Resolved?
      </div>

      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
        Do <strong>not</strong> modify or remove any existing tracking
        configurations without first consulting your{" "}
        <strong>CJ Client Integration Engineer</strong>. Uncoordinated changes
        to production tracking can break live affiliate reporting. Submit a
        support request and include your WordPress version, plugin version, and
        a description of the symptoms you are seeing.
      </p>
    </div>
  </div>

  {/* ── Next Steps ───────────────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 14px", letterSpacing: "-0.01em" }}>
    Related Guides
  </h2>

  <IntegrationSteps title="WooCommerce Resources">
    <Step title="Installation Guide" description="Step-by-step plugin installation, configuration, and credential entry." badge="Setup" badgeColor="#047857" href="/docs/woocommerce-installation-guide" />

    <Step title="How to Validate WooCommerce Plugin Installation" description="Place test orders and submit results to CJ for sign-off before going live." badge="Validation" badgeColor="#0369a1" href="/docs/how-to-validate-woocommerce-plugin-installation" />

    <Step title="WooCommerce Overview" description="Pre-integration setup: cjdata parameter acceptance and CSP configuration." badge="Reference" badgeColor="#6b7280" href="/docs/woocommerce-overview" />

    <Step title="Set Up Concurrent Tracking" description="Add a server-side tracking method alongside the plugin for more resilient attribution." badge="Recommended" badgeColor="#92400e" href="/docs/concurrent-tracking" />
  </IntegrationSteps>

  {/* ── Need Help footer ─────────────────────────────────────────────────── */}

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
        for any issue not resolved by this guide. You can also{" "}

        <a href="/docs/submitting-a-support-request" style={{ color: "#0369a1", textDecoration: "none" }}>
          submit a support request
        </a>

        {" "}

        via the developer portal — include your WordPress version, plugin
        version, and a clear description of the symptoms for fastest resolution.
      </p>
    </div>
  </div>
</div>
