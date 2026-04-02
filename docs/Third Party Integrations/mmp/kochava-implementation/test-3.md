---
title: Test
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

# CJ In-App Event Tracking via Kochava

This guide walks developers through configuring CJ (Commission Junction) in-app event tracking using the Kochava platform. By the end, you'll have postback URLs configured to attribute in-app conversions, iOS ATT compliance handled, and SmartLinks set up for app install attribution.

<IntegrationSteps title="Integration at a Glance">
  <Step number="01" title="Configure Postback URLs" description="Set up CJ postback templates in the Kochava console to forward conversion events to CJ's tracking system." badge="Required" badgeColor="#34d399" />

  <Step number="02" title="iOS App Tracking Transparency (ATT)" description="Implement Kochava's privacy profiles and handle ATT consent status to maintain attribution in a privacy-compliant way." badge="Required" badgeColor="#34d399" />

  <Step number="03" title="SmartLinks for Install Attribution" description="Create Kochava SmartLinks to route users to the correct app store and attribute app installs from off-network channels." badge="Recommended" badgeColor="#fbbf24" />

  <Step number="04" title="Test Your Implementation" description="Trigger test events, verify Kochava event logs, and confirm CJ is receiving the correct conversion data." badge="Required" badgeColor="#34d399" />
</IntegrationSteps>

***

# Prerequisites

<PreflightNote
  items={[
    "You must have an active Kochava account with your app already configured in the console.",
    "You will need your CJ CID (Campaign ID), event TYPE identifiers, and the Signature authentication token provided by your CJ account representative.",
    "The Kochava SDK must be integrated in your app before postbacks can fire. If using server-to-server (S2S) integration, ensure your S2S pipeline is operational.",
    "For iOS, ensure your app is requesting ATT authorization using Apple's AppTrackingTransparency framework before any tracking begins.",
    "Code examples are provided for reference only. CJ does not guarantee their accuracy for your specific platform or setup."
  ]}
/>

***

# Step 1 — Configure Postback URLs

When a user completes an in-app action (such as a purchase), Kochava fires a postback URL to notify CJ. Kochava provides pre-configured CJ postback templates that simplify this setup.

**How postbacks flow:**

<SectionWhite>
  1. User completes an in-app action (purchase, registration, etc.)
  2. Your app sends the event to the Kochava SDK or S2S endpoint
  3. Kochava processes the event and fires the configured CJ postback URL
  4. CJ receives the conversion data and attributes it to the correct campaign and publisher
</SectionWhite>

## Access Postback Configuration

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Log in to the <strong>Kochava console</strong> at <a href="https://console.kochava.com/" target="_blank" rel="noopener noreferrer">console.kochava.com</a>.</> },
    { n: "2", body: <>Navigate to your app under <strong>Apps & Assets</strong>.</> },
    { n: "3", body: <>Select <strong>Event Configuration</strong> &gt; <strong>Postbacks</strong>.</> },
    { n: "4", body: <>Click <strong>Add Postback</strong> or <strong>New Postback Template</strong>.</> },
    { n: "5", body: <>Select <strong>CJ (Commission Junction)</strong> from the network dropdown.</> },
    { n: "6", body: <>Enter your <strong>CID</strong>, specify the <strong>TYPE</strong> for the event, and input the <strong>Signature</strong> value provided by CJ.</> },
    { n: "7", body: <>Map the Kochava event to the postback — for example, your <strong>Purchase</strong> event maps to the CJ <code>sale</code> postback type.</> },
    { n: "8", body: <>Click <strong>Save</strong>.</> },
  ]}
/>

<Callout icon="📸" theme="default">
  ### **Suggested screenshot:** The Kochava postback configuration form with CID, TYPE, and Signature fields filled in for a CJ integration.
</Callout>

## Postback Parameters

<ExpandableParamTable
  params={[
    {
      name: "CID",
      description: "Your unique CJ Campaign Identifier. Provided by your CJ account representative.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [
          { value: "5558879" },
        ],
        note: "Your CID is tied to a specific advertiser program in CJ. Use the CID associated with the app you are configuring.",
      },
    },
    {
      name: "TYPE",
      description: "The event type you are tracking. Must match the action tracker configured in CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { label: "Purchase", value: "sale" },
          { label: "Form Submission", value: "lead" },
          { label: "Account Creation", value: "registration" },
        ],
        note: "The TYPE value must correspond to an active action tracker in your CJ advertiser account.",
      },
    },
    {
      name: "Signature",
      description: "Authentication token provided by CJ to verify that postback requests originate from an authorized source.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Event Value",
      description: "The revenue or conversion value passed with the event. Typically mapped to a dynamic Kochava macro such as {revenue}.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [
          { value: "29.99" },
          { value: "149.00" },
        ],
        note: "Map this to the Kochava {revenue} macro so the actual transaction value is forwarded to CJ dynamically.",
      },
    },
  ]}
