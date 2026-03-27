---
title: Implementation
deprecated: false
hidden: true
metadata:
  title: Tealium Implementation Guide | CJ Universal Tag | CJ Developer Documentation
  description: >-
    Step-by-step guide to implementing the CJ Universal Tag via Tealium iQ.
    Learn how to add the tag template, map UTAG variables to CJ conversion
    properties, publish to Dev and QA, and configure parameters like
    actionTrackerId, orderId, cjevent, and item-level details.
  keywords:
    - Tealium implementation
    - CJ Universal Tag Tealium
    - Tealium iQ CJ Affiliate
    - UTAG variable mapping
    - CJ tag template Tealium
    - actionTrackerId
    - cjevent
    - orderId
    - subTotal
    - conversion tag properties
    - item-based commissioning Tealium
    - affiliate tracking Tealium
    - reverse proxy CJ
    - CJ Enterprise ID
    - Tealium tag manager
    - affiliate conversion tracking
    - CJ tag configuration
    - publish Tealium tag
    - CJ tracking setup
    - third-party tag manager integration
  robots: index
---
# Pre-requisites

<PreflightNote
  items={[
    "Please ensure you have available all CJ specific IDs required to proceed with implementation. Specifically, you will need the Company ID, Tag ID, and Action Tracker ID.",
    "Code examples are provided for reference only and may not be compatible with all shopping carts or platforms. CJ does not guarantee their accuracy for your specific setup."
  ]}
/>

***

# Step 1 — Add the CJ Universal Tag in Tealium

CJ Affiliate hosts and manages a Universal Tag template in Tealium. Log into your Tealium account and complete the following steps to add CJ's tag template.

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Click on the <strong>Tags</strong> tab.</> },
    { n: "2", body: <>Click <strong>+Add Tag</strong>.</> },
    { n: "3", body: <>Search for <strong>CJ Universal Tag</strong> and click <strong>+Add</strong> to add the template.</> },
    { n: "4", body: <>Enter your account-specific fields:
      <ul style={{marginTop:"8px",paddingLeft:"20px",display:"flex",flexDirection:"column",gap:"4px"}}>
        <li><strong>Title:</strong> CJ Affiliate Universal Tag <em>(suggested)</em></li>
        <li><strong>Proxy Path:</strong> Enter your proxy path if using a reverse proxy (e.g. <code>https://www.yourdomain.com/proxydirectory/tags/[tagId]/tag.js</code>), or leave blank if not using a reverse proxy.</li>
        <li><strong>CJ Hosted Tag ID:</strong> Your Tag ID provided by CJ</li>
        <li><strong>Action Tracker ID:</strong> Your Action Tracker ID provided by CJ</li>
        <li><strong>CJ Enterprise ID:</strong> Your CJ Enterprise ID provided by CJ</li>
        <li><strong>Enable Page Visits:</strong> True</li>
      </ul>
    </> },
    { n: "5", body: <>Under <strong>Publish Locations</strong>, select <strong>Publish to Dev</strong> and <strong>Publish to QA</strong>. Do not push to production without first testing in Dev and QA.</> },
    { n: "6", body: <>Set the <strong>Bundle Flag</strong> to <strong>No</strong>. Including the tag in the utag.js bundle can disrupt tracking solution functionality.</> },
    { n: "7", body: <>Open <strong>Advanced Settings</strong> and configure:
      <ul style={{marginTop:"8px",paddingLeft:"20px",display:"flex",flexDirection:"column",gap:"4px"}}>
        <li><strong>Tag Timing:</strong> DOM Ready</li>
        <li><strong>Send Flag:</strong> Leave as is</li>
        <li><strong>Synchronous Load Type:</strong> No <em>(recommended)</em></li>
      </ul>
    </> },
    { n: "8", body: <>Click <strong>Finish</strong>.</> },
  ]}
/>

<Callout icon="📎" theme="default">
  **Using a reverse proxy?** Some browser privacy restrictions (Safari ITP, iOS) block third-party cookies, which can affect CJ tracking. A reverse proxy routes CJ tag requests through your own domain, resolving this. If your implementation requires one, see the full setup guide before continuing:

  **<Anchor label="→ Reverse Proxy Configuration" target="_blank" href="https://docs.cj.com/docs/reverse-proxy">→ Reverse Proxy Configuration</Anchor>**
</Callout>

***

# Step 2 — Map Variables to the CJ Template

With the CJ Universal Tag template added in Tealium, map your conversion properties to the tag's variables. Each data point sent to CJ must be mapped from data on your site (either a JS variable or UTAG data object) to a parameter in the CJ tag.

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Click the <strong>Edit</strong> icon next to the <strong>Mapped Variables</strong> section header.</> },
    { n: "2", body: <>From the <strong>Variables</strong> drop-down, select <strong>+Add Variable</strong>.</> },
    { n: "3", body: <>If you do not already have a JavaScript or UTAG data object for the CJ tag property, create a new variable for the property and click <strong>Apply</strong>.</> },
    { n: "4", body: <>Map the JavaScript or UTAG variable to the CJ tag property:
      <ul style={{marginTop:"8px",paddingLeft:"20px",display:"flex",flexDirection:"column",gap:"4px"}}>
        <li>Choose the variable from the drop-down</li>
        <li>Click <strong>+Select Destination</strong></li>
        <li>Rotate through each Category</li>
        <li>Select the CJ property under the <strong>Destination</strong> list</li>
      </ul>
    </> },
    { n: "5", body: <>Click <strong>+Add Custom Destination</strong>.</> },
    { n: "6", body: <>Select <strong>Done</strong>.</> },
    { n: "7", body: <>After all variables have been mapped, select <strong>Apply</strong>.</> },
  ]}
