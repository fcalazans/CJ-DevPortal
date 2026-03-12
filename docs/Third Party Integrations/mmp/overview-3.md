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

<SectionWhite anchor="supported MMP">
  CJ has established partnerships with the following MMPs, each offering robust attribution and tracking capabilities.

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

  ---

  ### Which events can I track?

  You can track any in-app event your MMP supports, including app installs, user registrations, purchases, add-to-cart actions, content views, subscription activations, and custom events specific to your app.

  ---

  ### Do I need separate integrations for iOS and Android?

  No. While you'll implement the MMP SDK in both your iOS and Android apps, you typically configure one integration in CJ that handles both platforms. Each platform may require specific setup steps within your MMP account.

  ---

  ### Will this affect my existing web tracking?

  No. Mobile app tracking through an MMP is completely separate from web-based tracking. Your existing web affiliate tracking will continue to function independently. All mobile app tracking will be through a separate Action/Type ID.

  ---

  ### What data is shared with CJ?

  Your MMP sends only the specific conversion data you configure — such as anonymous device identifiers, event names and timestamps, order values and item details, and any custom parameters you define. Personal identifying information (PII) should never be passed to CJ.

</SectionWhite>

## Getting Started

<SectionWhite anchor="next-steps">

  ### Your Next Steps

  1. **Select your MMP** from the supported partners listed above
  2. **Complete the App Tracking Questionnaire** (see below)
  3. **Implement the integration** following your MMP's specific guide
  4. **Test thoroughly** before launching to production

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
