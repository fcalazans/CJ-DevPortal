---
title: '# Mobile Measurement Partner (MMP) Overview'
excerpt: >-
  Mobile Measurement Partners (MMPs) are third-party attribution platforms that
  help track and measure mobile app user acquisition, engagement, and conversion
  events. Integrating an MMP with CJ enables accurate tracking of app installs,
  in-app purchases, and other mobile conversion events across your affiliate
  program.
deprecated: false
hidden: false
metadata:
  robots: index
---
<br />

## Overview

<SectionWhite anchor="MMP">
  Mobile Measurement Partners (MMPs) are third-party attribution platforms that help track and measure mobile app user acquisition, engagement, and conversion events. Integrating an MMP with CJ enables accurate tracking of app installs, in-app purchases, and other mobile conversion events across your affiliate program.
</SectionWhite>

## What is a Mobile Measurement Partner?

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
