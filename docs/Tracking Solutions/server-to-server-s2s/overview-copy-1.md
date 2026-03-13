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
https://www.emjcd.com/u?CID=[CID]&TYPE=[TYPE]&METHOD=S2S&CJEVENT=[INBOUNDVALUE]&OID=[OID]&CURRENCY=[CURRENCY]&ITEM1=[itemId]&AMT1=[unitPrice]&QTY1=[quantity]
```

<br />
