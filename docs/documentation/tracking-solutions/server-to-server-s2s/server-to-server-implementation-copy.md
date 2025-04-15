---
title: Server-to-Server Implementation (COPY)
deprecated: false
hidden: false
metadata:
  robots: index
---
# How S2S Tracking Works

Upon a click on an affiliate link, CJ passes a unique tracking parameter called `CJEVENT` via the landing page URL. Your system captures and stores this value. Upon conversion, your server sends a Server-to-Server (S2S) postback directly to CJ’s tracking server.

In concurrent tracking setups, this S2S postback occurs after the browser-based Universal Tag fires. CJ deduplicates transactions based on `Order ID (OID)` to ensure accurate attribution without duplication.

***

# Required Parameters for Inbound S2S Call

| Postback Property | Description                                                                                                                       | Expected Format | Required            |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------- | ------------------- |
| **CID**           | CJ Enterprise ID provided by CJ. This is a static numeric value.                                                                  | Numeric         | Mandatory           |
| **TYPE**          | Also called Action ID. Each action has a unique TYPE value, such as a sale or a lead.                                             | Numeric         | Mandatory           |
| **METHOD**        | Hardcoded value indicating tracking method. Must be set to `S2S`.                                                                 | `S2S`           | Mandatory           |
| **CJEVENT**       | Value passed in the URL on the landing page. Must be stored and included in the S2S postback. Required for affiliate attribution. | Alphanumeric    | Required when known |
| **EVENTTIME**     | Timestamp of the conversion event. Must use ISO 8601 format. Example (UTC): `2021-05-25T17:06:50.000Z`. Must be URL-encoded.      | ISO 8601        | Mandatory           |
| **OID**           | Unique Order ID. Max 96 characters. Only use alphanumeric characters, dashes, or underscores. No PII.                             | Alphanumeric    | Mandatory           |
| **CURRENCY**      | Currency of the transaction. Must use ISO 4217 alpha-3 code (e.g., USD, EUR).                                                     | ISO 4217        | Mandatory           |
| **COUPON**        | If a coupon is used, pass the code to enable related features. Allowed characters: letters, numbers, dashes, underscores.         | Alphanumeric    | Mandatory           |
| **DISCOUNT**      | Total discount applied to the order. Use `0` if not applicable. Do not pass empty values.                                         | Numeric         | Mandatory           |
| **AMOUNT**        | Total pre-tax, pre-shipping order value. Excludes discounts if `DISCOUNT` is passed.                                              | Numeric         | Mandatory           |

# Item-Level Parameters (Recommended for Granular Tracking)

Passing item-level parameters enables detailed reporting on product performance and enhances tracking precision. These parameters are **required only for advanced actions**.

&#x20;&#x20;
\| Parameter | Description | Format |
\|-----------|-------------|--------|
\| \*\*ITEMx\*\* | Product SKU or item identifier. Replace "x" with sequential numbering (e.g., ITEM1, ITEM2, etc.).\<br>- Use alphanumeric characters, dashes, or underscores\<br>- Must numerically correspond with \`AMTx\` and \`QTYx\` | Alphanumeric |
\| \*\*AMTx\*\* | Price of individual item (pre-tax, pre-shipping, and excluding discounts). Matches the index of \`ITEMx\` and \`QTYx\`. | Numeric |
\| \*\*QTYx\*\* | Quantity purchased per SKU. Must align with \`ITEMx\` and \`AMTx\`. | Numeric |


***

## Important Implementation Notes

* **Capture and Store`CJEVENT`**\
  Must be captured on all landing pages. Store and overwrite it with each new affiliate click.

* **Parameter Flexibility**\
  The order of parameters does not matter. Parameters are not case-sensitive.

* **Exclude Shipping and Tax**\
  Ensure `AMOUNT` and `AMTx` values do not include shipping or tax.

* **Timing in Concurrent Tracking**\
  In concurrent setups, the S2S call should be sent **after** the Universal Tag has fired.

* **Event Time Precision**\
  Use a valid ISO 8601 format for `eventTime` and ensure it is URL-encoded.

* **Currency Handling**\
  Only hardcode `USD` if your site exclusively handles transactions in USD.

***

## Frequent Mistakes to Avoid

* Missing or invalid `CJEVENT` value
* Incorrect or malformed `eventTime`
* Duplicate, invalid, or PII-containing `OID`
* Omitting required parameters (e.g., `CID`, `TYPE`, `AMOUNT`)
* Misalignment or missing item-level parameters (`ITEMx`, `AMTx`, `QTYx`)
* Incorrect timing in concurrent tracking setups

***

<br />



## Example S2S Postback with Item-Level Parameters

[https://www.emjcd.com/u?CID=\[YOUR\_ACCOUNT\_NUMBER\]\&TYPE=\[YOUR\_ACTION\_ID\]\&METHOD=S2S\&CJEVENT=\[INBOUNDVALUE\]\&eventTime=\[purchaseTime\]\&OID=\[OID\]\&CURRENCY=\[CURRENCY\]\&COUPON=\[couponcode\]\&ITEM1=\[ItemSku\]\&AMT1=\[AmountOfItem\]\&QTY1=\[Quantity\]\&DCNT1=\[ItemDiscount\]\&DISCOUNT=\[DiscountAmount](https://www.emjcd.com/u?CID=\[YOUR_ACCOUNT_NUMBER]\&TYPE=\[YOUR_ACTION_ID]\&METHOD=S2S\&CJEVENT=\[INBOUNDVALUE]\&eventTime=\[purchaseTime]\&OID=\[OID]\&CURRENCY=\[CURRENCY]\&COUPON=\[couponcode]\&ITEM1=\[ItemSku]\&AMT1=\[AmountOfItem]\&QTY1=\[Quantity]\&DCNT1=\[ItemDiscount]\&DISCOUNT=\[DiscountAmount)]



***

## Important Implementation Notes

* **Capture and Store`CJEVENT`**\
  Must be captured on all landing pages. Store and overwrite it with each new affiliate click.

* **Parameter Flexibility**\
  The order of parameters does not matter. Parameters are not case-sensitive.

* **Exclude Shipping and Tax**\
  Ensure `AMOUNT` and `AMTx` values do not include shipping or tax.

* **Timing in Concurrent Tracking**\
  In concurrent setups, the S2S call should be sent **after** the Universal Tag has fired.

* **Event Time Precision**\
  Use a valid ISO 8601 format for `eventTime` and ensure it is URL-encoded.

* **Currency Handling**\
  Only hardcode `USD` if your site exclusively handles transactions in USD.

***

## Frequent Mistakes to Avoid

* Missing or invalid `CJEVENT` value
* Incorrect or malformed `eventTime`
* Duplicate, invalid, or PII-containing `OID`
* Omitting required parameters (e.g., `CID`, `TYPE`, `AMOUNT`)
* Misalignment or missing item-level parameters (`ITEMx`, `AMTx`, `QTYx`)
* Incorrect timing in concurrent tracking setups

***

Implementing S2S tracking — either independently or alongside browser-based methods — helps ensure your affiliate tracking remains **accurate**, **resilient**, and **future-proof**, so your marketing efforts are reliably measured and rewarded.