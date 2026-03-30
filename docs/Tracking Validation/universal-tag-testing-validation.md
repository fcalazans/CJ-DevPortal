---
title: Universal Tag - Testing & Validation
excerpt: >-
  1. How to confirm Site Page tag 2. How to confirm Conversion Tag 3. How to
  place test order 4. Checking cookies. 
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  title: >-
    How to Validate CJ Universal Tag: Verify tag.js, pageInfo, and seteventid
    Calls for Affiliate Tracking
  description: >-
    Learn how to validate your CJ Universal Tag implementation using browser
    developer tools. This guide walks marketers and developers through verifying
    tag.js, pageInfo, and seteventid calls to ensure accurate affiliate
    tracking.
  keywords:
    - CJ Universal Tag
    - affiliate tracking validation
    - tag.js verification
    - pageInfo payload
    - seteventid cookie
    - cjevent parameter
    - CJ integration troubleshooting
    - CJ developer tools
  robots: index
---
# Validating the CJ Site Page Tag

This guide walks you through verifying that the CJ Site Page Tag is properly implemented on your site using browser developer tools.

## Prerequisites

* Access to your website with a CJ test link containing a cjevent parameter
* Browser with developer tools (Chrome, Firefox, Safari, or Edge)

## Opening Developer Tools

1. Open a new browser tab
2. Press the keyboard shortcut for your operating system:
   * **macOS**: Option + ⌘ + J
   * **Windows/Linux**: Shift + Ctrl + J

## Validation Steps

### Step 1: Verify tag.js Call

The `tag.js` call loads the CJ tracking script on your page.

1. With developer tools open, click on the **Network** tab
2. Click your test link (with the cjevent parameter in the URL)
3. Type `tag.js` into the Network tab's search filter

   <Image align="center" src="https://files.readme.io/f8b940925288ab0bc732e905a7384d8223e8cda1ed224a5e3679494819122b5c-tag.js.png" />
4. Verify the following:
   * **Status Code**: The call returns a `200` status code
   * **Request URL**: The URL matches the path in your Page Visit Tag Code (typically: `https://www.mczbf.com/tags/{tagId}/tag.js`)

### Step 2: Verify pageInfo Call

The `pageInfo` call sends page visit data to CJ.

1. Clear the Network tab filter and type `pageInfo`
2. Verify the following:
   * **Status Code**: The call returns a `200` status code
   * **Payload Present**: The response contains data
   * **Enterprise ID**: The payload includes at least the Enterprise ID parameter

#### Example pageInfo Payload

You should see calls to the `mczbf.com` domain. The `pageInfo` call should contain payload data similar to:

```json
{
  "sitePage": {
    "pageType": "homepage",
    "enterpriseId": "1567039"
  }
}
```

**Important**: The payload data comes from the `window.cj` object on your page. Ensure this object exists and contains correct data.

### Step 3: Verify seteventid Call

The `seteventid` call stores the cjevent cookie for tracking.

1. Clear the Network tab filter and type `seteventid`
2. Verify:
   * **Status Code**: The call returns a `200` status code

## Firing Pattern

On every page load, you should see 2-3 calls to the `mczbf.com` domain in this order:

1. **tag.js** - First call, loads the tracking script
2. **pageInfo** - Contains payload data from the `window.cj` object
3. **seteventid** (if applicable) - Stores the cjevent cookie

## Troubleshooting

### No tag.js Call

* Verify the Page Visit Tag code is properly installed on your page
* Check that the script tag has the correct Enterprise ID

### pageInfo Returns No Payload

* Ensure the `window.cj` object exists on your page
* Verify the object contains at least the Enterprise ID

### Non-200 Status Codes

* **404**: Check that the Enterprise ID in your tag code is correct
* **Network Error**: Verify there are no ad blockers or security settings blocking the requests

## Testing Without a Test Link

If you don't have a test link, you can manually add a cjevent parameter to your URL:

```
https://yourdomain.com?cjevent=anyvalue
```

Replace "anyvalue" with any test string to simulate a tracked click.

## Need Help?

Contact your CJ Integration Engineer (CIE) for:

* Account-specific Enterprise IDs
* Test links for your account
* Additional troubleshooting support

<GetTestLink />

<CommissionableSubtotal />

<br />