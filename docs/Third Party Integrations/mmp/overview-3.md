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
  ## Next Steps

  1. **Select your MMP** from the supported partners listed above
  2. **Complete the App Tracking Questionnaire** (see below)
  3. **Implement the integration** following your MMP's specific guide
  4. **Test thoroughly** before launching to production
</SectionWhite>

<SectionWhite>
  ## Getting Started: App Tracking Questionnaire

  Before your Client Integration Engineer (CIE) can help, you need to provide key information about your mobile app tracking requirements. This questionnaire helps ensure your CJ account is optimized for your specific business needs.
</SectionWhite>

<SectionWhite>
  ### Questionnaire Sections Explained

  #### Section 1: Business Objectives

  **Question**: "Please state the business objective of the new action integration."

  **What to provide**: Clearly articulate what you want to achieve with mobile tracking. This helps your CIE configure the integration to match your goals.

  **Examples**:

  * "Track app installs to measure affiliate-driven app user acquisition"
  * "Monitor in-app purchases to pay affiliates commission on mobile transactions"
  * "Measure both installs and in-app registrations to optimize for engaged users"

  #### Section 2: MMP Selection

  **Question**: "Which vendor is your mobile app integrated with that you plan to use for the CJ integration?"

  **What to provide**: Identify your chosen MMP from the supported partners (Kochava, Branch, Adjust, AppsFlyer, or Button).

  **Important**: Your app must already have the MMP SDK implemented, or you must plan to implement it as part of this integration.

  #### Section 3: Event Tracking Requirements

  **Question**: "Which events would you like to track in your app?"

  **What to provide**: List all conversion events you want to pass to CJ. Be specific about event names and purposes.

  **Common events**:

  * **App Install**: First-time app installation
  * **Purchase/Transaction**: In-app purchase completed
  * **Registration**: User account creation
  * **Add to Cart**: Product added to shopping cart
  * **Subscription**: Recurring subscription started

  **Best practice**: Start with 2-3 core events. You can add more events later as your program matures. Due to MMP restrictions and contraints some events may not be possible to send to CJ

  #### Section 4: Platform Coverage

  **Question**: "Do you have Android and iOS apps? If so, do you intend to track the above events in each?"

  **What to provide**: Specify which platforms you'll track and whether all events apply to both.

  **Examples**:

  * "Both iOS and Android - all events tracked on both platforms"
  * "iOS only initially, Android to follow in Q2"
  * "Both platforms, but subscription events only available on iOS"

  #### Section 5: Action Configuration

  **Question**: "Please complete the table for each new commissionable action you would like to add."

  **What to provide**: For each event that should trigger affiliate commission, specify:

  * **Action Name**: Descriptive name (e.g., "Mobile App Install", "In-App Purchase")
  * **Action Criteria**: What event will occur in order for a publisher to gain commission?
  * **Action Type**: Simple or Advanced Action type? Advanced actions require item-level information to be passed from the MMP in order to process correctly.
  * **Sale or Lead**: Is this a Sale or Lead action?
</SectionWhite>
<SectionWhite>
After you submit the questionnaire, your CIE will:

1. **Review your responses** for completeness and technical feasibility
2. **Create CJ actions** matching your specified events and commission structures
3. **Provide implementation values** (CID, TYPE) for your MMP setup
4. **Create testing procedures** to validate the integration

</SectionWhite>

<SectionWhite>
## Need Help?

For general questions about mobile tracking, visit the [CJ Help Center]
</SectionWhite>

<br />
