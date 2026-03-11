---
title: How to validate WooCommerce plugin installation
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

<div style={{ fontFamily: "'IBM Plex Sans', sans-serif", maxWidth: "820px" }}>
  {/* ── Lead paragraph ───────────────────────────────────────────────────── */}

  <p style={{ fontSize: "14px", color: "#374151", lineHeight: 1.75, margin: "0 0 20px" }}>
    Follow this guide after completing plugin installation and configuration.
    You will place two test orders to confirm that CJ's conversion tag fires
    correctly, that order data populates dynamically, and that your affiliate
    tracking is working end-to-end before going live.
  </p>

  {/* ── Metadata pills ───────────────────────────────────────────────────── */}

  <div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginBottom: "32px" }}>
    {[
                  { label: "~30 min",               color: "#047857" },
                  { label: "Incognito / Private",   color: "#0369a1" },
                  { label: "CJ Credentials",        color: "#92400e" },
                  { label: "Test Orders Required",  color: "#5b21b6" },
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

  {/* ── Validation at a Glance ───────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 14px", letterSpacing: "-0.01em" }}>
    Validation at a Glance
  </h2>

  <IntegrationSteps title="WooCommerce Plugin Validation">
    <Step title="Pre-Validation Checklist" description="Confirm your plugin is active and your CJ credentials are saved before placing any test orders." badge="Start Here" badgeColor="#047857" href="#checklist" />

    <Step title="Get Your Test Link" description="Generate a test link in CJAM or request one from your CJ Client Integration Engineer." badge="Step 1" badgeColor="#6b7280" href="#test-link" />

    <Step title="Place Test Orders" description="Complete Test 1 (cart discount) and Test 2 (item discount) — or the equivalent for your site." badge="Step 2" badgeColor="#6b7280" href="#test-orders" />

    <Step title="Submit Results to CJ" description="Send order screenshots and Order IDs to your CJ Client Integration Engineer for sign-off." badge="Step 3" badgeColor="#6b7280" href="#submit" />
  </IntegrationSteps>

  {/* ── Pre-Validation Checklist ─────────────────────────────────────────── */}

  <h2 id="checklist" style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "32px 0 10px", letterSpacing: "-0.01em", scrollMarginTop: "80px" }}>
    Pre-Validation Checklist
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 14px" }}>
    Confirm all of the following before placing any test orders. Running tests
    without these in place will produce inaccurate results.
  </p>

  <PreflightNote
    items={[
      "Plugin is installed and shows Active status under Plugins → Installed Plugins in your WordPress admin.",
      "Action ID, Tag ID, and Enterprise ID have been entered and saved in the plugin settings screen.",
      "You are testing in an Incognito or Private browser window to ensure a clean cookie state.",
      "Browser cache has been cleared, or you are using a fresh Incognito / Private session.",
      "Your CJ Client Integration Engineer has been notified and is available to assist with sign-off.",
    ]}
  />

  

 

  {/* ── Step 3: Submit Results ───────────────────────────────────────────── */}

  <div id="submit" style={{ scrollMarginTop: "80px" }}>
    <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "32px 0 6px", letterSpacing: "-0.01em" }}>
      Step 3 — Submit Results to CJ
    </h2>

    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 14px" }}>
      After completing both test orders, send the following to your CJ Client
      Integration Engineer so they can verify the transactions in the CJ
      platform.
    </p>

    {/* What to send */}

    <div
      style={{
      borderRadius: "8px", overflow: "hidden",
      border: "1px solid #e2e8f0", marginBottom: "20px",
    }}
    >
      <div
        style={{
        padding: "8px 14px", background: "#f1f5f9",
        borderBottom: "1px solid #e2e8f0",
        fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px",
        fontWeight: 600, letterSpacing: "0.08em",
        textTransform: "uppercase", color: "#6b7280",
      }}
      >
        Required Submission Items
      </div>

      {[
                          { icon: "🖼️", label: "Order summary screenshot", detail: "Must clearly show all line items, individual prices, taxes, shipping costs, any discounts applied, and the final order total." },
                          { icon: "🔢", label: "Order ID", detail: "The unique order identifier shown on your WooCommerce order confirmation page. CJ uses this to locate the transaction in the platform." },
                          { icon: "📦", label: "One submission per test", detail: "Submit a separate screenshot and Order ID for each test order (Test 1 and Test 2)." },
                        ].map(({ icon, label, detail }, i, arr) => (
                          <div key={label} style={{
                            padding: "12px 16px",
                            borderBottom: i < arr.length - 1 ? "1px solid #f1f5f9" : "none",
                            display: "flex", gap: "12px", alignItems: "flex-start",
                          }}>
                            <span style={{ fontSize: "16px", flexShrink: 0, marginTop: "1px" }}>{icon}</span>
                            <div>
                              <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "3px" }}>{label}</div>
                              <div style={{ fontSize: "12px", color: "#374151", lineHeight: 1.55 }}>{detail}</div>
                            </div>
                          </div>
                        ))}
    </div>

    {/* 📷 Visual Aid: Annotated example of a WooCommerce order confirmation page showing which values to include in the screenshot (Order ID, items, taxes, shipping, discount, total) */}

    <div
      style={{
      background: "rgba(4,120,87,0.06)", border: "1px solid rgba(4,120,87,0.2)",
      borderLeft: "3px solid #047857", borderRadius: "6px",
      padding: "12px 16px", marginBottom: "32px",
    }}
    >
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        What CJ Validates
      </div>

      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        Your CJ Client Integration Engineer will verify that the{" "}
        <strong>Order ID, order subtotal, item prices, discount values,
        and currency</strong> reported by the CJ conversion tag exactly match
        what appears in your order confirmation. Any discrepancies will be
        flagged before go-live.
      </p>
    </div>
  </div>

  {/* ── Completion callout ───────────────────────────────────────────────── */}

  <div
    style={{
    background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)",
    borderLeft: "3px solid #047857", borderRadius: "6px",
    padding: "14px 16px", margin: "0 0 36px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}
  >
    <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>🎉</span>

    <div>
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        Validation Complete
      </div>

      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
        Once your CJ Client Integration Engineer has reviewed the test results
        and confirmed everything looks correct, your WooCommerce integration is
        approved and ready for live affiliate traffic.
      </p>
    </div>
  </div>

  {/* ── Next Steps ───────────────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 14px", letterSpacing: "-0.01em" }}>
    Next Steps
  </h2>

  <IntegrationSteps title="After Validation">
    <Step title="Troubleshooting & QA" description="Resolve common issues such as missing cookies, duplicate conversion tags, or incorrect order values." badge="Reference" badgeColor="#6b7280" href="/docs/woocommerce-troubleshooting" />

    <Step title="Set Up Concurrent Tracking" description="Add a server-side method (S2S Postback or New Orders API) alongside the plugin for more resilient, cookieless tracking." badge="Recommended" badgeColor="#92400e" href="/docs/concurrent-tracking" />

    <Step title="Installation Guide" description="Return to the Installation Guide if you need to re-enter credentials or reinstall the plugin." badge="Reference" badgeColor="#6b7280" href="/docs/woocommerce-installation-guide" />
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
        for assistance with test links, tag validation, or any questions about
        your results. You can also{" "}

        <a href="/docs/submitting-a-support-request" style={{ color: "#0369a1", textDecoration: "none" }}>
          submit a support request
        </a>

        {" "}

        via the developer portal.
      </p>
    </div>
  </div>
</div>

# Step 1

<br />

{/* ── Step 1: Get Your Test Link ───────────────────────────────────────── */}

<div id="test-link" style={{ scrollMarginTop: "80px" }}>
  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "32px 0 6px", letterSpacing: "-0.01em" }}>
    Step 1 — Get Your Test Link
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
    Each test order must begin by clicking a CJ test link so that the CJ
    click ID is written into your store's session. This simulates a real
    affiliate referral and is required for the conversion tag to fire
    correctly.
  </p>

  {/* How to get a test link */}

  <div style={{ display: "flex", flexDirection: "column", gap: "10px", marginBottom: "20px" }}>
    {/* Option A — CJAM */}

    <div
      style={{
        background: "rgba(4,120,87,0.06)", border: "1px solid rgba(4,120,87,0.2)",
        borderLeft: "3px solid #047857", borderRadius: "6px", padding: "14px 16px",
        display: "flex", gap: "12px", alignItems: "flex-start",
      }}
    >
      <div
        style={{
          fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 700,
          color: "#fff", background: "#047857", borderRadius: "4px",
          padding: "2px 7px", flexShrink: 0, marginTop: "1px", letterSpacing: "0.05em",
        }}
      >
        OPTION A
      </div>

      <div>
        <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "4px" }}>
          Generate a test link in CJ Account Manager (CJAM)
        </div>

        <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6, margin: 0 }}>
          Log in to your{" "}
          <strong>CJ Account Manager (CJAM)</strong> and use the{" "}
          <strong>Tag Testing Tool</strong> to generate a test link for your
          site. The tool creates a properly formatted affiliate link that
          includes a valid CJ click ID for testing purposes.
        </p>
      </div>
    </div>

    {/* Option B — CJ IE */}

    <div
      style={{
        background: "rgba(3,105,161,0.06)", border: "1px solid rgba(3,105,161,0.2)",
        borderLeft: "3px solid #0369a1", borderRadius: "6px", padding: "14px 16px",
        display: "flex", gap: "12px", alignItems: "flex-start",
      }}
    >
      <div
        style={{
          fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 700,
          color: "#fff", background: "#0369a1", borderRadius: "4px",
          padding: "2px 7px", flexShrink: 0, marginTop: "1px", letterSpacing: "0.05em",
        }}
      >
        OPTION B
      </div>

      <div>
        <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "4px" }}>
          Request a test link from your CJ Client Integration Engineer
        </div>

        <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.6, margin: 0 }}>
          If you do not have access to the Tag Testing Tool, your{" "}
          <strong>CJ Client Integration Engineer</strong> can generate and
          send you the test link directly. Reach out before beginning your
          test orders so they can also monitor the session on the CJ side.
        </p>
      </div>
    </div>
  </div>

  {/* 📷 Visual Aid: Screenshot of the CJAM Tag Testing Tool with the "Generate Test Link" button highlighted */}

  <div
    style={{
      background: "rgba(146,64,14,0.06)", border: "1px solid rgba(146,64,14,0.2)",
      borderLeft: "3px solid #b45309", borderRadius: "6px",
      padding: "12px 16px", marginBottom: "8px",
      display: "flex", gap: "10px", alignItems: "flex-start",
    }}
  >
    <span style={{ fontSize: "15px", flexShrink: 0, marginTop: "1px" }}>⚠️</span>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
      <strong>Always start each test order by clicking your test link.</strong>{" "}
      Going directly to your store's product or checkout page will not write
      a CJ click ID into the session and the test will not validate correctly.
    </p>
  </div>
