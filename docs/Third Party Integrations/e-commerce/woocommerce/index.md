---
title: WooCommerce
excerpt: >-
  This guide walks you through integrating the CJ Affiliate WooCommerce plugin
  into your WordPress e-commerce site. The CJ tag integration provides long-term
  tracking capabilities, enabling accurate commission tracking and real-time
  transparency for your affiliate marketing program. 
deprecated: false
hidden: false
icon: fab fa-wordpress-simple
metadata:
  robots: index
---
> ⚠️ Important
>
> Do not remove or modify existing tracking solutions during integration unless explicitly instructed by your Client Integration Engineer. Changes to production tracking can negatively impact your affiliate program.

## Prerequisites

Before starting the integration process, ensure you have:

* WordPress admin access to your WooCommerce store

* The following CJ account identifiers:
  * **Action ID**
  * **Tag ID**
  * **Enterprise ID**

> ❓ Don't have your credentials?
>
> Contact your Client Integration Engineer to obtain your Action ID, Enterprise ID, and Tag ID before proceeding.

## Pre-Integration Setup

### 1. Accept the cjdata URL Parameter

CJ passes a URL parameter called `cjdata` for GDPR compliance. This parameter contains consent information that helps CJ's tracking solution comply with regulations.

**Action Required**: Ensure all landing pages where affiliates drive traffic can accept this URL parameter.

**Example**: `https://www.cj.com?cjdata=MXxOfDB8WXww`

### 2. Configure Content Security Policy (CSP)

If your website uses a Content Security Policy, add these domains to your allowed list:

* `mczbf.com`

* `cj.dotomi.com`

* `emjcd.com`

* `.cj.com`

These endpoints are necessary for CJ services.