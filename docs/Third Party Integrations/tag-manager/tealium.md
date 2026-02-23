---
title: Tealium
deprecated: false
hidden: false
metadata:
  title: CJ Universal Tag Integration with Tealium | Developer Guide
  description: >-
    Complete guide for implementing CJ Affiliate tracking with Tealium tag
    management. Includes server setup, variable mapping, and conversion tracking
    configuration.
  keywords:
    - CJ Universal Tag Tealium
    - Commission Junction Tealium integration
    - CJ affiliate tracking Tealium
    - Tealium CJ tag implementation
    - CJ Universal Tag setup
    - Affiliate tracking tag management
    - Commission Junction tag manager
    - CJ Tealium configuration
    - How to integrate CJ Universal Tag with Tealium
    - Commission Junction Tealium implementation guide
    - CJ affiliate tracking setup Tealium
    - Tealium CJ Universal Tag configuration
    - CJ reverse proxy setup Tealium
    - Commission Junction conversion tracking Tealium
  robots: index
---
<br />

# CJ Universal Tag Integration with Tealium

## Overview

<SectionWhite>
This guide walks you through integrating CJ Affiliate tracking into your website using Tealium. The CJ Universal Tag tracks customer shopping and purchasing events across devices in a privacy-compliant way, providing the foundation for affiliate commissioning and real-time program transparency.

> 🚧 Do Not Modify Existing Tracking
>
> Do not remove or modify any existing CJ tracking solution while you integrate this new tracking solution unless a CJ team member explicitly instructs you to do so. Changes to a production tracking solution can negatively impact your affiliate marketing program and require additional work to restore tracking.
</SectionWhite>

<br />

## Five Steps to CJ Integration

<SectionWhite>
  1. **[Implement a reverse proxy](#step-1-implement-a-reverse-proxy)** from your domain to CJ's servers
  2. **[Add page visit tags](#step-2-add-page-visit-tags)** on all pages from the homepage through the shopping cart
  3. **[Add a conversion page tag](#step-3-add-a-conversion-page-tag)** on your order confirmation page
  4. **[Set up concurrent tracking](#step-4-set-up-concurrent-tracking)** with an inbound server-to-server (S2S) method
  5. **[Test](#step-5-test-and-publish)** that your pages remain intact and dynamic values fire correctly in the tag

  Your CJ Client Integration team validates that data is received successfully. Coordinate testing with your Client Integration Engineer (CIE).
</SectionWhite>

***

<br />

_This documentation supports CJ Universal Tag integration with Tealium. For API-specific implementations or advanced configurations, consult your Client Integration Engineer._