</div>

# Step 2

<br />

{/* ── Step 2: Place Test Orders ────────────────────────────────────────── */}

<div id="test-orders" style={{ scrollMarginTop: "80px" }}>
  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "32px 0 6px", letterSpacing: "-0.01em" }}>
    Step 2 — Place Test Orders
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 14px" }}>
    Complete both test orders below. Each test is designed to validate a
    different discount scenario so that CJ can confirm your integration
    handles variable order values correctly.
  </p>

  {/* Discount flexibility note */}

  <div
    style={{
      background: "rgba(91,33,182,0.06)", border: "1px solid rgba(91,33,182,0.2)",
      borderLeft: "3px solid #5b21b6", borderRadius: "6px",
      padding: "12px 16px", marginBottom: "24px",
      display: "flex", gap: "10px", alignItems: "flex-start",
    }}
  >
    <span style={{ fontSize: "15px", flexShrink: 0, marginTop: "1px" }}>💡</span>

    <div>
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#5b21b6", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "4px" }}>
        Note on Discounts
      </div>

      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        It’s fine if your site does not support whole-order or item-level discounts. Please proceed with the test orders that best match the functionality your site provides. For example, if discounts are not available, you may complete a standard checkout without applying a coupon.
      </p>
    </div>
  </div>

  {/* 📷 Visual Aid: Side-by-side comparison of Test 1 and Test 2 cart screenshots showing different discount types applied */}

  {/* ── Test 1 ─────────────────────────────────────────────────────────── */}

  <div style={{ display: "flex", gap: "16px", marginBottom: "32px" }}>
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

    <div style={{ flex: 1, paddingTop: "4px" }}>
      <div style={{ display: "flex", alignItems: "center", gap: "10px", marginBottom: "6px" }}>
        <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#0f172a", margin: 0 }}>
          Test 1 — Cart Discount
        </h3>

        <span
          style={{
            fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 600,
            color: "#047857", background: "rgba(4,120,87,0.08)", border: "1px solid rgba(4,120,87,0.2)",
            borderRadius: "4px", padding: "2px 7px", letterSpacing: "0.04em",
          }}
        >
          WHOLE ORDER
        </span>
      </div>

      <p style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", color: "#6b7280", margin: "0 0 12px" }}>
        Test 1 of 2
      </p>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 14px" }}>
        This test validates that your plugin correctly reports the order
        subtotal <strong>after a coupon discount is applied to the entire cart</strong>.
      </p>

      <ol style={{ margin: "0", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "10px" }}>
        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Click your <strong>Test Link</strong> to begin the session.
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Add <strong>2 or more different items</strong> to your cart.
          At least one item should have a quantity of 2 or more.
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          At checkout, apply a coupon that discounts the{" "}
          <strong>entire cart total</strong> (a whole-order discount).
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Complete the order and capture a screenshot of the order summary.
          The screenshot must show{" "}
          <strong>prices, taxes, shipping costs, and the Order ID</strong>.
          Send the screenshot and Order ID to your CJ Client Integration
          Engineer.
        </li>
      </ol>
    </div>
  </div>

  {/* ── Test 2 ─────────────────────────────────────────────────────────── */}

  <div style={{ display: "flex", gap: "16px", marginBottom: "24px" }}>
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
      <div
        style={{
          width: "30px", height: "30px", borderRadius: "50%",
          background: "rgba(3,105,161,0.08)", border: "1px solid rgba(3,105,161,0.2)",
          display: "flex", alignItems: "center", justifyContent: "center",
        }}
      >
        <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#0369a1" }}>2</span>
      </div>
    </div>

    <div style={{ flex: 1, paddingTop: "4px" }}>
      <div style={{ display: "flex", alignItems: "center", gap: "10px", marginBottom: "6px" }}>
        <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#0f172a", margin: 0 }}>
          Test 2 — Item Specific Discount
        </h3>

        <span
          style={{
            fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 600,
            color: "#0369a1", background: "rgba(3,105,161,0.08)", border: "1px solid rgba(3,105,161,0.2)",
            borderRadius: "4px", padding: "2px 7px", letterSpacing: "0.04em",
          }}
        >
          ITEM LEVEL
        </span>
      </div>

      <p style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", color: "#6b7280", margin: "0 0 12px" }}>
        Test 2 of 2
      </p>

      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 14px" }}>
        This test validates that your plugin correctly reports item-level
        prices when a coupon discount is applied{" "}
        <strong>to a specific item in the cart</strong> rather than the
        whole order.
      </p>

      <ol style={{ margin: "0", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "10px" }}>
        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Click your <strong>Test Link</strong> to begin a fresh session.
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Add <strong>2 or more different items</strong> to your cart.
          At least one item should have a quantity of 2 or more.
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          At checkout, apply a coupon that discounts a{" "}
          <strong>specific item in the cart</strong> (an item-level discount).
        </li>

        <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
          Complete the order and capture a screenshot of the order summary.
          The screenshot must show{" "}
          <strong>prices, taxes, shipping costs, and the Order ID</strong>.
          Send the screenshot and Order ID to your CJ Client Integration
          Engineer.
        </li>
      </ol>
    </div>
  </div>
