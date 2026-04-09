---
title: Overview
deprecated: false
hidden: true
metadata:
  title: Concurrent Tracking Overview | CJ Developer Documentation
  description: >-
    Learn how CJ's Concurrent Tracking uses parallel frontend and server-side
    methods—GraphQL API, Server-to-Server Postback, and Data File Import—to
    accurately measure affiliate channel impact despite cookie deprecation and
    ad blockers.
  keywords:
    - concurrent tracking
    - CJ affiliate tracking
    - server-side tracking
    - GraphQL API tracking
    - server-to-server postback
    - S2S postback
    - Universal Tag
    - affiliate measurement
    - first-party data tracking
    - clickless tracking
    - situational commissioning
    - item-based commissioning
    - third-party cookie deprecation
    - ad blocker tracking loss
    - Tealium EventStream
    - Google Tag Manager server-side
    - Stape.io
    - Addingwell
    - CJ developer portal
    - affiliate marketing technology
  robots: index
next:
  pages:
    - slug: neworders-api-testing-and-validation
      title: New Orders API - Testing & Validation
      type: basic
    - slug: s2s-testing-and-validation
      title: Server-to-Server - Testing & Validation
      type: basic
    - slug: neworders-datafile-testing-and-validation
      title: New Orders Data File - Testing & Validation
      type: basic
---
# What is Concurrent Tracking

With the ongoing evolution of default browser privacy settings, deprecation of third-party cookies, and ongoing use of ad blockers, the ability to measure a marketing channel's true impact for an advertiser is at risk. To solve for this, the adoption of concurrent tracking with CJ will ensure the best measurement and insights from the channel.

Advertisers have the ability to opt for CJ tracking solutions that both run on the frontend and from backend in parallel for the same action event. Tracking the same event mitigates the risks of tracking loss without duplicating an action's impact on commissioning or reporting in CJ's platform.

# Why Use Concurrent Tracking?

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="🛡️" title="Resilient Measurement" description="Running two tracking methods in parallel ensures conversions are captured even when one method fails due to ad blockers, cookie restrictions, or browser limitations." />

    <FeatureWhite icon="📊" title="No Duplicate Commissioning" description="CJ deduplicates concurrent events so the same conversion is never commissioned twice — you get redundancy without inflated payouts." />

    <FeatureWhite icon="🔄" title="Flexible Implementation" description="Choose the server-side method that fits your infrastructure: GraphQL API, Data File Import, or S2S Postback — all work alongside the Universal Tag." />

    <FeatureWhite icon="📈" title="Accurate Insights" description="More complete tracking data means more reliable attribution, better publisher performance data, and stronger ROI reporting." />
  </FeatureGrid>
</SectionWhite>

# Concurrent Tracking Methods

CJ offers three methods for submitting referred action events concurrently with the Universal Tag. Each method offers the same suite of solutions including Clickless Tracking, Situational Commissioning, and Item-Based Commissioning.

<FeatureGrid>
  <TrackingMethod icon="🔗" title="Advertiser Tracking API (GraphQL)" description="Submit referred action events server-side via CJ's GraphQL API in real time." href="https://docs.cj.com/docs/neworders-api-overview" />

  <TrackingMethod icon="📂" title="New Orders Data File Import" description="Batch import order data directly into CJ's platform on a scheduled basis." href="https://docs.cj.com/docs/neworders-datafile-overview" />

  <TrackingMethod icon="🔁" title="Server to Server Post Back" description="Send action event data from your server directly to CJ's servers in real time." href="https://docs.cj.com/docs/s2s-overview" />
</FeatureGrid>

<Callout icon="🟡" theme="default">
  **Third-Party Integrations:** Some third parties, such as <Anchor label="Tealium EventStream" target="_blank" href="https://docs.tealium.com/server-side/getting-started/eventstream-api-hub/introduction/">Tealium EventStream</Anchor> and <Anchor label="server-side Google Tag Manager" target="_blank" href="https://developers.google.com/tag-platform/tag-manager/server-side">server-side Google Tag Manager</Anchor> connectors via <Anchor label="Stape.io" target="_blank" href="https://stape.io/blog/cj-server-to-server-tracking-using-sever-google-tag-manager">Stape.io</Anchor> and <Anchor label="Addingwell" target="_blank" href="https://docs.addingwell.com/en/cj-affiliate/import-cj-affiliate-tag-google-tag-manager">Addingwell</Anchor>, can offer brands server-side tracking solutions that address tracking risks.
</Callout>

# Next Steps

Leverage CJ's example documentation to explore the options within your organization. For questions, reach out to your CJ team or submit a case via the CJ Support Center.

<IntegrationSteps title="Integration at a Glance">
  <Step number="01" title="Explore Your Options" description="Review CJ's example documentation for all three concurrent tracking methods: Advertiser Tracking API (GraphQL), New Orders Data File Import, and Server to Server Post Back." badge="Required" />

  <Step number="02" title="Assess Your Data Sharing" description="Determine how your organization currently shares relevant first-party data with third parties to identify the best-fit concurrent tracking method." badge="Required" />

  <Step number="03" title="Evaluate Level of Effort" description="Compare the three methods based on your team's technical resources and existing infrastructure to choose the right approach." badge="Required" />

  <Step number="04" title="Engage Your CJ Team" description="Reach out to your CJ team or submit a case via the CJ Support Center to get support and build a path forward." badge="Recommended" badgeColor="#fbbf24" />
</IntegrationSteps>
