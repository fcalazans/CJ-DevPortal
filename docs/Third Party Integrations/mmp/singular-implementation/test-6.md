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

Setup Instructions

Step 1 — Configure Partner Settings in Singular
Log into your Singular dashboard and navigate to Settings > Partner Configuration. Search for CJ Affiliate and click Configure Postbacks.

Step 2 — Create S2S Postback Templates
In the postback configuration screen, click Add New Postback, select the event type you want to track, and configure the postback URL using CJ's endpoint and the required parameters below.

Postback URL structure:

`https://www.emjcd.com/u?CID=[YOUR_CID]&TYPE=[EVENT_TYPE]&OID={transaction_id}&AMOUNT={revenue}&CURRENCY={currency_code}`

Step 3 — Configure Tracking Links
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

<br />
