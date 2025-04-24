---
title: Universal Tag
deprecated: false
hidden: false
metadata:
  robots: index
---
The **CJ Universal Tag** streamlines tracking customer journeys and conversions, enabling seamless measurement of affiliate traffic, data capture, and compliance with privacy regulations.

This guide covers integration steps like site tagging, conversion tracking and concurrent tracking for accurate and scalable insights.

## How does it work?

* **Full-Funnel Tracking**: The Universal Tag consists of a **Site Page Tag** for tracking user activity across all pages and a **Conversion Tag** for capturing completed transactions on confirmation pages, ensuring comprehensive attribution.

* **Data Layer Integration**: Developers must set up structured data layer objects (`cj.sitePage` and` cj.order`) to pass critical information like page type, user channel, cart details, and order specifics to our servers.

* **Script Deployment**: Both tags require asynchronous JavaScript scripts that load CJ’s tracking library. These scripts must be placed after the data layers within the respective pages for accurate tracking.

> 📘 Note
>
> Both `cj.sitePage` and `cj.order` are required to be setup in order to use the Universal Tag as a tracking solution.

## Steps required

Before implementing the Universal Tag solution, developers should collaborate closely with their integration engineer who will provide essential guidance, including configuration details, validation support, and best practices.

1. Capture CJ’s Click ID (cjevent): Ensure the **cjevent** parameter is captured when a customer lands on your website. Store it in a first-party **[HTTP cookie](/docs/http-response-cookie#/)** for accurate tracking and attribution.

2. Implement the **[Site Page Tag](/docs/site-page-tag#/)**: Add the Site Page Tag to all website pages to track customer journey and pass key data (e.g., page type, cart details) via a structured data layer.

3. Configure the **[Conversion Page Tag](/docs/conversion-page-tag#/)**: Place the Conversion Tag on the confirmation page to capture completed transaction details.

4. Set Up Concurrent tracking (optional): Implement a parallel tracking method, such as **[server-to-server](/docs/server-to-server-\(s2s\)#/)** postbacks or the **[Advertiser Tracking API](/docs/api#/)**, alongside the Universal Tag to ensure accurate attribution and reduce tracking loss due to browser restrictions or ad blockers.

5. **[Test and validate](/docs/validating-tracking-solutions#/)**: Collaborate with your integration engineer to ensure the tags are firing correctly, the cjevent is captured, and the data (e.g., page type, transaction details) is accurate.