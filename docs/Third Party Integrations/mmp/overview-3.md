---
title: Mobile Measurement Partner (MMP) Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
## Overview

<SectionWhite anchor="MMP Overview">
  Mobile Measurement Partners (MMPs) are third-party attribution platforms that help track and measure mobile app user acquisition, engagement, and conversion events. Integrating an MMP with CJ enables accurate tracking of app installs, in-app purchases, and other mobile conversion events across your affiliate program.
</SectionWhite>

## What is a Mobile Measurement Partner?

<FeatureGrid>
  <FeatureWhite icon="🎯" title="Attribution" description="Attributes app installs to the correct traffic source, such as CJ affiliates." />

  <FeatureWhite icon="📲" title="In-App Event Tracking" description="Tracks in-app events like registrations, purchases, and other conversions." />

  <FeatureWhite icon="📊" title="Unified Reporting" description="Provides unified reporting across multiple marketing channels." />

  <FeatureWhite icon="🔗" title="Deep Linking" description="Manages deep linking to improve the end-user experience." />
</FeatureGrid>

<br />

## Supported Mobile Measurement Partners

## Supported Mobile Measurement Partners

<IntegrationSteps title="CJ Supported MMPs">
  <Step
    title="Kochava"
    description="Industry-leading attribution platform with advanced fraud detection and flexible event tracking. Best for advertisers who need granular fraud detection and highly customizable event tracking across a large app portfolio."
    badge="Moderate Setup"
    badgeColor="#fbbf24"
    href="kochava-integration"
  />
  <Step
    title="Branch"
    description="Deep linking and attribution platform specializing in user journey optimization and cross-platform tracking. Best for advertisers focused on seamless deep linking and optimizing the full user journey from click to conversion."
    badge="Moderate Setup"
    badgeColor="#fbbf24"
    href="branch-integration"
  />
  <Step
    title="Adjust"
    description="Mobile measurement solution with comprehensive fraud prevention and audience segmentation tools. Best for advertisers looking for a balance of strong fraud prevention, clean reporting, and audience management."
    badge="Low Setup"
    badgeColor="#34d399"
    href="adjust-integration"
  />
  <Step
    title="AppsFlyer"
    description="Enterprise-grade attribution platform with extensive partner integrations and analytics capabilities. Best for enterprise advertisers with complex multi-channel programs who need deep analytics."
    badge="High Setup"
    badgeColor="#f87171"
    href="appsflyer-integration"
  />
  <Step
    title="Button"
    description="Mobile commerce platform focused on optimizing the purchase journey and driving incremental revenue. Best for retail and commerce advertisers focused on driving high-intent mobile purchases."
    badge="Low Setup"
    badgeColor="#34d399"
    href="button-integration"
  />
</IntegrationSteps>

