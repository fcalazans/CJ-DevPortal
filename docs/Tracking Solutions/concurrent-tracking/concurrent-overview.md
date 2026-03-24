---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

# Concurrent Tracking Overview

## What is Concurrent Tracking?

With the ongoing evolution of default browser privacy settings, deprecation of third-party cookies, and ongoing use of ad blockers, the ability to measure a marketing channel's true impact for a brand is at risk. To solve for this, brands should adopt concurrent tracking with CJ to ensure the best measurement and insights from the channel.

With concurrent tracking, brands adopt CJ tracking solutions that both (1) run on the browser and (2) from the brand's back end in parallel for the same action event. Tracking the same event concurrently helps offset the risks of tracking loss without risk to duplicating an action's impact on commissioning or reporting in CJ's platform.

<SectionWhite anchor="why-concurrent-tracking">
  CJ continues to invest in our browser-based Universal Tag to bring industry leading insights into both customer and channel impact. While our server-side tracking options do not support those insights, they still provide full scalability when it comes to commissioning. Brands can have the best of both worlds — insights & channel measurement integrity — after implementing a concurrent tracking method alongside the Universal Tag implementation.
</SectionWhite>

***

## Concurrent Tracking Methods

CJ offers three methods for submitting referred action events concurrently with the Universal Tag. Each method offers the same suite of solutions including Clickless Tracking, Situational Commissioning, and Item-Based Commissioning.

<SectionWhite>
<FeatureGrid>
  <TrackingMethod icon="🔗" title="Advertiser Tracking API (GraphQL)" description="Submit referred action events server-side via CJ's GraphQL API in real time." />

  <TrackingMethod icon="📂" title="New Orders Data File Import" description="Batch import order data directly into CJ's platform on a scheduled basis." />

  <TrackingMethod icon="🔁" title="Server to Server Post Back" description="Send action event data from your server directly to CJ's servers in real time." />
  </FeatureGrid>
</SectionWhite>


Each concurrent tracking method has unique opportunities and challenges for each brand. CJ strives to ensure a brand's integration with our tracking solutions is purpose driven, seamless, and impactful. When considering which option to pursue, determine how your organization shares relevant first-party data with third parties today and which of the three methods differ in their level of effort.

<Callout icon="💡" theme="default">
  **Third-Party Integrations:** Some third parties — such as Tealium EventStream and server-side Google Tag Manager connectors via Stape.io and Addingwell — can offer brands server-side tracking solutions that address tracking risks.
</Callout>

***

## Next Steps

Leverage CJ's example documentation to explore the options within your org. Our teams are ready and able to address questions that arise and help build a path forward. For questions, reach out to your CJ team or submit a case via the CJ Support Center.

***

## Integration at a Glance

<IntegrationSteps title="Integration at a Glance">
  <Step number="01" title="Explore Your Options" description="Review CJ's example documentation for all three concurrent tracking methods: Advertiser Tracking API (GraphQL), New Orders Data File Import, and Server to Server Post Back." badge="Required" />

  <Step number="02" title="Assess Your Data Sharing" description="Determine how your organization currently shares relevant first-party data with third parties to identify the best-fit concurrent tracking method." badge="Required" />

  <Step number="03" title="Evaluate Level of Effort" description="Compare the three methods based on your team's technical resources and existing infrastructure to choose the right approach." badge="Required" />

  <Step number="04" title="Engage Your CJ Team" description="Reach out to your CJ team or submit a case via the CJ Support Center to get support and build a path forward." badge="Required" />
</IntegrationSteps>
