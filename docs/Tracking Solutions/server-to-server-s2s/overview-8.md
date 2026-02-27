---
title: Overview
excerpt: >-
  Server-to-Server (S2S) tracking provides a reliable solution for capturing
  affiliate conversions when browser-based tracking fails due to privacy
  restrictions, ad blockers, or cookie limitations. This guide helps backend
  developers implement S2S tracking either as a standalone solution or alongside
  existing browser-based tracking. 
deprecated: false
hidden: true
metadata:
  robots: index
---
## Why Implement S2S Tracking?

Modern browsers increasingly restrict third-party cookies and client-side scripts through features like Intelligent Tracking Prevention (ITP). S2S tracking bypasses these limitations by communicating directly between servers, ensuring accurate conversion attribution and commission tracking.

### Prerequisites

* [ ] Obtain CJ Enterprise ID (CID) from your account manager

* [ ] Identify Action IDs (TYPE) for each conversion type

* [ ] Plan CJEVENT storage strategy (Reverse Proxy, HTTP cookie, Database inject)

* [ ] Determine concurrent vs standalone implementation

<br />

<IntegrationSteps title="S2S Postback Integration">
  <Step title="Server-Side Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration." />

  <Step title="Construct Postback URL" description="Build out postback URL with CJ-provided static values CID and TYPE along with mapping other dynamic parameters to your data layer." />

  <Step title="Automate Postback fires" description="Ensure CJ referred transactions will fire this postback request automatically." />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that the postback is firing correctly and dynamic values are accurate." badge="Final Step" badgeColor="#60a5fa" />
</IntegrationSteps>