<SectionWhite anchor="supported MMP">
  CJ has established partnerships with the following MMPs, each offering robust attribution and tracking capabilities. Select a partner below to view their full integration guide.

  ### <span id="kochava">[Kochava](kochava-integration)</span>

  **Best for:** Advertisers who need granular fraud detection and highly customizable event tracking across a large app portfolio.

  **Key features:**

  * Advanced fraud detection with real-time blocking
  * Flexible custom event and postback configuration
  * Robust audience segmentation and retargeting tools
  * Cross-device and cross-channel attribution

  **Setup complexity:** Moderate — requires SDK implementation and postback configuration within the Kochava dashboard.

  📄 [Kochava Official Documentation](https://placeholder-kochava-docs-url.com)

  ***

  ### <span id="branch">[Branch](branch-integration)</span>

  **Best for:** Advertisers focused on seamless deep linking and optimizing the full user journey from click to conversion.

  **Key features:**

  * Industry-leading deep linking across all platforms
  * Cross-platform attribution (web, app, email, ads)
  * User journey visualization and funnel analytics
  * Universal Ads support for broad channel coverage

  **Setup complexity:** Moderate — SDK implementation is straightforward; deep link configuration requires additional setup.

  📄 [Branch Official Documentation](https://placeholder-branch-docs-url.com)

  ***

  ### <span id="adjust">[Adjust](adjust-integration)</span>

  **Best for:** Advertisers looking for a balance of strong fraud prevention, clean reporting, and audience management.

  **Key features:**

  * Comprehensive fraud prevention suite
  * Audience builder for retargeting and suppression
  * Real-time reporting and customizable dashboards
  * GDPR and privacy-compliant data handling

  **Setup complexity:** Low to moderate — well-documented SDK with a streamlined postback setup.

  📄 [Adjust Official Documentation](https://placeholder-adjust-docs-url.com)

  ***

  ### <span id="appsflyer">[AppsFlyer](appsflyer-integration)</span>

  **Best for:** Enterprise advertisers with complex multi-channel programs who need deep analytics and a wide partner ecosystem.

  **Key features:**

  * One of the largest partner integration networks available
  * Advanced ROI analytics and LTV measurement
  * Protect360 fraud protection suite
  * Data clean room and privacy-preserving measurement tools

  **Setup complexity:** Moderate to high — feature-rich platform with extensive configuration options.

  📄 [AppsFlyer Official Documentation](https://placeholder-appsflyer-docs-url.com)

  ***

  ### <span id="button">[Button](button-integration)</span>

  **Best for:** Retail and commerce advertisers focused on driving high-intent mobile purchases and maximizing cart conversions.

  **Key features:**

  * Optimized mobile commerce and checkout experiences
  * Incremental revenue measurement
  * Publisher-friendly deep linking for affiliate partners
  * Real-time performance insights

  **Setup complexity:** Low — streamlined setup focused specifically on mobile commerce use cases.

  📄 [Button Official Documentation](https://placeholder-button-docs-url.com)
</SectionWhite>

## Integration Prerequisites

<IntegrationSteps title="Before You Begin">
  <Step title="A mobile app published or in development" description="iOS and/or Android app required." />

  <Step title="An account with your chosen MMP" description="Must be one of CJ's supported partners: Kochava, Branch, Adjust, AppsFlyer, or Button." />

  <Step title="Access to your app's development environment" description="You or your dev team will need to implement the MMP SDK." />

  <Step title="Defined business objectives for mobile tracking" description="Know which events you want to track and what actions should trigger affiliate commission." />
</IntegrationSteps>

## Common Client Questions

<SectionWhite anchor="MMP FAQ">
  ### Why do I need an MMP instead of direct tracking?

  MMPs provide a single integration that handles attribution across all your marketing channels, with built-in fraud protection and detailed analytics — saving you the complexity of building and maintaining direct tracking.

  **Key benefits:**

  * Universal attribution across all marketing channels
  * Advanced fraud protection
  * Simplified integration through one SDK
  * Detailed analytics and reporting
  * Cross-device user journey tracking

  ***

  ### Which events can I track?

  You can track any in-app event your MMP supports, including app installs, user registrations, purchases, add-to-cart actions, content views, subscription activations, and custom events specific to your app.

  ***

  ### Do I need separate integrations for iOS and Android?

  No. While you'll implement the MMP SDK in both your iOS and Android apps, you typically configure one integration in CJ that handles both platforms. Each platform may require specific setup steps within your MMP account.

  ***

  ### Will this affect my existing web tracking?

  No. Mobile app tracking through an MMP is completely separate from web-based tracking. Your existing web affiliate tracking will continue to function independently. All mobile app tracking will be through a separate Action/Type ID.

  ***

  ### What data is shared with CJ?

  Your MMP sends only the specific conversion data you configure — such as anonymous device identifiers, event names and timestamps, order values and item details, and any custom parameters you define. Personal identifying information (PII) should never be passed to CJ.
</SectionWhite>

<br />

<br />

<br />
