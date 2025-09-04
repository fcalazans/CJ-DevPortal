---
title: Universal Tag - Site Page Tag Validation
deprecated: false
hidden: false
metadata:
  robots: index
---
# Validating CJ Universal Tag Site Page Implementation

## Overview

After implementing the CJ Universal Tag on your site, you need to validate that tracking persists correctly across all site pages beyond the initial landing page. This guide walks you through the essential validation steps using browser developer tools to ensure your site page tracking is functioning properly.

## What You'll Learn

By the end of this guide, you'll understand:

* How the Universal Tag fires `tag.js` network requests to send page data to CJ's tracking servers
* How to verify that `tag.js` requests properly set and update `cjevent_dc` and `cjevent_sc` cookies
* How to use browser developer tools to inspect network requests, payloads, and cookie persistence

## Prerequisites

Before starting this validation:

* ✅ CJ Universal Tag must already be implemented on your site
* ✅ You need a test link from your Client Integration Engineer (CIE) or obtain a test link from the platform by navigating to Campaigns > Links and then clicking on a text or banner link to reveal the Click Test URL.

## Step-by-Step Validation Process

### Step 1: Navigate to Your Landing Page

1. **Open a new Incognito/Private browsing session** to ensure clean testing conditions

2. **Open Developer Tools** in your browser:
   * **Chrome/Edge**: `F12` or `Ctrl+Shift+I` (Windows/Linux) / `Cmd+Option+I` (Mac)
   * **Firefox**: `F12` or `Ctrl+Shift+I` (Windows/Linux) / `Cmd+Option+I` (Mac)
   * **Safari**: `Cmd+Option+I` (Mac) - _Developer menu must be enabled_

3. **Click on the Network tab in Developer Tools** and enter your assigned **Tag ID** in the filter box.
   * **Check "Preserve log"** to maintain the request history during page navigation
   * **Clear the current log** to start fresh (optional)

4. **Copy and paste the test link into the URL and navigate**
   ```
   Example: https://yoursite.com/?cjevent=test123
   ```

### Step 2: Validate Network Requests

#### Validate Consent Management (If Applicable)

If your site requires consent management, test both pre-consent and post-consent scenarios:

##### Pre-Consent Testing

1. **Load your page** but **don't interact with any consent banner**
2. **Monitor the Network tab** to see if any Universal Tag requests fire automatically
3. **Document the behavior** - some implementations may fire immediately, others wait for consent

##### Post-Consent Testing

1. **Interact with the consent banner** to provide consent (full or categorical)
2. **Observe new network requests** triggered after consent
3. **Measure timing** between consent and Universal Tag firing

#### Analyze Request Timing

Understanding when your Universal Tag fires helps optimize performance:

1. **Click on each network request** of interest (`tag.js`, `pageinfo`, `seteventid.png`)
2. **Navigate to the Timing tab** in the request details
3. **Note the "Started at" time** for each request
4. **Calculate delays** between page load and tag firing

**Performance Indicators**:

* Tag should fire within 1-2 seconds of page load (or consent)
* Multiple requests should fire in logical sequence
* No excessive delays or timeouts

#### Check tag.js Request

