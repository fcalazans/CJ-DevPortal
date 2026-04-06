---
title: Test 2
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

# CJ In-App Event Tracking via Kochava

This guide walks developers through configuring CJ in-app event tracking using the Kochava platform. By the end, you'll have postback URLs configured to attribute in-app conversions, iOS ATT compliance handled, and SmartLinks set up for app install attribution.

<IntegrationSteps title="Integration at a Glance">
  <Step number="01" title="Configure Postback URLs" description="Set up CJ postback templates in the Kochava console to forward conversion events to CJ's tracking system." badge="Required" badgeColor="#34d399" />

  <Step number="02" title="iOS App Tracking Transparency (ATT)" description="Implement Kochava's privacy profiles and handle ATT consent status to maintain attribution in a privacy-compliant way." badge="Required" badgeColor="#34d399" />

  <Step number="03" title="SmartLinks for Install Attribution" description="Create Kochava SmartLinks to route users to the correct app store and attribute app installs from off-network channels." badge="Recommended" badgeColor="#fbbf24" />

  <Step number="04" title="Test Your Implementation" description="Trigger test events, verify Kochava event logs, and confirm CJ is receiving the correct conversion data." badge="Required" badgeColor="#34d399" />
</IntegrationSteps>

# Prerequisites

<PreflightNote
  items={[
    "You must have an active Kochava account with your app already configured in the console.",
    "You will need your CJ CID (Account ID), event TYPE identifiers (action IDs), and the Signature authentication token provided by your CJ account representative.",
    "The Kochava SDK must be integrated in your app before postbacks can fire. If using server-to-server (S2S) integration, ensure your S2S pipeline is operational.",
    "For iOS, ensure your app is requesting ATT authorization using Apple's AppTrackingTransparency framework before any tracking begins.",
    "Code examples are provided for reference only. CJ does not guarantee their accuracy for your specific platform or setup."
  ]}
/>

# Step 1 — Configure Postback URLs

When a user completes an in-app action (such as a purchase), Kochava fires a postback URL to notify CJ. Kochava provides pre-configured CJ postback templates that simplify this setup.

As of March 2026, both simple and advanced actions are supported, and select vertical parameters are supported (see the [Vertical Parameters](#vertical-parameters) section below).

**How postbacks flow:**

<SectionWhite>
  1. User completes an in-app action (purchase, registration, etc.)
  2. Your app sends the event to the Kochava SDK or S2S endpoint
  3. Kochava processes the event and fires the configured CJ postback URL
  4. CJ receives the conversion data and attributes it to the correct campaign and publisher
</SectionWhite>

## Choosing a Postback Template

Kochava provides two postback templates for CJ, differentiated by the type of tracking link used in your campaign. Both templates send a `trackingSource` parameter to CJ to identify the origin.

<FilterableParamTable
  columns={[
    { key: "template", label: "Template" },
    { key: "useWith", label: "Use With" },
    { key: "trackingSource", label: "trackingSource Value", isCode: true },
  ]}
  filters={[]}
  searchKeys={["template", "useWith"]}
  rows={[
    { template: "Legacy Template", useWith: "Platform-specific tracking links (iOS or Android links created separately)", trackingSource: "Kochava_legacy" },
    { template: "Universal / SmartLink Template", useWith: "Universal links or Kochava SmartLinks that route to multiple platforms from a single URL", trackingSource: "Kochava_universal" },
  ]}
/>

## Configuring CJ Actions

Create actions in CJ as you would for pixel tracking — the same action setup process applies for Kochava postback tracking. Your CJ integration engineer will provide the **CID**, **TYPE**, and **Signature** values you need to configure each postback. No additional tagging document is required.

## Access Postback Configuration

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Log in to the <strong>Kochava console</strong> at <a href="https://console.kochava.com/" target="_blank" rel="noopener noreferrer">console.kochava.com</a>.</> },
    { n: "2", body: <>Navigate to your app under <strong>Apps &amp; Assets</strong>.</> },
    { n: "3", body: <>Select <strong>Event Configuration</strong> &gt; <strong>Postbacks</strong>.</> },
    { n: "4", body: <>Click <strong>Add Postback</strong> or <strong>New Postback Template</strong>.</> },
    { n: "5", body: <>Select <strong>CJ (Commission Junction)</strong> from the network dropdown.</> },
    { n: "6", body: <>Choose the appropriate template (<strong>Legacy</strong> or <strong>Universal / SmartLink</strong>) based on your link type.</> },
    { n: "7", body: <>Enter your <strong>CID</strong>, specify the <strong>TYPE</strong> (action ID) for the event, and input the <strong>Signature</strong> value. These values are provided by your CJ integration engineer.</> },
    { n: "8", body: <>Click <strong>Save</strong>. Repeat for each in-app event you want to track.</> },
  ]}
