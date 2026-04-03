---
title: ' Singular S2S In-App Event Tracking for CJ'
deprecated: false
hidden: true
metadata:
  robots: index
---
Set up server-to-server postback tracking for CJ through Singular to track in-app events including app downloads, sign-ups, logins, and purchases.

<br />

<PreflightNote
  items={[
"You must have an active Singular account with admin access before starting.",
"Your app must already be integrated with the Singular SDK.",
"You will need your CJ advertiser account credentials to configure postback endpoints.",
]}
/>

***

## Supported Events

| Event                     | Description            |
| ------------------------- | ---------------------- |
| App Downloads             | New app installations  |
| Membership Sign-ups       | New user registrations |
| Membership Authentication | Existing user logins   |
| Purchase Events           | In-app transactions    |

> **Note:** Only simple sale or lead actions are supported. Custom event parameters and complex event structures are not available in this template.

***

## Setup

### 1. Configure Partner Settings

1. Log into Singular and go to **Settings > Partner Configuration**
2. Search for and select **CJ Affiliate**
3. Click **Configure Postbacks**

### 2. Create S2S Postback Templates

1. Click **Add New Postback** and select the event type
2. Configure the postback URL using CJ's endpoint and required parameters:

```
https://www.emjcd.com/u?CID=[YOUR_CID]&TYPE=[EVENT_TYPE]&OID={transaction_id}&AMOUNT={revenue}&CURRENCY={currency_code}
```

| Singular Macro     | Maps To                                |
| ------------------ | -------------------------------------- |
| `{transaction_id}` | Unique transaction identifier          |
| `{revenue}`        | Transaction amount                     |
| `{currency_code}`  | Three-letter currency code (e.g., USD) |

See [Singular's Postback Macros documentation](https://support.singular.net/hc/en-us/articles/115004063323) for the full parameter list.

### 3. Configure Tracking Links

Singular tracking links handle iOS, Android, and web from a single URL.

| Traffic Type           | Behavior                               |
| ---------------------- | -------------------------------------- |
| Mobile (no app)        | Redirected to App Store or Google Play |
| Mobile (app installed) | Deep linked into app                   |
| Desktop                | Redirected to web fallback URL         |

To create a link: go to **Links > Create New Link**, enter your app details, set a web fallback URL for desktop traffic, and save.

> **Important:** Singular tracking links are designed for mobile. Desktop deep linking is not supported — always configure a fallback URL.

***

## Testing

1. Install the app on a test device and complete a tracked action
2. Check **Dashboard > Events** in Singular within 5–10 minutes
3. Confirm postback status is `200`
4. Verify the event appears in CJ reporting within 24 hours

**Checklist:**

* [ ] Events fire in Singular's Event Dashboard
* [ ] Transaction IDs match between Singular and CJ
* [ ] Revenue values and currency are accurate
* [ ] Postbacks appear in CJ reporting

***

## Troubleshooting

| Issue                         | Likely Cause                | Fix                                                  |
| ----------------------------- | --------------------------- | ---------------------------------------------------- |
| Events not in Singular        | SDK not initialized         | Verify SDK integration and API key                   |
| Postback 400/500 errors       | Incorrect parameter mapping | Review postback URL and parameter syntax             |
| Events in Singular but not CJ | Misconfigured template      | Check CJ endpoint URL and required params            |
| Inaccurate revenue            | Currency mismatch           | Confirm `currency_code` matches transaction currency |
| Desktop not redirecting       | No fallback URL             | Set web fallback URL in Singular link settings       |

For additional help, contact Singular Support at [support@singular.net](mailto:support@singular.net) or reach out through your CJ account manager.
