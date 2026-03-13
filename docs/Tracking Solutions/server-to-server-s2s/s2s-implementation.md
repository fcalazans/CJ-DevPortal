---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
# Implementing Server-to-Server (S2S) Postback

<PreflightNote
  items={[
    "Obtain your Company ID (CID) and Action Tracker ID (TYPE) from your CJ Client Integration Engineer before starting. These are static values that can be hard-coded.",
    "Parameter order doesn't matter — you can arrange query string parameters in any order.",
    "Do not remove or modify any existing CJ tracking while integrating S2S unless explicitly instructed to by your CJ Client Integration Engineer.",
    "Replace all placeholder values with your actual data. Brackets are for illustration only and should not appear in your final code."
  ]}
/>

## S2S Postback Structure

<DynamicCodeBlock
  label="Server-to-Server"
  snippet={`https://www.emjcd.com/u?CID={{cid}}&TYPE={{type}}&METHOD=S2S&CJEVENT=[cje_cookie_value]&eventTime=[ISO8601_timestamp]&OID=[order_id]&CURRENCY=USD&COUPON=[coupon_code]&ITEM1=[sku_1]&AMT1=[unit_price_1]&QTY1=[quantity_1]&DCNT1=[item_discount_1]&DISCOUNT=[order_discount]&CUST_STATUS=[New|Return|Lapsed]`}
  params={[
    { key: "cid",  fallback: "{cid}" },
    { key: "type", fallback: "{type}" },
  ]}
/>

## S2S Parameters

<br />

<ExpandableParamTable
  params={[
    {
      name: "CID",
      description: "Your CJ-assigned Company ID. This value is static and can be hard-coded for all calls from your program.",
      required: "Required",
      expandable: false,
      details: {
        type: "Integer",
        examples: [{ value: "CID=2539845" }],
        note: "Provided by your CJ Client Integration Engineer. Found in the Action table in your integration instructions.",
      },
    },
    {
      name: "TYPE",
      description: "The CJ-assigned Action Tracker ID identifying the specific commissionable action being tracked. Also referred to as the Action ID in CJ Account Manager.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        examples: [{ value: "TYPE=123456" }],
        note: "Your program may have multiple actions (e.g., a sale and a lead), each with a different TYPE value. Pass the TYPE corresponding to the action being tracked in each call.",
      },
    },
    {
      name: "METHOD",
      description: "Identifies the tracking method. Must always be set to S2S for server-to-server postback calls.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        examples: [{ value: "METHOD=S2S" }],
        note: "This value is static and should be hard-coded in all calls.",
      },
    },
    {
      name: "CJEVENT",
      description: "The unique CJ click ID captured from the affiliate landing page URL and stored in the cje cookie. Required for publisher attribution.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, up to 64 characters",
        examples: [{ value: "CJEVENT=XBMn0HYfI5Ky3Yt6AU7I" }],
        note: "Read from the cje server-side cookie at the time of conversion. Must always reflect the most recent click value — when a new affiliate link is clicked, the cookie value must be overwritten. If CJEVENT is not available at conversion time, the transaction will not be attributed to a publisher.",
      },
    },
    {
      name: "EVENTTIME",
      description: "The date and time the conversion occurred. Allows you to specify an event timestamp rather than relying on CJ's receipt time.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 8601 — must be URL encoded",
        examples: [
          { value: "eventTime=2018-09-15T15%3A53%3A00%2D07%3A00" },
          { value: "eventTime=2020-10-26T17%3A06%3A50%2E000Z" },
        ],
        note: "If omitted, CJ uses the time the call is received. If the value is malformed, the transaction errors. If sent as empty, CJ uses receipt time. Timestamps more than 24 hours in the future will cause a transaction error.",
      },
    },
    {
      name: "OID",
      description: "Your unique Order ID or confirmation identifier for the transaction. Used to cross-reference your system with CJ's records.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, dashes, and underscores only. Max 96 characters.",
        examples: [{ value: "OID=145683" }, { value: "OID=ORD-2024-001234" }],
        note: "Do not include special characters, spaces, or PII such as email addresses. Values are truncated after 96 characters.",
      },
    },
    {
      name: "CURRENCY",
      description: "ISO 4217 three-letter currency code for the transaction. Applies to all AMTx values in the call.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-letter code",
        examples: [{ value: "CURRENCY=USD" }, { value: "CURRENCY=GBP" }],
        note: "Do not pass a blank value — CURRENCY= with no value will cause a transaction error. If omitted, CJ records the amount in your program's functional currency. If a currency other than your functional currency is passed, CJ converts the amount using the current exchange rate.",
      },
    },
    {
      name: "COUPON",
      description: "The coupon or promo code applied to the order. Enables coupon-level reporting and lets you control which coupons are commissionable.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "Letters, numbers, dashes, and underscores only. Multiple codes separated by commas.",
        examples: [{ value: "COUPON=SAVE20" }, { value: "COUPON=SPRING25,LOYALTY10" }],
        note: "Omit this parameter if no coupon was applied.",
      },
    },
    {
      name: "DISCOUNT",
      description: "Whole order discount amount applied to the transaction.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [{ value: "DISCOUNT=12.99" }, { value: "DISCOUNT=0" }],
        note: "If no discount applies, use DISCOUNT=0 or omit the parameter. Do not pass DISCOUNT= with an empty value — this will cause a transaction error. For item-level discounts, use DCNTx instead.",
      },
    },
    {
      name: "CUST_STATUS",
      description: "Indicates the customer's purchase history status. Enables segmentation-based commissioning and reporting.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { label: "No purchase in 2+ years", value: "New" },
          { label: "Purchased within 1 year", value: "Return" },
          { label: "No purchase in 1 year", value: "Lapsed" },
        ],
        examples: [{ value: "CUST_STATUS=Return" }],
      },
    },
  ]}
/>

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
https://www.emjcd.com/u?CID=[CID]&TYPE=[TYPE]&METHOD=S2S&CJEVENT=[INBOUNDVALUE]&OID=[OID]&CURRENCY=[CURRENCY]&ITEM1=[itemId]&AMT1=[unitPrice]&QTY1=[quantity]
```

<br />
