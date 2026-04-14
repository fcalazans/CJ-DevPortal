---
title: Testing & Validation
deprecated: false
hidden: true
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
    "Disable any ad blockers that may suppress requests."
  ]}
/>

***

## Testing Scenarios

<TestingScenarios />

> The scenarios on this page represent commonly tested situations for each vertical. They are not exhaustive —your account may have additional action trackers, custom parameters, or program-specific requirements that require further testing. Contact your CJ Integration Engineer for a complete list of scenarios specific to your account setup. 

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

<Image align="center" border={true} width="90% " src="https://files.readme.io/96be77369ef777eed2e6717897d682eb6d16cc8e95c287b03e4464374493c04a-Screenshot_2026-04-07_at_5.33.45_AM.png" className="border" />

<Callout icon="🚧" theme="warn">
  The request URL will be different if you are utilizing the <Anchor label="reverse proxy" target="_blank" href="https://docs.cj.com/docs/reverse-proxy">reverse proxy</Anchor> solution.
</Callout>

### Step 2: Verify pageInfo

The `pageInfo` call sends page visit data to CJ. It carries the payload from your `cj.sitePage` object.

1. Clear the filter and type `pageInfo`
2. Confirm the following:
   * **Status Code**: `200`
   * **Payload**: response contains data
   * **Enterprise ID**: appears in the payload

<Image align="center" border={true} width="90% " src="https://files.readme.io/2319d092eb5c36f54ff052a9e90c92965e5d09a5d631d3cf4ba5bee88e112b22-Screenshot_2026-04-07_at_5.55.45_AM.png" className="border" />

### Step 3: Verify seteventid

The `seteventid` call stores the `cjevent` cookie from the affiliate click.

1. Clear the filter and type `seteventid`
2. Confirm the following:
   * **Status Code**: `200`
   * This call only fires when a `cjevent` value is present in the URL

<Image align="center" border={true} width="90% " src="https://files.readme.io/9685333e53ba3b7e6afa93ec457d6dc3954a5740fd23cbacb594ad9e475c38be-Screenshot_2026-04-07_at_6.04.49_AM.png" className="border" />

### Step 4: Verify the Conversion Tag

Navigate to an order confirmation or thank-you page while your test session is active.

1. Clear the filter and type `emjcd`
2. Confirm the following:
   * **cid**: Your account's Enterprise ID
   * **type**: Your account's Action Tracker ID
   * **oid**: Unique ID
   * **amount**: Subtotal of order
   * **cjeventOrder**: CJ's click-id, present in **cje** cookie
   * If returning Item-Level details, **item**, **quantity**, **amt** are present
   * Confirm additional <Anchor label="**vertical parameters**" target="_blank" href="https://docs.cj.com/docs/additional-vertical-parameters">**vertical parameters**</Anchor> are returning, if required

<Image align="center" border={true} width="90% " src="https://files.readme.io/e4316dd79e33959685a07f83a93a11ed21bc0d19bb6eb2d90c27e4de1e4463d6-Screenshot_2026-04-07_at_6.25.14_AM.png" className="border" />

<NeedHelp />
