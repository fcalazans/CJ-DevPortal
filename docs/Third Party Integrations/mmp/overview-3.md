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

<SectionWhite anchor="supported MMP">
  CJ has established partnerships with the following MMPs, each offering robust attribution and tracking capabilities.

  <a href="/docs/mmp/kochava" style={{ textDecoration: "none" }}>
    <FeatureWhite
      icon="📡"
      title="Kochava"
      description={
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
          <p>📄 <a href="https://placeholder-kochava-docs-url.com" onClick={(e) => e.stopPropagation()}>Kochava Official Documentation</a></p>
        </div>
      }
    />
  </a>
  <a href="/docs/mmp/branch" style={{ textDecoration: "none" }}>
    <FeatureWhite
      icon="🌿"
      title="Branch"
      description={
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
          <p>📄 <a href="https://placeholder-branch-docs-url.com" onClick={(e) => e.stopPropagation()}>Branch Official Documentation</a></p>
        </div>
      }
    />
  </a>
  <a href="/docs/mmp/adjust" style={{ textDecoration: "none" }}>
    <FeatureWhite
      icon="🎛️"
      title="Adjust"
      description={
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
          <p>📄 <a href="https://placeholder-adjust-docs-url.com" onClick={(e) => e.stopPropagation()}>Adjust Official Documentation</a></p>
        </div>
      }
    />
  </a>
  <a href="/docs/mmp/appsflyer" style={{ textDecoration: "none" }}>
    <FeatureWhite
      icon="🚀"
      title="AppsFlyer"
      description={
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
          <p>📄 <a href="https://placeholder-appsflyer-docs-url.com" onClick={(e) => e.stopPropagation()}>AppsFlyer Official Documentation</a></p>
        </div>
      }
    />
  </a>
  <a href="/docs/mmp/button" style={{ textDecoration: "none" }}>
    <FeatureWhite
      icon="🛒"
      title="Button"
      description={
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
          <p>📄 <a href="https://placeholder-button-docs-url.com" onClick={(e) => e.stopPropagation()}>Button Official Documentation</a></p>
        </div>
      }
    />
  </a>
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
