---
title: Overview
deprecated: false
hidden: true
metadata:
  title: 'Server-to-Server Tracking: S2S Postback Integration Guide for Affiliates'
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
next:
  pages:
    - title: Server-to-Server Implementation
      type: link
      url: https://docs.cj.com/docs/s2s-implementation
---
# What is Server-to-Server

The Inbound Server-to-Server (S2S) Postback is a server-side tracking method that sends conversion data directly from your server to CJ's tracking servers at the moment a commissionable event occurs. Unlike browser-based tracking, S2S does not rely on a JavaScript tag firing in the user's browser — making it resilient to ad blockers, browser restrictions, and cookie limitations.

When a qualifying conversion happens, your server fires a request to CJ's tracking endpoint with the order details embedded as query string parameters. CJ receives the call, attributes the event to the correct publisher, and records the commission.

# Why use Server-to-Server

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="🔒" title="No Browser Dependency" description="Tracking fires from your server — not the user's browser. Ad blockers, JavaScript errors, and slow page loads cannot interrupt the conversion call." />

    <FeatureWhite icon="🍪" title="Cookie-Restriction Proof" description="Works independently of browser cookies. Pairing S2S with server-side cjevent storage ensures attribution survives Apple ITP, Firefox ETP, and user-deleted cookies." href="https://docs.cj.com/docs/http-cookie" />

    <FeatureWhite icon="⚡" title="Real-Time Attribution" description="Fire the postback immediately upon order confirmation on your server — no waiting for a page to render or a tag to execute." />

    <FeatureWhite icon="🔁" title="Concurrent Tracking" description="Run S2S alongside the Universal Tag or Data File Import for redundant coverage without replacing your existing setup." href="https://docs.cj.com/docs/concurrent-tracking-overview" />
  </FeatureGrid>
</SectionWhite>

# Integration Steps

<IntegrationSteps title="S2S Postback Integration">
  <Step title="HTTP Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a HTTP cookie named 'cje' with a 13-month duration." href="https://docs.cj.com/docs/http-cookie" />

  <Step title="Construct Postback URL" description="Build out postback URL with CJ-provided static values CID and TYPE along with mapping other dynamic conversion parameters." href="https://docs.cj.com/docs/s2s-implementation" />

  <Step title="Automate Postback fires" description="Ensure CJ referred transactions will fire this postback request automatically." />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that the postback is firing correctly and dynamic values are accurate." href="https://docs.cj.com/docs/validation" />
</IntegrationSteps>

# Concurrent Tracking

<SectionWhite anchor="concurrent">
  The Data File Import can run alongside any of CJ's other tracking methods. Use it to supplement browser-based or server-side tracking, or as a standalone solution for batch order pipelines.

  <FeatureGrid>
    <TrackingMethod icon="🏷️" title="Universal Tag" description="Browser-based JavaScript tag for real-time page visit and conversion tracking. Pairs well with Data File Import for concurrent coverage." href="https://docs.cj.com/docs/universal-tag-overview" />

    <TrackingMethod icon="⚡" title="New Orders API" description="Submit individual orders programmatically in real time via CJ's Tracking API. Best for low-latency, event-driven architectures." href="https://docs.cj.com/docs/neworders-api-overview" />

    <TrackingMethod icon="🔗" title="New Orders Data File" description="Send a data file with the required CJ IDs and conversion data." href="https://docs.cj.com/docs/neworders-datafile-overview" />
  </FeatureGrid>
</SectionWhite>

<FeatureGrid>
<MethodCard
    icon="🔗"
    title="Advertiser Tracking API (GraphQL)"
    description="Submit referred action events server-side via CJ's GraphQL API in real time."
    tags={["Real-time", "GraphQL"]}
    bestFor="High-volume, API-first stacks that need real-time event submission."
    href="https://docs.cj.com/docs/neworders-api-overview"
  />
  <MethodCard
    icon="📂"
    title="New Orders Data File Import"
    description="Batch import order data directly into CJ's platform on a scheduled basis."
    tags={["Scheduled", "CSV"]}
    bestFor="Teams that prefer batch reconciliation over real-time processing."
    href="https://docs.cj.com/docs/neworders-datafile-overview"
  />
  <MethodCard
    icon="🔁"
    title="Server to Server Post Back"
    description="Send action event data from your server directly to CJ's servers in real time."
    tags={["Real-time", "HTTP POST"]}
    bestFor="Stacks with an existing server-side event pipeline."
    href="https://docs.cj.com/docs/s2s-overview"
    />
</FeatureGrid>
