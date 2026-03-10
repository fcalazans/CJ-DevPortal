---
title: Overview (test)
deprecated: false
hidden: true
metadata:
  robots: index
---
# New Orders Data File

<SectionWhite anchor="what">
  The New Orders Data File is a batch-based method for submitting affiliate order data to CJ on a scheduled basis. Upload a structured ASCII or CSV file containing your order records and CJ will process and attribute them to the correct publishers.

  This is one of three methods in CJ's Data Import System — which also supports order restatements and cancellations — and can run alongside other tracking methods like the Universal Tag or the GraphQL Tracking API.
</SectionWhite>

# Why Use the Data File Import?

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="📁" title="Batch Submission" description="Upload thousands of orders at once on a scheduled basis — ideal for advertisers with existing order pipelines or delayed confirmation workflows." />

    <FeatureWhite icon="🔄" title="Concurrent Tracking" description="Use alongside the Universal Tag or GraphQL API for redundant tracking coverage without replacing your existing setup." />

    <FeatureWhite icon="🎯" title="Situational Commissioning" description="Pass item-level SKU, price, and quantity data to enable dynamic, rules-based commission structures across your product catalog." />

    <FeatureWhite icon="📊" title="Open-Ended Lifecycle" description="Utilized in conjunction with other tracking solutions to close out (Accepted/Declined) pending transactions for the Travel vertical." />
  </FeatureGrid>
</SectionWhite>

# Integration Steps

<IntegrationSteps title="Getting Started with Data File Import">
  <Step title="Get Your IDs from CJ" description="Obtain your Company ID (companyId), Subscription ID (subscriptionId), and Action Tracker ID (actionTrackerId) from your CJ team before building your file." href="/docs/data-imports/overview" />

  <Step title="Build Your File" description="Structure your file with a header row listing field names and a corresponding data row for each order. Use ASCII or CSV format." href="/docs/data-imports/new-orders-data" />

  <Step title="Include Attribution Data" description="Pass the cjEvent value from the cje cookie as the primary attribution signal. Optionally include adId and promotionalPropertyId as fallback." href="/docs/data-imports/new-orders-data" />

  <Step title="Submit Your File" description="Upload the file to CJ via the Data Import System. You will receive an email confirmation upon receipt." href="/docs/data-imports/new-orders-data" />

  <Step title="Monitor Processing Results" description="Review the processing result email for Success, Partial Failure, or Failure status. Investigate any failed records using the details provided." href="/docs/data-imports/new-orders-data" />

  <Step title="Add Restatements & Cancellations" description="Implement the restatements and cancellations data files to manage the full order lifecycle." badge="Recommended" badgeColor="#fbbf24" href="/docs/data-imports/order-restatements-data" />
</IntegrationSteps>

# Transaction Lifecycle

<SectionWhite anchor="lifecycle">
  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
    <TrackingMethod icon="🆕" title="New Orders" description="Submit orders that have not yet been sent to CJ. A unique order is defined by the combination of Order ID + Action ID + Enterprise ID." />

    <TrackingMethod icon="✏️" title="Restatements" description="Send the full current state of an existing order to overwrite its record. Used to correct or update attributes before an order locks." />

    <TrackingMethod icon="❌" title="Cancellations" description="Cancel a commissionable order to prevent a commission from being paid. Equivalent to a full correction in CJ's legacy batch corrections process." />
  </div>
</SectionWhite>

# Concurrent Tracking Methods

<SectionWhite anchor="concurrent">
  The Data File Import can run alongside any of CJ's other tracking methods. Use it to supplement browser-based or server-side tracking, or as a standalone solution for batch order pipelines.

  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
    <TrackingMethod icon="🏷️" title="Universal Tag" description="Browser-based JavaScript tag for real-time page visit and conversion tracking. Pairs well with Data File Import for concurrent coverage." />

    <TrackingMethod icon="⚡" title="GraphQL API" description="Submit individual orders programmatically in real time via CJ's Tracking API. Best for low-latency, event-driven architectures." />

    <TrackingMethod icon="🔗" title="S2S Postback" description="Send real-time server-to-server postback requests to CJ upon conversion. No browser dependency required." />
  </div>
</SectionWhite>

# File Processing & Notifications

<SectionWhite anchor="notifications">
  After submitting a New Orders file, CJ sends two email notifications:

  **CJ Import Receipt Confirmation** — confirms CJ received your file and has queued it for processing.

  **CJ New Orders File Processed** — sent after processing completes and includes aggregated results. The subject line reflects one of three statuses:

  <AdvancedTable
    data={[
      { "Status": "Success", "Meaning": "All records in the file processed without errors." },
      { "Status": "Partial Failure", "Meaning": "A mix of successful and failed records. Review the email body or attached file for details on which records failed." },
      { "Status": "Failure", "Meaning": "All records failed to process. Review the email body or attached file to identify and correct the issues before resubmitting." },
    ]}
  />

  For Partial Failure or Failure results, details are provided either in the body of the notification email or in an attached report file.
</SectionWhite>

# Submission Rules

<SectionWhite anchor="rules">
  Before building your file, note the following constraints:

  * A unique order is defined by the combination of **Order ID + Action ID + Enterprise ID**. Duplicate combinations are rejected.
  * Duplicate transactions **within the same file** result in only one record being processed.
  * New orders cannot include an **eventTime in the future**.
  * New orders cannot contain more than **100 line items**.
  * Each header field must have a corresponding value in every data row. Use a placeholder if no value is available for a given field.
  * Do not include characters that break your file format — for example, unescaped commas in a CSV file.
  * Custom Parameters can be added by prepending `cp.` to the parameter name (e.g., `cp.mkt_channel`).
</SectionWhite>
