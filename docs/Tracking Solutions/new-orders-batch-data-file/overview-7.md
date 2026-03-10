---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
<SectionWhite anchor="what">
  The **New Orders Data File** is a batch-based method for submitting affiliate order data to CJ on a scheduled basis. Upload a structured ASCII or CSV file containing your order records and CJ will process and attribute them to the correct publishers.

  This is one of three methods in CJ's Data Import System — which also supports order restatements and cancellations — and can run alongside other tracking methods like the Universal Tag or the GraphQL Tracking API.
</SectionWhite>

# What This Guide Covers

### By the end of this guide, you'll know how to:

<PreflightNote
  items={[
    "Create a file with your order data",
    "Include the correct information to track which publishers drove sales",
    "Upload your file",
    "Set up a regular schedule for importing orders"
  ]}
/>

# Why Import Order Data?

<SectionWhite anchor="what">
  When customers make purchases through your affiliate program, you will need to upload these orders so publishers get credited and paid correctly. The New Orders import lets you send this information in batches, ensuring nothing gets missed.
</SectionWhite>

<SectionWhite vanchor="why">
  <FeatureGrid>
    <FeatureWhite icon="🎯" title="Accurate Attribution" description="Accurate publisher attribution and commission payments" />

    <FeatureWhite icon="🔄" title="Concurrent Tracking" description="Backup tracking alongside your website tracking" />

    <FeatureWhite icon="🗺️" title="Detailed Reporting" description="Detailed reporting for your affiliate program performance" />

    <FeatureWhite icon="📁" title="Commissioning Options" description="Support for complex commission structures" />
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