/>

> **📸 Visual:** Screenshot of the Kochava postback configuration form with CJ Affiliate selected and CID/TYPE/Signature fields populated.

## Postback Parameters

<ExpandableParamTable
  params={[
    {
      name: "CID",
      description: "Your unique CJ Account Identifier. Provided by your CJ account representative.",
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
      description: "The action ID for the event you are tracking. Must match the action tracker ID configured in CJ.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [
          { value: "456354" },
        ],
        note: "Your TYPE corresponds to a specific action ID on your CJ advertiser account.",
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

## OID Behavior

The value sent in the `OID` parameter varies by event type:

* **Install events:** Kochava always sends `{kochava_device_id}_{timestamp_md5}`.
* **In-app purchase events:** Kochava sends the value of whatever macro the client has entered for OID — as long as the mapping matches an available value in the event segmentation. If no value is entered, Kochava defaults to `{kochava_device_id}_{timestamp_md5}`.

For example, if an advertiser passes a value called `offer_id` in their event segmentation and wants it forwarded to CJ, they should enter `{offer_id}` in the OID field.

## cjevent Click Tracking Setup

For CJ to attribute in-app conversions back to the correct publisher click, the `cjevent` value must be passed in the click tracking link. Add the following parameter at the advertiser account level in the CJ platform:

```
cjevent={eventId}
```

Contact your CJ integration engineer to confirm this is configured on your advertiser account before going live.

## Example Event Mapping

<DynamicCodeBlock
  label="Postback Mapping"
  language="javascript"
  snippet={`// Kochava event → CJ postback configuration
{
  kochava_event_name: "Purchase",
  cj_postback: {
    CID:       "{{cid}}",
    TYPE:      "000000",
    Signature: "{{signature}}",
    value:     "{revenue}"   // Kochava dynamic macro
  }
}`}
  params={[
    { key: "cid",       fallback: "YOUR_CJ_CID" },
    { key: "signature", fallback: "YOUR_SIGNATURE_TOKEN" },
  ]}
/>

## Vertical Parameters

Kochava supports a set of CJ vertical parameters for situational commissioning. A complete reference is also available on the CJ Developer Portal.

<ExpandableParamTable
  params={[
    {
      name: "applicationStatus",
      description: "Identifies the status of the application at the time the transaction is sent to CJ.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "instant_approved" },
          { value: "instant_declined" },
          { value: "pended" },
          { value: "approved" },
          { value: "declined" },
          { value: "declined_counter" },
        ],
      },
    },
    {
      name: "brand",
      description: "Brand of items purchased. If there are multiple items with different brands, one brand must be designated for the order.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "brandId",
      description: "Identifier of the brand of items purchased. If there are multiple items with different brands, one brand must be designated for the order.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "businessUnit",
      description: "Identifies the business unit the customer purchased through. If there are multiple items with different business units, one must be designated for the order.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "category",
      description: "Category of items purchased. If there are multiple items with different categories, one category must be designated for the order.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "class",
      description: "Class of item.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "contractLength",
      description: "Contract length, in months.",
      required: "Optional",
      expandable: true,
      details: { type: "Numeric" },
    },
    {
      name: "contractType",
      description: "Advertiser-specific contract description.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "customerStatus",
      description: "Indicates customer status based on past purchases.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "New" },
          { value: "Lapsed" },
          { value: "Return" },
        ],
      },
    },
    {
      name: "customerType",
      description: "Indicates the type of individual making the purchase as someone representing a group.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "destinationCity",
      description: "Customer service destination city name (e.g., New York City, Boston, Atlanta).",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "destinationCountry",
      description: "Customer service destination country code.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 3166-1 alpha 3 (e.g., USA, GBR, SWE)",
      },
    },
    {
      name: "destinationState",
      description: "Customer service destination state or province code.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 3166-2 country subdivision standard",
      },
    },
    {
      name: "location",
      description: "Identifies the customer location if different from customerCountry.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "loyaltyEarned",
      description: "Loyalty points earned on the transaction.",
      required: "Optional",
      expandable: true,
      details: { type: "Numeric" },
    },
    {
      name: "loyaltyStatus",
      description: "Indicates if the customer is a loyalty member.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "Yes" },
          { value: "No" },
        ],
      },
    },
    {
      name: "originCity",
      description: "Customer service origin city name (e.g., New York City, Ottawa, Los Angeles).",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "originCountry",
      description: "Customer service origin country code.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 3166-1 alpha 3 (e.g., USA, GBR, SWE)",
      },
    },
    {
      name: "originState",
      description: "Customer service origin state or province code (e.g., Alaska = US-AK, Bangkok = TH-10).",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 3166-2 country subdivision standard",
      },
    },
    {
      name: "promotion",
      description: "Promotion applied. If multiple promotions, values must be comma-separated.",
      required: "Optional",
      expandable: true,
      details: { type: "Alphanumeric" },
    },
    {
      name: "promotionAmount",
      description: "The numeric value associated with the promotion.",
      required: "Optional",
      expandable: true,
      details: { type: "Numeric" },
    },
    {
      name: "promotionConditionThreshold",
      description: "The threshold needed to qualify for the promotion.",
      required: "Optional",
      expandable: true,
      details: { type: "Numeric" },
    },
    {
      name: "promotionConditionType",
      description: "The type of conditions applied to the promotion.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "BRAND_CARD_SIGNUP_SPECIFIC" },
          { value: "BRAND_CARD_SPECIFIC" },
          { value: "LOCATION_SPECIFIC" },
          { value: "MEMBERSHIP_REQUIRED" },
          { value: "LOYALTY_REQUIRED" },
          { value: "EMAIL_SIGNUP_REQUIRED" },
          { value: "NEW_CUSTOMER_SPECIFIC" },
          { value: "PRODUCT_SPECIFIC" },
          { value: "POINT_OF_SALE_SPECIFIC" },
        ],
      },
    },
    {
      name: "promotionEnds",
      description: "End date of the promotion.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 8601 Timestamp (yyyy-mm-ddThh24:mm:ss.sss)",
        examples: [{ value: "2025-12-31T23:59:59.000" }],
      },
    },
    {
      name: "promotionStarts",
      description: "Start date of the promotion.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 8601 Timestamp (yyyy-mm-ddThh24:mm:ss.sss)",
        examples: [{ value: "2025-01-01T00:00:00.000" }],
      },
    },
    {
      name: "promotionType",
      description: "Category of promotion.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { value: "BOGO" },
          { value: "AMOUNT_OFF" },
          { value: "FREE_GIFT" },
          { value: "FREE_SHIP" },
          { value: "INTRODUCTORY_OFFER" },
          { value: "PERCENT_OFF" },
          { value: "COUPON" },
        ],
      },
    },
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

