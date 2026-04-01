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

<SectionWhite anchor="what">
  The New Orders API is CJ's GraphQL Tracking API for submitting affiliate conversion data directly from your server. Use the `createOrders` mutation to send new orders, attribute them to the correct publisher, and unlock advanced capabilities like Situational Commissioning and enhanced Insights reporting.

  This API is part of CJ's full transaction lifecycle suite, which also includes <a href="https://docs.cj.com/docs/api-restatements" target="_blank" rel="noopener noreferrer">restateOrders</a> for modifications and <a href="https://docs.cj.com/docs/api-cancellations" target="_blank" rel="noopener noreferrer">cancelOrder</a> for cancellations.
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
