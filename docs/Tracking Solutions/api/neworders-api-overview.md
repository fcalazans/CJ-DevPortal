---
title: Overview
deprecated: false
hidden: true
metadata:
  title: CJ New Orders API | GraphQL Affiliate Order Tracking
  description: >-
    An overview of CJ's New Orders API — a GraphQL-based server-to-server
    tracking API for submitting affiliate conversion data. Covers the purpose of
    the API, key capabilities (real-time attribution, concurrent tracking,
    Situational Commissioning, and full order lifecycle management), API
    endpoints for test and production environments, and a five-step integration
    guide covering authentication, CJEVENT capture, mutation submission,
    response validation, and lifecycle management.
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
    - restateOrders
    - cancelOrders
    - CJ affiliate network
    - personal access token
    - test endpoint
    - production endpoint
    - affiliate commission tracking
    - CJ Developer Portal
  robots: index
---
# New Orders API

<SectionWhite anchor="what">
  The New Orders API is CJ's GraphQL Tracking API for submitting affiliate conversion data directly from your server. Use the `createOrders` mutation to send new orders, attribute them to the correct publisher, and unlock advanced capabilities like Situational Commissioning and enhanced Insights reporting.

  This API is part of CJ's full transaction lifecycle suite, which also includes <a href="https://docs.cj.com/docs/api-restatements" target="_blank" rel="noopener noreferrer">restateOrders</a> for modifications and <a href="https://docs.cj.com/docs/api-cancellations" target="_blank" rel="noopener noreferrer">cancelOrder</a> for cancellations.
</SectionWhite>

# Why Use the New Orders API?

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="⚡" title="Real-Time Attribution" description="Submit orders programmatically the moment a transaction completes — no batch delays or file uploads required." />

    <FeatureWhite icon="🔄" title="Concurrent Tracking" description="Run alongside the Universal Tag for full measurement redundancy. Capture conversions even when browser-based tracking is blocked." />

    <FeatureWhite icon="🎯" title="Situational Commissioning" description="Pass item-level SKU, price, quantity, and discount data to enable dynamic, rules-based commission structures." />

    <FeatureWhite icon="🛡️" title="Full Lifecycle Control" description="Manage the complete order lifecycle — create, restate, and cancel orders — through a single deterministic API." />
  </FeatureGrid>
</SectionWhite>

# Endpoints

<SectionWhite anchor="endpoints">
  Use the **test endpoint** during development to validate requests without affecting production data. Switch to the **production endpoint** when you are ready to go live.

  **Test Mode**

  ```
  https://tracking.api.cj.com/graphqltest
  ```

  Requests sent to the test endpoint run through full validation and order processing but are not posted to production reporting. Test Mode does not validate order lock or closed status — it is possible for a request to succeed in test but fail in production.

  **Live Mode**

  ```
  https://tracking.api.cj.com/graphql
  ```

  All valid requests are processed and appear in production reporting. Processing can take up to an hour.
</SectionWhite>

# Integration Steps

<IntegrationSteps title="Getting Started with the New Orders API">
  <Step title="Authenticate" description="Generate a Personal Access Token in CJ Account Manager and include it as a Bearer token in all API requests." href="/docs/authentication/overview" />

  <Step title="Capture CJEVENT" description="Set either a HTTP cookie or reverse proxy solution to capture CJ's click-id (cjevent) on landing." href="/docs/http-cookie" />

  <Step title="Implement newOrders API" description="Submit your first createOrders mutation to the test endpoint to validate your integration without affecting production data." href="/docs/advertiser-api-tracking/new-orders" badge="Required" />

  <Step title="Validate API Response" description="Check the response for a `submissionId` to confirm CJ received your order. A valid ID means the request passed initial validation" href="/graphql/reference/Commission%20Detail" />

  <Step title="Add Restatements & Cancellations" description="Implement restateOrders and cancelOrders to manage the full order lifecycle." badge="Recommended" badgeColor="#fbbf24" href="/docs/advertiser-api-tracking/restatements" />
</IntegrationSteps>

# Open-Ended Lifecycle

<SectionWhite anchor="open-ended">
  For orders that use an open-ended lifecycle (Pending Actions), you must pass the `status` field in all `restateOrders` and `cancelOrders` requests. If `status` is omitted, the request will be accepted but will fail during processing.

  The `restateOrders` mutation supports statuses of `Accepted` and `Pending`. The `cancelOrders` mutation supports a status of `Declined`.

  > ⚠️ **Important:** Cancellations sent with a status field will not process for non-open-ended actions.
</SectionWhite>

<ApiSetup />

<APIEndpoints />

<GetTestLink />

<CommissionableSubtotal />

<br />