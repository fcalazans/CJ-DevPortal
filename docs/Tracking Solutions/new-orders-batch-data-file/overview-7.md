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

# Before You Start

## What You'll Need

* Your order data from your e-commerce system
* Access to CJ Affiliate platform or SFTP credentials
* Your account specific IDs like Enterprise ID, Action Tracker ID, and Subscription ID

## Quick Checklist

* [ ] Gather order data from your system
* [ ] Identify which orders came from affiliates
* [ ] Prepare attribution information (tracking codes)
* [ ] Create your CSV file
* [ ] Upload your file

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
