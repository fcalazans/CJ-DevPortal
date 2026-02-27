---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
## Implementation Methods

<SectionWhite vanchor="methods">
  <FeatureGrid>
    <FeatureWhite icon="📡" title="Standalone S2S Tracking" description="Replaces browser-based tracking entirely when client-side tracking is unreliable or infeasible" />

    <FeatureWhite
      icon="♾️"
      title="Concurrent S2S Tracking (Recommended)"
      description="
Maintains existing frontend tracking and adds server-side backup for missed conversions"
    />
  </FeatureGrid>
</SectionWhite>

### Implementation Flow

<IntegrationSteps>
  <Step title="Server-Side Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration." />

  <Step title="Page Visit Tags" description="Add the CJ page visit tag to all site pages (homepage, category, product, cart, etc.) to track browsing activity." />

  <Step title="Conversion Tag" description="Add the CJ conversion tag to your order confirmation page to report completed transactions." />

  <Step title="Concurrent Tracking" description="Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag." badge="Recommended" badgeColor="#fbbf24" />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate." />
</IntegrationSteps>

1. **Capture CJEVENT**: When users click affiliate links, CJ appends a unique `CJEVENT` parameter to your landing page URL

2. **Store Tracking Data**: Your server captures and stores the `CJEVENT` value for the duration of the referral period ([See implementation guide](#store-tracking-data))

3. **Send Conversion Data**: Upon conversion, your server sends a postback call directly to CJ's tracking servers

4. **Deduplication**: CJ uses Order ID (OID) to prevent duplicate transactions in concurrent setups

## Required Parameters

export const ParamTable = ({ params }) => (
  <div className="param-table">
    <div className="param-table__header">
      <span>Parameter</span>
      <span>Description</span>
      <span>Required</span>
    </div>
    {params.map(({ name, description, required }) => (
      <div className="param-row" key={name}>
        <code className="param-name">{name}</code>
        <span className="param-description">{description}</span>
				<span className={
  				required === "Required"
    			? "param-badge param-badge--required"
    			: required === "Cross-Channel"
    			? "param-badge param-badge--cross-channel param-badge--tooltip"
    			: "param-badge param-badge--optional"
  				}
  				data-tooltip="Required for Cross-Channel Journey"
>
  {required}
</span>
      </div>
    ))}
  </div>
);

<ParamTable
  params={[
    {
      name: "CID",
      description: "Your CJ Enterprise ID (provided by CJ)",
      required: "Required"
    },
    {
      name: "TYPE",
      description: "Conversion action ID (provided by CJ)",
      required: "Required"
    },
    {
      name: "METHOD",
      description: "S2S",
      required: "Required"
    },
    {
      name: "CJEVENT",
      description: "The cjevent click ID value",
      required: "Required"
    },
   {
      name: "EVENTTIME",
      description: "ISO 8601 - Local time with UTC offset or ISO 8601 - UTC coordinated time",
      required: "Required"
   },
   {
      name: "OID",
      description: "Unique order identifier (no PII)",
      required: "Required"
   },   {
      name: "CURRENCY",
      description: "ISO currency code (e.g., 'USD')",
      required: "Required"
   },   {
      name: "COUPON",
      description: "Coupon/promo code used",
      required: "Recommended"
   },   {
      name: "DISCOUNT",
      description: "Cart-Level discount (e.g. 50% off entire order)",
      required: "Recommended"
   },   {
      name: "AMOUNT",
      description: "Order total (excluding tax/shipping)",
      required: "Required"
    },
  ]}
/>

### EVENTTIME Format

```javascript Local time with UTC offset
yyyy-mm-ddThh24:mm:ss+/-hh:mm 

Example: 2024-05-25T15:53:00-07:00 
```
```javascript UTC coordinated time
yyyy-mm-ddThh24:mm:ss.000Z 

Example: 2024-05-25T17:06:50.000Z
```

## Item-Level Parameters (Recommended)

For granular product tracking and enhanced reporting, include item-level parameters:

<ParamTable
  params={[
    {
      name: "ITEMX",
      description: "Product SKU or identifier",
      required: "Required"
    },
    {
      name: "AMTX",
      description: "Individual item price (pre-tax, pre-shipping)",
      required: "Required"
    },
    {
      name: "QTYX",
      description: "Quantity purchased",
      required: "Required"
}
  ]}
/>

<PreflightNote
  items={[
    "Replace `x` with sequential numbers starting with index 1 when looping through your items array (ITEM1, ITEM2, etc.). For example, if you have 3 items in your order, you would use ITEM1/AMT1/QTY1 for the first item, ITEM2/AMT2/QTY2 for the second item, and ITEM3/AMT3/QTY3 for the third item"
  ]}
/>

## Postback URL Structure

```html
https://www.emjcd.com/u?CID=[CID]&TYPE=[TYPE]&METHOD=S2S&CJEVENT=[INBOUNDVALUE]&OID=[OID]&CURRENCY=[CURRENCY]&ITEM1=[sku]&AMT1=[price]&QTY1=[qty]
```

<br />
