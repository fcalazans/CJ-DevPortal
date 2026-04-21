---
title: AppsFlyer
deprecated: false
hidden: true
icon: far fa-a
metadata:
  title: 'AppsFlyer CJ inegration '
  description: >-
    AppsFlyer-CJ integration guide. Set up affiliate tracking, configure
    postbacks, test mobile app events. Step-by-step instructions
    included."**Keywords**: appsflyer cj integration, cj appsflyer setup,
    appsflyer affiliate tracking, appsflyer postback, in-app events cj,
    integrate cj with appsflyer, appsflyer cj not working, configure cj
    postbacks, test appsflyer cj, troubleshoot cj integration
  robots: index
---
# Pre-requisites

<PreflightNote
  items={[
    "Ensure you have admin access to your AppsFlyer dashboard and an active CJ advertiser account.",
    "Your mobile app (iOS and/or Android) must have the AppsFlyer SDK installed before proceeding.",
    "Contact CJ Support to obtain your CID (Company ID), Signature (optional), and Action IDs for each event type you intend to track.",
    "Code examples are provided for reference only. CJ does not guarantee their accuracy for your specific setup."
  ]}
/>

# Step 1 — Enable CJ Integration in AppsFlyer

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>In AppsFlyer, navigate to <strong>Collaboration &gt; Partner Marketplace</strong>.</> },
    { n: "2", body: <>Search for CJ using the PID: <code>cj_int</code> and select the CJ integration.</> },
    { n: "3", body: <>For each app (iOS and Android), open the <strong>Integration</strong> tab and toggle <strong>Activate partner</strong> to <strong>ON</strong>.</> },
    { n: "4", body: <>Navigate to <strong>Active Integrations</strong>, find CJ, and under the <strong>Permissions</strong> tab toggle <strong>Ad network permissions</strong> to <strong>ON</strong>.</> },
    { n: "5", body: <>To grant permissions to a specific user, add <strong>integrations@cj.com</strong>. Enabling view permissions allows CJ to assist with troubleshooting and optimisation.</> },
  ]}
/>

<Image align="center" border={true} width="75% " src="https://files.readme.io/2710dc233f78be2cb3918970d0b40552198e2f20803f18dbeedf9e0c7bcf8a3c-AppsFlyer_8.jpg" className="border" />

# Step 2 — Configure Postback Settings

## Disable Advanced Privacy

CJ's integration does not currently support Advanced Privacy for iOS 14.5+ users. Advanced Privacy must be turned off before configuring postbacks.

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>Locate the <strong>Advanced Privacy</strong> settings within the integration.</> },
    { n: "2", body: <>Toggle <strong>Advanced Privacy</strong> to <strong>OFF</strong>.</> },
    { n: "3", body: <>If the toggle is unavailable, Aggregated Advanced Privacy must first be disabled at the App Settings level. Contact your AppsFlyer account administrator if you lack the required permissions.</> },
  ]}
/>

<Image align="center" border={true} src="https://files.readme.io/957f9e0d381d017950ff137f2bf17c05824572cd0c6de49c332ba09c6447e4e3-AppsFlyer_2.jpg" className="border" />

<div
  style={{
    background: "rgba(180,83,9,0.06)", border: "1px solid rgba(251,191,36,0.25)",
    borderLeft: "3px solid #b45309", borderRadius: "6px",
    padding: "14px 16px", margin: "8px 0 36px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}
>
  <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>⚠️</span>

  <div>
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#b45309", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      Advanced Privacy Warning
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
      With Advanced Privacy <strong>ON</strong>, user-level data and fraud reports will not be available for non-consenting iOS users. This will impact CJ's ability to attribute and report on affiliate-driven installs from iOS traffic.
    </p>
  </div>
</div>

## General Settings

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Within the integration, open the <strong>Integration</strong> tab and locate <strong>General Settings</strong>.</> },
    { n: "2", body: <>Enter your CJ-provided IDs and configure the fields as described in the table below.</> },
    { n: "3", body: <>Leave <strong>Event Name</strong> as <code>Install</code> and <strong>Sending Option</strong> as <code>This partner only</code> unless otherwise advised by your CJ team.</> },
    { n: "4", body: <>Click <strong>Save Integration</strong>.</> },
  ]}
/>

<ExpandableParamTable
  params={[
    {
      name: "CID",
      description: "Your unique CJ Company ID. A static value provided by CJ.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Action ID (Type)",
      description: "Identifies app install events. A static value provided by CJ — one Action ID is issued per event type.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Signature",
      description: "An additional security parameter provided by CJ. Not required for all accounts.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "Event Name",
      description: "The name of the event being tracked. Leave as the default value unless instructed otherwise by CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "Install" },
        ],
        note: "Keep as default. Changing this value may cause postbacks to be unrecognised by CJ.",
      },
    },
    {
      name: "Sending Option",
      description: "Controls which traffic sources send postbacks to CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "This partner only" },
          { value: "All media sources, including organic" },
        ],
        note: "Use 'This partner only' as the default. Only change to 'All media sources' if explicitly required by your CJ programme setup.",
      },
    },
  ]}
