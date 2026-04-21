---
title: Overview
deprecated: false
hidden: true
metadata:
  title: CJ New Orders API | GraphQL Affiliate Order Tracking
  description: >-
    An overview of CJ's GraphQL-based New Orders API for submitting affiliate
    conversion data server-to-server, covering key capabilities, test and
    production endpoints, and a five-step integration guide.
  keywords:
    - CJ New Orders API
    - GraphQL tracking API
    - affiliate order tracking
    - createOrders mutation
    - server-to-server tracking
    - real-time attribution
    - Situational Commissioning
    - CJEVENT
    - order lifecycle management
    - CJ Developer Portal
  robots: index
next:
  pages:
    - slug: neworders-api-implementation
      title: Implementation
      type: basic
---
# New Orders API

The New Orders API is CJ's GraphQL Tracking API for submitting affiliate conversion data directly from your server. Use the <Anchor label="`createOrders`" target="_blank" href="https://docs.cj.com/docs/neworders-api-implementation">`createOrders`</Anchor> mutation to send new orders, attribute them to the correct publisher, and unlock advanced capabilities like Situational Commissioning and enhanced Insights reporting.

This API is part of CJ's full transaction lifecycle suite, which also includes <Anchor label="`restateOrders`" target="_blank" href="https://docs.cj.com/docs/restatement-api">`restateOrders`</Anchor>for modifications and <Anchor label="`cancelOrder`" target="_blank" href="https://docs.cj.com/docs/cancellations-api">`cancelOrder`</Anchor>for cancellations.

# Why Use the New Orders API?

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="⚡" title="Real-Time Server-Side Tracking" description="Submit conversions directly from your server at the moment they occur — no browser, no tag, no delays." />

    <FeatureWhite icon="🎯" title="Situational Commissioning" description="Pass item-level SKU, price, and quantity data to enable dynamic, rules-based commission structures across your product catalog." />

    <FeatureWhite icon="🔁" title="Full Transaction Lifecycle" description="Manage the complete order lifecycle with createOrders, restateOrders, and cancelOrder mutations in a single API." href="https://docs.cj.com/docs/api-restatements" />

    <FeatureWhite icon="📊" title="Enhanced Reporting" description="Unlock richer Insights reporting by passing structured item and order data directly through the GraphQL API." />
  </FeatureGrid>
</SectionWhite>

# API Endpoints

<APIEndpoints />

# Getting started with the CJ API

<ApiSetup />

# Open-Ended Lifecycle

<SectionWhite anchor="open-ended">
  For orders that use an open-ended lifecycle (Pending Actions), you must pass the `status` field in all `restateOrders` and `cancelOrders` requests. If `status` is omitted, the request will be accepted but will fail during processing.

  The `restateOrders` mutation supports statuses of `Accepted` and `Pending`. The `cancelOrders` mutation supports a status of `Declined`.

  > ⚠️ **Important:** Cancellations sent with a status field will not process for non-open-ended actions.
</SectionWhite>

# Concurrent Tracking
