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

<SectionWhite anchor="MMP Overview">
  Mobile Measurement Partners (MMPs) are third-party attribution platforms that help track and measure mobile app user acquisition, engagement, and conversion events. Integrating an MMP with CJ enables accurate tracking of app installs, in-app purchases, and other mobile conversion events across your affiliate program.
</SectionWhite>

## What is a Mobile Measurement Partner?

<SectionWhite anchor="what MMP">
- **Attributes app installs** to the correct traffic source (such as CJ affiliates)
- **Tracks in-app events** like registrations, purchases, and other conversions
- **Provides unified reporting** across multiple marketing channels
- **Manages deep linking** to improve user experience
</SectionWhite>

<br />



<br />

<br />

## Supported Mobile Measurement Partners

CJ has established partnerships with the following MMPs, each offering robust attribution and tracking capabilities:
(This is where I imagine where links to more detail about the other MMPs will go. More can be added if neccesary)

### [Kochava](kochava-integration)

Industry-leading attribution platform with advanced fraud detection and flexible event tracking.

### [Branch](branch-integration)

Deep linking and attribution platform specializing in user journey optimization and cross-platform tracking.

### [Adjust](adjust-integration)

Mobile measurement solution with comprehensive fraud prevention and audience segmentation tools.

### [AppsFlyer](appsflyer-integration)

Enterprise-grade attribution platform with extensive partner integrations and analytics capabilities.

### [Button](button-integration)

Mobile commerce platform focused on optimizing the purchase journey and driving incremental revenue.

<SectionWhite vanchor="why">
  <FeatureGrid>
    <FeatureWhite icon="🎯" title="Accurate Attribution" description="Works alongside a server-side cookie to capture CJ's unique click ID — even in browsers that block third-party cookies (Safari, iOS, etc.)." />

    <FeatureWhite icon="🗺️" title="Cross Channel Journey" description="Measure all touchpoints before purchase — Affiliate, Search, Social, Email, Display, and Direct — to understand how affiliate fits your marketing mix." />

    <FeatureWhite icon="🛡️" title="Privacy Compliance" description="Automatically handles GDPR and other regulations via the cjdata URL parameter. No additional effort from your team required." />

    <FeatureWhite icon="🔄" title="Concurrent Tracking" description="Run browser-based and server-side tracking in parallel to maintain full measurement integrity despite ad blockers and cookie deprecation." />
  </FeatureGrid>
</SectionWhite>

<IntegrationSteps title="Integration Prerequisites">
  <Step title="A mobile app (iOS and/or Android) published or in development" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration." />

  <Step title="An account with your chosen MMP" description="Add the CJ page visit tag to all site pages (homepage, category, product, cart, etc.) to track browsing activity." />

  <Step title="Access to your app's development environment" description="Add the CJ conversion tag to your order confirmation page to report completed transactions." />

  <Step title="Defined business objectives for mobile tracking" description="Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag." badge="Recommended" badgeColor="#fbbf24" />
</IntegrationSteps>
