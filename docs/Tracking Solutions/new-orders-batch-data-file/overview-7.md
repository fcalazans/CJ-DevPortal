---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
<SectionWhite anchor="what">
  The **New Orders Data File** is a batch-based method for submitting affiliate order data to CJ on a scheduled basis. Upload a CSV file containing your order records and CJ will process and attribute them to the correct publishers.

  This is one of three methods in CJ's Data Import System, which also supports **restatements** and **cancellations**, and can run alongside other tracking methods like the Universal Tag or the GraphQL Tracking API.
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

<br />

***

# Best Practices

## Data Quality

1. **Double-check attribution data** - This is what pays your publishers
2. **Validate order amounts** - Ensure they match your actual sales
3. **Use consistent formatting** - Especially for dates and currencies
4. **Test with small files first** - Before uploading large batches

## Workflow Efficiency

1. **Set calendar reminders** if manually uploading
2. **Create templates** for your CSV files
3. **Document your process** so team members can help
4. **Keep backup copies** of uploaded files

<br />
