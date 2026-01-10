---
title: Welcome to CJ Developer Portal
deprecated: false
hidden: false
icon: fad fa-hand-wave
metadata:
  robots: index
---
Modern affiliate marketing requires a robust strategy to navigate the evolution of browser privacy settings, the deprecation of third-party cookies, and the prevalence of ad blockers. To ensure the highest level of measurement integrity, CJ recommends a **Concurrent Tracking** approach. 

Concurrent tracking runs a browser-side solution (Universal Tag) and a server-side solution in parallel. This hybrid model ensures full scalability for commissioning while maintaining deep consumer insights—all without risking duplicate reporting or commissioning impact.

## 🚀 I want to set up new tracking

To achieve "the best of both worlds"—measurement integrity and deep insights—most developers will implement the Universal Tag alongside one of our three server-side methods.

### 1. Implement the Browser-Side Foundation

* **Universal Tag:** Our primary client-side solution. It is essential for capturing industry-leading insights into customer behavior and channel impact.

### 2. Choose Your Server-Side Method

Select the backend integration that best fits your technical stack to ensure 100% commissioning scalability:

* **Advertiser Tracking API (GraphQL):** Best for modern web applications requiring real-time, programmatic event submission.
* **Server to Server (S2S) Post Back:** Ideal for developers who prefer traditional server-side triggers to communicate action events.
* **New Orders Data File Import:** Best for high-volume, batch-processing of order data via secure file transfer.

***

## 🛠️ I want to use a Third-Party Connector

If your organization already leverages a Customer Data Platform (CDP) or a Server-Side Tag Manager, you can integrate with CJ using our certified connectors:

* **Tealium EventStream**
* **Server-Side Google Tag Manager** (via connectors like **Stape.io** or **Addingwell**)

***

## 📊 I want to enable Advanced Solutions

Our tracking infrastructure is purpose-built to support complex commissioning logic. All integration methods listed above support:

* **Clickless Tracking:** Track conversions that occur without a traditional click.
* **Situational Commissioning:** Create dynamic commissioning rules based on specific order attributes.
* **Item-Based Commissioning:** Reward partners based on the specific products or categories within a single order.

***

## ✅ Integration Checklist

Follow these steps to ensure a successful, high-fidelity integration with CJ.

* [ ] **Audit Data Sharing:** Determine how your organization currently shares first-party data with third parties to identify the easiest integration path.
* [ ] **Select Your Method:** Choose between GraphQL, S2S Post Back, or File Import based on your backend capabilities.
* [ ] **Deploy Universal Tag:** Ensure the CJ Universal Tag is firing correctly across all relevant browser-side events.
* [ ] **Map Action Events:** Align your internal event triggers (e.g., `order_complete`) with CJ's required data fields.
* [ ] **Verify Concurrency:** Ensure both browser and server signals are sending the same unique transaction ID to allow for automated de-duplication.
* [ ] **Test Commissioning:** Use CJ's testing environment to verify that Clickless or Item-Based rules are triggering as expected.
* [ ] **Go Live:** Coordinate with your CJ Account Team to move your integration into production.

***

### Need Help?

* **Documentation:** Explore our deep-dive guides for [GraphQL API](#) or [S2S Post Back](#).
* **Direct Support:** Reach out to your dedicated CJ team or submit a case via the [CJ Support Center](https://support.cj.com).
