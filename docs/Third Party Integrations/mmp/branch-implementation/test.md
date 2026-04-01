---
title: Test
deprecated: false
hidden: true
metadata:
  robots: index
---
<div style={{ maxWidth: "860px", margin: "0 auto", padding: "40px 24px 80px", fontFamily: "IBM Plex Sans, sans-serif" }}>

  {/* ── Page Header ── */}
  <h1 style={{ fontSize: "28px", fontWeight: 600, color: "#0f172a", margin: "0 0 8px", letterSpacing: "-0.02em", lineHeight: 1.25 }}>
    Branch&#8211;CJ Affiliate Integration
  </h1>
  <p style={{ fontSize: "15px", color: "#475569", lineHeight: 1.7, margin: "0 0 32px", maxWidth: "720px" }}>
    Integrate CJ affiliate tracking with Branch&#39;s mobile measurement platform (MMP) to attribute app installs and in-app events through the CJ network using Branch deep linking and S2S postbacks.
  </p>

  {/* ── Overview ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Overview
  </h2>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 16px" }}>
    This integration connects CJ&#39;s affiliate network to Branch&#39;s attribution platform via server-to-server (S2S) postbacks. Once complete, CJ publishers receive accurate credit for app installs and downstream in-app events, and commission payouts are calculated from verified, deduplicated data.
  </p>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 16px" }}>
    Three assets drive the integration:
  </p>

  <SectionWhite>
    <ul style={{ margin: 0, padding: "0 0 0 20px", display: "flex", flexDirection: "column", gap: "8px" }}>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>CJ Enterprise ID</strong> &#8212; your unique advertiser identifier within the CJ network</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>Action IDs</strong> &#8212; event-level identifiers that map Branch events to CJ commission rules</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>Branch Attribution Links</strong> &#8212; deep links shared with publishers that carry CJ tracking parameters</li>
    </ul>
  </SectionWhite>

  <PreflightNote
    items={[
      "Coordinate with your assigned CJ Integration Engineer (CIE) before starting. They provision the IDs in Step 1 and validate postback delivery in Step 6.",
      "Most integrations complete in 2-3 business days including CIE coordination, testing, and production approval.",
      "Ensure admin access to your Branch dashboard and an active CJ advertiser account before beginning.",
    ]}
  />

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Integration at a Glance ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 16px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Integration at a Glance
  </h2>

  <IntegrationSteps title="Branch-CJ Integration at a Glance">
    <Step
      number="01"
      title="Request IDs from CJ"
      description="Contact your CIE to receive your CJ Enterprise ID and Action IDs for each trackable event."
      badge="Start Here"
      badgeColor="#34d399"
    />
    <Step
      number="02"
      title="Access the CJ Affiliate Template in Branch"
      description="Navigate to Ads > Partner Management in your Branch dashboard and select the CJ Affiliate template."
      badge="Required"
      badgeColor="#34d399"
    />
    <Step
      number="03"
      title="Configure Integration Settings"
      description="Enter your CJ Enterprise ID. If you integrated before November 2020, reset and re-enable the template first."
      badge="Required"
      badgeColor="#34d399"
    />
    <Step
      number="04"
      title="Configure Postback Settings"
      description="Enable event postbacks and enter the CIE-provided Action ID for each event type you want to track."
      badge="Required"
      badgeColor="#34d399"
    />
    <Step
      number="05"
      title="Create Attribution Links"
      description="Generate Branch attribution links and provide them to your CIE for publisher distribution."
      badge="Required"
      badgeColor="#34d399"
    />
    <Step
      number="06"
      title="Test the Integration"
      description="Run install and in-app event tests on iOS and Android. Confirm postback receipt with your CIE."
      badge="Required"
      badgeColor="#34d399"
    />
    <Step
      number="07"
      title="Go Live and Monitor"
      description="Launch with production links and monitor postback delivery rate, attribution accuracy, and revenue data."
      badge="Required"
      badgeColor="#34d399"
    />
  </IntegrationSteps>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Prerequisites ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 16px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Prerequisites
  </h2>

  <table style={{ width: "100%", borderCollapse: "collapse", fontFamily: "IBM Plex Sans, sans-serif", marginBottom: "24px" }}>
    <thead>
      <tr>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Requirement</th>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Detail</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Branch Account</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Admin access to your Branch dashboard</td>
      </tr>
      <tr style={{ background: "#f9fafb" }}>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>CJ Network Account</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Active CJ advertiser account with CIE support assigned</td>
      </tr>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Mobile App</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>iOS and/or Android app with Branch SDK installed</td>
      </tr>
      <tr style={{ background: "#f9fafb" }}>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Commission Structure</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Defined commission rates for installs and in-app events</td>
      </tr>
    </tbody>
  </table>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Step 1 ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Step 1 &#8212; Request IDs from CJ
  </h2>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 20px" }}>
    Contact your CIE and provide the following details before beginning any configuration in Branch.
  </p>

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "0 0 12px" }}>Events for commissioning</h3>
  <SectionWhite>
    <ul style={{ margin: 0, padding: "0 0 0 20px", display: "flex", flexDirection: "column", gap: "6px" }}>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}>App installs</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}>Specific in-app events (e.g., purchases, registrations, subscriptions)</li>
    </ul>
  </SectionWhite>

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "0 0 12px" }}>Attribution requirements</h3>
  <SectionWhite>
    <ul style={{ margin: 0, padding: "0 0 0 20px", display: "flex", flexDirection: "column", gap: "6px" }}>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}>Attribution window per event type</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}>Commission rules for new vs. returning users</li>
    </ul>
  </SectionWhite>

  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 16px" }}>Your CIE will return:</p>
  <SectionWhite>
    <ul style={{ margin: 0, padding: "0 0 0 20px", display: "flex", flexDirection: "column", gap: "6px" }}>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>CJ Enterprise ID</strong> &#8212; your unique company identifier in the CJ network</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>Action IDs</strong> &#8212; one per trackable event type</li>
    </ul>
  </SectionWhite>

  <SectionWhite>
    <p style={{ margin: 0, fontSize: "14px", lineHeight: 1.6 }}>
      <strong>Security:</strong> Treat your CJ Enterprise ID as a credential. Limit access to team members who administer the Branch dashboard.
    </p>
  </SectionWhite>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Step 2 ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Step 2 &#8212; Access the CJ Affiliate Template in Branch
  </h2>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 20px" }}>
    Navigate to the CJ Affiliate partner within your Branch dashboard and enter your Enterprise ID.
  </p>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <span>Log into your <strong>Branch dashboard</strong>.</span> },
      { n: "2", body: <span>Navigate to <strong>Ads &gt; Partner Management</strong>.</span> },
      { n: "3", body: <span>Search for <code className="step-list__code">CJ Affiliate</code> in the partner directory.</span> },
      { n: "4", body: <span>Select <strong>CJ Affiliate Template</strong> from the available partner options.</span> },
      { n: "5", body: <span>Enter your CIE-provided <strong>CJ Enterprise ID</strong> and verify it matches exactly.</span> },
    ]}
  />

  <SectionWhite>
    <p style={{ margin: 0, fontSize: "14px", lineHeight: 1.6 }}>
      <strong>Screenshot opportunity:</strong> Ads &gt; Partner Management search results showing CJ Affiliate, and the CJ Affiliate Template selection screen with the Enterprise ID input field highlighted.
    </p>
  </SectionWhite>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Step 3 ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Step 3 &#8212; Configure Integration Settings
  </h2>

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "0 0 12px" }}>First-time integration</h3>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 20px" }}>
    If this is your first CJ integration in Branch, the template automatically configures S2S postback delivery. Proceed directly to Step 4.
  </p>

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "0 0 12px" }}>Updating a pre-November 2020 integration</h3>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 16px" }}>
    If you completed the original integration before November 2020, reset the template before proceeding.
  </p>

  <SectionWhite>
    <p style={{ margin: 0, fontSize: "14px", lineHeight: 1.6 }}>
      <strong>Warning:</strong> If CJ provided custom parameter mapping for your integration (non-standard parameter names or JSON data passing), that configuration will not survive a reset. Contact your CIE before resetting.
    </p>
  </SectionWhite>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <span>Navigate to <strong>Ads &gt; Partner Management</strong> and search for <code className="step-list__code">CJ Affiliate</code>.</span> },
      { n: "2", body: <span><strong>Record all currently enabled postbacks</strong> &#8212; you will need to re-add them after the reset.</span> },
      { n: "3", body: <span>Click <strong>Reset all settings</strong> and confirm the action.</span> },
      { n: "4", body: <span>Click <strong>Save and Enable</strong> to refresh the integration.</span> },
      { n: "5", body: <span>Re-add each postback from your documented list.</span> },
    ]}
  />

  <SectionWhite>
    <p style={{ margin: 0, fontSize: "14px", lineHeight: 1.6 }}>
      <strong>Screenshot opportunity:</strong> Reset all settings confirmation dialog and the Save and Enable button state after reset.
    </p>
  </SectionWhite>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Step 4 ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Step 4 &#8212; Configure Postback Settings
  </h2>

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "0 0 12px" }}>Supported event types</h3>

  <ExpandableParamTable
    params={[
      {
        name: "install",
        description: "App installation event. Fires when a user installs the app through a CJ affiliate link.",
        required: "Required",
        expandable: false,
      },
      {
        name: "purchase",
        description: "In-app purchase transaction. Pass revenue values to enable commission calculation.",
        required: "Required",
        details: {
          type: "String",
          note: "Ensure your Branch event passes the revenue parameter. Missing revenue data breaks commission calculation.",
        },
      },
      {
        name: "sign_up",
        description: "User account creation and registration event.",
        required: "Optional",
        expandable: false,
      },
      {
        name: "subscribe",
        description: "Subscription activation event.",
        required: "Optional",
        expandable: false,
      },
      {
        name: "custom_event",
        description: "Business-specific conversion event. Work with your CIE to define the event name and commission rule.",
        required: "Optional",
        expandable: false,
      },
    ]}
  />

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "24px 0 12px" }}>Enable postbacks</h3>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <span>In the postback configuration screen, <strong>check the checkbox</strong> next to each event you want to send to CJ.</span> },
      { n: "2", body: <span>For each enabled event, enter the <strong>Action ID</strong> provided by your CIE.</span> },
      { n: "3", body: <span>Verify each Action ID matches your CIE documentation exactly &#8212; mismatches prevent postback delivery.</span> },
    ]}
  />

  <SectionWhite>
    <p style={{ margin: 0, fontSize: "14px", lineHeight: 1.6 }}>
      <strong>Best practice:</strong> Start with core conversion events &#8212; <code>install</code> and <code>purchase</code> &#8212; before enabling additional event types. This limits debugging scope during initial validation.
    </p>
  </SectionWhite>

  <SectionWhite>
    <p style={{ margin: 0, fontSize: "14px", lineHeight: 1.6 }}>
      <strong>Screenshot opportunity:</strong> Postback configuration screen showing enabled events and Action ID input fields.
    </p>
  </SectionWhite>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Step 5 ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Step 5 &#8212; Create Attribution Links
  </h2>

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "0 0 12px" }}>Link format options</h3>

  <table style={{ width: "100%", borderCollapse: "collapse", fontFamily: "IBM Plex Sans, sans-serif", marginBottom: "24px" }}>
    <thead>
      <tr>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Format</th>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Best For</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Standard Branch Link</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Default attribution tracking</td>
      </tr>
      <tr style={{ background: "#f9fafb" }}>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Custom Domain</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Branded link appearance for publisher campaigns</td>
      </tr>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Universal Link</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>iOS-optimized deep linking</td>
      </tr>
    </tbody>
  </table>

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "0 0 12px" }}>Create and share the link</h3>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <span>Navigate to the <strong>Link Setup</strong> section in Branch.</span> },
      { n: "2", body: <span>Choose your preferred <strong>link format</strong> from the available options.</span> },
      { n: "3", body: <span>Enter a <strong>descriptive link name</strong> for tracking purposes (e.g., <code className="step-list__code">cj-brand-q3-2025</code>).</span> },
      { n: "4", body: <span>Select <strong>CJ</strong> from the Ad Partner dropdown.</span> },
      { n: "5", body: <span>Add any additional <strong>analytics parameters</strong> needed for your reporting setup.</span> },
      { n: "6", body: <span>Click <strong>Create Link</strong> and copy the generated attribution URL.</span> },
      { n: "7", body: <span><strong>Provide the link to your CIE</strong> for testing, validation, and publisher distribution.</span> },
    ]}
  />

  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 12px" }}>Generated links follow this format:</p>

  <DynamicCodeBlock
    label="Link Format"
    language="text"
    snippet="https://[your-app].app.link/[unique-identifier]?[parameters]"
    params={[]}
  />

  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "16px 0 12px" }}>Optional analytics parameters to append:</p>

  <DynamicCodeBlock
    label="Optional Parameters"
    language="text"
    snippet={"campaign=[your_campaign_id]\nchannel=affiliate_marketing\nfeature=cj_integration\nstage=conversion"}
    params={[]}
  />

  <SectionWhite>
    <p style={{ margin: 0, fontSize: "14px", lineHeight: 1.6 }}>
      <strong>Screenshot opportunity:</strong> Branch link creation form with CJ selected as the Ad Partner and the generated link displayed with the copy button.
    </p>
  </SectionWhite>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Step 6 ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Step 6 &#8212; Test the Integration
  </h2>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 20px" }}>
    Complete testing on both iOS and Android before going live. Share results with your CIE for postback validation.
  </p>

  <PreflightNote
    items={[
      "CJ Enterprise ID is entered correctly in Branch.",
      "All required Action IDs are configured and match CIE documentation.",
      "Attribution links are generated and accessible.",
      "Branch SDK is correctly implemented in the app.",
    ]}
  />

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "24px 0 12px" }}>Install testing</h3>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <span>Use the <strong>CJ-provided test link</strong> to initiate a clean app install on a test device.</span> },
      { n: "2", body: <span>Confirm the install event fires and attributes correctly to the CJ partner in Branch.</span> },
      { n: "3", body: <span>Verify postback delivery with your CIE and confirm revenue attribution if applicable.</span> },
    ]}
  />

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "24px 0 12px" }}>In-app event testing</h3>

  <StepList
    color="#025450"
    steps={[
      { n: "1", body: <span>Trigger each configured in-app event on the test device.</span> },
      { n: "2", body: <span>Verify event data reaches CJ systems and revenue values pass accurately.</span> },
      { n: "3", body: <span>Test events both within and outside attribution windows to confirm window enforcement.</span> },
    ]}
  />

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "24px 0 12px" }}>Enable debug mode</h3>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 12px" }}>
    Use Branch&#39;s debug mode to capture detailed event logs during testing.
  </p>

  <DynamicCodeBlock
    label="iOS"
    language="objectivec"
    snippet="[Branch setDebug];"
    params={[]}
  />

  <DynamicCodeBlock
    label="Android"
    language="java"
    snippet="Branch.enableDebugMode();"
    params={[]}
  />

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "24px 0 12px" }}>Document and submit test results</h3>

  <DynamicCodeBlock
    label="Test Results Template"
    language="text"
    snippet={"Device:         [iOS / Android version]\nTest Link:      [CJ test URL used]\nEvents Tested:  [list of events]\nResults:        [pass / fail per event]\nTimestamps:     [when each test ran]\nIssues:         [any problems encountered]"}
    params={[]}
  />

  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "16px 0 0" }}>
    Send this documentation to your CIE. CIE confirms successful postback receipt and approves production launch.
  </p>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Step 7 ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Step 7 &#8212; Go Live and Monitor
  </h2>

  <PreflightNote
    items={[
      "All tests passed and CIE has confirmed postback receipt.",
      "Production attribution links are configured.",
      "Monitoring alerts are active.",
      "Team is trained on the dashboard and escalation process.",
    ]}
  />

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "24px 0 12px" }}>Post-launch monitoring</h3>

  <AdvancedTable
    data={[
      { "Metric": "Postback Delivery Rate", "Frequency": "Daily",  "Alert Threshold": "Less than 95% delivery" },
      { "Metric": "Attribution Accuracy",   "Frequency": "Weekly", "Alert Threshold": "Variance greater than 5%" },
      { "Metric": "Revenue Tracking",       "Frequency": "Daily",  "Alert Threshold": "Missing revenue data" },
      { "Metric": "Link Performance",       "Frequency": "Daily",  "Alert Threshold": "Broken or slow links" },
    ]}
  />

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Troubleshooting ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 16px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Troubleshooting
  </h2>

  <AdvancedTable
    data={[
      { "Issue": "No Postbacks Received",           "Symptoms": "CJ reports no data after 24 hours",                  "Resolution": "Verify Enterprise ID accuracy. Confirm Action IDs match CIE specs. Check Branch SDK implementation." },
      { "Issue": "Incorrect Attribution",            "Symptoms": "Events attributed to wrong source",                  "Resolution": "Verify link configuration. Review attribution window settings. Re-check SDK integration." },
      { "Issue": "Missing Revenue Data",             "Symptoms": "Events fire but revenue is absent",                  "Resolution": "Confirm revenue parameter passes through Branch event. Check data mapping configuration." },
      { "Issue": "Link Errors",                      "Symptoms": "Links fail to redirect",                             "Resolution": "Test link functionality. Verify app store configurations. Check deep link handling in-app." },
      { "Issue": "Lost Custom Mappings After Reset", "Symptoms": "Non-standard parameter data no longer passes to CJ", "Resolution": "Contact your CIE immediately. Provide your pre-reset configuration backup. A custom integration rebuild may be required." },
    ]}
  />

  <h3 style={{ fontSize: "15px", fontWeight: 600, color: "#1e293b", margin: "28px 0 12px" }}>CIE escalation guide</h3>

  <table style={{ width: "100%", borderCollapse: "collapse", fontFamily: "IBM Plex Sans, sans-serif", marginBottom: "24px" }}>
    <thead>
      <tr>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Urgency</th>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Condition</th>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Immediate</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>No postbacks after 24 hours</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Contact CIE now</td>
      </tr>
      <tr style={{ background: "#f9fafb" }}>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Priority</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Revenue discrepancies greater than 10%</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Contact CIE same day</td>
      </tr>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Standard</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>General configuration questions</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Submit via CJ Support</td>
      </tr>
      <tr style={{ background: "#f9fafb" }}>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Scheduled</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Performance reviews</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Monthly cadence</td>
      </tr>
    </tbody>
  </table>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Best Practices ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 16px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Best Practices
  </h2>

  <SectionWhite>
    <ul style={{ margin: 0, padding: "0 0 0 20px", display: "flex", flexDirection: "column", gap: "12px" }}>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>Attribution windows</strong> &#8212; Align Branch and CJ attribution periods to prevent discrepancies between platforms.</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>Link naming</strong> &#8212; Use descriptive, consistent naming conventions (e.g., cj-campaign-date) so links are easy to identify in reports.</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>SDK versions</strong> &#8212; Keep the Branch SDK updated to the latest stable release. Outdated SDKs are a common source of attribution and postback errors.</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>Regular testing</strong> &#8212; Run monthly validation tests to catch drift before it affects commission payments.</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>Access control</strong> &#8212; Limit Branch dashboard access to team members who need it. Treat the Enterprise ID as a credential.</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}><strong>Data privacy</strong> &#8212; Ensure your CJ and Branch configurations comply with GDPR, CCPA, and any other applicable privacy regulations.</li>
    </ul>
  </SectionWhite>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Advanced Configuration ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 12px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Advanced Configuration
  </h2>
  <p style={{ fontSize: "14px", color: "#334155", lineHeight: 1.7, margin: "0 0 16px" }}>
    For complex event structures, work with your CIE to configure:
  </p>
  <SectionWhite>
    <ul style={{ margin: 0, padding: "0 0 0 20px", display: "flex", flexDirection: "column", gap: "8px" }}>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}>Custom parameter mapping and event data transformation</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}>Advanced attribution logic and multi-touch attribution models</li>
      <li style={{ fontSize: "14px", lineHeight: 1.6 }}>Integration with Google Analytics, Facebook Ads, CRM systems, or internal analytics pipelines</li>
    </ul>
  </SectionWhite>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Resources ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 16px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Resources
  </h2>

  <FeatureGrid>
    <FeatureWhite
      icon="🌿"
      title="Branch Universal Links"
      description="Configure iOS Universal Links for seamless app-to-web attribution."
      href="https://help.branch.io/developers-hub/docs/ios-universal-links"
    />
    <FeatureWhite
      icon="📊"
      title="Branch Attribution Methods"
      description="Understand how Branch attributes installs and events across channels."
      href="https://help.branch.io/developers-hub/docs/attribution-methods"
    />
    <FeatureWhite
      icon="📡"
      title="Branch Postback Configuration"
      description="Reference guide for configuring and debugging postback delivery."
      href="https://help.branch.io/developers-hub/docs/postback-configuration"
    />
    <FeatureWhite
      icon="🔧"
      title="CJ Technical Documentation"
      description="CJ developer resources including API references and integration guides."
      href="https://developers.cj.com/"
    />
    <FeatureWhite
      icon="🧪"
      title="Branch Link Validator"
      description="Test and debug attribution links before sharing with publishers."
      href="https://branch.io/resources/tools/link-validator"
    />
    <FeatureWhite
      icon="💬"
      title="CJ Support Center"
      description="Reach CJ support for account, integration, and technical questions."
      href="https://support.cj.com/"
    />
  </FeatureGrid>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── FAQ ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 16px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    FAQ
  </h2>

  <SectionWhite>
    <p style={{ margin: "0 0 6px", fontSize: "14px", fontWeight: 600, color: "#0f172a" }}>How long does the full integration take?</p>
    <p style={{ margin: 0, fontSize: "14px", color: "#475569", lineHeight: 1.65 }}>Typically 2&#8211;3 business days, including CIE coordination, testing, and production approval.</p>
  </SectionWhite>

  <SectionWhite>
    <p style={{ margin: "0 0 6px", fontSize: "14px", fontWeight: 600, color: "#0f172a" }}>Can I track both new and existing users?</p>
    <p style={{ margin: 0, fontSize: "14px", color: "#475569", lineHeight: 1.65 }}>Yes. Attribution rules for new vs. returning users depend on your CJ program terms and Branch configuration. Confirm the logic with your CIE.</p>
  </SectionWhite>

  <SectionWhite>
    <p style={{ margin: "0 0 6px", fontSize: "14px", fontWeight: 600, color: "#0f172a" }}>What happens if I need to change an Action ID after going live?</p>
    <p style={{ margin: 0, fontSize: "14px", color: "#475569", lineHeight: 1.65 }}>Contact your CIE to update the Action ID in the CJ system, then update the corresponding postback in Branch. Re-testing is strongly recommended before treating new data as reliable.</p>
  </SectionWhite>

  <SectionWhite>
    <p style={{ margin: "0 0 6px", fontSize: "14px", fontWeight: 600, color: "#0f172a" }}>Does this integration support deep linking?</p>
    <p style={{ margin: 0, fontSize: "14px", color: "#475569", lineHeight: 1.65 }}>Yes. Branch deep linking works seamlessly alongside CJ affiliate attribution.</p>
  </SectionWhite>

  <SectionWhite>
    <p style={{ margin: "0 0 6px", fontSize: "14px", fontWeight: 600, color: "#0f172a" }}>Can I use a custom domain for CJ attribution links?</p>
    <p style={{ margin: 0, fontSize: "14px", color: "#475569", lineHeight: 1.65 }}>Yes. Configure your custom domain in Branch settings before generating CJ links.</p>
  </SectionWhite>

  <SectionWhite>
    <p style={{ margin: "0 0 6px", fontSize: "14px", fontWeight: 600, color: "#0f172a" }}>How accurate is the attribution?</p>
    <p style={{ margin: 0, fontSize: "14px", color: "#475569", lineHeight: 1.65 }}>Branch provides industry-leading attribution accuracy when the SDK is correctly implemented and postbacks are validated by the CIE before launch.</p>
  </SectionWhite>

  <hr style={{ border: "none", borderTop: "1px solid #e2e8f0", margin: "36px 0" }} />

  {/* ── Support ── */}
  <h2 style={{ fontSize: "20px", fontWeight: 600, color: "#0f172a", margin: "0 0 16px", paddingBottom: "10px", borderBottom: "1px solid #e2e8f0" }}>
    Support
  </h2>

  <table style={{ width: "100%", borderCollapse: "collapse", fontFamily: "IBM Plex Sans, sans-serif" }}>
    <thead>
      <tr>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Resource</th>
        <th style={{ padding: "10px 16px", textAlign: "left", fontSize: "11px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", background: "#025450", color: "#fff" }}>Link</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Branch Help Center</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px" }}><a href="https://help.branch.io" style={{ color: "#025450" }}>help.branch.io</a></td>
      </tr>
      <tr style={{ background: "#f9fafb" }}>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Branch Developer Docs</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px" }}><a href="https://developers.branch.io" style={{ color: "#025450" }}>developers.branch.io</a></td>
      </tr>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Branch Community</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px" }}><a href="https://community.branch.io" style={{ color: "#025450" }}>community.branch.io</a></td>
      </tr>
      <tr style={{ background: "#f9fafb" }}>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>CJ Support Center</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px" }}><a href="https://support.cj.com" style={{ color: "#025450" }}>support.cj.com</a></td>
      </tr>
      <tr>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>CJ Developer Docs</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px" }}><a href="https://developers.cj.com" style={{ color: "#025450" }}>developers.cj.com</a></td>
      </tr>
      <tr style={{ background: "#f9fafb" }}>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Your CIE</td>
        <td style={{ padding: "10px 16px", borderTop: "1px solid #edf2f7", fontSize: "13px", color: "#4a5568" }}>Contact your assigned CJ Integration Engineer directly</td>
      </tr>
    </tbody>
  </table>

</div>
