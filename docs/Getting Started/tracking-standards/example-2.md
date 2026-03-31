---
title: example 2
deprecated: false
hidden: true
icon: fad fa-hand-wave
metadata:
  robots: index
---
<br />

Build accurate affiliate tracking with CJ. These six standards protect program performance, ensure publishers are credited correctly, and unlock CJ's full reporting capabilities.

<FeatureGrid>
  <FeatureWhite icon="🏷️" title="Universal Tag" description="Primary sitewide tracking. Always required." href="#1-universal-tag" />

  <FeatureWhite icon="🔄" title="Concurrent Tracking" description="Server-side backup alongside the Universal Tag. Always required." href="#2-concurrent-tracking" />

  <FeatureWhite icon="📱" title="Mobile App Tracking" description="Tracks affiliate conversions inside your app. Required if you have an app." href="#3-mobile-app-tracking" />

  <FeatureWhite icon="🔒" title="CMP Configuration" description="Ensures affiliate cookies aren't blocked by your consent platform. Always required." href="#4-cmp-configuration" />

  <FeatureWhite icon="↩️" title="Corrections" description="Automated cancellation and restatement reporting. Required if applicable." href="#5-corrections" />

  <FeatureWhite icon="📦" title="Product Feed" description="Structured product catalog for publisher promotion. Required if applicable." href="#6-product-feed" />
</FeatureGrid>

***

## 1. Universal Tag

CJ's Universal Tag is the foundation of compliant, modern affiliate tracking for web events. Unlike legacy integrations, it provides full-funnel tracking with built-in failsafes and minimizes the impact of browser restrictions on attribution.

UT can be deployed directly on your site or through eCommerce platform apps (Shopify, WooCommerce, Magento, PrestaShop), tag manager templates (Google Tag Manager, Tealium iQ), or server-side methods that persist `cjevent` to protect tracking accuracy even under Apple ITP.

***

## 2. Concurrent Tracking

Even with UT in place, conversions can still be missed due to ad blockers, browser limitations, or technical outages. An offline tracking method runs alongside your Universal Tag to capture these gaps.

<StepList
  color="#025450"
  steps={[
    { n: "A", body: <><strong>Advertiser Tracking API (GraphQL)</strong> — Real-time, direct data sharing. Ideal for teams using an API integration platform or CDP such as Tealium EventStream with CJ's built-in connector.</> },
    { n: "B", body: <><strong>New Orders Data File Import</strong> — Batch upload via SFTP. Great for brands that already use data exports or prefer file-based order reporting.</> },
    { n: "C", body: <><strong>Server-to-Server Postback (S2S)</strong> — Sends conversion data directly to CJ without a browser dependency. CJ partners <a href="https://stape.io/blog/cj-server-to-server-tracking-using-sever-google-tag-manager" target="_blank">Stape</a> and <a href="https://junction.cj.com/article/streamline-google-tag-manager-server-side-tracking-with-addingwell" target="_blank">Addingwell</a> simplify S2S setup for Google Tag Manager users.</> },
  ]}
/>

Choose one method to run alongside your Universal Tag. The method you select should align with your existing infrastructure.

***

## 3. Mobile App Tracking

If customers convert inside a mobile app, those actions must be tracked through CJ to ensure publishers receive proper credit. With more shoppers completing purchases in apps, missing this tracking directly impacts publisher revenue and your program's accuracy.

> **Without app tracking, affiliate-driven conversions in your app will not be credited.**

**Integration options:** Leverage your existing Mobile Measurement Platform (MMP), complete a direct server-side integration with CJ, or use CJ's partner [Button](https://forms.office.com/r/C9wQjHN8Pp).

***

## 4. CMP Configuration

Consent Management Platforms may block affiliate cookies if they are incorrectly classified, preventing attribution even when a user has given consent. Review your CMP configuration against [CJ's Services Privacy Policy](https://www.cj.com/legal/privacy-policy-services) to verify affiliate cookies are classified correctly and executing properly after consent is granted.

**Loyalty Exemption:** Under PECR, cookies necessary for loyalty or cashback programs do not require explicit user consent. Implementing this exemption prevents 20–40% data loss, ensures users receive their rewards, and protects publisher revenue through correct attribution.

***

## 5. Corrections

When customers cancel or return orders, advertisers can update commission records within CJ. An automated corrections integration prevents unnecessary spend on unrealized revenue, improves channel spend accuracy, and eliminates the risk of manual errors. CJ supports corrections through GraphQL APIs, data transfer, and in-platform methods.

***

## 6. Product Feed

A product feed is a structured file containing product attributes — category, SKU, price, and more — that publishers use to find and promote your products. Advertisers across retail, travel, and finance can use API and data transfer methods to keep feeds updated automatically, enabling product-level commissioning at scale, broader publisher partnerships, and deeper performance insights in CJ's platform.

***

> **Summary:** Universal Tag + Concurrent Tracking are required for every program. Mobile App Tracking and CMP Configuration apply based on your setup. Corrections and Product Feed are required where applicable. Strong tracking protects your investment and ensures publishers are rewarded.
