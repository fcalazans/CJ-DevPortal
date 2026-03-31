---
title: example 1
deprecated: false
hidden: true
icon: fad fa-hand-wave
metadata:
  robots: index
---
<br />

Build accurate affiliate tracking with CJ. The six standards below protect program performance, ensure publishers are paid correctly, and unlock CJ's full reporting capabilities.

<IntegrationSteps title="CJ Tracking Standards">
  <Step title="Universal Tag" description="Primary sitewide tracking for all web conversions. The foundation of every compliant CJ integration." badge="Always Required" badgeColor="#34d399" href="/docs/universal-tag" />

  <Step title="Concurrent Tracking" description="A server-side backup method that runs alongside the Universal Tag to capture conversions that would otherwise be missed." badge="Always Required" badgeColor="#34d399" href="/docs/concurrent-tracking" />

  <Step title="Mobile App Tracking" description="Tracks affiliate-driven conversions that happen inside your mobile app. Required if you have an app." badge="If You Have an App" badgeColor="#fbbf24" href="/docs/mobile-app-tracking" />

  <Step title="CMP Configuration" description="Ensures your Consent Management Platform is correctly classifying affiliate cookies and not blocking tracking." badge="Always Required" badgeColor="#34d399" href="/docs/cmp-compatibility" />

  <Step title="Corrections" description="Automated cancellation and restatement reporting to keep commission data accurate when orders change." badge="If Applicable" badgeColor="#94a3b8" href="/docs/corrections" />

  <Step title="Product Feed" description="A structured product catalog that enables product-level commissioning and expands publisher partnerships." badge="If Applicable" badgeColor="#94a3b8" href="/docs/product-feed" />
</IntegrationSteps>

***

## 1. Universal Tag

<SectionWhite>
  CJ's Universal Tag is the foundation of compliant, modern affiliate tracking for web events. It gives brands real-time, comprehensive visibility into affiliate performance so they can optimize more quickly and efficiently.

  **Why it matters:** Unlike legacy integrations that only record conversions, the Universal Tag provides full-funnel tracking with built-in failsafes and minimizes the impact of browser restrictions.

  UT can be implemented directly on your site or through eCommerce platform apps (Shopify, WooCommerce, Magento, PrestaShop), tag manager templates (Google Tag Manager, Tealium iQ), or server-side methods that store `cjevent` to preserve accuracy even with Apple ITP.
</SectionWhite>

## 2. Concurrent Tracking

<SectionWhite>
  Even with UT in place, some conversions may still be missed due to ad blockers, browser limitations, or technical outages. Concurrent tracking acts as a server-side backup running alongside your Universal Tag.

  **Choose one of the following methods:**

  **Advertiser Tracking API (GraphQL)** — Ideal for real-time, direct data sharing, especially if your team uses an API integration platform or CDP such as Tealium EventStream with CJ's built-in connector.

  **New Orders Data File Import** — Great for brands that already use data exports or prefer SFTP-based file sharing for order data.

  **Server-to-Server Postback (S2S)** — A reliable and widely used method for sending conversion data directly to CJ. CJ partners [Stape](https://stape.io/blog/cj-server-to-server-tracking-using-sever-google-tag-manager) and [Addingwell](https://junction.cj.com/article/streamline-google-tag-manager-server-side-tracking-with-addingwell) offer server-side services that simplify S2S implementation for Google Tag Manager users.
</SectionWhite>

## 3. Mobile App Tracking

<SectionWhite>
  If your customers convert inside a mobile app, those actions must also be tracked through CJ to ensure fair compensation for your partners. With more shoppers preferring apps for speed, stored payment info, and personalization, mobile tracking is critical to capturing all customer journey paths.

  > **Without app tracking, affiliate-driven conversions in your app will not be credited.**

  **Integration options:** Leverage your existing Mobile Measurement Platform (MMP), complete a direct integration with CJ using a server-side method, or use CJ's partner [Button](https://forms.office.com/r/C9wQjHN8Pp).
</SectionWhite>

## 4. Consent Management Platform (CMP) Compatibility

<SectionWhite>
  Advertisers may leverage Consent Management Platforms (CMPs) to gather site visitor consent and meet regulatory requirements for data privacy. If your CMP incorrectly classifies affiliate cookies, it can block tracking and prevent attribution even when consent is given.

  Reviewing [CJ's Services Privacy Policy](https://www.cj.com/legal/privacy-policy-services) and using proper classification ensures tracking remains functional, user consent is honored, and regulatory requirements are met.

  **Loyalty Exemption:** CJ supports a loyalty exemption under PECR. Cookies necessary for loyalty or cashback programs do not require explicit user consent, because users knowingly participate to earn rewards. Brands that use this exemption prevent 20–40% data loss, users receive their rewards, and publishers are protected through correct attribution.
</SectionWhite>

## 5. Corrections

<SectionWhite>
  When customers cancel or return orders, advertisers can modify the order record within CJ to update eligible commissions. An automated corrections integration prevents unnecessary loss of channel budget for unrealized revenue, increases accuracy of channel spend metrics, and avoids costly mistakes from manual processes.

  CJ offers solutions to cancel and modify orders through GraphQL APIs, data transfer, and in-platform methods.
</SectionWhite>

## 6. Product Feeds

<SectionWhite>
  A product feed is a structured file containing a list of products and their attributes — category, SKU, price, and more. Publishers use it to research and promote the types of products an advertiser offers.

  Advertisers across retail, travel, and finance sectors can leverage API and data transfer methods to automatically update products. Brands that complete this integration can leverage product-level commissioning at scale, expand partnerships to publishers with feed-based models, and gain further insight into product-level performance in CJ's platform.
</SectionWhite>

***

<PreflightNote
  items={[
    "Universal Tag — primary sitewide tracking for all web conversions.",
    "Concurrent Tracking — API, S2S, or batch file backup running alongside the Universal Tag.",
    "Mobile App Tracking — required if any part of your customer journey completes inside an app.",
    "Proper CMP Configuration — including the loyalty exemption where applicable.",
    "Corrections — automated cancellation and restatement reporting, if applicable.",
    "Product Feed — structured catalog for product-level commissioning, if applicable."
  ]}
/>
