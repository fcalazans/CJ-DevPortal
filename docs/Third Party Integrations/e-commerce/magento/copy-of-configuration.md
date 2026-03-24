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

<br />

# Access Configuration Settings

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Log in to your Magento 2.x admin panel.</> },
    { n: "2", body: <>Navigate to <strong>Stores</strong> → <strong>Configuration</strong>.</> },
    { n: "3", body: <>Locate and click <strong>CJ UNIVERSAL TAG</strong> in the settings list.</> },
  ]}
/>

# Configure Tracking Parameters

<ExpandableParamTable
  params={[
    {
      name: "Enterprise ID",
      description: "Your unique CJ enterprise identifier.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Action ID",
      description: "Conversion action identifier.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Tag ID",
      description: "Tracking tag identifier.",
      required: "Required",
      expandable: false,
    },
  ]}
/>

<div
  style={{
    background: "rgba(255, 235, 238, 0.6)",
    border: "1px solid rgba(255, 107, 107, 0.2)",
    borderLeft: "3px solid #ff6b6b",
    borderRadius: "6px",
    padding: "14px 16px",
    margin: "8px 0 36px",
    display: "flex",
    gap: "12px",
    alignItems: "flex-start",
  }}
>
  <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>❗️</span>

  <div>
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#ff6b6b", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      Important
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
      Never share your Enterprise ID, Action ID, or Tag ID publicly. These values are unique to your account and should be kept confidential.
    </p>
  </div>
</div>

# Customer Tracking Settings

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Choose whether to track:</> },
    { n: "2", body: <ul><li><strong>New Customers</strong>: First-time purchasers</li><li><strong>Existing Customers</strong>: Returning customers</li></ul> },
    { n: "3", body: <><strong>Note</strong>: Customer status is determined by the email address entered at checkout.</> },
  ]}
/>

# Save Configuration

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Enter the provided tracking parameters.</> },
    { n: "2", body: <>Select your customer tracking preferences.</> },
    { n: "3", body: <>Click <strong>Save Config</strong> at the top of the page.</> },
    { n: "4", body: <>Optionally configure specific website or store views by changing the <strong>Scope</strong>.</> },
  ]}
/>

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
