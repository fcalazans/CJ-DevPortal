---
title: Overview
deprecated: false
hidden: false
metadata:
  robots: index
---
The CJ Universal Tag streamlines tracking customer journeys and conversions, enabling seamless measurement of affiliate traffic, data capture, and compliance with privacy regulations. This guide covers integration steps like site tagging, conversion tracking and concurrent tracking for accurate and scalable insights.

## How does it work?

* **Full-Funnel Tracking**: The Universal Tag consists of a **Site Page Tag** for tracking user activity across all pages and a **Conversion Tag** for capturing completed transactions on confirmation pages, ensuring comprehensive attribution.

* **Data Layer Integration**: Developers must set up structured data layer objects (`cj.sitePage` and` cj.order`) to pass critical information like page type, user channel, cart details, and order specifics to our servers.

* **Script Deployment**: Both tags require asynchronous JavaScript scripts that load CJ’s tracking library. These scripts must be placed after the data layers within the respective pages for accurate tracking.

> 📘 Both Site Page & Conversion Tags are required to be implemented in order to use the Universal Tag as a tracking solution.