/>

***

# Step 3 — Publish Your Tag

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>In the view of the CJ tag template, confirm all variables you mapped are shown. Click the <strong>Save/Publish</strong> icon.</> },
    { n: "2", body: <>On the pop-up screen, select <strong>Publish To</strong> options <strong>Dev</strong> and <strong>QA</strong>.</> },
    { n: "3", body: <>Select <strong>Publish</strong>.</> },
  ]}
/>

***

# Conversion Tag Properties

The table below covers the description, expected format, and requirement level for each CJ conversion tag property. Additional properties can be leveraged for deeper insights and situational commissioning on CJ's platform — refer to the Additional Template Parameters section below.

<ExpandableParamTable
  params={[
    {
      name: "actionTrackerId",
      description: "A static value provided by CJ. Each action will have a unique actionTrackerId value.",
      required: "Required",
      expandable: true,
      details: {
        type: "Numeric",
        examples: [{ value: "431952" }],
        note: "This value is provided by your CJ Client Integration team.",
      },
    },
    {
      name: "subTotal",
      description: "Order subtotal. Do not include shipping or tax. CJ assumes the amount is in the currency specified in the currency parameter. If you specify a currency other than your functional currency, the system converts the amount using a current conversion rate.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [{ value: "99.99" }, { value: "1409.00" }],
        note: "Recommended to return the subtotal pre-tax and pre-shipping.",
      },
    },
    {
      name: "cjeventOrder",
      description: "Contains the click ID value stored in the cje cookie (see Server-Side Cookie step above). Required for CJ to attribute the conversion back to affiliate partners.",
      required: "Required",
      expandable: false,
    },
    {
      name: "currency",
      description: "Identifies the currency used for the order amount. This three-letter ISO code can be hard-coded into the cj.order object. If no code is specified, prices display in your functional currency. If a blank value is submitted, a transaction error will occur.",
      required: "Required",
      expandable: true,
      details: {
        type: "ISO Currency Code",
        examples: [{ value: "USD" }, { value: "EUR" }, { value: "GBP" }],
        note: "For a full list of supported currencies, visit the CJ Support Center.",
      },
    },
    {
      name: "discount",
      description: "Whole order discount associated with the transaction, in the currency specified in the currency parameter.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [{ value: "50" }, { value: "20.49" }],
      },
    },
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID. A static value provided by CJ.",
      required: "Required",
      expandable: false,
    },
    {
      name: "orderId",
      description: "A unique identifier such as an order number or invoice number. Used to reconcile orders in your system with CJ to validate each sale or lead. Transactions are deduped based on the Order ID and Action Tracker ID values.",
      required: "Required",
      expandable: true,
      details: {
        type: "Alphanumeric",
        format: "Max 96 chars — alphanumeric, dashes, underscores only",
        examples: [{ value: "Order-145683" }, { value: "INV-2024-001" }],
        note: "Value will be truncated after the 96th character. CJ prohibits personally identifiable information such as full or partial email addresses in this field.",
      },
    },
    {
      name: "pageType",
      description: "Should always be conversionConfirmation on transaction/conversion confirmation pages.",
      required: "Required",
      expandable: true,
      details: {
        type: "Alphanumeric",
        allowedValues: [{ value: "conversionConfirmation" }],
      },
    },
    {
      name: "promoCode",
      description: "The coupon or voucher code used in the transaction.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        examples: [{ value: "SAVE20" }, { value: "WELCOME10" }],
        note: "Pass an empty string if no coupon was applied. Omitting this field entirely may cause attribution issues for coupon-based publishers.",
      },
    },
    {
      name: "userId",
      description: "Unique user ID you have assigned to the customer (e.g. membership ID, customer ID). Must not contain any Personally Identifiable Information.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "emailHash",
      description: "SHA-256 hash of the customer's email address. Remove leading/trailing spaces and convert the email address to lowercase before hashing.",
      required: "Optional",
      expandable: false,
    },
  ]}
/>

***

# Item-Level Details

<ExpandableParamTable
  params={[
    {
      name: "List of Product IDs",
      description: "Identifier for each item purchased. A maximum of 100 sets of item-based values is supported per order. Alphanumeric with dashes or underscores only — spaces and other characters are not permitted. Item SKU values must be 100 characters or fewer.",
      required: "Required",
      expandable: true,
      details: {
        type: "Alphanumeric",
        format: "Max 100 chars — alphanumeric, dashes, underscores only",
        note: "A maximum of 100 line items is supported per order.",
      },
    },
    {
      name: "List of Prices",
      description: "Unit price for each individual item. Numeric only — no dollar signs or commas. Do not multiply by quantity (e.g. for two items at $3.00 each, send 3.00 not 6.00). Max 100 line items per order.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [{ value: "13.49" }, { value: "3.00" }],
        note: "The system multiplies unitPrice by quantity to calculate the line total. Do not pre-multiply.",
      },
    },
    {
      name: "List of Quantities",
      description: "Quantity for each item in the transaction. Multiplied by the unit price to determine the line total. Must be a whole number — the quantity field does not recognize decimal amounts (e.g. quantity=1.0 is read as quantity=10).",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        note: "Must be a whole number. Decimal values will be misread by the system.",
      },
    },
    {
      name: "List of Discounts",
      description: "Discount for each line item. The discount is spread across all units: (unitPrice − (discount ÷ quantity)) × quantity. Example: unitPrice=10, quantity=2, discount=5 → per-item amount = 7.50, subtotal = 15.00.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        note: "The discount applies to the total line, not per unit.",
      },
    },
  ]}
/>

***