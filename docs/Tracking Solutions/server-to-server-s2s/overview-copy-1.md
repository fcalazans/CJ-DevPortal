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

### Standalone S2S Tracking

Replace browser-based tracking entirely with server-side implementation. Use this method when client-side tracking is unreliable or when maximum data accuracy is required.

### Concurrent S2S Tracking (Recommended)

Deploy S2S tracking alongside existing browser-based methods for comprehensive coverage. This approach:

* Maintains existing frontend tracking

* Adds server-side backup for missed conversions

* Provides redundancy without duplication through Order ID deduplication

### Implementation Flow

1. **Capture CJEVENT**: When users click affiliate links, CJ appends a unique `CJEVENT` parameter to your landing page URL

2. **Store Tracking Data**: Your server captures and stores the `CJEVENT` value for the duration of the referral period ([See implementation guide](#store-tracking-data))

3. **Send Conversion Data**: Upon conversion, your server sends a postback call directly to CJ's tracking servers

4. **Deduplication**: CJ uses Order ID (OID) to prevent duplicate transactions in concurrent setups

## Required Parameters

<br />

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
      description: "Your CJ Enterprise ID.",
      required: "Required"
    },
    {
      name: "TYPE",
      description: "Type of page. See Page Types table below.",
      required: "Required for Cross-Channel Journey"
    },
    {
      name: "METHOD",
      description: "Marketing channel source.",
      required: "Required for Cross-Channel Journey"
    },
    {
      name: "CJEVENT",
      description: "Cart subtotal. Applicable on cart pages only.",
      required: "Optional"
    },
   {
      name: "EVENTTIME",
      description: "Cart subtotal. Applicable on cart pages only.",
      required: "Optional"
   },
   {
      name: "OID",
      description: "Cart subtotal. Applicable on cart pages only.",
      required: "Optional"
   },   {
      name: "CURRENCY",
      description: "Cart subtotal. Applicable on cart pages only.",
      required: "Optional"
   },   {
      name: "COUPON",
      description: "Cart subtotal. Applicable on cart pages only.",
      required: "Optional"
   },   {
      name: "DISCOUNT",
      description: "Cart subtotal. Applicable on cart pages only.",
      required: "Optional"
   },   {
      name: "AMOUNT",
      description: "Cart subtotal. Applicable on cart pages only.",
      required: "Optional"
    },
  ]}
/>

### Mandatory Parameters

| Parameter   | Description                                    | Format       | Example                             |
| ----------- | ---------------------------------------------- | ------------ | ----------------------------------- |
| `CID`       | Your CJ Enterprise ID (static value)           | Numeric      | `1234567`                           |
| `TYPE`      | Action ID for the specific conversion type     | Numeric      | `89`                                |
| `METHOD`    | Tracking method identifier                     | String       | `S2S`                               |
| `CJEVENT`   | Unique tracking identifier from affiliate link | Alphanumeric | `XBMn0HYfI5Ky3Yt6AU7I`              |
| `EVENTTIME` | Conversion timestamp                           | ISO 8601     | `2024-05-25T15%3A53%3A00%2D07%3A00` |
| `OID`       | Unique Order ID for the transaction            | Alphanumeric | `ORDER_12345`                       |
| `CURRENCY`  | Transaction currency                           | ISO 4217     | `USD`                               |
| `COUPON`    | Coupon code used (if applicable)               | Alphanumeric | `SAVE20`                            |
| `DISCOUNT`  | Total discount amount applied                  | Numeric      | `10.00`                             |
| `AMOUNT`    | Pre-tax, pre-shipping order total              | Numeric      | `99.99`                             |

### Parameter Details

#### CJEVENT

* **Critical**: Must be captured from every affiliate link click

* **Storage**: Store for the entire referral period

* **Updates**: New clicks overwrite previous CJEVENT values

* **Required**: Essential for affiliate attribution

#### EVENTTIME

Supports two ISO 8601 formats:

**Local time with UTC offset:**

```javascript Local time with UTC offset
yyyy-mm-ddThh24:mm:ss+/-hh:mm 

Example: 2024-05-25T15:53:00-07:00 
```
```javascript UTC coordinated time
yyyy-mm-ddThh24:mm:ss.000Z 

Example: 2024-05-25T17:06:50.000Z
```

#### OID (Order ID)

* **Uniqueness**: Must be unique for each transaction

* **Characters**: Alphanumeric, dashes, underscores only

* **Length**: Maximum 96 characters

* **Privacy**: No personally identifiable information (PII)

#### AMOUNT vs DISCOUNT

* **AMOUNT**: Order total before tax and shipping

* **DISCOUNT**: If using DISCOUNT parameter, exclude discounts from AMOUNT

* **Zero Discounts**: Use `DISCOUNT=0` or omit parameter entirely

## Item-Level Parameters (Optional)

For granular product tracking and enhanced reporting, include item-level parameters:

| Parameter | Description                                   | Format       |
| --------- | --------------------------------------------- | ------------ |
| `ITEMx`   | Product SKU or identifier                     | Alphanumeric |
| `AMTx`    | Individual item price (pre-tax, pre-shipping) | Numeric      |
| `QTYx`    | Quantity purchased                            | Numeric      |

> 🚧 Sequential Numbering
>
> Replace `x` with sequential numbers starting with index 1 when looping through your items array (ITEM1, ITEM2, etc.). For example, if you have 3 items in your order, you would use ITEM1/AMT1/QTY1 for the first item, ITEM2/AMT2/QTY2 for the second item, and ITEM3/AMT3/QTY3 for the third item.

<PreflightNote
  items={[
"Replace `x` with sequential numbers starting with index 1 when looping through your items array (ITEM1, ITEM2, etc.). For example, if you have 3 items in your order, you would use ITEM1/AMT1/QTY1 for the first item, ITEM2/AMT2/QTY2 for the second item, and ITEM3/AMT3/QTY3 for the third item."
  ]}
/>

<br />

## Postback URL Structure

```Text Advanced (Item Level)
https://www.emjcd.com/u?CID=1234567&TYPE=89&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-05-25T15%3A53%3A00%2D07%3A00&OID=ORDER_12345&CURRENCY=USD&COUPON=SAVE20&DISCOUNT=10.00&AMOUNT=99.99&ITEM1=SKU123&AMT1=49.99&QTY1=1&ITEM2=SKU456&AMT2=49.99&QTY2=1
```
```text Simple (Order Subtotal Only)

https://www.emjcd.com/u?CID=1234567&TYPE=89&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-05-25T15%3A53%3A00%2D07%3A00&OID=ORDER_12345&CURRENCY=USD&COUPON=SAVE20&DISCOUNT=10.00&AMOUNT=99.99 

```

### Development

* [ ] Implement CJEVENT capture on all landing pages

* [ ] Set HTTP Response Cookie to capture CJEVENT

* [ ] Build postback URL construction logic

* [ ] Implement proper URL encoding for all parameters

* [ ] Add error handling and retry logic for failed postbacks

### Testing

* [ ] Test CJEVENT capture and storage

* [ ] Verify postback URL construction

* [ ] Test with sample conversion data

* [ ] Validate parameter formatting (especially EVENTTIME)

* [ ] Test concurrent tracking deduplication (if applicable)

### Production

* [ ] Monitor postback success rates

* [ ] Set up logging for debugging

* [ ] Implement alerting for failed postbacks

* [ ] Regular validation of tracking accuracy