/>

## Example Event Mapping

<DynamicCodeBlock
  label="Postback Mapping"
  language="javascript"
  snippet={`// Kochava event → CJ postback configuration
{
  kochava_event_name: "Purchase",
  cj_postback: {
    CID:       "{{cid}}",
    TYPE:      "sale",
    Signature: "{{signature}}",
    value:     "{revenue}"   // Kochava dynamic macro
  }
}`}
  params={[
    { key: "cid",       fallback: "YOUR_CJ_CID" },
    { key: "signature", fallback: "YOUR_SIGNATURE_TOKEN" },
  ]}
/>

***

# Step 2 — iOS App Tracking Transparency (ATT)

Since iOS 14, apps must request user permission before collecting device identifiers used for tracking. Kochava's Privacy Profiles automate the correct behavior based on each user's ATT consent status.

## How Kochava Handles ATT

<SectionWhite>
  Kochava applies a **default ATT opt-out privacy profile** automatically for users who deny tracking. This profile maximizes data collection within Apple's compliance guidelines and maintains attribution capability — typically through SKAdNetwork — without requiring additional configuration for most apps.

  You only need to customize the privacy profile if your organization requires stricter data limits beyond Apple's baseline requirements.
</SectionWhite>

## SDK Integration (Client-Side)

When using the Kochava SDK, the privacy profile rules apply automatically based on the user's ATT response. No additional code is required for standard compliance.

<DynamicCodeBlock
  label="Swift — ATT Request (iOS)"
  language="javascript"
  snippet={`import AppTrackingTransparency

// Request ATT authorization before initializing Kochava
ATTrackingManager.requestTrackingAuthorization { status in
    switch status {
    case .authorized:
        // Full IDFA available — standard tracking enabled
        print("ATT authorized")
    case .denied, .restricted:
        // Kochava privacy profile takes effect automatically
        print("ATT denied — privacy profile active")
    case .notDetermined:
        print("ATT not yet determined")
    @unknown default:
        break
    }
    // Initialize Kochava SDK after ATT response
    KochavaTracker.shared.start(withAppGuid: "{{appGuid}}")
}`}
  params={[
    { key: "appGuid", fallback: "YOUR_KOCHAVA_APP_GUID" },
  ]}
/>

## Server-to-Server (S2S) Integration

When using S2S integration, privacy profile rules **do not apply automatically**. You must apply data redaction on your server before sending payloads to Kochava, and you must include the ATT status in every request.

<PreflightNote
  items={[
    "Apply data redaction for opted-out users BEFORE sending payloads to Kochava — privacy profiles do not automatically filter S2S data.",
    "Always include the att parameter in your S2S payload. If omitted, Kochava infers opt-out status from the absence of an IDFA.",
    "Only include the idfa field when ATT status is authorized (att: 3). Sending IDFA for denied or restricted users violates Apple's privacy policy."
  ]}
/>

<DynamicCodeBlock
  label="S2S Payload — JSON"
  language="javascript"
  snippet={`{
  "app_tracking_transparency": {
    "att": {{attStatus}}
  },
  "device_ids": {
    "idfa": "{{idfa}}"
  },
  "event_name": "purchase",
  "event_data": {
    "revenue": 29.99,
    "currency": "USD"
  }
}

// att values:
// 0 = not determined
// 1 = restricted
// 2 = denied
// 3 = authorized (only send idfa when att is 3)`}
  params={[
    { key: "attStatus", fallback: "3" },
    { key: "idfa",      fallback: "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" },
  ]}
/>

## ATT Tracking Behavior

<ExpandableParamTable
  params={[
    {
      name: "ATT Authorized",
      description: "User has opted in. Full device identifier (IDFA) collection is available. Standard attribution and postbacks fire with complete data.",
      required: "Full tracking",
      expandable: true,
      details: {
        note: "IDFA is available. All standard Kochava tracking features are enabled. CJ postbacks fire with full attribution data including device-level identifiers.",
      },
    },
    {
      name: "ATT Denied / Restricted",
      description: "User has opted out. No IDFA is collected. Kochava uses SKAdNetwork for privacy-preserving attribution. Postbacks fire with available data per the active privacy profile.",
      required: "Limited tracking",
      expandable: true,
      details: {
        note: "Attribution relies on Apple's SKAdNetwork framework. Conversion data is aggregated — individual-level attribution is not available. Privacy profile controls which fields are included in postbacks.",
      },
    },
    {
      name: "ATT Not Determined",
      description: "The ATT prompt has not been shown yet. Kochava treats this as opted-out until the user responds.",
      required: "Deferred",
      expandable: true,
      details: {
        note: "Request ATT authorization as early as possible in your app flow, before any tracking-dependent features are used.",
      },
    },
  ]}
