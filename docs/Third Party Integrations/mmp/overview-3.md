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

## App Tracking Questionnaire

<PreflightNote
  items={[
    "Have your MMP account and SDK implementation plan ready before filling this out.",
    "Be specific about which events you want to track — start with 2–3 core events and expand later.",
    "Identify whether you need iOS, Android, or both platforms covered.",
    "Know whether each event is a Sale or Lead, and whether you need item-level data (Advanced Action).",
  ]}
/>

<SectionWhite anchor="questionnaire">

  Your Client Integration Engineer (CIE) uses this questionnaire to configure your CJ account for mobile tracking. Complete each section carefully to avoid delays.

  #### Section 1: Business Objectives
  Clearly state what you want to achieve with mobile tracking — for example, *"Track app installs to measure affiliate-driven user acquisition"* or *"Pay affiliates commission on in-app purchases."*

  #### Section 2: MMP Selection
  Identify your chosen MMP. Your app must already have the MMP SDK implemented, or you must plan to implement it as part of this integration.

  #### Section 3: Event Tracking Requirements
  List all conversion events you want to pass to CJ, with specific event names and purposes. Common events include app installs, purchases, registrations, add-to-cart, and subscription activations. Note that some events may not be possible to send due to MMP restrictions.

  #### Section 4: Platform Coverage
  Specify which platforms you'll track (iOS, Android, or both) and whether all events apply to each platform.

  #### Section 5: Action Configuration
  For each commissionable event, provide the action name, criteria, action type (Simple or Advanced), and whether it's a Sale or Lead.

</SectionWhite>

## What Happens After You Submit

<IntegrationSteps title="Your CIE Will">
  <Step title="Review your responses" description="Checked for completeness and technical feasibility." />
  <Step title="Create CJ actions" description="Matching your specified events and commission structures." />
  <Step title="Provide implementation values" description="CID and TYPE values for configuring your MMP." />
  <Step title="Create testing procedures" description="To validate the integration before going live." />
</IntegrationSteps>

<SectionWhite>
  For general questions about mobile tracking, visit the [CJ Help Center].
</SectionWhite>
