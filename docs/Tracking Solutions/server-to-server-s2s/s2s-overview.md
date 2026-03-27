---
title: Overview
deprecated: false
hidden: true
metadata:
  description: >-
    An overview of CJ Affiliate's Server-to-Server (S2S) Postback tracking
    method, explaining how it works, why it's preferred over browser-based
    tracking, and the four integration steps required to implement it.
  keywords:
    - Server-to-Server Postback
    - S2S Tracking
    - Affiliate Conversion Tracking
    - CJ Affiliate Integration
    - Ad Blocker Resistant Tracking
    - Real-Time Attribution
    - Postback URL Implementation
  robots: index
---
# What is Server-to-Server

The Inbound Server-to-Server (S2S) Postback is a server-side tracking method that sends conversion data directly from your server to CJ's tracking servers at the moment a commissionable event occurs. Unlike browser-based tracking, S2S does not rely on a JavaScript tag firing in the user's browser — making it resilient to ad blockers, browser restrictions, and cookie limitations.

When a qualifying conversion happens, your server fires an HTTP GET request to CJ's tracking endpoint with the order details embedded as query string parameters. CJ receives the call, attributes the event to the correct publisher, and records the commission.

<SectionWhite anchor="what">
  The Inbound Server-to-Server (S2S) Postback is a server-side tracking method that sends conversion data directly from your server to CJ's tracking servers at the moment a commissionable event occurs. Unlike browser-based tracking, S2S does not rely on a JavaScript tag firing in the user's browser — making it resilient to ad blockers, browser restrictions, and cookie limitations.

  When a qualifying conversion happens, your server fires an HTTP GET request to CJ's tracking endpoint with the order details embedded as query string parameters. CJ receives the call, attributes the event to the correct publisher, and records the commission.
</SectionWhite>

# Why use Server-to-Server

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="🔒" title="No Browser Dependency" description="Tracking fires from your server — not the user's browser. Ad blockers, JavaScript errors, and slow page loads cannot interrupt the conversion call." />

    <FeatureWhite icon="🍪" title="Cookie-Restriction Proof" description="Works independently of browser cookies. Pairing S2S with server-side cjevent storage ensures attribution survives Apple ITP, Firefox ETP, and user-deleted cookies." />

    <FeatureWhite icon="⚡" title="Real-Time Attribution" description="Fire the postback immediately upon order confirmation on your server — no waiting for a page to render or a tag to execute." />

    <FeatureWhite icon="🔁" title="Concurrent Tracking" description="Run S2S alongside the Universal Tag or Data File Import for redundant coverage without replacing your existing setup." />
  </FeatureGrid>
</SectionWhite>

# Integration Steps

<IntegrationSteps title="S2S Postback Integration">
  <Step title="Server-Side Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration." />

  <Step title="Construct Postback URL" description="Build out postback URL with CJ-provided static values CID and TYPE along with mapping other dynamic parameters to your data layer." />

  <Step title="Automate Postback fires" description="Ensure CJ referred transactions will fire this postback request automatically." />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that the postback is firing correctly and dynamic values are accurate." badge="Final Step" badgeColor="#60a5fa" />
</IntegrationSteps>
