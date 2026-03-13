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

export const kochavaContent = (
  <div>
    <p><strong>Best for:</strong> Advertisers who need granular fraud detection and highly customizable event tracking across a large app portfolio.</p>
    <p><strong>Key features:</strong></p>
    <ul>
      <li>Advanced fraud detection with real-time blocking</li>
      <li>Flexible custom event and postback configuration</li>
      <li>Robust audience segmentation and retargeting tools</li>
      <li>Cross-device and cross-channel attribution</li>
    </ul>
    <p><strong>Setup complexity:</strong> Moderate — requires SDK implementation and postback configuration within the Kochava dashboard.</p>
  </div>
);

export const branchContent = (
  <div>
    <p><strong>Best for:</strong> Advertisers focused on seamless deep linking and optimizing the full user journey from click to conversion.</p>
    <p><strong>Key features:</strong></p>
    <ul>
      <li>Industry-leading deep linking across all platforms</li>
      <li>Cross-platform attribution (web, app, email, ads)</li>
      <li>User journey visualization and funnel analytics</li>
      <li>Universal Ads support for broad channel coverage</li>
    </ul>
    <p><strong>Setup complexity:</strong> Moderate — SDK implementation is straightforward; deep link configuration requires additional setup.</p>
  </div>
);

export const adjustContent = (
  <div>
    <p><strong>Best for:</strong> Advertisers looking for a balance of strong fraud prevention, clean reporting, and audience management.</p>
    <p><strong>Key features:</strong></p>
    <ul>
      <li>Comprehensive fraud prevention suite</li>
      <li>Audience builder for retargeting and suppression</li>
      <li>Real-time reporting and customizable dashboards</li>
      <li>GDPR and privacy-compliant data handling</li>
    </ul>
    <p><strong>Setup complexity:</strong> Low to moderate — well-documented SDK with a streamlined postback setup.</p>
  </div>
);

export const appsflyerContent = (
  <div>
    <p><strong>Best for:</strong> Enterprise advertisers with complex multi-channel programs who need deep analytics and a wide partner ecosystem.</p>
    <p><strong>Key features:</strong></p>
    <ul>
      <li>One of the largest partner integration networks available</li>
      <li>Advanced ROI analytics and LTV measurement</li>
      <li>Protect360 fraud protection suite</li>
      <li>Data clean room and privacy-preserving measurement tools</li>
    </ul>
    <p><strong>Setup complexity:</strong> Moderate to high — feature-rich platform with extensive configuration options.</p>
  </div>
);

export const buttonContent = (
  <div>
    <p><strong>Best for:</strong> Retail and commerce advertisers focused on driving high-intent mobile purchases and maximizing cart conversions.</p>
    <p><strong>Key features:</strong></p>
    <ul>
      <li>Optimized mobile commerce and checkout experiences</li>
      <li>Incremental revenue measurement</li>
      <li>Publisher-friendly deep linking for affiliate partners</li>
      <li>Real-time performance insights</li>
    </ul>
    <p><strong>Setup complexity:</strong> Low — streamlined setup focused specifically on mobile commerce use cases.</p>
  </div>
);

export const tuneContent = (
  <div>
    <p><strong>Best for:</strong> Advertisers looking for a flexible, partner-agnostic platform with strong campaign management and payout automation across mobile and web.</p>
    <p><strong>Key features:</strong></p>
    <ul>
      <li>Cross-channel attribution across mobile and web</li>
      <li>Automated partner payouts and commission management</li>
      <li>Customizable reporting and performance dashboards</li>
      <li>Fraud detection and traffic quality controls</li>
    </ul>
    <p><strong>Setup complexity:</strong> Low to moderate — straightforward SDK integration with flexible postback configuration.</p>
  </div>
);

export const singularContent = (
  <div>
    <p><strong>Best for:</strong> Advertisers who need a unified view of marketing ROI by combining attribution data with cost aggregation across all channels.</p>
    <p><strong>Key features:</strong></p>
    <ul>
      <li>Unified marketing analytics combining attribution and cost data</li>
      <li>Cross-channel ROI and ROAS measurement</li>
      <li>SKAdNetwork and privacy-first attribution support</li>
      <li>Granular fraud prevention and anomaly detection</li>
    </ul>
    <p><strong>Setup complexity:</strong> Moderate — SDK implementation is well-documented; cost aggregation setup requires additional configuration.</p>
  </div>
);

## Supported Mobile Measurement Partners

<SectionWhite anchor="supported MMP">
  CJ has established partnerships with the following MMPs, each offering robust attribution and tracking capabilities. Click a partner to view details.

  <Accordion
    items={[
      {
        name: "Kochava",
        icon: "📡",
        content: kochavaContent,
        primaryLabel: "View Integration Guide →",
        primaryUrl: "https://docs.cj.com/docs/kochava",
        secondaryLabel: "📄 Official Documentation",
        secondaryUrl: "https://support.kochava.com/",
      },
      {
        name: "Branch",
        icon: "🌿",
        content: branchContent,
        primaryLabel: "View Integration Guide →",
        primaryUrl: "https://docs.cj.com/docs/branch",
        secondaryLabel: "📄 Official Documentation",
        secondaryUrl: "https://help.branch.io/developer-hub/docs",
      },
      {
        name: "Adjust",
        icon: "🎛️",
        content: adjustContent,
        primaryLabel: "View Integration Guide →",
        primaryUrl: "https://docs.cj.com/docs/adjust",
        secondaryLabel: "📄 Official Documentation",
        secondaryUrl: "https://placeholder-adjust-docs-url.com",
      },
      {
        name: "AppsFlyer",
        icon: "🚀",
        content: appsflyerContent,
        primaryLabel: "View Integration Guide →",
        primaryUrl: "https://docs.cj.com/docs/appsflyer",
        secondaryLabel: "📄 Official Documentation",
        secondaryUrl: "https://placeholder-appsflyer-docs-url.com",
      },
      {
        name: "Button",
        icon: "🛒",
        content: buttonContent,
        primaryLabel: "View Integration Guide →",
        primaryUrl: "https://docs.cj.com/docs/button",
        secondaryLabel: "📄 Official Documentation",
        secondaryUrl: "https://placeholder-button-docs-url.com",
      },
			{
        name: "Tune",
        icon: <img src="https://placeholder-tune-logo-url.com/tune_logo.png" alt="Tune" height="28" />,
        content: tuneContent,
        primaryLabel: "View Integration Guide →",
        primaryUrl: "https://docs.cj.com/docs/tune",
        secondaryLabel: "📄 Official Documentation",
        secondaryUrl: "https://placeholder-tune-docs-url.com",
      },
      {
        name: "Singular",
        icon: <img src="https://placeholder-singular-logo-url.com/singular_logo.png" alt="Singular" height="28" />,
        content: singularContent,
        primaryLabel: "View Integration Guide →",
        primaryUrl: "https://docs.cj.com/docs/singular",
        secondaryLabel: "📄 Official Documentation",
        secondaryUrl: "https://placeholder-singular-docs-url.com",
      },
    ]}
  />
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
