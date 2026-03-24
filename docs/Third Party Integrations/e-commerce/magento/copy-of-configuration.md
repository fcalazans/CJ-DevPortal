---
title: Copy of Configuration
deprecated: false
hidden: true
metadata:
  description: Magento Plugin Configuration & Parameters
  keywords:
    - magento
    - configuration
    - tracking
    - parameters
    - tracking parameters
    - settings
    - tracking settings
  robots: index
---
<br />

<SectionWhite>
  1. Enter the provided tracking parameters
  2. Select your customer tracking preferences
  3. Click **Save Config** at the top of the page
  4. Optionally configure specific website or store views by changing the **Scope**
</SectionWhite>

<br />

# Pre-requisites

<PreflightNote
  items={[
    "Please ensure you have received your CJ-specific IDs (Enterprise ID, Action ID, Tag ID) from your CJ Client Integration Engineer before proceeding.",
    "Configuration should be completed in a staging environment before deploying to production."
  ]}
/>

***

# Step 1: Access Configuration Settings

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Log in to your Magento 2.x admin panel.</> },
    { n: "2", body: <>Navigate to <strong>Stores</strong> → <strong>Configuration</strong>.</> },
    { n: "3", body: <>Locate and click <strong>CJ UNIVERSAL TAG</strong> in the settings list.</> },
  ]}
/>

***

# Step 2: Configure Tracking Parameters

<ExpandableParamTable
  params={[
    {
      name: "Enterprise ID",
      description: "Your unique CJ enterprise identifier. Provided by your CJ Client Integration Engineer.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Action ID",
      description: "Conversion action identifier. Provided by your CJ Client Integration Engineer.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Tag ID",
      description: "Tracking tag identifier. Provided by your CJ Client Integration Engineer.",
      required: "Required",
      expandable: false,
    },
  ]}
/>

<div
  style={{
    background: "rgba(255, 235, 238, 1)",
    border: "1px solid rgba(239, 68, 68, 0.2)",
    borderLeft: "3px solid #ef4444",
    borderRadius: "6px",
    padding: "14px 16px",
    margin: "8px 0 36px",
    display: "flex",
    gap: "12px",
    alignItems: "flex-start",
  }}
>
  <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>❗</span>

  <div>
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#ef4444", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      IMPORTANT
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
      Never share your Enterprise ID, Action ID, or Tag ID publicly. These values are unique to your account and should be kept confidential.
    </p>
  </div>
</div>

***

# Step 3: Customer Tracking Settings

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Choose whether to track:</> },
    { n: "1a", body: <><strong>New Customers:</strong> First-time purchasers</> },
    { n: "1b", body: <><strong>Existing Customers:</strong> Returning customers</> },
  ]}
/>

<div style={{ fontSize: "13px", color: "#64748b", margin: "8px 0 36px" }}>
  <strong>Note:</strong> Customer status is determined by the email address entered at checkout.
</div>

***

# Step 4: Save Configuration

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>Enter the provided tracking parameters.</> },
    { n: "2", body: <>Select your customer tracking preferences.</> },
    { n: "3", body: <>Click <strong>Save Config</strong> at the top of the page.</> },
    { n: "4", body: <>Optionally configure specific website or store views by changing the <strong>Scope</strong>.</> },
  ]}
/>

<br />
