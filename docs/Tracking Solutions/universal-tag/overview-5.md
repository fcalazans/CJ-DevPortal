---
title: Overview
deprecated: false
hidden: false
metadata:
  robots: index
---
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

<Hero subtitle="Tracking Integration" title="CJ Universal Tag" description="CJ Affiliate's browser-based tracking solution for accurate measurement of affiliate-driven activity across your website. From page visits to completed transactions, the Universal Tag captures the data you need to attribute conversions, commission partners, and unlock customer journey insights." />
<Section1 title="What Is the Universal Tag?" anchor="what">
  The Universal Tag is a lightweight JavaScript tag placed on your website pages. It serves two functions:

  **Page Visit Tracking** — Placed on all pages from the homepage through the shopping cart, the page visit tag captures browsing activity and enables CJ to understand how affiliate-referred customers navigate your site.

  **Conversion Tracking** — Placed on your order confirmation page, the conversion tag reports completed transactions back to CJ so that affiliate partners are accurately commissioned.
</Section1>

***

<Section1 title="What Is the Universal Tag?" anchor="what">
  The Universal Tag is a lightweight JavaScript tag placed on your website pages. It serves two functions:

  **Page Visit Tracking** — Placed on all pages from the homepage through the shopping cart, the page visit tag captures browsing activity and enables CJ to understand how affiliate-referred customers navigate your site.

  **Conversion Tracking** — Placed on your order confirmation page, the conversion tag reports completed transactions back to CJ so that affiliate partners are accurately commissioned.
</Section1>

## What Is the Universal Tag?

The Universal Tag is a lightweight JavaScript tag that you place on your website pages. It serves two primary functions:

**Page Visit Tracking** — Placed on all pages from the homepage through the shopping cart, the page visit tag captures browsing activity and enables CJ to understand how affiliate-referred customers navigate your site.

**Conversion Tracking** — Placed on your order confirmation or "thank you" page, the conversion tag reports completed transactions back to CJ so that affiliate partners can be accurately commissioned.

The tag is designed to have no impact on page load performance or user experience.

***

## Why Use the Universal Tag?

### Accurate Affiliate Attribution

The Universal Tag works alongside a server-side cookie (`cje`) to capture CJ's unique click ID (`cjevent`) from affiliate links. This ensures that conversions are properly attributed back to the affiliate partners who drove them — even in browsers that block third-party cookies by default (Safari, iOS devices, etc.).

### Cross Channel Journey Insights

With the Universal Tag, you gain visibility into the full customer journey across marketing channels. By passing a `referringChannel` parameter (e.g., Affiliate, Search, Social, Email, Display, Direct Navigation), CJ can measure all touchpoints a shopper has before making a purchase — not just the affiliate touchpoints. This helps you understand how affiliate fits into your broader marketing mix.

### Regulatory Compliance Built In

The tag automatically handles GDPR and other privacy regulation compliance. CJ passes a `cjdata` URL parameter on landing pages that communicates consent information, so the tag behaves in accordance with applicable regulations without additional effort from your team.

### Item-Level Reporting

The Universal Tag supports passing item-level details (SKU, unit price, quantity, discount) on both page visit and conversion tags. This enables granular reporting and item-based commissioning strategies.

<br />

<IntegrationSteps title="Integration at a Glance">
  <Step title="Server-Side Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration." />

  <Step title="Page Visit Tags" description="Add the CJ page visit tag to all site pages (homepage, category, product, cart, etc.) to track browsing activity." />

  <Step title="Conversion Tag" description="Add the CJ conversion tag to your order confirmation page to report completed transactions." />

  <Step title="Concurrent Tracking" description="Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag." badge="Recommended" badgeColor="#fbbf24" />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate." />
</IntegrationSteps>

### Tag Types

**Site Page Tag** — Fires on every page except the confirmation page. Captures page type, user identifiers, cart contents, and referring channel data.

**Conversion Tag** — Fires once on the order confirmation page. Captures order ID, transaction amount, currency, item details, coupon codes, customer status, and the `cje` cookie value for attribution.

***

## Concurrent Tracking Options

CJ offers three methods for server-side tracking that run alongside the Universal Tag:

| Method                                | Description                                                              |
| ------------------------------------- | ------------------------------------------------------------------------ |
| **Advertiser Tracking API (GraphQL)** | Submit conversion events programmatically via CJ's GraphQL API.          |
| **New Orders Data File Import**       | Upload batch files of conversion data to CJ.                             |
| **Server to Server (S2S) Postback**   | Send real-time postback requests from your server to CJ upon conversion. |

Each method supports Clickless Tracking, Situational Commissioning, and Item-Based Commissioning. Your CJ team can help determine which option best fits your technical environment.

***

## Content Security Policy Requirements

If your website uses a Content Security Policy (CSP), you'll need to add the following domains to your allowlist:

* `mczbf.com`
* `sjwoe.com`
* `cj.dotomi.com`
* `emjcd.com`
* `idsync.rlcdn.com`
* `.cj.com`

***

## Next Steps

Ready to get started? Here's where to go from here:

1. **Review the full integration guide** — Detailed code examples and parameter references for both page visit and conversion tags.
2. **Coordinate with your CJ Client Integration Engineer** — They'll provide your `enterpriseId`, `actionTrackerId` values, and walk you through testing.
3. **Set up concurrent tracking** — Explore the GraphQL API, data file import, or S2S postback options to maximize tracking reliability.

For questions or technical support during integration, reach out to your CJ team or submit a case via the [CJ Support Center](https://junction.cj.com).