/>

<Callout icon="📸" theme="default">
  ### **Suggested diagram:** A flowchart showing the three ATT decision paths (authorized / denied / not determined) and the resulting data collection and attribution behavior for each.
</Callout>

## Customize Privacy Profiles (Optional)

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>In the Kochava console, navigate to <strong>Apps & Assets</strong> &gt; <strong>Privacy</strong>.</> },
    { n: "2", body: <>Select <strong>Privacy Profiles</strong>.</> },
    { n: "3", body: <>Click <strong>Create New Profile</strong> or edit the existing default profile.</> },
    { n: "4", body: <>Configure data collection rules for opted-out users per your organization's requirements.</> },
    { n: "5", body: <>Apply the profile to your app and click <strong>Save</strong>.</> },
  ]}
/>

For full documentation on privacy profile configuration, see [Kochava Privacy Profiles Guide](https://support.kochava.com/create-manage-apps/creating-and-editing-privacy-profiles/).

***

# Step 3 — SmartLinks for Install Attribution

SmartLinks are intelligent deep links that route users to the correct app store based on device type and attribute app installs back to the originating campaign.

## What SmartLinks Do

<FeatureGrid>
  <FeatureWhite icon="📱" title="Platform-Aware Routing" description="Automatically redirects iOS users to the App Store and Android users to Google Play — no manual branching required." />

  <FeatureWhite icon="📧" title="Off-Network Attribution" description="Attributes installs from email, SMS, social media, and QR codes — channels that don't pass through traditional affiliate networks." />

  <FeatureWhite icon="⬛" title="QR Code Generation" description="Generates dynamic (digital) or static (print) QR codes directly from the Kochava console. Ideal for packaging, print ads, and onboarding flows." />
</FeatureGrid>

## Platform Routing Reference

<FilterableParamTable
  description="SmartLinks detect the user's device platform and redirect to the configured destination. Set a catch-all URL for platforms without a dedicated app."
  columns={[
    { key: "platform", label: "Device Platform", isCode: true },
    { key: "destination", label: "Redirect Destination" },
    { key: "notes", label: "Notes" },
  ]}
  filters={[]}
  searchKeys={["platform", "destination"]}
  rows={[
    { platform: "iOS", destination: "Apple App Store", notes: "Configured via the iOS App Store URL field in the SmartLink settings." },
    { platform: "Android", destination: "Google Play Store", notes: "Configured via the Android Play Store URL field." },
    { platform: "Amazon", destination: "Google Play Store", notes: "Routes to Google Play unless an Amazon app is explicitly added to the SmartLink." },
    { platform: "Windows", destination: "Catch-All Destination URL", notes: "Requires a Windows app to be added, otherwise falls back to the catch-all URL." },
    { platform: "Other / Unknown", destination: "Catch-All Destination URL", notes: "Set a fallback URL (e.g. your website) to handle unrecognized platforms." },
  ]}
/>

## Create a SmartLink

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Navigate to <strong>SmartLinks</strong> in the Kochava console.</> },
    { n: "2", body: <>Click <strong>Create SmartLink</strong>.</> },
    { n: "3", body: <>Enter a descriptive <strong>SmartLink Name</strong> — for example, <code>Email_Campaign_Q1</code> or <code>QR_Onboarding_Print</code>.</> },
    { n: "4", body: <>Add your <strong>iOS App Store URL</strong> and <strong>Android Play Store URL</strong>.</> },
    { n: "5", body: <>Optionally, set a <strong>Catch-All URL</strong> (your website or a landing page) as a fallback for unsupported platforms.</> },
    { n: "6", body: <>If you need a QR code, select <strong>Generate QR Code</strong> and choose <strong>Dynamic</strong> (for digital use) or <strong>Static</strong> (for print).</> },
    { n: "7", body: <>Copy the SmartLink URL and deploy it in your campaign.</> },
  ]}
/>

<Callout icon="📸" theme="default">
  ### **Suggested screenshot/diagram:** A SmartLink QR code with annotations showing how iOS, Android, and unknown devices are routed to different destinations.
