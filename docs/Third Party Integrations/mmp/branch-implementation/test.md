---
title: Test
deprecated: false
hidden: true
metadata:
  robots: index
---
<div>

  {/* ── INTEGRATION AT A GLANCE ──────────────────────────────────────────── */}

  <IntegrationSteps title="Integration at a Glance">
    <Step
      number="01"
      title="Select CJ's Affiliate Template"
      description="Find CJ Affiliate under Partner Management and enter your CJ Enterprise ID."
      badge="Required"
      badgeColor="#34d399"
    />
    <Step
      number="02"
      title="Configure Postback Events"
      description="Enable postbacks for your conversion events and add CIE-provided Action IDs."
      badge="Required"
      badgeColor="#34d399"
    />
    <Step
      number="03"
      title="Create Affiliate Tracking Links"
      description="Generate Branch links with CJ as the ad partner and share with CJ for testing."
      badge="Required"
      badgeColor="#34d399"
    />
  </IntegrationSteps>

  <hr />

  {/* ── PREREQUISITES ────────────────────────────────────────────────────── */}

  <h2>Prerequisites</h2>

  <p>Before you begin, confirm you have the following from your CJ Client Integration Engineer (CIE):</p>

  <ul>
    <li><strong>CJ Enterprise ID</strong> — Your unique advertiser identifier in the CJ network.</li>
    <li><strong>Action IDs</strong> — One Action ID per conversion event you want to track (e.g., install, purchase).</li>
    <li><strong>Branch Dashboard Access</strong> — Admin or developer access to your Branch account.</li>
  </ul>

  <div style={{ display: "flex", gap: "12px", padding: "14px 16px", borderRadius: "10px", background: "#fffbeb", border: "1px solid #fcd34d", color: "#78350f", fontSize: "13.5px", lineHeight: "1.65", margin: "16px 0" }}>
    <span style={{ flexShrink: 0, fontSize: "16px", marginTop: "1px" }}>⚠️</span>
    <div>
      <strong>Existing integrations (pre-November 2020):</strong> If you completed your Branch–CJ setup before November 2020 and need to update postback configuration, you must reset the integration first. Note all currently enabled postbacks before resetting — they will need to be re-enabled after. If CJ provides custom parameter mapping (non-standard parameter names or JSON-encoded data), that custom mapping will <strong>not</strong> be preserved after a reset. Contact your CIE before proceeding.
    </div>
  </div>

  <details>
    <summary style={{ padding: "12px 16px", fontSize: "13.5px", fontWeight: 600, cursor: "pointer" }}>
      Steps to reset an existing pre-November 2020 integration
    </summary>
    <div style={{ padding: "4px 0 8px" }}>
      <StepList
        color="#025450"
        steps={[
          { n: "1", body: <>Navigate to <strong>Ads → Partner Management</strong> in the Branch dashboard.</> },
          { n: "2", body: <>Search for <strong>CJ Affiliate</strong> and note down all currently enabled postbacks.</> },
          { n: "3", body: <>Click <code className="step-list__code">Reset all settings</code>.</> },
          { n: "4", body: <>Click <code className="step-list__code">Save and Enable</code>. Branch refreshes the integration with the current CJ S2S endpoint.</> },
          { n: "5", body: <>Re-enable your required postbacks and add the CIE-provided Action IDs.</> },
        ]}
      />
    </div>
  </details>

  <hr />

  {/* ── STEP 1: AFFILIATE TEMPLATE ───────────────────────────────────────── */}

  <h2>Step 1: Select CJ's Affiliate Template</h2>

  <p>In Branch, navigate to <strong>Ads → Partner Management</strong> and search for <strong>CJ Affiliate</strong>.</p>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <>Navigate to <strong>Ads → Partner Management</strong> in the Branch dashboard.</> },
      { n: "2", body: <>Search for and select <strong>CJ Affiliate</strong> from the partner list.</> },
      { n: "3", body: <>In the <strong>Account Settings</strong> tab, enter your <strong>CJ Enterprise ID</strong> provided by your CIE.</> },
    ]}
  />

  {/* 📸 SCREENSHOT: image1.png — Partner Management → CJ Affiliate → Account Settings with Enterprise ID field. */}

  <div style={{ display: "flex", gap: "12px", padding: "14px 16px", borderRadius: "10px", background: "#e8f4f3", border: "1px solid #b2d8d6", color: "#1a4441", fontSize: "13.5px", lineHeight: "1.65", margin: "16px 0" }}>
    <span style={{ flexShrink: 0, fontSize: "16px", marginTop: "1px" }}>ℹ️</span>
    <div>
      If you are enabling CJ Affiliate for the <strong>first time</strong>, the template automatically configures Branch to send CJ S2S postback calls — no manual endpoint configuration is required.
    </div>
  </div>

  <hr />

  {/* ── STEP 2: POSTBACK EVENTS ───────────────────────────────────────────── */}

  <h2>Step 2: Configure Postback Events</h2>

  <p>Postbacks tell Branch which conversion events to report back to CJ via S2S. Each event requires a unique CIE-provided <strong>Action ID</strong>.</p>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <>Open the <strong>Postbacks</strong> tab within the CJ Affiliate partner configuration.</> },
      { n: "2", body: <>Check the <strong>checkbox</strong> next to each event you want to send to CJ (for example, <em>Install</em>, <em>Purchase</em>).</> },
      { n: "3", body: <>For each enabled event, enter the corresponding <strong>Action ID</strong> provided by your CIE.</> },
    ]}
  />

  {/* 📸 SCREENSHOT: image2.png — Checkbox enabled next to a postback event. */}
  {/* 📸 SCREENSHOT: image3.png — Full postback configuration panel with Action ID fields populated. */}

  <div style={{ display: "flex", gap: "12px", padding: "14px 16px", borderRadius: "10px", background: "#eff6ff", border: "1px solid #bfdbfe", color: "#1e40af", fontSize: "13.5px", lineHeight: "1.65", margin: "16px 0" }}>
    <span style={{ flexShrink: 0, fontSize: "16px", marginTop: "1px" }}>💡</span>
    <div>
      <strong>Tip:</strong> Only enable postbacks for events that CJ is actively commissioning. Sending unnecessary events can create noise in your CJ reporting dashboard.
    </div>
  </div>

  <hr />

  {/* ── STEP 3: TRACKING LINKS ───────────────────────────────────────────── */}

  <h2>Step 3: Create Affiliate Tracking Links</h2>

  <p>Generate Branch tracking links with CJ Affiliate as the ad partner. Provide these links to CJ for distribution through your publisher network.</p>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <>Navigate to <strong>Ads → Links</strong> and click <code className="step-list__code">Create Ad Link</code>. Choose a <strong>link format</strong> appropriate for your campaign type.</> },
      { n: "2", body: <>Enter a descriptive <strong>link name</strong> and select <strong>CJ Affiliate</strong> as the <em>Ad Partner</em>.</> },
      { n: "3", body: <>(Optional) Add any <strong>analytics parameters</strong> required for campaign segmentation or reporting.</> },
      { n: "4", body: <>Click <code className="step-list__code">Create Link</code>. Copy the generated link and provide it to CJ for testing and distribution.</> },
    ]}
  />

  {/* 📸 SCREENSHOT: image4.png — Link format selection screen. */}
  {/* 📸 SCREENSHOT: image5.png — Link name field with CJ Affiliate selected as Ad Partner. */}
  {/* 📸 SCREENSHOT: image6.png — Analytics parameters entry. */}
  {/* 📸 SCREENSHOT: image7.png — Generated Branch tracking link ready to share. */}

  <hr />

  {/* ── TESTING ──────────────────────────────────────────────────────────── */}

  <h2>Testing Your Integration</h2>

  <p>Once setup is complete, work with your CJ CIE team to validate the full data flow.</p>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <>Work with your CJ CIE team to place test conversions through your app using CJ affiliate links.</> },
      { n: "2", body: <>Verify that conversion events appear correctly in <strong>CJ's reporting dashboard</strong> after test orders are placed.</> },
      { n: "3", body: <>Confirm that event data and attribution all match between your <strong>Branch dashboard</strong> and CJ's records.</> },
    ]}
  />

  <hr />

  {/* ── NEED HELP ────────────────────────────────────────────────────────── */}

  <div style={{ borderRadius: "12px", borderWidth: "1px 1px 1px 4px", borderStyle: "solid", borderColor: "rgba(2,84,80,0.2) rgba(2,84,80,0.2) rgba(2,84,80,0.2) rgb(2,84,80)", background: "rgba(2,84,80,0.05)", padding: "16px 20px" }}>
    <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
      <span>🔧</span>
      <span style={{ fontSize: "11px", fontWeight: 700, color: "rgb(2,84,80)", textTransform: "uppercase", letterSpacing: "0.08em" }}>Need Help?</span>
    </div>
    <div style={{ fontSize: "14px", color: "rgb(55,65,81)", lineHeight: 1.7 }}>
      Contact your <strong>CJ Client Integration Engineer</strong> for assistance with setup, postback configuration, or credential questions. You can also submit a support request via the developer portal.
    </div>
  </div>

</div>
