---
title: Magento
deprecated: false
hidden: false
icon: fab fa-magento
metadata:
  robots: index
---
## Overview

The CJ Affiliate Magento Plugin enables seamless conversion tracking for your e-commerce store, allowing you to accurately measure and attribute affiliate-driven sales. This integration provides real-time transparency and forms the foundation for commission tracking across customer devices in a privacy-compliant manner.

### What You'll Accomplish

After completing this guide, you will:

* Install and configure the CJ Affiliate plugin on your Magento 2.x store
* Enable accurate conversion tracking for affiliate transactions
* Implement GDPR-compliant tracking mechanisms
* Test your integration to ensure proper functionality

### Prerequisites

Before you begin, ensure you have:

* Magento 2.0 or higher (latest version recommended)
* Admin access to your Magento store
* Command line access to your server
* CJ Affiliate account credentials
* Integration details provided by your CJ Client Integration Engineer

> **Important**: This plugin is designed for Magento 2.x only. We recommend using the latest version of Magento for optimal performance.

## Integration Requirements

### GDPR Compliance Setup

Your website must accept the `cjdata` URL parameter on all landing pages where affiliates drive traffic. This parameter passes GDPR consent information to ensure compliant tracking.

**Example landing page format:**

```
https://www.yourstore.com?cjdata=mx87hgm
```

### Content Security Policy Configuration

If your website uses Content Security Policy (CSP), add these domains to your allowed list:

```
mczbf.com
sjwoe.com  
cj.dotomi.com
emjcd.com
idsync.rlcdn.com
.cj.com
```

These endpoints are required for the CJ Universal Tag to retrieve customer location data for regulatory compliance.

## Best Practices

### Performance Optimization

* Keep your Magento installation updated to the latest version
* Regularly clear cache after configuration changes
* Monitor server resources during peak traffic periods

### Security Considerations

* Maintain secure file permissions on the extension directory
* Regularly update the plugin when new versions are available
* Follow Magento security best practices

### Maintenance

* Test tracking functionality after Magento updates
* Verify configuration settings remain intact after system changes
* Keep communication with your CJ Client Integration Engineer for optimization opportunities