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

<IntegrationSteps title="S2S Postback Setup">
  <Step title="Generate Postback URL" description="Create your unique S2S postback endpoint in the CJ platform." />

  <Step title="Configure Parameters" description="Map your conversion parameters to CJ's expected format." />

  <Step title="Test & Validate" description="Fire test postbacks and verify they appear in CJ's system." badge="Final Step" badgeColor="#60a5fa" />
</IntegrationSteps>
