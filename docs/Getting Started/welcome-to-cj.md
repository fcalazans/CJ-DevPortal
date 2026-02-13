---
title: Welcome to CJ Developer Portal
deprecated: false
hidden: false
icon: fad fa-hand-wave
metadata:
  robots: index
---
<CodePlayground
  language="javascript"
  defaultCode={`// 🚀 Try the API response!\nconst response = {\n  status: 200,\n  data: {\n    id: "usr_12345",\n    name: "Jane Developer",\n    plan: "enterprise"\n  }\n};\n\nconsole.log("Status:", response.status);\nconsole.log("User:", response.data.name);\nconsole.log("Plan:", response.data.plan);`}
/>

Modern affiliate marketing requires a robust strategy to navigate the evolution of browser privacy settings, the deprecation of third-party cookies, and the prevalence of ad blockers. To ensure the highest level of measurement integrity, CJ recommends a **Concurrent Tracking** approach.

Concurrent tracking runs a browser-side solution (Universal Tag) and a server-side solution in parallel. This hybrid model ensures full scalability for commissioning while maintaining deep consumer insights—all without risking duplicate reporting or commissioning impact.

## I want to set up new tracking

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

## ✅ Integration Checklist

Selecting the optimal method requires an evaluation of how your organization currently shares first-party data and the required level of technical effort for implementation.

### Phase 1: Assessment & Strategy

* [ ] **Data Audit:** Identify current first-party data sharing protocols with third-party partners.
* [ ] **Method Selection:** Evaluate the level of effort between GraphQL, S2S, and File Import based on internal engineering resources.

### Phase 2: Implementation

* [ ] **Universal Tag Deployment:** Implement the browser-based tag to capture granular consumer insights.
* [ ] **Server-Side Configuration:** Configure your selected backend method to run in parallel with the Universal Tag.
* [ ] **Event Mapping:** Align internal event triggers with CJ-required data fields.

### Phase 3: Validation & Launch

* [ ] **Solution Testing:** Verify that both client-side and server-side implementations are working and sending data accurately.
* [ ] **Final Review:** Consult with your CJ account team to review the integration path and address any technical nuances.

***

## Support and Resources

For comprehensive technical specifications or to resolve implementation queries:

* **Documentation:** Review CJ’s technical documentation and example guides.
* **Inquiries:** Contact your dedicated CJ account representative.
* **Support Center:** Submit a technical inquiry via the CJ Support Center.