</div>

# Step 3


{/* ── Step 3: Submit Results ───────────────────────────────────────────── */}
  <div id="submit" style={{ scrollMarginTop: "80px" }}>
    <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "32px 0 6px", letterSpacing: "-0.01em" }}>
      Step 3 — Submit Results to CJ
    </h2>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 14px" }}>
      After completing both test orders, send the following to your CJ Client
      Integration Engineer so they can verify the transactions in the CJ
      platform.
    </p>

    {/* What to send */}
    <div style={{
      borderRadius: "8px", overflow: "hidden",
      border: "1px solid #e2e8f0", marginBottom: "20px",
    }}>
      <div style={{
        padding: "8px 14px", background: "#f1f5f9",
        borderBottom: "1px solid #e2e8f0",
        fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px",
        fontWeight: 600, letterSpacing: "0.08em",
        textTransform: "uppercase", color: "#6b7280",
      }}>
        Required Submission Items
      </div>
      {[
        { icon: "🖼️", label: "Order summary screenshot", detail: "Must clearly show all line items, individual prices, taxes, shipping costs, any discounts applied, and the final order total." },
        { icon: "🔢", label: "Order ID", detail: "The unique order identifier shown on your WooCommerce order confirmation page. CJ uses this to locate the transaction in the platform." },
        { icon: "📦", label: "One submission per test", detail: "Submit a separate screenshot and Order ID for each test order (Test 1 and Test 2)." },
      ].map(({ icon, label, detail }, i, arr) => (
        <div key={label} style={{
          padding: "12px 16px",
          borderBottom: i < arr.length - 1 ? "1px solid #f1f5f9" : "none",
          display: "flex", gap: "12px", alignItems: "flex-start",
        }}>
          <span style={{ fontSize: "16px", flexShrink: 0, marginTop: "1px" }}>{icon}</span>
          <div>
            <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "3px" }}>{label}</div>
            <div style={{ fontSize: "12px", color: "#374151", lineHeight: 1.55 }}>{detail}</div>
          </div>
        </div>
      ))}
    </div>

    {/* 📷 Visual Aid: Annotated example of a WooCommerce order confirmation page showing which values to include in the screenshot (Order ID, items, taxes, shipping, discount, total) */}

    <div style={{
      background: "rgba(4,120,87,0.06)", border: "1px solid rgba(4,120,87,0.2)",
      borderLeft: "3px solid #047857", borderRadius: "6px",
      padding: "12px 16px", marginBottom: "32px",
    }}>
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        What CJ Validates
      </div>
      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        Your CJ Client Integration Engineer will verify that the{" "}
        <strong>Order ID, order subtotal, item prices, discount values,
        and currency</strong> reported by the CJ conversion tag exactly match
        what appears in your order confirmation. Any discrepancies will be
        flagged before go-live.
      </p>
    </div>
  </div>

  {/* ── Completion callout ───────────────────────────────────────────────── */}
  <div style={{
    background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)",
    borderLeft: "3px solid #047857", borderRadius: "6px",
    padding: "14px 16px", margin: "0 0 36px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}>
    <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>🎉</span>
    <div>
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        Validation Complete
      </div>
      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
        Once your CJ Client Integration Engineer has reviewed the test results
        and confirmed everything looks correct, your WooCommerce integration is
        approved and ready for live affiliate traffic.
      </p>
    </div>
  </div>

  {/* ── Next Steps ───────────────────────────────────────────────────────── */}
  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 14px", letterSpacing: "-0.01em" }}>
    Next Steps
  </h2>

  <IntegrationSteps title="After Validation">
    <Step
      title="Troubleshooting & QA"
      description="Resolve common issues such as missing cookies, duplicate conversion tags, or incorrect order values."
      badge="Reference"
      badgeColor="#6b7280"
      href="/docs/woocommerce-troubleshooting"
    />
    <Step
      title="Set Up Concurrent Tracking"
      description="Add a server-side method (S2S Postback or New Orders API) alongside the plugin for more resilient, cookieless tracking."
      badge="Recommended"
      badgeColor="#92400e"
      href="/docs/concurrent-tracking"
    />
    <Step
      title="Installation Guide"
      description="Return to the Installation Guide if you need to re-enter credentials or reinstall the plugin."
      badge="Reference"
      badgeColor="#6b7280"
      href="/docs/woocommerce-installation-guide"
    />
  </IntegrationSteps>

  {/* ── Need Help ────────────────────────────────────────────────────────── */}
  <div style={{
    background: "linear-gradient(135deg, rgba(52,211,153,0.06) 0%, rgba(56,189,248,0.04) 100%)",
    border: "1px solid rgba(52,211,153,0.25)",
    borderRadius: "10px", padding: "20px 24px",
    display: "flex", gap: "16px", alignItems: "flex-start",
  }}>
    <span style={{ fontSize: "22px" }}>🔧</span>
    <div>
      <div style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", marginBottom: "6px" }}>
        Need Help?
      </div>
      <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.65, margin: 0 }}>
        Contact your{" "}
        <strong style={{ color: "#065f46" }}>CJ Client Integration Engineer</strong>{" "}
        for assistance with test links, tag validation, or any questions about
        your results. You can also{" "}
        <a href="/docs/submitting-a-support-request" style={{ color: "#0369a1", textDecoration: "none" }}>
          submit a support request
        </a>{" "}
        via the developer portal.
      </p>
    </div>
  </div>


<br />

<br />

<br />
