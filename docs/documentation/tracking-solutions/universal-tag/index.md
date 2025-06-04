---
title: Universal Tag
excerpt: >-
  The CJ Universal Tag is a JavaScript-based tracking solution that captures
  customer interactions across your website to enable accurate affiliate
  marketing attribution. This guide provides step-by-step instructions for
  implementing the Universal Tag on your website.
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: site-page-tag
      title: Site Page Tag
      type: basic
---
## What You'll Accomplish

After completing this integration, you'll have:

* ✅ CJ tracking script loaded on all website pages
* ✅ Page visit tracking on non-conversion pages
* ✅ Conversion tracking on confirmation/thank you pages
* ✅ Cross-channel journey insights (optional)

***

## Prerequisites

Before starting, ensure you have:

* [ ] **Enterprise ID**: Your CJ Account ID - provided by your CJ Client Integration Engineer
* [ ] **Action Tracker ID(s)**: Specific to your conversion events - provided by your CJ Client Integration Engineer.
* [ ] **GDPR Compliance**: Ability to accept `cjdata` URL parameter
* [ ] **Content Security Policy**: Updated to allow CJ domains

## Required Domain Allowlist

If your site uses Content Security Policy, add these domains to your allowlist:

* `mczbf.com`
* `sjwoe.com`
* `cj.dotomi.com`
* `emjcd.com`
* `idsync.rlcdn.com`
* `.cj.com`