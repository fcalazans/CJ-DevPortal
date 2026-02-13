---
title: Troubleshooting & FAQ
deprecated: false
hidden: false
icon: far fa-seal-exclamation
metadata:
  title: Validating the CJ Conversion Tag | CJ Universal Tag
  description: >-
    Learn how to validate your CJ conversion tag implementation using browser
    Developer Tools. Step-by-step guide to checking network calls and order data
    on your confirmation page.
  keywords:
    - CJ conversion tag validation
    - emjcd call
    - browser developer tools
    - conversion tracking verification
    - CJ Universal Tag testing
    - order object validation
    - tag.js validation
  robots: index
---
# Validating the CJ Conversion Tag

## Overview

This guide helps you verify that the CJ Universal Tag conversion tracking is working correctly on your confirmation page. You'll use browser Developer Tools to check network calls and validate order data.

## Prerequisites

* CJ Universal Tag installed on your site
* Access to complete a test transaction
* Basic familiarity with browser Developer Tools

## Validation Process

### Step 1: Prepare for Testing

1. Navigate to your site and begin the checkout process
2. **Before submitting payment**, open your browser's Developer Tools:
   * **Chrome/Edge**: Press `F12` or `Ctrl+Shift+I` (Windows) or `Cmd+Option+I` (Mac)
   * **Firefox**: Press `F12` or `Ctrl+Shift+I` (Windows) or `Cmd+Option+I` (Mac)
   * **Safari**: Enable Developer menu in Preferences, then press `Cmd+Option+I`

### Step 2: Verify Initial Tag Loading

In the Developer Tools **Network tab**:

1. Ensure the Network tab is recording (red circle icon should be active)
2. Look for these requests and confirm both return a **200 status code**:
   * `tag.js`
   * `pageInfo` (should include a payload in the response)

> **Visual aid suggestion**: Screenshot showing Network tab with tag.js and pageInfo requests highlighted, displaying 200 status codes.

### Step 3: Complete the Transaction

Submit your test payment to reach the confirmation page.

### Step 4: Check the Conversion Tracking Call

In the **Network tab** of Developer Tools:

1. Type `emjcd` into the filter field at the top of the Network tab
2. Verify that an `emjcd` call appears in the filtered results
3. Confirm the `emjcd` call returns a **200 status code**

A 200 status code indicates the conversion data was successfully sent to CJ's servers.

> **Visual aid suggestion**: Screenshot showing the Network tab with "emjcd" filter applied and the successful network call with 200 status.

### Step 5: Validate Order Data in the Console

Switch to the **Console tab** in Developer Tools:

1. Type the following command and press Enter:
   ```javascript
   window.cj.order
   ```
2. Examine the order object that appears
3. Verify the object contains your expected order details, including:
   * Order ID
   * Order total
   * Item details (if applicable)
   * Discount codes (if applicable)
   * Customer information (if included in your implementation)

> **Visual aid suggestion**: Screenshot showing the Console tab with the window.cj.order command and a sample order object expanded to show its structure.

## Troubleshooting

| Issue                               | Possible Cause               | Solution                                                                           |
| ----------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------- |
| `tag.js` returns non-200 status     | Tag not properly installed   | Verify the Universal Tag code is present in your page source                       |
| `pageInfo` missing or fails         | Incorrect tag configuration  | Check that the pageInfo call is configured correctly in your tag implementation    |
| No `emjcd` call appears             | Conversion tag not firing    | Ensure the conversion-specific code is present on the confirmation page            |
| `emjcd` returns non-200 status      | Server or connectivity issue | Check network connectivity and try again; contact CJ Support if issue persists     |
| `window.cj.order` returns undefined | Order object not populated   | Verify conversion tag implementation and that order data is being passed correctly |
| Incorrect order data                | Incorrect variable mapping   | Recheck variable mapping and ensure no PII is included.                            |

## What Success Looks Like

✅ All network calls (`tag.js`, `pageInfo`, `emjcd`) return **200 status codes**

✅ The `window.cj.order` object populates with complete and accurate order data

✅ Order details match the transaction you just completed

## Next Steps

* If validation fails, review the [CJ Universal Tag Implementation Guide](#) for proper setup instructions
* For persistent issues, contact CJ Technical Support with screenshots of your Developer Tools findings