</Callout>

<Callout icon="💡" theme="default">
  ### **Tip:** Default SmartLinks for iOS and Android are created automatically when you configure a new app in Kochava — check these before creating new ones.
</Callout>

***

# Testing Your Implementation

Before enabling live traffic, verify that events are reaching Kochava correctly and that CJ is receiving the expected conversion data.

## Verify Postbacks

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Trigger a test event in your app using a test device or Kochava's built-in test mode.</> },
    { n: "2", body: <>In the Kochava console, navigate to <strong>Real-Time Reports</strong> and confirm the event appears with the correct parameters.</> },
    { n: "3", body: <>Check CJ's reporting interface to confirm the conversion was received and attributed to the correct campaign.</> },
    { n: "4", body: <>Repeat for each event type you have configured (e.g., <code>sale</code>, <code>lead</code>).</> },
  ]}
/>

## Test Scenarios

<ExpandableParamTable
  params={[
    {
      name: "Opted-In User Purchase",
      description: "User authorizes ATT, then completes a purchase. Full attribution data should appear in the CJ postback.",
      required: "Test this",
      expandable: true,
      details: {
        note: "Expected result: CJ postback fires with complete attribution data including IDFA and revenue value. Verify in Kochava Real-Time Reports and CJ reporting.",
      },
    },
    {
      name: "Opted-Out User Purchase",
      description: "User denies ATT, then completes a purchase. Postback should fire with limited data per your active privacy profile.",
      required: "Test this",
      expandable: true,
      details: {
        note: "Expected result: Postback fires without IDFA. Attribution is handled via SKAdNetwork. Verify that your privacy profile is not blocking the postback entirely.",
      },
    },
    {
      name: "SmartLink Click-Through Install",
      description: "User clicks a SmartLink in an email or QR code, installs the app from the store, and launches the app.",
      required: "Test this",
      expandable: true,
      details: {
        note: "Expected result: App install is attributed to the SmartLink campaign in Kochava. Verify the install appears in campaign reporting with the correct channel.",
      },
    },
  ]}
/>

***

# Troubleshooting

<ExpandableParamTable
  params={[
    {
      name: "Postbacks not firing",
      description: "Events are arriving in Kochava but CJ is not receiving postbacks.",
      required: "Check",
      expandable: true,
      details: {
        note: "Verify that event names in your app match exactly what is configured in Kochava. Confirm CID, TYPE, and Signature values are correct. Review the postback queue status in Kochava for error messages.",
      },
    },
    {
      name: "Missing attribution data",
      description: "Postbacks are firing but conversion data is incomplete or attribution is missing.",
      required: "Check",
      expandable: true,
      details: {
        note: "For S2S integrations: confirm you are passing the att parameter and applying data redaction before sending to Kochava. For SDK integrations: confirm ATT authorization is requested before tracking begins.",
      },
    },
    {
      name: "SmartLink not redirecting correctly",
      description: "Users are landing on the wrong destination or the catch-all URL instead of the app store.",
      required: "Check",
      expandable: true,
      details: {
        note: "Test the SmartLink on each target platform (iOS, Android). Verify that App Store and Play Store URLs are correctly formatted and that the correct apps are configured in SmartLink settings.",
      },
    },
    {
      name: "S2S events failing ATT compliance check",
      description: "S2S payloads are being rejected or returning privacy-related errors.",
      required: "Check",
      expandable: true,
      details: {
        note: "Ensure you are only including the idfa field when att is set to 3 (authorized). For all other ATT states, omit the IDFA from the payload and apply server-side redaction before submitting.",
      },
    },
  ]}
/>

***

# Additional Resources

<FeatureGrid>
  <FeatureWhite icon="🔐" title="Privacy Profiles Guide" description="Configure data collection rules for opted-out users in the Kochava console." href="https://support.kochava.com/create-manage-apps/creating-and-editing-privacy-profiles/" />

  <FeatureWhite icon="🔗" title="SmartLinks Setup Guide" description="Step-by-step instructions for creating and managing SmartLinks in Kochava." href="https://support.kochava.com/linksoverview/creating-and-editing-smartlinks/" />

  <FeatureWhite icon="🛠️" title="Kochava Support Portal" description="Access the Kochava learning center, documentation, and support resources." href="https://support.kochava.com/" />
</FeatureGrid>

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
      Once postbacks, ATT handling, and SmartLinks are configured and tested, contact your <strong>CJ account representative</strong> to confirm that conversion data is flowing correctly in production reporting before enabling live affiliate traffic.
    </p>
  </div>
</div>
