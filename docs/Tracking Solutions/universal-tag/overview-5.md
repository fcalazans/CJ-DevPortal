---
title: Overview
excerpt: >-
  The CJ Universal Tag is a JavaScript-based tracking solution that captures
  customer interactions across your website to enable accurate affiliate
  marketing attribution. This guide provides step-by-step instructions for
  implementing the Universal Tag on your website.
deprecated: false
hidden: false
metadata:
  robots: index
---
## What You'll Accomplish

<Tabs>
  <Tab title="First Tab">
    Welcome to the content that you can only see inside the first Tab.
  </Tab>

  <Tab title="Second Tab">
    Here's content that's only inside the second Tab.
  </Tab>

  <Tab title="Third Tab">
    Here's content that's only inside the third Tab.
  </Tab>
</Tabs>

After completing this integration, you'll have:

✅ CJ tracking script loaded on all website pages

✅ Page visit tracking on non-conversion pages

✅ Conversion tracking on confirmation/thank you pages

✅ Cross-channel journey insights (optional)

***

## Prerequisites

Before starting, ensure you have:

* **Enterprise ID**: Your CJ Account ID - provided by your CJ Client Integration Engineer
* **Action Tracker ID(s)**: Specific to your conversion events - provided by your CJ Client Integration Engineer.
* **Tag ID**: Specific to your conversion events - provided by your CJ Client Integration Engineer
* **GDPR Compliance**: Ability to accept `cjdata` URL parameter
* **Content Security Policy**: Updated to allow CJ domains

## Required Domain Allowlist

If your site uses Content Security Policy, add these domains to your allowlist:

* `mczbf.com`
* `sjwoe.com`
* `cj.dotomi.com`
* `emjcd.com`
* `idsync.rlcdn.com`
* `.cj.com`

## Best Practices

### ✅ Do's

* **Tags should be closer to top** within the opening and closing \<body> tags.
* **Test on all page types** before going live
* **Use consistent parameter formatting** across all pages
* **Validate all dynamic values** are populating correctly

### ❌ Don'ts

* **Never include PII** in userId or orderId fields
* **Don't place conversion tags** on non-conversion pages
* **Avoid special characters** in itemId (use only alphanumeric, dashes, underscores)
* **Don't include tax or shipping** in amount calculations
* **Never hardcode test values** in production

### Testing

<Anchor label="UT Testing" target="_blank" href="https://developer-portal-example.readme.io/docs/ut-1#/">UT Testing</Anchor>
