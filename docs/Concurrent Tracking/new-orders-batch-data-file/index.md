---
title: New Orders Data File
deprecated: false
hidden: true
icon: far fa-file-csv
metadata:
  robots: index
---
# What is the New Orders Data File?

The **New Orders Data File** is a batch-based method for submitting affiliate order data to CJ on a scheduled basis. Upload a CSV file containing your order records and CJ will process and attribute them to the correct publishers.

This is one of three methods in CJ's Data Import System, which also supports <Anchor label="**restatements**" target="_blank" href="https://docs.cj.com/docs/datafile-restatements">**restatements**</Anchor> and <Anchor label="**cancellations**" target="_blank" href="https://docs.cj.com/docs/datafile-cancellations">**cancellations**</Anchor>, and can run alongside other tracking methods like the <Anchor label="**Universal Tag**" target="_blank" href="https://docs.cj.com/docs/universal-tag-overview">**Universal Tag**</Anchor>.

# Why Use the Data File Import?

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="📁" title="Batch Submission" description="Upload thousands of orders at once on a scheduled basis — ideal for advertisers with existing order pipelines or delayed confirmation workflows." />

    <FeatureWhite icon="🔄" title="Concurrent Tracking" description="Use alongside the Universal Tag or GraphQL API for redundant tracking coverage without replacing your existing setup." href="https://docs.cj.com/docs/concurrent-tracking-overview" />

    <FeatureWhite icon="🎯" title="Situational Commissioning" description="Pass item-level SKU, price, and quantity data to enable dynamic, rules-based commission structures across your product catalog." href="https://junction.cj.com/article/situational-commissioning-to-create-data-driven-affiliate-strategies" />

    <FeatureWhite icon="📊" title="Open-Ended Lifecycle" description="Utilized in conjunction with other tracking solutions to close out (Accepted/Declined) pending transactions for the Travel vertical." href="https://docs.cj.com/docs/open-ended-locking-pending-action" />
  </FeatureGrid>
</SectionWhite>

# Integration Steps

<IntegrationSteps title="Getting Started with Data File Import">
  <Step title="HTTP Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a HTTP cookie named 'cje' with a 13-month duration." href="https://docs.cj.com/update/docs/http-cookie" />

  <Step title="Build Your File" description="Structure your file with a header row listing field names and a corresponding data row for each order - use CSV format." href="https://docs.cj.com/docs/neworders-datafile-implementation#building-your-new-orders-file" />

  <Step title="Submit Your File" description="Upload the file to CJ via the Data Import System. You will receive an email confirmation upon receipt." href="/docs/data-imports/new-orders-data" href="https://docs.cj.com/docs/neworders-datafile-implementation#how-to-upload" />

  <Step title="Monitor Processing Results" description="Review the processing result email for Success, Partial Failure, or Failure status. Investigate any failed records using the details provided." href="https://docs.cj.com/update/docs/neworders-datafile-validation" />
</IntegrationSteps>

# Concurrent Tracking Methods

<SectionWhite anchor="concurrent">
  The Data File Import can run alongside any of CJ's other tracking methods. Use it to supplement browser-based or server-side tracking, or as a standalone solution for batch order pipelines.

  <FeatureGrid>
    <TrackingMethod icon="🏷️" title="Universal Tag" description="Browser-based JavaScript tag for real-time page visit and conversion tracking. Pairs well with Data File Import for concurrent coverage." href="https://docs.cj.com/docs/universal-tag-overview" />

    <TrackingMethod icon="⚡" title="GraphQL API" description="Submit individual orders programmatically in real time via CJ's Tracking API. Best for low-latency, event-driven architectures." href="https://docs.cj.com/docs/neworders-api-overview" />

    <TrackingMethod icon="🔗" title="S2S Postback" description="Send real-time server-to-server postback requests to CJ upon conversion. No browser dependency required." href="https://docs.cj.com/docs/s2s-overview" />
  </FeatureGrid>
</SectionWhite>