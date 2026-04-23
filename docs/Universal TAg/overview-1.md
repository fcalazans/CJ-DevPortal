---
title: Overview
deprecated: false
hidden: true
icon: far fa-compass
metadata:
  robots: index
---
# What is the Universal Tag?

The Universal Tag is a lightweight JavaScript tag placed on your website pages. It serves two functions:

**Site Page Tracking** — Placed on all pages from the homepage through to the shopping cart, the page visit tag captures browsing activity and enables CJ to understand how affiliate-referred customers navigate your site.

**Conversion Tracking** — Placed on your order confirmation page, the conversion tag reports completed transactions back to CJ so that affiliate partners are accurately commissioned.

# Why is the Universal Tag our Best in Class solution

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="🎯" title="Accurate Attribution" description="Works alongside a server-side cookie to capture CJ's unique click ID — even in browsers that block third-party cookies (Safari, iOS, etc.)." href="https://docs.cj.com/docs/click-events" />

    <FeatureWhite icon="🗺️" title="Cross Channel Journey" description="Measure all touchpoints before purchase — Affiliate, Search, Social, Email, Display, and Direct — to understand how affiliate fits your marketing mix." href="https://junction.cj.com/article/cross-channel-customer-journey-is-key-to-proving-how-affiliate-amplifies-all-marketing" />

    <FeatureWhite icon="🛡️" title="Privacy Compliance" description="Automatically handles GDPR and other regulations via the cjdata URL parameter. No additional effort from your team required." href="https://www.cj.com/legal/privacy" />

    <FeatureWhite icon="🔄" title="Concurrent Tracking" description="Run browser-based and server-side tracking in parallel to maintain full measurement integrity despite ad blockers and cookie deprecation." href="https://docs.cj.com/docs/concurrent-tracking-overview" />
  </FeatureGrid>
</SectionWhite>

<PreflightNote
  items={[
    "only setup one of these solutions",
  ]}
  />

<Callout icon="❗️">
  <SectionWhite anchor="csp">
    If your website uses a CSP, add the following domains to your allowlist:

    <CSPDomains domains={["mczbf.com", "sjwoe.com", "cj.dotomi.com", "emjcd.com", "idsync.rlcdn.com", ".cj.com"]} />
  </SectionWhite>
</Callout>

# Integration Steps

<IntegrationSteps>
  <Step title="HTTP Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a HTTP cookie named 'cje' with a 13-month duration." href="https://docs.cj.com/docs/http-cookie" />

  <Step title="Page Visit Tags" description="Add the CJ page visit tag to all pages but the confirmation page to track browsing activity." href="https://docs.cj.com/docs/universal-tag-implementation#site-page-tag" />

  <Step title="Conversion Tag" description="Add the CJ conversion tag to your order confirmation page to report completed transactions." href="https://docs.cj.com/docs/universal-tag-implementation#conversion-page-tag" />

  <Step title="Concurrent Tracking" description="Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag." badge="Required" badgeColor="#fbbf24" href="https://docs.cj.com/docs/concurrent-tracking-overview" />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate." href="https://docs.cj.com/docs/testing-validation" />
</IntegrationSteps>

# CSP Whitelist

<SectionWhite anchor="csp">
  If your website uses a CSP, add the following domains to your allowlist:

  <CSPDomains domains={["mczbf.com", "sjwoe.com", "cj.dotomi.com", "emjcd.com", "idsync.rlcdn.com", ".cj.com"]} />
</SectionWhite>

# Concurrent Tracking

Concurrent tracking runs a server-side backup method alongside the Universal Tag to capture conversions that would otherwise be lost. Ad blockers, browser restrictions, and technical outages can prevent client-side tags from firing — a secondary method fills these gaps and ensures accurate attribution.

Choose one of the three options below based on your technical setup.

<ConcurrentTracking />
