---
title: Server-to-Server Implementation
deprecated: false
hidden: false
metadata:
  robots: index
---
# How S2S Tracking Works

Upon a click on an affiliate link, CJ passes a unique tracking parameter called `CJEVENT` via the landing page URL. Your system captures and stores this value. Upon conversion, your server sends a Server-to-Server (S2S) postback directly to CJ’s tracking server.

In concurrent tracking setups, this S2S postback occurs after the browser-based Universal Tag fires. CJ deduplicates transactions based on `Order ID (OID)` to ensure accurate attribution without duplication.

### Required Parameters for Inbound S2S Call

| Postback Property | Description & Examples                                                                                                                                                                                                                                                                                                                                                                                | Expected Format       | Requisite           |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | ------------------- |
| CID               | This value is set to your CJ Enterprise ID, which is a static value provided by CJ.                                                                                                                                                                                                                                                                                                                   | Numeric               | Mandatory           |
| TYPE              | This is also called an Action ID in the Account Manager, which is a static value provided by CJ. Each action will have a unique TYPE value. Your account may have multiple actions, such as a sale and a lead, and each will be referenced by a different TYPE value.                                                                                                                                 | Numeric               | Mandatory           |
| METHOD            | Hardcoded value indicating tracking method for Server to Server. Must be set to “S2S” in the Server to Server postback URL.                                                                                                                                                                                                                                                                           | S2S                   | Mandatory           |
| CJEVENT           | Example: CJEVENT=XBMn0HYfI5Ky3Yt6AU7I. This value is provided by CJ in a URL parameter on the customer’s landing page. It must be stored and resubmitted in the server to server postback call. The value must be stored for the duration of the action’s referral period. When there is a new link click, a new CJEVENT value will be provided on the landing page and must overwrite the old value. | Alphanumeric          | Required when known |
| EVENTTIME         | This value is to state the desired event date in the S2S call query string. If the date is malformed or more than 24 hours in the future, the transaction will error out. If sent but empty, we’ll use the received timestamp. Must be in ISO 8601 format and URL encoded. Example: eventTime=2021-05-25T17%3A06%3A50%2E000Z                                                                          | ISO 8601              | Mandatory           |
| OID               | Unique alphanumeric Order ID for the transaction or event. Include only alphanumeric characters, dashes, or underscores. Do not include special characters or spaces. This value truncates after 96 characters and is used to cross-reference with CJ’s system. PII such as email addresses is prohibited.                                                                                            | Alphanumeric          | Mandatory           |
| CURRENCY          | Currency of the value in the AMTx or AMOUNT parameter. If a blank value is submitted (e.g., CURRENCY=), a transaction error will occur.                                                                                                                                                                                                                                                               | ISO 4217 alpha 3 code | Mandatory           |
| COUPON            | If a coupon is used, this enables coupon control features and reporting. This field supports letters, numbers, dashes, and underscores. Multiple codes can be passed, separated by commas.                                                                                                                                                                                                            | Alphanumeric          | Mandatory           |
| DISCOUNT          | Total amount of discount applied to the order. If not applicable, use DISCOUNT=0 or omit the parameter. Do not pass DISCOUNT= without a value.                                                                                                                                                                                                                                                        | Numeric               | Mandatory           |
| AMOUNT            | The pre-tax, pre-shipping sales amount of the order. If using DISCOUNT, do not subtract it from AMOUNT.                                                                                                                                                                                                                                                                                               | Numeric               | Mandatory           |

<br />

### Item-Level Parameters (Recommended for Granular Tracking)

Passing item-level parameters enables detailed reporting on product performance and enhances your tracking precision. These parameters are required **only for advanced actions**.

***

### Item-Level Parameter Reference

| Parameter | Description & Notes                                                                                                                                                                                        | Format       |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| **ITEMx** | Product SKU or item identifier. Replace "x" with sequential numbering (e.g., ITEM1, ITEM2, etc.). Use alphanumeric characters, dashes, or underscores. Must correspond numerically with `AMTx` and `QTYx`. | Alphanumeric |
| **AMTx**  | Individual item price amount (pre-tax, pre-shipping, and excluding discounts). Numerically matches `ITEMx` and `QTYx`.                                                                                     | Numeric      |
| **QTYx**  | Quantity of items purchased per SKU. Must align numerically with `ITEMx` and `AMTx`.                                                                                                                       | Numeric      |

***

### Example S2S Postback Call (with Item-Level Parameters)

[https://www.emjcd.com/u?CID=\[YOUR\_ACCOUNT\_NUMBER\]\&TYPE=\[YOUR\_ACTION\_ID\]\&METHOD=S2S\&CJEVENT=\[INBOUNDVALUE\]\&eventTime=\[purchaseTime\]\&OID=\[OID\]\&CURRENCY=\[CURRENCY\]\&COUPON=\[couponcode\]\&ITEMx=\[ItemSku\]\&AMTx=\[AmountOfItem\]\&QTYx=\[Quantity\]\&DCNTx=\[ItemDiscount\]\&DISCOUNT=\[DiscountAmount](https://www.emjcd.com/u?CID=\[YOUR_ACCOUNT_NUMBER]\&TYPE=\[YOUR_ACTION_ID]\&METHOD=S2S\&CJEVENT=\[INBOUNDVALUE]\&eventTime=\[purchaseTime]\&OID=\[OID]\&CURRENCY=\[CURRENCY]\&COUPON=\[couponcode]\&ITEMx=\[ItemSku]\&AMTx=\[AmountOfItem]\&QTYx=\[Quantity]\&DCNTx=\[ItemDiscount]\&DISCOUNT=\[DiscountAmount)]

> Replace `x` with a number (e.g., ITEM1, AMT1, QTY1, etc.) for each individual item in the order.

<br />

### Important Implementation Notes

* **Capture and Store`CJEVENT`**\
  Must be captured on all landing pages and updated with each new affiliate click.

* **Parameter Flexibility**\
  The order of parameters in the postback does not matter. Parameters are not case-sensitive.

* **Exclude Shipping and Tax**\
  Ensure that shipping and tax amounts are not included in the `AMOUNT` parameter.

* **Timing for Concurrent Tracking**\
  In concurrent setups, send the S2S call **after** the browser-based Universal Tag fires.

* **Event Time Precision**\
  Use proper ISO 8601 formatting for the `eventTime` value and ensure it is URL encoded.

* **Currency Hardcoding**\
  Only hardcode `USD` if your site exclusively handles transactions in USD.

***

### Frequent Mistakes to Avoid

* Missing `CJEVENT` value
* Incorrect or improperly formatted `EVENTTIME`
* Duplicate, invalid, or PII-containing `OID`
* Omitting or incorrectly populating mandatory parameters
* Misalignment or missing item-level parameters (`ITEMx`, `AMTx`, `QTYx`)
* Incorrect timing of S2S postback in concurrent tracking setups

***

Implementing S2S tracking—either independently or concurrently—positions your brand to maintain **resilient**, **accurate**, and **future-proof** affiliate tracking, ensuring your marketing efforts are reliably measured and properly rewarded.