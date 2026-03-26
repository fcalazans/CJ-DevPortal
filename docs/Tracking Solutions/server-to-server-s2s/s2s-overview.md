---
title: Overview
deprecated: false
hidden: true
metadata:
  description: >-
    Server-to-Server (S2S) - A server-side tracking method that sends conversion
    data directly to CJ without relying on the user's browser.

    Inbound Postback - An HTTP GET request fired from your server to CJ's
    tracking endpoint when a commissionable event occurs.

    cjevent - CJ's unique click ID appended to affiliate URLs, used to attribute
    conversions to the correct publisher.

    cje cookie - A server-side cookie that stores the cjevent value for up to 13
    months to persist attribution data.

    Conversion Tracking - The process of recording a commissionable event and
    attributing it to a CJ publisher.

    Affiliate Attribution - The method by which CJ identifies and credits the
    publisher responsible for driving a conversion.

    HTTP GET Request - The network call your server makes to CJ's endpoint
    containing order details as query string parameters.

    CID - A static, CJ-provided advertiser account identifier included in every
    postback URL.

    TYPE - A static, CJ-provided parameter that defines the event type being
    tracked in the postback.

    Ad Blocker Resilience - The ability of S2S tracking to fire successfully
    regardless of browser-based ad blocking tools.

    Cookie Restriction Proof - S2S's resistance to browser privacy measures like
    Apple ITP and Firefox ETP that shorten cookie lifespans.Real-Time
    AttributionThe immediate firing of a postback at the moment of order
    confirmation on the server.

    Concurrent Tracking - Running S2S alongside other CJ tracking methods like
    the Universal Tag for redundant coverage.

    Universal Tag - CJ's browser-based JavaScript tracking tag that can run in
    parallel with S2S postback.

    Data File Import - An alternative CJ tracking method that can be used
    concurrently with S2S for additional redundancy.

    Apple ITP - Intelligent Tracking Prevention, a Safari privacy feature that
    limits cookie duration and impacts browser-based tracking.

    Firefox ETP - Enhanced Tracking Protection, a Firefox feature that blocks
    tracking cookies and scripts.

    Client Integration Engineer - A CJ technical resource that assists with
    validating postback implementation during testing and QA.

    Postback URL - The constructed endpoint URL containing both static CJ
    parameters and dynamic order data sent during a conversion.

    Server-Side Cookie Storage - Storing the cjevent value on the server rather
    than the browser to protect against client-side cookie restrictions.
  keywords:
    - Server-to-Server (S2S)
    - Inbound Postback
    - cjevent
    - cje cookie
    - Conversion Tracking
    - Affiliate Attribution
    - HTTP GET Request
    - CID
    - TYPE
    - Ad Blocker Resilience
    - Cookie Restriction Proof
    - Cookie Restriction Proof
    - Concurrent Tracking
    - Universal Tag
    - Data File Import
    - Apple ITP
    - Firefox ETP
    - Client Integration Engineer
    - Postback URL
    - Server-Side Cookie Storage
  robots: index
---
# What is Server-to-Server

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