---
title: ' Singular S2S In-App Event Tracking for CJ'
deprecated: false
hidden: true
metadata:
  robots: index
---
Set up server-to-server postback tracking for CJ through Singular to track in-app events including app downloads, sign-ups, logins, and purchases.

<PreflightNote
  items={[
"You must have an active Singular account with admin access before starting.",
"Your app must already be integrated with the Singular SDK.",
"You will need your CJ advertiser account credentials to configure postback endpoints.",
]}
/>

## Overview

Singular's S2S postback template enables CJ advertisers to pass in-app events directly to CJ for attribution. When a user clicks a publisher affiliate link and completes an action inside your app — a purchase, sign-up, or login — Singular fires a server-to-server postback to CJ with the transaction details.
This approach does not rely on browser-based tracking and is unaffected by ITP, cookie restrictions, or consent-mode changes.

Scope: Singular supports simple sale and simple lead actions only. Complex event structures and custom event parameters are not supported in this template.

## What You Can Track

<br />

Singular's S2S template supports the following in-app event types for CJ:

<AdvancedTable
  data={[
{ "Event Type": "App Downloads",             "Action Type": "Simple Sale", "Use Case": "Track acquisition campaigns driven by publisher traffic" },
{ "Event Type": "Membership Sign-ups",        "Action Type": "Simple Lead", "Use Case": "Measure conversion from install to registration" },
{ "Event Type": "Membership Authentication",  "Action Type": "Simple Lead", "Use Case": "Track returning user logins and re-engagement" },
{ "Event Type": "Purchase Events",            "Action Type": "Simple Sale", "Use Case": "Monitor in-app revenue and ROI per publisher" },
]}
/>

***

### Setup Instructions

#### Step 1 — Configure Partner Settings in Singular


Log into your Singular dashboard and navigate to Settings > Partner Configuration. Search for CJ Affiliate and click Configure Postbacks.

#### Step 2 — Create S2S Postback Templates


In the postback configuration screen, click Add New Postback, select the event type you want to track, and configure the postback URL using CJ's endpoint and the required parameters below.

Postback URL structure:

`https://www.emjcd.com/u?CID=[YOUR_CID]&TYPE=[EVENT_TYPE]&OID={transaction_id}&AMOUNT={revenue}&CURRENCY={currency_code}`

#### Step 3 — Configure Tracking Links


Singular tracking links work across iOS and Android from a single URL. Desktop visitors are redirected to a configurable web fallback.

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <span>Navigate to <strong>Links &gt; Create New Link</strong> in your Singular dashboard.</span> },
    { n: "2", body: <span>Enter your app details and configure destination URLs for iOS App Store and Google Play.</span> },
    { n: "3", body: <span>Set a <strong>web fallback URL</strong> for desktop traffic — typically your homepage. Deep linking is not supported on desktop.</span> },
    { n: "4", body: <span>Save and generate the tracking link. Test it before use.</span> },
  ]}
/>

> **Important:** Singular tracking links are designed for mobile traffic only. Always configure a desktop fallback URL to prevent dead-ends for non-mobile visitors.

***

## Testing Your Integration

Before going live, complete all steps below and verify each item in the validation checklist.

### Test Procedure

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <span>Install your app on a test device.</span> },
    { n: "2", body: <span>Complete the tracked action (sign-up, purchase, etc.).</span> },
    { n: "3", body: <span>Check <strong>Singular's Events Log</strong> (Dashboard &gt; Events) within 5–10 minutes and confirm the event appears.</span> },
    { n: "4", body: <span>Verify the postback status is <code>200</code> in the postback log.</span> },
    { n: "5", body: <span>Confirm the event appears in CJ reporting within 24 hours.</span> },
  ]}
/>

***

## Troubleshooting

<AdvancedTable
  data={[
    { "Issue": "Events not appearing in Singular",          "Possible Cause": "SDK not properly initialized",          "Solution": "Verify SDK integration and confirm your API key is correct" },
    { "Issue": "Postbacks failing (400/500 errors)",        "Possible Cause": "Incorrect parameter mapping",           "Solution": "Review postback URL configuration and parameter syntax" },
    { "Issue": "Events in Singular but not in CJ",          "Possible Cause": "Postback template misconfigured",       "Solution": "Check CJ endpoint URL and all required parameters" },
    { "Issue": "Revenue tracking inaccurate",               "Possible Cause": "Currency mismatch",                     "Solution": "Ensure currency_code matches the transaction currency" },
    { "Issue": "Desktop users not redirecting correctly",   "Possible Cause": "No fallback URL configured",            "Solution": "Set a web fallback URL in Singular's link settings" },
  ]}
/>

If your issue is not listed above, refer to Singular's [Partner Settings Configuration Guide](https://support.singular.net/hc/en-us/articles/360053018851-How-to-Configure-Partner-Settings-and-Postbacks) or contact support below.

***

## Resources

* [Singular: Postback Macros Reference](https://support.singular.net/hc/en-us/articles/115004063323-Postback-Macros-and-Passthrough-Parameters-for-Ad-Networks)
* [Singular: Partner Configuration Guide](https://support.singular.net/hc/en-us/articles/360053018851-How-to-Configure-Partner-Settings-and-Postbacks)

<Callout icon="🔧" theme="default">
  **Need Help?**
  Contact your CJ Client Integration Engineer for assistance with postback configuration, parameter mapping, or credential questions. You can also submit a request via our <Anchor label="Support Center" target="_blank" href="https://cjaffiliate.my.site.com/advertiser/s/contactsupport">Support Center</Anchor>.
</Callout>

<br />