/>

<Image align="center" width="55% " src="https://files.readme.io/ef2147b7f3c0adbe0cf174aaf82f5b7cfd0ce1383d0ccf5e953bc0d30541c945-AppsFlyer4.jpg" />

<Image align="center" width="75% " src="https://files.readme.io/6419a0f3dd178e8df80a224646044712c58a7d682505e8b3a3ecdce90898dba1-AppsFlyer5.jpg" />

## In-App Event Configuration

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Enter the same <strong>CID</strong> and <strong>Signature</strong> (if applicable) used in General Settings.</> },
    { n: "2", body: <>Toggle <strong>In-app event postback</strong> to <strong>ON</strong>.</> },
    { n: "3", body: <>Set the postback window to be <strong>equal to or greater than</strong> the Action Referral Period defined in your CJ Programme Terms. Best practice is to set a longer window in AppsFlyer and control the actual referral period within CJ.</> },
    { n: "4", body: <>Click <strong>Add Event</strong> for each in-app event you wish to track and configure the fields as described in the table below.</> },
    { n: "5", body: <>Click <strong>Save Integration</strong>.</> },
  ]}
/>

<ExpandableParamTable
  params={[
    {
      name: "AppsFlyer Event",
      description: "The in-app event as defined in your AppsFlyer SDK implementation. Select from the dropdown.",
      required: "Required",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "af_purchase" },
          { value: "af_complete_registration" },
          { value: "af_subscribe" },
        ],
        note: "The dropdown is populated from events your SDK has already sent to AppsFlyer. If an event is missing, ensure the SDK has fired it at least once.",
      },
    },
    {
      name: "Mapped to Partner Event",
      description: "The CJ Action ID that corresponds to this in-app event. Provided by CJ — one Action ID per event type.",
      required: "Required",
      expandable: false,
    },
    {
      name: "For Users From",
      description: "Determines which attributed users trigger a postback to CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "This partner only" },
          { value: "All media sources, including organic" },
        ],
        note: "Set to 'This partner only' unless your programme requires broader attribution reporting.",
      },
    },
    {
      name: "Including",
      description: "Controls whether revenue and event values are included in the postback sent to CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "Enum",
        allowedValues: [
          { value: "Values & revenue" },
          { value: "No values" },
        ],
        note: "Always select 'Values & revenue' to ensure accurate commission calculation and ROI reporting in CJ.",
      },
    },
  ]}
/>

<Image align="center" src="https://files.readme.io/738db435ceb5b7beb81e731e60cc44a0f731508a0c58a2afd43c8bb67fcf065e-AppsFlyer7.jpg" />

# Step 3 — Generate Attribution Link

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Within the integration, navigate to the <strong>Attribution link</strong> tab.</> },
    { n: "2", body: <>Under attribution link type, select <strong>Use OneLink</strong>.</> },
    { n: "3", body: <>Copy the URL from the <strong>Click attribution link</strong> field.</> },
    { n: "4", body: <>Send this URL to your <strong>CJ Integration team</strong>. They will append the necessary attribution and retargeting parameters and return test links for validation.</> },
  ]}
/>

<div
  style={{
    background: "rgba(2,84,80,0.05)", border: "1px solid rgba(2,84,80,0.15)",
    borderLeft: "3px solid #025450", borderRadius: "6px",
    padding: "14px 16px", margin: "8px 0 36px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}
>
  <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>📱</span>

  <div>
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#025450", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      About OneLink
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
      OneLink automatically routes users to the correct destination — desktop web, in-app, or the App Store / Google Play — based on the user's device and context. Do not substitute a standard deep link or direct store URL.
    </p>
  </div>
</div>

# Step 4 — Test the Integration

Before activating live affiliate traffic, work with your CJ Integration team to validate postback receipt end-to-end. Perform all tests on both iOS and Android.

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>Use the CJ-provided test link to perform a <strong>fresh app install</strong> on a test device.</> },
    { n: "2", body: <>Trigger each <strong>in-app event</strong> configured in Step 2 and confirm revenue values are passing correctly.</> },
    { n: "3", body: <>Document your test results including device types used, event timestamps, and any error messages encountered.</> },
    { n: "4", body: <>Share results with your <strong>CJ Integration team</strong> and await confirmation that postbacks have been received from AppsFlyer.</> },
  ]}
/>

<div
  style={{
    background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)",
    borderLeft: "3px solid #047857", borderRadius: "6px",
    padding: "14px 16px", margin: "8px 0 36px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}
>
  <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>🎉</span>

  <div>
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      Integration Complete
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
      Once your <strong>CJ Integration Engineering team</strong> confirms postback receipt, your AppsFlyer–CJ integration is ready for live traffic. Remember to retest after any updates to your app or AppsFlyer configuration.
    </p>
  </div>
</div>