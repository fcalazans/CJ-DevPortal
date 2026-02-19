---
title: Overview
deprecated: false
hidden: false
metadata:
  robots: index
next:
  description: Move forward with integrating both the Site Page & Conversion Tags
  pages:
    - slug: site-page-tag
      title: Site Page Tag
      type: basic
    - slug: conversion-page-tag
      title: Conversion Page Tag
      type: basic
---
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

<HeroWhite subtitle="Tracking Integration" title="Universal Tag" description="CJ Affiliate's browser-based tracking solution for accurate measurement of affiliate-driven activity across your website. From page visits to completed transactions, the Universal Tag captures the data you need to attribute conversions, commission partners, and unlock customer journey insights." />

# What is the Universal Tag

<SectionWhite anchor="what">
  The Universal Tag is a lightweight JavaScript tag placed on your website pages. It serves two functions:

  **Page Visit Tracking** — Placed on all pages from the homepage through the shopping cart, the page visit tag captures browsing activity and enables CJ to understand how affiliate-referred customers navigate your site.

  **Conversion Tracking** — Placed on your order confirmation page, the conversion tag reports completed transactions back to CJ so that affiliate partners are accurately commissioned.
</SectionWhite>

<br />

# Why Use the Universal Tag?

<SectionWhite vanchor="why">
  <FeatureGrid>
    <FeatureWhite icon="🎯" title="Accurate Attribution" description="Works alongside a server-side cookie to capture CJ's unique click ID — even in browsers that block third-party cookies (Safari, iOS, etc.)." />

    <FeatureWhite icon="🗺️" title="Cross Channel Journey" description="Measure all touchpoints before purchase — Affiliate, Search, Social, Email, Display, and Direct — to understand how affiliate fits your marketing mix." />

    <FeatureWhite icon="🛡️" title="Privacy Compliance" description="Automatically handles GDPR and other regulations via the cjdata URL parameter. No additional effort from your team required." />

    <FeatureWhite icon="🔄" title="Concurrent Tracking" description="Run browser-based and server-side tracking in parallel to maintain full measurement integrity despite ad blockers and cookie deprecation." />
  </FeatureGrid>
</SectionWhite>

<IntegrationSteps title="Integration at a Glance">
  <Step title="Server-Side Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration." />

  <Step title="Page Visit Tags" description="Add the CJ page visit tag to all site pages (homepage, category, product, cart, etc.) to track browsing activity." />

  <Step title="Conversion Tag" description="Add the CJ conversion tag to your order confirmation page to report completed transactions." />

  <Step title="Concurrent Tracking" description="Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag." badge="Recommended" badgeColor="#fbbf24" />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate." />
</IntegrationSteps>

<br />

<SectionWhite anchor="concurrent">
  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
    <TrackingMethod icon="⚡" title="GraphQL API" description="Submit conversion events programmatically via CJ's Advertiser Tracking API." />

    <TrackingMethod icon="📁" title="Data File Import" description="Upload batch files of conversion data to CJ on a scheduled basis." />

    <TrackingMethod icon="🔗" title="S2S Postback" description="Send real-time postback requests from your server upon conversion." />
  </div>
</SectionWhite>

<SectionWhite anchor="csp">
  If your website uses a CSP, add the following domains to your allowlist:

  <CSPDomains domains={["mczbf.com", "sjwoe.com", "cj.dotomi.com", "emjcd.com", "idsync.rlcdn.com", ".cj.com"]} />
</SectionWhite>

<SectionWhite>
The Universal Tag is a lightweight JavaScript tag placed on your website pages. It serves two functions:

  TEST TEST
</SectionWhite>
