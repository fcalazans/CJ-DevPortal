---
title: WooCommerce
deprecated: false
hidden: true
icon: fab fa-wordpress-simple
link:
  new_tab: false
metadata:
  title: 'CJ Affiliate WooCommerce Plugin: Pre-Integration Setup & Prerequisites Guide'
  description: >-
    Complete pre-integration guide for CJ Affiliate WooCommerce plugin -
    includes cjdata parameter configuration, Content Security Policy setup, and
    prerequisites for accurate conversion tracking on WordPress stores
  keywords:
    - WooCommerce CJ Affiliate plugin
    - CJ Affiliate WooCommerce integration
    - WordPress affiliate tracking
    - WooCommerce conversion tracking
    - CJ WooCommerce setup
    - Affiliate attribution WooCommerce
    - Content Security Policy CSP
    - WooCommerce plugin configuration
    - CJ Universal Tag WooCommerce
    - How to install CJ on WooCommerce
    - WordPress e-commerce affiliate tracking
    - cjdata parameter configuration
  robots: index
---
<div style={{ fontFamily: "'IBM Plex Sans', sans-serif", maxWidth: "820px" }}>
  {/* ── Lead paragraph ───────────────────────────────────────────────────── */}

  <p style={{ fontSize: "14px", color: "#374151", lineHeight: 1.75, margin: "0 0 20px" }}>
    This guide walks you through integrating the CJ Affiliate WooCommerce plugin
    into your WordPress e-commerce site. The CJ tag integration provides
    long-term tracking capabilities, enabling accurate commission tracking and
    real-time transparency for your affiliate marketing program.
  </p>

  {/* ── What the Plugin Delivers ─────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 10px", letterSpacing: "-0.01em" }}>
    What the Plugin Delivers
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
    Once installed and configured, the CJ Affiliate plugin automates all
    required tracking touchpoints for your WooCommerce store — no custom code
    required.
  </p>

  {/* 📷 Visual Aid: Diagram — affiliate click → WooCommerce store → CJ network reporting */}

  <FeatureGrid>
    <TrackingMethod icon="🔗" title="Affiliate Attribution" description="Captures CJ click IDs from affiliate traffic and stores them for accurate last-click and cross-channel attribution." />

    <TrackingMethod icon="📊" title="Conversion Tracking" description="Automatically fires conversion tags on order confirmation pages, reporting completed transactions to the CJ network." />

    <TrackingMethod icon="🔍" title="Real-Time Transparency" description="Sends order data to CJ in real time so publishers and advertisers can monitor performance without reporting delays." />

    <TrackingMethod icon="⚙️" title="No-Code Setup" description="Install directly from the WordPress plugin directory and configure with your CJ credentials — no custom development needed." />
  </FeatureGrid>

  {/* ── Important warning ────────────────────────────────────────────────── */}

  <div
    style={{
    background: "rgba(146,64,14,0.06)",
    border: "1px solid rgba(251,191,36,0.25)",
    borderLeft: "3px solid #b45309",
    borderRadius: "6px",
    padding: "14px 16px",
    margin: "8px 0 28px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}
  >
    <span style={{ fontSize: "16px", flexShrink: 0, marginTop: "1px" }}>⚠️</span>

    <div>
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#92400e", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        Important
      </div>

      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
        Do <strong>not</strong> remove or modify existing tracking solutions
        during integration unless explicitly instructed by your Client
        Integration Engineer. Changes to production tracking can negatively
        impact your affiliate program performance and commission reporting.
      </p>
    </div>
  </div>

  {/* ── Prerequisites ────────────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 10px", letterSpacing: "-0.01em" }}>
    Prerequisites
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
    Before starting the integration process, confirm you have the following
    access and credentials available.
  </p>

  <PreflightNote
    items={[
      "WordPress Administrator access to your WooCommerce store — the Administrator role is required to install and activate plugins.",
      "Action ID — your CJ purchase action identifier, used to report conversion events for completed WooCommerce orders.",
      "Tag ID — your CJ tracking tag identifier, used by the Universal Tag to attribute affiliate-driven traffic.",
      "Enterprise ID — your CJ advertiser enterprise identifier, links the plugin configuration to your CJ account.",
    ]}
  />

  {/* Don't have credentials callout */}

  <div
    style={{
    background: "rgba(91,33,182,0.06)",
    border: "1px solid rgba(167,139,250,0.2)",
    borderLeft: "3px solid #5b21b6",
    borderRadius: "6px",
    padding: "14px 16px",
    margin: "0 0 32px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}
  >
    <span style={{ fontSize: "16px", flexShrink: 0, marginTop: "1px" }}>💡</span>

    <div>
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#5b21b6", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        Don't Have Your Credentials?
      </div>

      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
        Contact your <strong>Client Integration Engineer</strong> to obtain your
        Action ID, Enterprise ID, and Tag ID before proceeding. These values are
        also available in your CJ account under{" "}
        <strong>Account Settings → Tracking Setup</strong>.
      </p>
    </div>
  </div>

  {/* ── Pre-Integration Setup ────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 10px", letterSpacing: "-0.01em" }}>
    Pre-Integration Setup
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 20px" }}>
    Complete these two configuration steps on your site{" "}
    <strong style={{ color: "#0f172a" }}>before</strong> installing the plugin.
    Both ensure CJ tracking operates correctly in your environment.
  </p>

  {/* Step 1 — cjdata */}

  <div style={{ display: "flex", gap: "16px", marginBottom: "28px" }}>
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "28px" }}>
      <div
        style={{
        width: "28px", height: "28px", borderRadius: "50%",
        background: "rgba(4,120,87,0.08)", border: "1px solid rgba(52,211,153,0.25)",
        display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0,
      }}
      >
        <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", fontWeight: 700, color: "#047857" }}>1</span>
      </div>

      <div style={{ width: "1px", flex: 1, background: "rgba(4,120,87,0.08)", marginTop: "6px" }} />
    </div>

    <div style={{ flex: 1, paddingTop: "4px" }}>
      <h3 style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", margin: "0 0 10px" }}>
        Accept the cjdata URL Parameter
      </h3>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
        CJ passes a URL parameter called{" "}
        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>cjdata</code>{" "}
        on all affiliate links for GDPR compliance. This parameter carries
        consent information required for CJ's tracking solution to operate
        within data privacy regulations.
      </p>

      <div
        style={{
        background: "rgba(3,105,161,0.06)", border: "1px solid rgba(56,189,248,0.2)",
        borderLeft: "3px solid #0369a1", borderRadius: "6px",
        padding: "12px 16px", marginBottom: "14px",
      }}
      >
        <div style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
          Action Required
        </div>

        <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
          Ensure all landing pages where affiliates drive traffic can accept and
          pass through the{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>cjdata</code>{" "}
          URL parameter without stripping or redirecting it.
        </p>
      </div>

      <div
        style={{
        background: "#f8fafc", border: "1px solid rgba(51,65,85,0.5)",
        borderLeft: "3px solid #047857", borderRadius: "6px", padding: "12px 16px",
      }}
      >
        <div style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 600, color: "#6b7280", textTransform: "uppercase", letterSpacing: "0.08em", marginBottom: "7px" }}>
          Example URL
        </div>

        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "13px", color: "#065f46", display: "block", wordBreak: "break-all", lineHeight: 1.5 }}>
          [https://www.yourstore.com/landing?cjdata=MXxOfDB8WXww](https://www.yourstore.com/landing?cjdata=MXxOfDB8WXww)
        </code>
      </div>
    </div>
  </div>

  {/* Step 2 — CSP */}

  <div style={{ display: "flex", gap: "16px", marginBottom: "32px" }}>
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "28px" }}>
      <div
        style={{
        width: "28px", height: "28px", borderRadius: "50%",
        background: "rgba(4,120,87,0.08)", border: "1px solid rgba(52,211,153,0.25)",
        display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0,
      }}
      >
        <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", fontWeight: 700, color: "#047857" }}>2</span>
      </div>
    </div>

    <div style={{ flex: 1, paddingTop: "4px" }}>
      <h3 style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", margin: "0 0 10px" }}>
        Configure Content Security Policy (CSP)
      </h3>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
        If your website uses a Content Security Policy header, you must
        allowlist the following CJ domains. Without these entries, CSP will
        block CJ tracking scripts from loading and conversions will not be
        reported.
      </p>

      {/* 📷 Visual Aid: Screenshot of CSP header config in Nginx or Cloudflare showing correct script-src and connect-src format */}

      <div
        style={{
        background: "#f8fafc", border: "1px solid rgba(51,65,85,0.5)",
        borderRadius: "6px", overflow: "hidden", marginBottom: "14px",
      }}
      >
        <div
          style={{
          padding: "8px 14px", background: "#f1f5f9", borderBottom: "1px solid #252c3d",
          fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 600,
          letterSpacing: "0.08em", textTransform: "uppercase", color: "#6b7280",
        }}
        >
          Allowed CSP Domains
        </div>

        {["mczbf.com", "cj.dotomi.com", "emjcd.com", ".cj.com"].map((domain, i, arr) => (
                                          <div key={domain} style={{
                                            padding: "9px 16px",
                                            borderBottom: i < arr.length - 1 ? "1px solid rgba(51,65,85,0.3)" : "none",
                                            fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", color: "#047857",
                                            display: "flex", alignItems: "center", gap: "10px",
                                          }}>
                                            <span style={{ color: "#6b7280", fontSize: "10px" }}>›</span>
                                            {domain}
                                          </div>
                                        ))}
      </div>

      <div
        style={{
        background: "rgba(3,105,161,0.06)", border: "1px solid rgba(56,189,248,0.2)",
        borderLeft: "3px solid #0369a1", borderRadius: "6px", padding: "12px 16px",
      }}
      >
        <div style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
          Where to Configure CSP
        </div>

        <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
          CSP rules are typically set in your web server config (Nginx / Apache),
          CDN (Cloudflare, Fastly), or via a WordPress security plugin. Add the
          domains above to your{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>script-src</code>{" "}
          and{" "}
          <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>connect-src</code>{" "}
          directives.
        </p>
      </div>
    </div>
  </div>

  {/* ── Next Steps ───────────────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 10px", letterSpacing: "-0.01em" }}>
    Next Steps
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
    Once prerequisites are confirmed and pre-integration setup is complete,
    proceed to plugin installation.
  </p>

  <IntegrationSteps title="Continue With WooCommerce">
    <Step title="Installation Guide" description="Install and configure the CJ Affiliate plugin in your WordPress admin — takes under 10 minutes." badge="Start Here" badgeColor="#047857" href="/docs/installation-guide-1" />

    <Step title="How to Validate WooCommerce Plugin Installation" description="Step-by-step QA process to verify tag firing and confirm order data is accurate before going live." badge="Next" badgeColor="#0369a1" href="/docs/how-to-validate-woocommerce-plugin-installation" />

    <Step title="Troubleshooting & QA" description="Resolve common issues including missing cookies, duplicate conversion tags, or incorrect order values." badge="Reference" badgeColor="#374151" href="/docs/woocommerce-troubleshooting" />
  </IntegrationSteps>
</div>
