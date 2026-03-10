---
title: Cancellations
deprecated: false
hidden: true
icon: far fa-eraser
metadata:
  robots: index
---
<br />

// ─── BLOCK 1: Overview ────────────────────────────────────────────────────────

<SectionWhite anchor="overview">
  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", margin: 0 }}>
    The Cancellation API enables advertisers to cancel existing orders programmatically,
    ensuring no commission or fees are charged for cancelled transactions. This functionality
    is equivalent to the traditional "full correction" process available through batch corrections.
  </p>
</SectionWhite>

// ─── BLOCK 2: Key Benefits ────────────────────────────────────────────────────

<FeatureGrid>
  <FeatureWhite icon="⚙️" title="Automated Order Management" description="Cancel orders programmatically without manual intervention." />

  <FeatureWhite icon="💰" title="Commission Control" description="Prevent commission payments on invalid or cancelled orders." />

  <FeatureWhite icon="⚡" title="Real-Time Processing" description="Submit cancellations that process within 2 hours." />

  <FeatureWhite icon="🔗" title="Flexible Integration" description="Use GraphQL mutations for modern API integration." />
</FeatureGrid>

// ─── BLOCK 3: Authentication ──────────────────────────────────────────────────

<SectionWhite anchor="authentication">
  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", margin: "0 0 8px" }}>
    You'll need a <strong>Personal Access Token</strong> to authenticate your API requests.
    If you don't have one yet, you can generate a Personal Access Token in your CJ Developer account.
  </p>

  <p style={{ fontSize: "13px", color: "#64748b", lineHeight: 1.6, fontFamily: "'IBM Plex Sans', sans-serif", margin: 0 }}>
    <strong>Note for developers:</strong> To access the CJ Developer Portal, your email address
    must first be added to the CJ Account Manager by your account SuperUser (administrator).
  </p>
</SectionWhite>

// ─── BLOCK 4: Prerequisites ───────────────────────────────────────────────────

<PreflightNote
  items={[
    "Enterprise ID — Your unique CJ enterprise identifier (provided by CJ).",
    "Action Tracker ID — Your tracking action identifier (provided by CJ).",
    "Order ID — Unique identifier for the order to cancel (from your original order submission or Commission Detail reports).",
  ]}
/>

// ─── BLOCK 5: How Cancellations Work ─────────────────────────────────────────

<SectionWhite anchor="how-it-works">
  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", marginBottom: "12px" }}>
    When you cancel an order through the <code>cancelOrders</code> mutation, CJ's system identifies
    the specified order and sets all financial values to zero: sale amount → $0, item quantities → 0,
    publisher commission → $0, and CJ fee → $0.
  </p>

  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", margin: "0 0 12px" }}>
    The cancellation appears as a new line item in Commission Detail reporting.
  </p>

  <div style={{ background: "#fffbeb", border: "1px solid #f6e05e", borderRadius: "8px", padding: "12px 16px", fontSize: "13px", color: "#4a5568", lineHeight: 1.6, fontFamily: "'IBM Plex Sans', sans-serif" }}>
    <strong>⚠️ Important:</strong> Cancellations cannot modify order attributes. To change order
    details before cancelling, use the <code>restateOrders</code> mutation first.
  </div>
</SectionWhite>

// ─── BLOCK 6: Cancellation Rules table ───────────────────────────────────────

<AdvancedTable
  data={[
    { Requirement: "Order State", Description: "Orders must be in an editable state and not locked for processing" },
    { Requirement: "Order Modifications", Description: "Use restateOrders for partial returns or before cancelling if attribute changes are needed" },
    { Requirement: "Correction Reason", Description: "Optional but recommended for tracking and auditing purposes" },
  ]}
/>

// ─── BLOCK 7: Open-ended Locking note ────────────────────────────────────────

<SectionWhite anchor="open-ended-locking">
  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", margin: 0 }}>
    <strong>Programs with Open-ended Locking Cycles:</strong> Programs using open-ended locking
    (pending actions) have additional requirements for order cancellations. Review specific
    parameters and implementation details at: <a href="URL:XXX" style={{ color: "#025450" }}>URL:XXX</a>.
  </p>
</SectionWhite>

// ─── BLOCK 8: GraphQL mutation ────────────────────────────────────────────────

<DynamicCodeBlock
  label="GraphQL"
  language="graphql"
  snippet={`mutation cancelOrder {
  cancelOrders(cancelledOrders: {
    enterpriseId: {{enterpriseId}}
    actionTrackerId: {{actionTrackerId}}
    orderId: "myorderId"
    updateTime: "2025-05-01T01:01:01.0-07:00"
    correctionReason: InvalidCreditCard
  }) {
    orders {
      submissionId
    }
    errors {
      message
      fields
    }
  }
}`}
  params={[
    { key: "enterpriseId", fallback: "[your_enterprise_id]" },
    { key: "actionTrackerId", fallback: "[your_action_tracker_id]" },
  ]}
/>

// ─── BLOCK 9: cURL example ────────────────────────────────────────────────────

<DynamicCodeBlock
  label="Bash"
  language="bash"
  snippet={`curl 'https://tracking.api.cj.com/graphql' \\
 -X POST \\
 -H 'Authorization: Bearer <your-personal-access-token>' \\
 -d '{"query":"mutation { cancelOrders(cancelledOrders:{ enterpriseId: [your_enterprise_id], actionTrackerId: [your_action_tracker_id], orderId: \\"myorderId\\", updateTime: \\"2025-05-01T01:01:01.0-07:00\\", correctionReason: InvalidCreditCard }) { orders { submissionId } errors { message, fields } } }"}'`}
  params={[]}
