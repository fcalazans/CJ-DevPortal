---
title: Mobile Measurement Partner (MMP) Overview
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
  * **Attributes app installs** to the correct traffic source (such as CJ affiliates)
  * **Tracks in-app events** like registrations, purchases, and other conversions
  * **Provides unified reporting** across multiple marketing channels
  * **Manages deep linking** to improve user experience
</SectionWhite>

## Supported Mobile Measurement Partners

<SectionWhite anchor="supported MMP">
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
</SectionWhite>

<br />

<IntegrationSteps title="Integration Prerequisites">
  <Step title="A mobile app (iOS and/or Android) published or in development" />

  <Step title="An account with your chosen MMP" />

  <Step title="Access to your app's development environment" />

  <Step title="Defined business objectives for mobile tracking" />
</IntegrationSteps>

## Common Client Questions

<SectionWhite anchor="MMP FAQ">
  ### Why do I need an MMP instead of direct tracking?

  MMPs provide:

  * Universal attribution across all marketing channels
  * Advanced fraud protection
  * Simplified integration through one SDK
  * Detailed analytics and reporting
  * Cross-device user journey tracking
</SectionWhite>

<SectionWhite>
  ### Which events can I track?

  You can track any in-app event your MMP supports, including:

  * App installs
  * User registrations
  * Purchases and transactions
  * Add to cart actions
  * Content views
  * Subscription activations
  * Custom events specific to your app
</SectionWhite>

<SectionWhite>
  ### Do I need separate integrations for iOS and Android?

  While you'll implement the MMP SDK in both your iOS and Android apps, you typically configure one integration in CJ that handles both platforms. Each platform may require specific setup steps within your MMP account.
</SectionWhite>

<SectionWhite>
  ### Will this affect my existing web tracking?

  No. Mobile app tracking through an MMP is separate from web-based tracking. Your existing web affiliate tracking will continue to function independently. All Mobile app tracking will be through a seperate TYPE/Action ID
</SectionWhite>

<SectionWhite>
  ### What data is shared with CJ?

  Your MMP sends only the specific conversion data you configure, such as:

  * Anonymous device identifiers
  * Event names and timestamps
  * Order values and item details
  * Custom parameters you define

  Personal identifying information (PII) should not be passed to CJ.
</SectionWhite>




<SectionWhite>
1. **Select your MMP** from the supported partners listed above
2. **Complete the App Tracking Questionnaire** (see below)
3. **Implement the integration** following your MMP's specific guide
4. **Test thoroughly** before launching to production
</SectionWhite>

