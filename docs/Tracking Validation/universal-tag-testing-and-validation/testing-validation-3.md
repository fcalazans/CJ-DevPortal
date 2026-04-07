---
title: Testing & Validation
deprecated: false
hidden: true
icon: far fa-rocket
metadata:
  robots: index
---
This guide walks you through validating that the CJ Universal Tag is firing correctly on your site using browser developer tools.

***

<PreflightNote
  items={[
    "The Universal Tag (Site Page Tag and Conversion Tag) must be implemented on your site before testing.",
    "You will need a browser with developer tools (Chrome, Firefox, Safari, or Edge).",
    "Have your CJ Enterprise ID on hand to verify it appears in network payloads.",
    "Disable any ad blockers that may suppress requests to mczbf.com."
  ]}
/>

***

## Get a Test Link

Before you begin testing, you'll need a CJ test link. Clicking the test link appends a unique `cjevent` parameter to your URL — this simulates an affiliate click and is required to validate the full tracking flow.

<GetTestLink />

***

## Validation Steps

Open your browser's developer tools before navigating to your site:

* **macOS**: Option + ⌘ + J
* **Windows / Linux**: Shift + Ctrl + J

Click on the **Network** tab, then click your test link to load your site.

### Step 1: Verify tag.js

The `tag.js` call loads the CJ tracking script on the page. It fires on every page load.

1. Type `tag.js` into the Network tab's search filter
2. Confirm the following:
   * **Status Code**: `200`
   * **Request URL**: matches `https://www.mczbf.com/tags/{tagId}/tag.js`

<Callout icon="🚧" theme="warn">
  The request URL will be different if you are utilizing the <Anchor label="reverse proxy" target="_blank" href="https://docs.cj.com/docs/reverse-proxy">reverse proxy</Anchor> solution.
</Callout>

<Image align="center" width="90% " src="https://files.readme.io/96be77369ef777eed2e6717897d682eb6d16cc8e95c287b03e4464374493c04a-Screenshot_2026-04-07_at_5.33.45_AM.png" />

### Step 2: Verify pageInfo

The `pageInfo` call sends page visit data to CJ. It carries the payload from your `cj.sitePage` object.

1. Clear the filter and type `pageInfo`
2. Confirm the following:
   * **Status Code**: `200`
   * **Payload**: response contains data
   * **Enterprise ID**: appears in the payload

**Expected payload:**

```json
{
  "sitePage": {
    "pageType": "homepage",
    "enterpriseId": "1567039"
  }
}
```

### Step 3: Verify seteventid

The `seteventid` call stores the `cjevent` cookie from the affiliate click.

1. Clear the filter and type `seteventid`
2. Confirm the following:
   * **Status Code**: `200`
   * This call only fires when a `cjevent` value is present in the URL

### Step 4: Verify the Conversion Tag

Navigate to an order confirmation or thank-you page while your test session is active.

1. Clear the filter and type `mczbf`
2. Confirm the following:
   * A second `pageInfo` call fires for the confirmation page
   * **pageType**: `conversionConfirmation`
   * **orderId**, **amount**, and **cjeventOrder** are present in the payload

**Expected payload:**

```json
{
  "order": {
    "enterpriseId": "1567039",
    "actionTrackerId": "494152",
    "orderId": "ORD-2024-001234",
    "pageType": "conversionConfirmation",
    "amount": "89.97",
    "currency": "USD",
    "cjeventOrder": "7166ddf3b35b11eb834200a10a1eb972"
  }
}
```

***
