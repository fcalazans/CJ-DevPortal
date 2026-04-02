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

Button tracking is not impacted by Apple's App Tracking Transparency policy or IDFA loss, as Button does not require IDFA or use it for attribution.

## In-App Action Tracking (Reach)

Button supports in-app action tracking through the Reach integration, enabling tracking of sales and installs for both iOS and Android applications.

<Callout icon="🔔" theme="default">
  ### **Note**

  If you have a CJ account representative ask them to open a ticket on your behalf. A dedicated client integration engineer will be assigned to the case and provide you your unique required account ID and action ID values to populate the Button template. Otherwise you may submit a case using our <Anchor label="Support Center " target="_blank" href="https://cjaffiliate.my.site.com/advertiser/s/contactsupport">Support Center </Anchor>
</Callout>

## &#x20;SMS Integration

Button's SMS integration re-engages customers who visit your site but don't immediately convert.

### **Note**

<Callout icon="🔔" theme="default">
  If you have a CJ account representative ask them to open a ticket on your behalf. A dedicated client integration engineer will be assigned to the case and provide you your unique required account ID and action ID values to populate the Button template. Otherwise you may submit a case using our <Anchor label="Support Center " target="_blank" href="https://cjaffiliate.my.site.com/advertiser/s/contactsupport">Support Center </Anchor>
</Callout>

***

## Button Link Structure

### How Button Redirection Works

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>Traffic redirects through Button's endpoint (<code>r.bttn.io</code>) immediately after integration begins.</> },
    { n: "2", body: <>By default, Button passes customers to the standard web experience.</> },
    { n: "3", body: <>Button can configure experiments to redirect specific traffic percentages to in-app or mobile interstitial experiences.</> },
  ]}
/>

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

<Callout icon="🔧" theme="default">
  ### **Need Help?**

  Contact your CJ Client Integration Engineer for assistance with installation, configuration, or credential questions. You can also submit a support request via the developer portal.
</Callout>
