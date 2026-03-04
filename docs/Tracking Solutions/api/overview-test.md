---
title: Overview-Test
deprecated: false
hidden: true
metadata:
  robots: index
---
# New Orders API

<SectionWhite anchor="what">
  The New Orders API is CJ's GraphQL Tracking API for submitting affiliate conversion data directly from your server. Use the `createOrders` mutation to send new orders, attribute them to the correct publisher, and unlock advanced capabilities like Situational Commissioning and enhanced Insights reporting.

  This API is part of CJ's full transaction lifecycle suite, which also includes [restateOrders](https://docs.cj.com/docs/api-restatements) for modifications and [cancelOrders](https://docs.cj.com/docs/api-cancellation) for cancellations.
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

# Integration Steps

<IntegrationSteps title="Getting Started with the New Orders API">
  <Step title="Authenticate" description="Generate a Personal Access Token in CJ Account Manager and include it as a Bearer token in all API requests." href="/docs/authentication/overview" />

  <Step title="Capture CJ's click-id (cjevent)" description="Set either a HTTP cookie or reverse proxy solution to capture CJ's click-id (cjevent) on landing." href="/docs/http-cookie" />

  <Step title="Integrate New Orders API" description="Submit your first createOrders mutation to the test endpoint to validate your integration without affecting production data." href="/docs/advertiser-api-tracking/new-orders" badge="Start Here" badgeColor="#38bdf8" />

  <Step title="Verify in Commission Detail" description="Confirm processed orders appear in the Commission Detail report or via the Commission Detail API." href="/graphql/reference/Commission%20Detail" />

  <Step title="Go Live" description="Switch your endpoint to production and begin submitting real orders." href="/docs/advertiser-api-tracking/new-orders" />

  <Step title="Add Restatements & Cancellations" description="Implement restateOrders and cancelOrders to manage the full order lifecycle." badge="Recommended" badgeColor="#fbbf24" href="/docs/advertiser-api-tracking/restatements" />
</IntegrationSteps>

# Transaction Lifecycle

<SectionWhite anchor="lifecycle">
  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
    <TrackingMethod icon="🆕" title="New Orders" description="Submit a unique order that has not yet been sent to CJ. A unique order is defined by a combination of Order ID + Action ID + Enterprise ID." />

    <TrackingMethod icon="✏️" title="Restatements" description="Send the full current state of an order to overwrite its existing record. Used to correct or add attributes before an order locks." />

    <TrackingMethod icon="❌" title="Cancellations" description="Cancel a commissionable order and prevent a commission from being paid. Equivalent to a full correction in CJ's batch file process." />
  </div>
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

  <Callout icon="📋" theme="default">
    ### **Note:** A CJ team member can provide testing results during your development process.
  </Callout>
</SectionWhite>

# Error Handling

<SectionWhite anchor="errors">
  The API returns immediate errors for issues related to authentication, schema, authorization, and field-level validation. Errors are returned in this order — fix each layer before the next becomes visible.

  <AdvancedTable
    data={[
      { "Category": "Authentication", "Description": "Missing authentication token", "Error Message": "Missing Token" },
      { "Category": "Authentication", "Description": "Invalid authentication token", "Error Message": "Invalid Token" },
      { "Category": "Authorization", "Description": "Enterprise ID not associated with the token provided", "Error Message": "Unauthorized" },
      { "Category": "Malformed Request", "Description": "Incorrectly formatted request body", "Error Message": "Invalid Syntax" },
      { "Category": "Schema Validation", "Description": "Missing required fields", "Error Message": "Validation error of type WrongType: argument ... is missing required fields" },
      { "Category": "Schema Validation", "Description": "Incorrect data format or type", "Error Message": "Validation error of type WrongType: argument ... is not a valid $FIELD_TYPE" },
      { "Category": "Field Validation", "Description": "Order contains more than 100 items", "Error Message": "Order may not have more than 100 items" },
      { "Category": "Field Validation", "Description": "Event time or update time is in the future", "Error Message": "Order may not have a eventTime/updateTime in the future" },
      { "Category": "Generic", "Description": "Excessive load on CJ system. Reduce batch size to 10,000 or fewer records.", "Error Message": "504 error code" },
    ]}
  />

  **Processing errors** — failures that occur after a successful API receipt — will not appear in Commission Detail reporting. Contact your CJ team member if orders are accepted but not appearing in reports.
</SectionWhite>

# Submission Limits

<SectionWhite anchor="limits">
  Submit a maximum of **10,000 orders per request**. New orders cannot include more than **100 line items** per order. Event times must not be set in the future.
</SectionWhite>

# Open-Ended Locking

<SectionWhite anchor="open-ended">
  For orders that use an open-ended locking cycle (Pending Actions), you must pass the `status` field in all `restateOrders` and `cancelOrders` requests. If `status` is omitted, the request will be accepted but will fail during processing.

  The `restateOrders` mutation supports statuses of `Accepted` and `Pending`. The `cancelOrders` mutation supports a status of `Declined`.

  > ⚠️ **Important:** Cancellations sent with a status field will not process for non-open-ended actions.
</SectionWhite>
