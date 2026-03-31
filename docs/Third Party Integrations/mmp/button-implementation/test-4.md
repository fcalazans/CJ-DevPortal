---
title: Test
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

# CJ Button Integration Setup Guide

Enable mobile tracking for CJ advertisers via Button redirection — supporting in-app actions and SMS campaigns.

<PreflightNote
  items={[
    "Active cjevent tracking must be configured for attribution before starting.",
    "Standard integration setup is required — custom or complex configurations require additional review with CJ support.",
    "AID/PID/SID attribution methods are NOT compatible with Button integration.",
  ]}
/>

***

## Overview

Button integration enables mobile tracking for CJ advertisers, redirecting traffic through Button's endpoint for enhanced mobile experiences. This integration supports in-app action tracking and SMS campaigns while maintaining standard CJ attribution through `cjevent`.

<IntegrationSteps title="Integration at a Glance">
  <Step number="01" title="In-App Action Tracking (Reach)" description="Set up iOS and Android action tracking via Button's Reach integration." badge="Optional" badgeColor="#34d399" />

  <Step number="02" title="SMS Integration" description="Re-engage customers who visit but don't convert with follow-up SMS via CJ links." badge="Optional" badgeColor="#34d399" />

  <Step number="03" title="Configure Button Link Structure" description="Set up endpoint URL parameters to route traffic through r.bttn.io correctly." badge="Required" badgeColor="#f59e0b" />

  <Step number="04" title="Test Your Integration" description="Verify redirection and deep linking with standard and advanced test flows." badge="Required" badgeColor="#f59e0b" />
</IntegrationSteps>

***

## Step 1 — In-App Action Tracking (Reach)

Button supports in-app action tracking through the Reach integration, enabling tracking of sales and installs for both iOS and Android applications.

**Setup Requirements:**

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Complete standard iOS and Android action creation in your CJ account.</> },
    { n: "2", body: <>Configure direct data transmission from your platform to Button.</> },
    { n: "3", body: <>Submit a CJ support ticket to finalize configuration.</> },
  ]}
/>

<Callout icon="🔔" theme="default">
  ### **Note**

  For detailed implementation steps, contact your CJ Client Integration Engineer.
</Callout>

***

## Step 2 — SMS Integration

Button's SMS integration re-engages customers who visit your site but don't immediately convert.

**Customer Journey:**

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Customer clicks a CJ link and redirects to Button.</> },
    { n: "2", body: <>Button requests SMS consent from the customer.</> },
    { n: "3", body: <>Customer redirects to your website (not app).</> },
    { n: "4", body: <>If the customer doesn't convert, Button sends a follow-up SMS containing a CJ link.</> },
    { n: "5", body: <>Customer completes purchase through the SMS link.</> },
    { n: "6", body: <>CJ shares mobile customer data with Button to prevent duplicate engagement.</> },
  ]}
/>

**Setup Requirements:** Data transmission setup from your platform to Button via a CJ support ticket.

<Callout icon="🔔" theme="default">
  ### **Note**

  For detailed implementation steps, contact your CJ Client Integration Engineer.
</Callout>

***

## Step 3 — Button Link Structure

### How Button Redirection Works

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>Traffic redirects through Button's endpoint (<code>r.bttn.io</code>) immediately after integration begins.</> },
    { n: "2", body: <>By default, Button passes customers to the standard web experience.</> },
    { n: "3", body: <>Button can configure experiments to redirect specific traffic percentages to in-app or mobile interstitial experiences.</> },
  ]}
/>

### Base Endpoint URL

```
https://r.bttn.io/?
```

### Required URL Parameters

<AdvancedTable
  data={[
    { parameter: "btn_url",         description: "URL-encoded final landing page (determines in-app destination)",  example: "http%3A%2F%2Fwww.example.com" },
    { parameter: "btn_ref",         description: "CJ traffic identifier (hardcoded for all CJ traffic)",            example: "org-6658d51db36e0f38" },
    { parameter: "btn_reach_pub",   description: "Publisher ID for Button reporting",                               example: "{pid}" },
    { parameter: "btn_mobile_url",  description: "URL-encoded fallback URL for desktop/mobile web",                 example: "http%3A%2F%2Fwww.example.com" },
    { parameter: "btn_network_ref", description: "Captures cjevent value for server-to-server tracking",            example: "{eventId}" },
    { parameter: "btn_cj_sid",      description: "SID tracking for SMS advertisers",                               example: "{url(sid)}" },
  ]}
/>

***

## Step 4 — Testing Your Integration

### 4.1 — Standard Redirection Test

**Step 1: Access Your Test Link**

<GetTestLink />

**Step 2: Set Up Browser Tools**

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>Open your browser's developer tools (<code>F12</code> on Windows/Linux, <code>Cmd+Option+I</code> on Mac).</> },
    { n: "2", body: <>Switch to the <strong>Network</strong> tab.</> },
    { n: "3", body: <>Enable <strong>Preserve Log</strong> to maintain the request history during redirects.</> },
  ]}
/>

**Step 3: Execute the Test**

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>Paste your test link into a new browser tab.</> },
    { n: "2", body: <>Append <code>&bttn=test</code> to the end of the URL.</> },
    { n: "3", body: <>Press Enter to load the link.</> },
  ]}
/>

**Step 4: Verify Results**

Confirm that all CJ parameters appear correctly on the final landing page:

* `cjevent` — Event tracking parameter
* `AID` — Advertiser ID
* `PID` — Publisher ID
* `SID` — Session ID
* UTM codes (if applicable)

***

### 4.2 — Deep Linking Test

Follow Steps 1–2 from the Standard Redirection Test above, then continue:

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>Paste your test link into a new browser tab.</> },
    { n: "2", body: <>Append <code>&bttn=test&url=</code> followed by your desired deep link destination. Example: <code>http://www.jdoqocy.com/click-1245-XXXXXX?SID=TrackingTest&bttn=test&url=https://www.example.com/products/category</code></> },
    { n: "3", body: <>Press Enter to load the link.</> },
    { n: "4", body: <>Confirm the redirect goes to the specified deep link page.</> },
    { n: "5", body: <>Verify all CJ parameters appear correctly on the final landing page.</> },
  ]}
/>

***

## Step 5 — Next Steps

After completing your Button integration setup:

<FeatureGrid>
  <FeatureWhite icon="📱" title="Reach Integration" description="Implementing in-app tracking? Contact your CJ Client Integration Engineer for detailed Reach setup instructions." />

  <FeatureWhite icon="💬" title="SMS Integration" description="Implementing SMS campaigns? Contact your CJ Client Integration Engineer for configuration steps." />

  <FeatureWhite icon="🎫" title="Submit a Support Ticket" description="Open a CJ support ticket to configure data transmission between your platform and Button." />
</FeatureGrid>

<Callout icon="🔧" theme="default">
  ### **Need Help?**

  Contact your CJ Client Integration Engineer for assistance with installation, configuration, or credential questions. You can also submit a support request via the developer portal.
</Callout>
