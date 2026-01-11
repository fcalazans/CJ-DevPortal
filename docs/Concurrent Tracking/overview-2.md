---
title: Overview
excerpt: >-
  With the evolution of browser privacy settings, the deprecation of third-party
  cookies, and the increasing use of ad blockers, client-side measurement alone
  is no longer sufficient to capture a marketing channel's true impact. To
  ensure high-fidelity measurement and robust insights, CJ recommends adopting
  Concurrent Tracking
deprecated: false
hidden: false
metadata:
  robots: index
---
## What is Concurrent Tracking?

Concurrent tracking allows brands to adopt CJ tracking solutions that run in parallel for the same action event:

* **Client-Side:** Runs directly on the user's browser via the CJ Universal Tag.
* **Server-Side:** Runs from the brand's back end.

Tracking the same event concurrently helps offset the risks of tracking loss without the risk of duplicating an action's impact on commissioning or reporting in the CJ platform.

### The Best of Both Worlds

By implementing a concurrent tracking method alongside the Universal Tag, you gain both measurement integrity and deep channel insights:

* **Universal Tag:** CJ continues to invest in our browser-based tag to bring industry-leading insights into both customer and channel impact.
* **Server-Side Tracking:** While these options do not support the same browser-based insights, they provide full scalability for commissioning.

***

## Integration Options

CJ offers three primary methods for submitting referred action events concurrently with the Universal Tag. Each method offers the same suite of solutions, including **Clickless Tracking**, **Situational Commissioning**, and **Item-Based Commissioning**.

| Method                                                                                              | Implementation Type |
| :-------------------------------------------------------------------------------------------------- | :------------------ |
| [_Advertiser Tracking API_](https://developer-portal-example.readme.io/docs/overview-6)             | GraphQL             |
| [*_New Orders Data File Import_](https://developer-portal-example.readme.io/docs/overview-7)*       | File Import         |
| [*_Server to Server Post Back_](https://developer-portal-example.readme.io/update/docs/overview-8)* | Post Back           |

***

## Implementation Strategy

When considering which option to pursue, determine how your organization shares relevant first-party data with third parties today and evaluate the level of effort required for each method.

### Third-Party Solutions

Some third parties can offer brands server-side tracking solutions that address tracking risks, including:

* **Tealium EventStream**
* **Server-side Google Tag Manager** (via connectors such as **Stape.io** and **Addingwell**)

***

## Next Steps

* **Review Documentation:** Leverage CJ's example documentation to explore the options within your organization.
* **Consultation:** Our teams are ready to address questions and help build a path forward.
* **Support:** Reach out to your CJ team or submit a case via the **CJ Support Center**.
