---
title: Test Overview
deprecated: false
hidden: false
metadata:
  robots: index
---
{/* ── Page Content ── */}

<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

<Hero
  subtitle="Tracking Integration"
  title="CJ Universal Tag"
  description="CJ Affiliate's browser-based tracking solution for accurate measurement of affiliate-driven activity across your website. From page visits to completed transactions, the Universal Tag captures the data you need to attribute conversions, commission partners, and unlock customer journey insights."
/>

<StatBar>
  <Stat icon="🏷️" value="2 Tags" label="Page Visit + Conversion" />
  <Stat icon="🔒" value="GDPR" label="Compliant by Default" />
  <Stat icon="⚡" value="0ms" label="Page Load Impact" />
  <Stat icon="📊" value="100%" label="Item-Level Detail" />
</StatBar>

<Section title="What Is the Universal Tag?" anchor="what">

The Universal Tag is a lightweight JavaScript tag placed on your website pages. It serves two functions:

**Page Visit Tracking** — Placed on all pages from the homepage through the shopping cart, the page visit tag captures browsing activity and enables CJ to understand how affiliate-referred customers navigate your site.

**Conversion Tracking** — Placed on your order confirmation page, the conversion tag reports completed transactions back to CJ so that affiliate partners are accurately commissioned.

</Section>

<Section title="Why Use the Universal Tag?" anchor="why">

<FeatureGrid>
  <Feature
    icon="🎯"
    title="Accurate Attribution"
    description="Works alongside a server-side cookie to capture CJ's unique click ID — even in browsers that block third-party cookies (Safari, iOS, etc.)."
  />
  <Feature
    icon="🗺️"
    title="Cross Channel Journey"
    description="Measure all touchpoints before purchase — Affiliate, Search, Social, Email, Display, and Direct — to understand how affiliate fits your marketing mix."
  />
  <Feature
    icon="🛡️"
    title="Privacy Compliance"
    description="Automatically handles GDPR and other regulations via the cjdata URL parameter. No additional effort from your team required."
  />
  <Feature
    icon="🔄"
    title="Concurrent Tracking"
    description="Run browser-based and server-side tracking in parallel to maintain full measurement integrity despite ad blockers and cookie deprecation."
  />
</FeatureGrid>

</Section>

<Section title="How It Works" anchor="how">

</Section>

<Section title="Concurrent Tracking Options" anchor="concurrent">

<div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
  <TrackingMethod icon="⚡" title="GraphQL API" description="Submit conversion events programmatically via CJ's Advertiser Tracking API." />
  <TrackingMethod icon="📁" title="Data File Import" description="Upload batch files of conversion data to CJ on a scheduled basis." />
  <TrackingMethod icon="🔗" title="S2S Postback" description="Send real-time postback requests from your server upon conversion." />
</div>

All three methods support Clickless Tracking, Situational Commissioning, and Item-Based Commissioning.

</Section>

<Section title="Content Security Policy" anchor="csp">

If your website uses a CSP, add the following domains to your allowlist:

<CSPDomains domains={["mczbf.com", "sjwoe.com", "cj.dotomi.com", "emjcd.com", "idsync.rlcdn.com", ".cj.com"]} />

</Section>

<Section title="Get Started" anchor="next">

<NextSteps>
  <NextStep number="1" title="Review the full integration guide" description="Detailed code examples and parameter references for both page visit and conversion tags." />
  <NextStep number="2" title="Coordinate with your CJ Client Integration Engineer" description="They'll provide your enterpriseId, actionTrackerId values, and walk you through testing." />
  <NextStep number="3" title="Set up concurrent tracking" description="Explore the GraphQL API, data file import, or S2S postback options to maximize tracking reliability." />
</NextSteps>

</Section>
