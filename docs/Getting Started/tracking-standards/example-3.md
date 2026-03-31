---
title: example 3
deprecated: false
hidden: true
icon: fad fa-hand-wave
metadata:
  robots: index
---
<br />

A healthy affiliate program begins with strong tracking. Accurate tracking protects performance insights, ensures publishers are paid correctly, and empowers brands to make data-driven decisions.

When your tracking meets CJ's standards, you capture conversions that would otherwise go missing, ensure publishers receive proper credit, and unlock CJ's full reporting capabilities.

***

## Core Standards

<SectionWhite anchor="universal-tag">
  ### 🏷️ Universal Tag — Always Required

  **Why it matters:** The Universal Tag provides full-funnel visibility rather than just a conversion record. It includes built-in failsafes that minimize the impact of browser restrictions and gives your team the real-time data needed to optimize quickly.

  **How to implement:** Deploy directly on your site, or through a supported eCommerce platform app (Shopify, WooCommerce, Magento, PrestaShop), a tag manager template (Google Tag Manager, Tealium iQ), or a server-side method that stores `cjevent` to maintain accuracy under Apple ITP.
</SectionWhite>

<SectionWhite anchor="concurrent-tracking">
  ### 🔄 Concurrent Tracking — Always Required

  **Why it matters:** Ad blockers, browser limitations, and technical outages can cause the Universal Tag to miss conversions. A concurrent server-side method fills these gaps and safeguards your program's attribution completeness.

  **How to implement:** Choose one of the three methods below to run alongside your Universal Tag.

  <FeatureGrid>
    <TrackingMethod icon="⚡" title="Advertiser Tracking API" description="Real-time GraphQL API. Ideal for teams using an integration platform or CDP like Tealium EventStream." href="/docs/new-orders-api" />

    <TrackingMethod icon="📁" title="New Orders Data File" description="SFTP or manual batch upload. Great for brands that already use data exports for order reporting." href="/docs/new-orders-data-file" />

    <TrackingMethod icon="📡" title="Server-to-Server Postback" description="Sends conversion data directly to CJ without a browser. Stape and Addingwell simplify setup for GTM users." href="/docs/server-to-server" />
  </FeatureGrid>
</SectionWhite>

<SectionWhite anchor="mobile-app-tracking">
  ### 📱 Mobile App Tracking — Required If You Have an App

  **Why it matters:** If any part of your customer journey completes inside a mobile app, those conversions must be tracked for publishers to receive credit. App purchases are a growing share of affiliate-driven revenue — leaving them untracked directly reduces program accuracy and publisher trust.

  **How to implement:** Leverage your existing Mobile Measurement Platform (MMP), complete a direct server-side integration with CJ, or use CJ's partner [Button](https://forms.office.com/r/C9wQjHN8Pp). Without app tracking, affiliate-driven conversions in your app will not be credited.
</SectionWhite>

<SectionWhite anchor="cmp-configuration">
  ### 🔒 CMP Configuration — Always Required

  **Why it matters:** A misconfigured Consent Management Platform can block affiliate cookies even when a user has given consent, creating invisible attribution gaps. Proper classification keeps tracking intact while remaining compliant with data privacy regulations.

  **How to implement:** Review your CMP configuration against [CJ's Services Privacy Policy](https://www.cj.com/legal/privacy-policy-services) to verify affiliate cookies are classified correctly and fire properly after consent is given.

  **Loyalty Exemption:** Under PECR, cookies necessary for loyalty or cashback programs do not require explicit user consent. Implementing this exemption prevents 20–40% data loss for brands, ensures users receive their rewards, and protects publisher revenue through correct attribution.
</SectionWhite>

***

## Conditional Standards

<SectionWhite anchor="corrections">
  ### ↩️ Corrections — Required If Applicable

  **Why it matters:** When customers cancel or return orders, commissions must be updated to reflect actual revenue. Without automation, this process is error-prone and leads to overpayment, budget waste, and inaccurate channel metrics.

  **How to implement:** CJ supports corrections through GraphQL APIs, data transfer, and in-platform methods. Automating this integration prevents unnecessary channel spend, improves cost accuracy, and eliminates manual processing risk.
</SectionWhite>

<SectionWhite anchor="product-feed">
  ### 📦 Product Feed — Required If Applicable

  **Why it matters:** Publishers use product feeds to research and promote the specific products you offer. A well-structured, up-to-date feed expands the pool of publishers who can work with your program and enables product-level commissioning at scale.

  **How to implement:** Advertisers across retail, travel, and finance can use CJ's API and data transfer methods to keep feeds automatically updated. This enables product-level commissioning in real time, broader publisher partnerships, and deeper performance insights in CJ's platform.
</SectionWhite>

***

<PreflightNote
  items={[
    "Universal Tag — always required. The foundation of every CJ integration.",
    "Concurrent Tracking — always required. Choose API, S2S, or Data File to run alongside the Universal Tag.",
    "Mobile App Tracking — required if conversions happen inside your app.",
    "CMP Configuration — always required. Includes loyalty exemption where applicable.",
    "Corrections — required if you process cancellations or returns.",
    "Product Feed — required if you offer products across retail, travel, or finance verticals."
  ]}
/>
