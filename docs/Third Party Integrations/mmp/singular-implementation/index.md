---
title: Singular
deprecated: false
hidden: true
metadata:
  robots: index
---
# Singular-CJ Integration Guide

## Overview

This guide walks through integrating CJ tracking with Singular's mobile measurement platform (MMP). After completing this integration, you'll be able to track customer app installs and in-app events through CJ's affiliate network using Singular's deep linking and attribution capabilities.

<br />

<PreflightNote
  items={[
    "Active cjevent tracking must be configured for attribution before starting.",
    "Standard integration setup is required — custom or complex configurations require additional review with CJ support.",
    "AID/PID/SID attribution methods are NOT compatible with Button integration.",
  ]}
/>

## Prerequisites

* **Active Singular account**
* **CJ advertiser credentials**
* **App with Singular SDK**

## Supported Event Types

* **App Downloads**- New app installations from affiliate-driven traffic.
* **Membership Sign-ups** - New user registrations post-install.
* **Membership Auth** - Existing user logins and re-engagement.
* **Purchase Events** - In-app transactions with revenue tracking.

Scope limitation: Singular currently supports only simple sale and simple lead actions for CJ. Complex event structures and custom event parameters are not supported in this template.

## Step 1 - Configure partner settings in Singular

Log into your Singular dashboard and navigate to Settings › Partner Configuration. Search for CJ Affiliate and click Configure Postbacks.

## Step 2 — Create S2S postback templates

In the postback configuration screen, click Add New Postback, select the event type, and configure the postback URL with CJ's endpoint and required parameters.

### Key parameter mappings

* **transaction_id**- Singular's unique transaction identifier
* **revenue** - Transaction amount
* **currency_code** - Three-letter currency code (USD, EUR, etc.)
* **Purchase Events** - In-app transactions with revenue tracking.

## Step 3 — Configure tracking links

Singular tracking links work across iOS and Android from a single URL, with configurable web fallbacks for desktop traffic.

1. Create a new link
   Navigate to Links › Create New Link in your Singular dashboard.
2. Enter app details and destination URLs
   Configure iOS App Store URL, Google Play URL, and a web fallback for desktop traffic.
3. Set a desktop fallback URL
   Set this to your website homepage — deep linking is not supported on desktop.
4. Generate and test the tracking link
   Save and validate the link before using it in a campaign.

Singular tracking links are designed for mobile traffic only. Desktop deep linking is not supported. Always set a web fallback URL in Singular's link configuration to avoid dead-ends for desktop visitors.

## Testing & validation

Before going live, run through the steps below and confirm each item in the checklist.

### Test event procedure

1. Install the app on a test device
2. Complete the tracked action
   Sign-up, purchase, or whichever event type you're validating.
3. Check Singular's Events Log within 5–10 minutes
   Navigate to Dashboard › Events and confirm the event appears.
4. Verify the postback was sent successfully
   Look for HTTP Status: 200 in the postback log.
5. Confirm the event in CJ reporting within 24 hours

### Validation checklist

* Test events fire correctly in Singular's Event Dashboard
* Postbacks appear in CJ's reporting interface within 24 hours
* Transaction IDs match between Singular and CJ
* Revenue values are accurate and in the correct currency
* Attribution data is correctly passed to CJ

<br />
