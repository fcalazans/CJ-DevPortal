---
title: Overview
excerpt: >-
  Submit affiliate order data to CJ in bulk via scheduled CSV file uploads,
  enabling accurate publisher attribution without real-time tracking
  dependencies.
deprecated: false
hidden: true
metadata:
  robots: index
---
<div style={{ marginBottom: "24px" }}>
  <div style={{ fontSize: "12px", fontWeight: 700, color: "#64748b", textTransform: "uppercase", letterSpacing: "0.08em", marginBottom: "10px" }}>Keywords</div>

  <div style={{ display: "flex", flexWrap: "wrap", gap: "8px" }}>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Data Import</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Batch Processing</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>CSV</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>New Orders</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Order Attribution</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Affiliate Tracking</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Concurrent Tracking</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>S2S</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>CJ Network</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Action Tracker</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Publisher Commissions</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Server-Side</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Item-Level Data</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Situational Commissioning</span>
    <span style={{ background: "#0254500d", border: "1px solid #02545033", borderRadius: "999px", padding: "4px 12px", fontSize: "12px", fontWeight: 600, color: "#025450", fontFamily: "'IBM Plex Sans', sans-serif" }}>Travel Vertical</span>
  </div>
</div>

<br />

<br />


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

  <Step title="Build Your File" description="Structure your file with a header row listing field names and a corresponding data row for each order - use CSV format." href="/docs/data-imports/new-orders-data" />

  <Step title="Submit Your File" description="Upload the file to CJ via the Data Import System. You will receive an email confirmation upon receipt." href="/docs/data-imports/new-orders-data" />

  <Step title="Monitor Processing Results" description="Review the processing result email for Success, Partial Failure, or Failure status. Investigate any failed records using the details provided." href="/docs/data-imports/new-orders-data" />
</IntegrationSteps>

# Concurrent Tracking Methods

<SectionWhite anchor="concurrent">
  The Data File Import can run alongside any of CJ's other tracking methods. Use it to supplement browser-based or server-side tracking, or as a standalone solution for batch order pipelines.

  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
    <TrackingMethod icon="🏷️" title="Universal Tag" description="Browser-based JavaScript tag for real-time page visit and conversion tracking. Pairs well with Data File Import for concurrent coverage." />

    <TrackingMethod icon="⚡" title="GraphQL API" description="Submit individual orders programmatically in real time via CJ's Tracking API. Best for low-latency, event-driven architectures." />

    <TrackingMethod icon="🔗" title="S2S Postback" description="Send real-time server-to-server postback requests to CJ upon conversion. No browser dependency required." />
  </div>
</SectionWhite>

<DataFileUpload />

<br />
