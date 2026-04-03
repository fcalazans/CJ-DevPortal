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

<br />
