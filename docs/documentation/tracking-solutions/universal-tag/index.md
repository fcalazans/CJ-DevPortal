---
title: Universal Tag
deprecated: false
hidden: false
metadata:
  robots: index
---
## Overview

The CJ Universal Tag is a JavaScript-based tracking solution that captures customer interactions across your website to enable accurate affiliate marketing attribution. This guide provides step-by-step instructions for implementing the Universal Tag on your website.

### What You'll Accomplish

After completing this integration, you'll have:

* ✅ CJ tracking script loaded on all website pages
* ✅ Page visit tracking on non-conversion pages
* ✅ Conversion tracking on confirmation/thank you pages
* ✅ Cross-channel journey insights (optional)

***

## Prerequisites

Before starting, ensure you have:

* [ ] **Enterprise ID**: Provided by your CJ Client Integration Engineer
* [ ] **Action Tracker ID(s)**: Specific to your conversion events. Provided by your CJ Client Integration Engineer.
* [ ] **Reverse Proxy**: Configured (see separate reverse proxy documentation)
* [ ] **GDPR Compliance**: Ability to accept `cjdata` URL parameter
* [ ] **Content Security Policy**: Updated to allow CJ domains

### Required Domain Allowlist

If your site uses Content Security Policy, add these domains to your allowlist:

* `mczbf.com`
* `sjwoe.com`
* `cj.dotomi.com`
* `emjcd.com`
* `idsync.rlcdn.com`
* `.cj.com`