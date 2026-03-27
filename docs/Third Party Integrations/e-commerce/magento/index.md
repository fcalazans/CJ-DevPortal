---
title: Magento
deprecated: false
hidden: true
icon: fab fa-magento
link:
  new_tab: false
metadata:
  title: CJ Affiliate Magento Plugin Overview
  description: CJ Affiliate Magento Plugin Overview
  keywords:
    - overview
    - prerequisites
    - version
    - requirements
    - CSP
    - content security policy
    - domains
  robots: index
---
<br />

# &#x20;Overview

<SectionWhite anchor="plugin">
  The CJ Affiliate Magento Plugin enables seamless conversion tracking for your e-commerce store, allowing you to accurately measure and attribute affiliate-driven sales. This integration provides real-time transparency and forms the foundation for commission tracking across customer devices in a privacy-compliant manner.
</SectionWhite>

# What You'll Accomplish

<SectionWhite anchor="what">
  After completing this guide, you will:

  * Install and configure the CJ Affiliate plugin on your Magento 2.x store
  * Enable accurate conversion tracking for affiliate transactions
  * Implement GDPR-compliant tracking mechanisms
  * Test your integration to ensure proper functionality
</SectionWhite>

# Prerequisities

<SectionWhite vanchor="prerequisities">
  <FeatureGrid>
    <FeatureWhite icon="✅" title="Magento 2.0 or higher" description="latest version recommended" />

    <FeatureWhite icon="✅" title="Admin access" description="Administrator access to your Magento store" />

    <FeatureWhite icon="✅" title="Command Line Access" description="Command line access to your server" />

    <FeatureWhite icon="✅" title="CJ Login" description="CJ Affiliate account credentials" />

    <FeatureWhite icon="✅" title="Integration Details" description="Integration details provided by your CJ Client Integration Engineer" />
  </FeatureGrid>
</SectionWhite>

> 📘 **Note**
>
> This plugin is designed for Magento 2.x only. We recommend using the latest version of Magento for optimal performance and security.

# Integration Requirements

<SectionWhite>
  ### GDPR Compliance Setup

  Your website must accept the `cjdata` URL parameter on all landing pages where affiliates drive traffic. This parameter passes GDPR consent information to ensure compliant tracking.

  **Example landing page format:**

  ```
  https://www.yourstore.com?cjdata=mx87hgm
  ```
</SectionWhite>

<SectionWhite>
  ### Content Security Policy Configuration

  If your website uses Content Security Policy (CSP), add these domains to your allowed list:

  * `mczbf.com`
  * `sjwoe.com`
  * `cj.dotomi.com`
  * `emjcd.com`
  * `idsync.rlcdn.com`
  * `.cj.com`

  These endpoints are required for the CJ Universal Tag to retrieve customer location data for regulatory compliance.

  > ❗️ **Important**
  >
  > Failure to add these domains to your CSP allowlist will prevent tracking from functioning correctly.
</SectionWhite>

<br />