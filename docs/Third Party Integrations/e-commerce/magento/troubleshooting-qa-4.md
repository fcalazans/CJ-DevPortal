---
title: Integration Requirements
deprecated: false
hidden: true
metadata:
  robots: index
---
# GDPR Compliance Setup

<SectionWhite>
  **GDPR Compliance Setup**

  Your website must accept the `cjdata` URL parameter on all landing pages where affiliates drive traffic. This parameter passes GDPR consent information to ensure compliant tracking.

  **Example landing page format:** [https://www.yourstore.com?cjdata=mx87hgm](https://www.yourstore.com?cjdata=mx87hgm)
</SectionWhite>

# Content Security Policy Configuration

<SectionWhite>
	If your website uses Content Security Policy (CSP), add these domains to your allowed list:

- `mczbf.com`
- `sjwoe.com`
- `cj.dotomi.com`
- `emjcd.com`
- `idsync.rlcdn.com`
- `.cj.com`

These endpoints are required for the CJ Universal Tag to retrieve customer location data for regulatory compliance.

> ❗️ **Important**
> 
> Failure to add these domains to your CSP allowlist will prevent tracking from functioning correctly.
</SectionWhite>