4. **Verify the following**:
   * ✅ `tag.js` call returns a **200 status code**
   * ✅ Request URL matches your expected tracking domain
     * [https://www.mczbf.com/tags/YOURTAGID/tag.js](https://www.mczbf.com/tags/YOURTAGID/tag.js) if using HTTP Response cookie
     * [https://www.yourdomain.com/proxydirectory/tags/YOURTAGID/tag.js](https://www.yourdomain.com/proxydirectory/tags/YOURTAGID/tag.js) if using Reverse Proxy
   * ✅ Request fires on every page navigation

> **⚠️ Important**: If you don't see the tag.js request, review and modify the triggers used for the tag.js script

#### Check pageInfo Request

1. In the Network tab filter, type: `pageInfo`

2. **Verify the following**:
   * ✅ `pageInfo` call returns a **200 status code**
   * ✅ `pageInfo` call contains a payload
   * ✅ Payload includes at minimum your **Enterprise ID**

3. **Click on the pageInfo request** to inspect the payload:
   ```json
   {
     "enterpriseId": "your-enterprise-id",
     "pageType": "product",
     // Additional page data...
   }
   ```

### Step 4: Validate Cookie Persistence

#### Check Required Cookies

1. In Developer Tools, click the **Application** tab (Chrome) or **Storage** tab (Firefox)
2. Under **Cookies**, select your site domain
3. **Verify these cookies are present and contain values**:

| Cookie Name  | Purpose                                      | Required                  |
| ------------ | -------------------------------------------- | ------------------------- |
| `cje`        | Stores cjevent click ID for attribution      | ✅ Yes                     |
| `cjevent_dc` | Stores cjevent click ID for attribution      | ✅ Yes                     |
| `cjevent_sc` | Stores cjevent click ID (Reverse Proxy only) | ⚠️ If using Reverse Proxy |

> **⚠️ Important**: The `cjevent_sc` cookie is only required for Reverse Proxy integrations. If you're not using Reverse Proxy, you won't see this cookie.

#### Test Cookie Updates

1. **Click the test link again**:
   ```
   https://yoursite.com/current-page?cjdata=MXxZfDB8WXww&cjevent=newtest456
   ```
2. **Check the Application/Storage tab** again
3. **Verify** that `cje`, `cjevent_dc`, and `cjevent_sc` (if applicable) cookies have **updated with the new cjevent value**

### Step 5: Navigate to Internal Site Pages

From your landing page, **click on any product page, category page, or other internal site page** to test tracking persistence.

* ✅ `tag.js` call returns a **200 status code**
* ✅ `pageinfo` call returns a **200 status code**
* ✅ cookies cjevent_dc, cje, and cjevent_s all persist

## Troubleshooting Common Issues

### ❌ tag.js Returns 404 or Fails to Load

* **Check**: Verify the Universal Tag script is properly implemented
* **Check**: Ensure your tracking domain is correct
* **Solution**: Review your tag implementation code

### ❌ pageInfo Request Missing or Empty

* **Check**: Verify your page data configuration
* **Check**: Ensure Enterprise ID is properly set
* **Solution**: Review your pageInfo data mapping

### ❌ Cookies Not Persisting Across Pages

* **Check**: Verify cookie domain settings
* **Check**: Ensure tracking code fires on all pages
* **Solution**: Review your Universal Tag placement across site templates

### ❌ Cookies Not Updating with New cjevent

* **Check**: Verify the new cjevent parameter is in the URL
* **Check**: Ensure the tracking code is processing URL parameters
* **Solution**: Review your cjevent capture logic

## Browser-Specific Notes

### Chrome/Edge

* Use the **Network** tab's **Preserve log** option to maintain requests across page navigations
* **Application** tab shows cookies under the domain tree

### Firefox

* Use the **Network** tab's **Persist logs** option
* **Storage** tab contains cookie information

### Safari

* Enable **Develop** menu in Safari preferences
* Use **Web Inspector** > **Network** and **Storage** tabs

## Success Criteria Checklist

Your site page validation is complete when you can confirm:

* [ ] `tag.js` request fires with 200 status on all site pages
* [ ] `pageInfo` request fires with 200 status and valid payload
* [ ] Required cookies (`cje`, `cjevent_dc`, `cjConsent`, `cjUser`) persist across page navigation
* [ ] Cookies update correctly when new cjevent parameters are present
* [ ] All network requests complete successfully without errors

## Next Steps

Once site page validation is complete, proceed to:

1. **[Confirmation Page Validation](link-to-confirmation-page-validation)** - Validate conversion tracking
2. **[Testing Conversions](link-to-conversion-testing)** - End-to-end conversion testing
3. **[Go Live Checklist](link-to-go-live-checklist)** - Final pre-launch validation

## Need Help?

If you encounter issues during validation:

* Contact your **Client Integration Engineer (CIE)** for account-specific guidance
* Review the **[Universal Tag Implementation Guide](link-to-implementation-guide)**
* Check our **[FAQ section](link-to-faq)** for common questions

***

_Last updated: [Current Date] | For technical support, contact your CIE_