> **📸 Visual:** Flowchart showing the ATT decision tree — opted-in path (full IDFA, standard tracking) vs. opted-out path (no IDFA, SKAdNetwork, privacy profile rules).

## Customize Privacy Profiles (Optional)

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>In the Kochava console, navigate to <strong>Apps &amp; Assets</strong> &gt; <strong>Privacy</strong>.</> },
    { n: "2", body: <>Select <strong>Privacy Profiles</strong>.</> },
    { n: "3", body: <>Click <strong>Create New Profile</strong> or edit the existing default profile.</> },
    { n: "4", body: <>Configure data collection rules for opted-out users per your organization's requirements.</> },
    { n: "5", body: <>Apply the profile to your app and click <strong>Save</strong>.</> },
  ]}
/>

For full documentation on privacy profile configuration, see the [Kochava Privacy Profiles Guide](https://support.kochava.com/create-manage-apps/creating-and-editing-privacy-profiles/).

***

# Step 3 — SmartLinks for Install Attribution

SmartLinks are intelligent deep links that route users to the correct app store based on device type and attribute app installs back to the originating campaign.

## What SmartLinks Do

<FeatureGrid>
  <FeatureWhite icon="📱" title="Platform-Aware Routing" description="Automatically redirects iOS users to the App Store and Android users to Google Play — no manual branching required." />

  <FeatureWhite icon="📧" title="Off-Network Attribution" description="Attributes installs from email, SMS, social media, and QR codes — channels that don't pass through traditional affiliate networks." />

  <FeatureWhite icon="⬛" title="QR Code Generation" description="Generates dynamic QR codes for digital use or static QR codes for print media directly from the Kochava console. Ideal for packaging, print ads, and employee onboarding flows." />
</FeatureGrid>

> **💡 Tip:** Default SmartLinks for iOS and Android are created automatically when you configure a new app in Kochava — check these before creating new ones.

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
    { platform: "Amazon", destination: "Google Play Store", notes: "Routes to Google Play when an Amazon app is added to the SmartLink." },
    { platform: "Windows", destination: "Catch-All Destination URL", notes: "Requires a Windows app to be added; otherwise falls back to the catch-all URL." },
    { platform: "Other / Unknown", destination: "Catch-All Destination URL", notes: "Set a fallback URL (e.g., your website) to handle unrecognized platforms." },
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

For detailed SmartLink setup instructions, see [Creating and Editing SmartLinks](https://support.kochava.com/linksoverview/creating-and-editing-smartlinks/).

> **📸 Visual:** Example QR code with annotations showing how it routes to the App Store (iOS), Google Play (Android), and a catch-all URL (other platforms).

***

# Step 4 — Test Your Implementation

Before enabling live traffic, verify that events are reaching Kochava correctly and that CJ is receiving the expected conversion data.

## Verify Postbacks

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Trigger a test event in your app using a test device or Kochava's built-in test mode.</> },
    { n: "2", body: <>In the Kochava console, navigate to <strong>Real-Time Reports</strong> and confirm the event appears with the correct parameters.</> },
    { n: "3", body: <>Send the postback information to your CJ integration engineer to validate that CJ received the call and that all parameters were formatted properly.</> },
    { n: "4", body: <>Repeat for each event type you have configured (e.g., <code>sale</code>, <code>lead</code>).</> },
  ]}
/>

***

# Troubleshooting

<ExpandableParamTable
  params={[
    {
      name: "Postbacks not firing",
      description: "Events are arriving in Kochava but CJ is not receiving postbacks.",
      expandable: true,
      details: {
        note: "Verify that event names in your app match exactly what is configured in Kochava. Confirm CID, TYPE, and Signature values are correct. Review the postback queue status in Kochava for error messages.",
      },
    },
    {
      name: "Missing attribution data",
      description: "Postbacks are firing but conversion data is incomplete or attribution is missing.",
      expandable: true,
      details: {
        note: "For S2S integrations: confirm you are passing the att parameter and applying data redaction before sending to Kochava. For SDK integrations: confirm ATT authorization is requested before tracking begins.",
      },
    },
    {
      name: "SmartLink not redirecting correctly",
      description: "Users are landing on the wrong destination or the catch-all URL instead of the app store.",
      expandable: true,
      details: {
        note: "Test the SmartLink on each target platform (iOS, Android). Verify that App Store and Play Store URLs are correctly formatted and that the correct apps are configured in SmartLink settings.",
      },
    },
    {
      name: "S2S events failing ATT compliance check",
      description: "S2S payloads are being rejected or returning privacy-related errors.",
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