/>

// ─── BLOCK 10: Required Parameters ───────────────────────────────────────────

<ExpandableParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID.",
      required: "Required",
      details: {
        type: "Integer",
        format: "Numeric",
        note: "Provided by CJ on account setup.",
      },
    },
    {
      name: "actionTrackerId",
      description: "The action ID for the order.",
      required: "Required",
      details: {
        type: "Integer",
        note: "Provided by CJ.",
      },
    },
    {
      name: "orderId",
      description: "Unique order identifier.",
      required: "Required",
      details: {
        type: "String",
        note: "From your original order submission or Commission Detail reports.",
      },
    },
    {
      name: "updateTime",
      description: "Timestamp of the cancellation request.",
      required: "Required",
      details: {
        type: "String",
        format: "ISO 8601 DateTime",
        examples: [{ value: "2025-05-01T01:01:01.0-07:00" }],
      },
    },
    {
      name: "correctionReason",
      description: "Reason for cancellation. Recommended for tracking.",
      required: "Optional",
      details: {
        type: "String",
        allowedValues: [
          { value: "InvalidCreditCard" },
          { value: "CustomerCancelled" },
          { value: "Fraud" },
          { value: "ReturnedItem" },
        ],
      },
    },
  ]}
/>

// ─── BLOCK 11: Sample Response ────────────────────────────────────────────────

<DynamicCodeBlock
  label="JSON"
  language="json"
  snippet={`{
  "data": {
    "cancelOrders": {
      "orders": [
        {
          "submissionId": "bcae41b7-0ace-11eb-80b2-000c0a0001f8"
        }
      ],
      "errors": null
    }
  }
}`}
  params={[]}
/>

// ─── BLOCK 12: Testing steps ──────────────────────────────────────────────────

<IntegrationSteps title="Testing Workflow">
  <Step title="Use Test Endpoint" description="Point requests to https://tracking.api.cj.com/graphqltest to avoid any impact on production data." badge="Start Here" badgeColor="#38bdf8" />

  <Step title="Validate Requests" description="Confirm full validation, simulated processing, and zero production impact before proceeding." badge="Required" badgeColor="#34d399" />

  <Step title="Switch to Production" description="Once validated, switch to https://tracking.api.cj.com/graphql for live processing." badge="Final Step" badgeColor="#a78bfa" />
</IntegrationSteps>

// ─── BLOCK 13: Verifying Cancellations ───────────────────────────────────────

<SectionWhite anchor="verifying">
  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", marginBottom: "8px" }}>
    <strong>Commission Detail Reporting:</strong> Successful cancellations create one new record in Commission Detail.
  </p>

  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", marginBottom: "8px" }}>
    <strong>Processing Time:</strong> Up to 2 hours.
  </p>

  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", margin: 0 }}>
    <strong>Verification Methods:</strong> Commission Detail API · Commission Detail Report in CJ Account Manager · Contact CJ support for details on failed processing.
  </p>
</SectionWhite>

// ─── BLOCK 14: Best Practices ─────────────────────────────────────────────────

<FeatureGrid>
  <FeatureWhite icon="📦" title="Submission Limits" description="Maximum 10,000 orders per API request. Each modification creates two new reporting records." />

  <FeatureWhite icon="🔍" title="Validate First" description="Validate order state before attempting cancellation and use correction reasons to track patterns." />

  <FeatureWhite icon="🧪" title="Test Thoroughly" description="Always test in Test Mode before switching to production deployment." />
</FeatureGrid>

// ─── BLOCK 15: Troubleshooting table ─────────────────────────────────────────

<AdvancedTable
  data={[
    { Issue: "Request accepted but order not cancelled", "Possible Cause": "Order is locked or closed", Solution: "Verify order status before cancelling" },
    { Issue: "Order not found", "Possible Cause": "Incorrect orderId or enterpriseId", Solution: "Verify order exists and belongs to your account" },
    { Issue: "Processing delays", "Possible Cause": "High volume period", Solution: "Allow up to 2 hours for processing" },
  ]}
/>

// ─── BLOCK 16: Getting Help ───────────────────────────────────────────────────

<SectionWhite anchor="getting-help">
  <p style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif", marginBottom: "8px" }}>
    If cancellations fail to process after a successful submission:
  </p>

  <ul style={{ margin: "0 0 12px", paddingLeft: "20px", display: "flex", flexDirection: "column", gap: "4px" }}>
    <li style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif" }}>Check Commission Detail reports for error indicators.</li>
    <li style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif" }}>Verify all required fields were included.</li>
    <li style={{ fontSize: "14px", color: "#475569", lineHeight: 1.7, fontFamily: "'IBM Plex Sans', sans-serif" }}>Contact CJ by logging into the Support Center to update an existing case or open a new one.</li>
  </ul>

  <p style={{ fontSize: "13px", color: "#64748b", lineHeight: 1.6, fontFamily: "'IBM Plex Sans', sans-serif", margin: 0 }}>
    Include with your support request: Submission ID · API mutation details · Time of request.
  </p>
</SectionWhite>


## Metadata Description

**Meta Description**: Learn how to use CJ's Order Cancellation API to programmatically cancel orders, prevent commission charges, and manage transactions. Complete guide with GraphQL examples, testing procedures, and troubleshooting tips for developers and marketers.

**Keywords and Phrases**:

* **Primary**: CJ cancellation API, order cancellation, cancelOrders mutation, commission correction
* **Secondary**: GraphQL cancellation, CJ tracking API, order management, commission reversal
* **Long-tail**: how to cancel CJ orders, CJ API order cancellation guide, troubleshoot CJ cancellation errors
