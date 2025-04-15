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