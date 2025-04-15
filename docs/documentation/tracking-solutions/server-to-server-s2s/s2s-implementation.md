---
title: Server-to-Server Implementation
deprecated: false
hidden: false
metadata:
  robots: index
---
# How S2S Tracking Works

Upon a click on an affiliate link, CJ passes a unique tracking parameter called `CJEVENT` via the landing page URL. Your system captures and stores this value. Upon conversion, your server sends a Server-to-Server (S2S) postback directly to CJ’s tracking server.In concurrent tracking setups, this S2S postback occurs after the browser-based Universal Tag fires. CJ deduplicates transactions based on `Order ID (OID)` to ensure accurate attribution without duplication.***

# Required Parameters for Inbound S2S Call

&#x20;&#x20;

Below is a list of required parameters for a successful Server-to-Server call to CJ:

\| \*\*Postback Property\*\* | \*\*Description\*\* | \*\*Expected Format\*\* | \*\*Required\*\* |
\|-----------------------|------------------|----------------------|--------------|
\| \*\*CID\*\* | Your CJ Enterprise ID, provided by CJ. This is a static numeric value. | Numeric | Mandatory |
\| \*\*TYPE\*\* | Also known as Action ID in the Account Manager. Each action (e.g., sale or lead) has a unique TYPE value. | Numeric | Mandatory |
\| \*\*METHOD\*\* | Hardcoded tracking method indicator. Must be set to \`S2S\`. | \`S2S\` | Mandatory |
\| \*\*CJEVENT\*\* | - Passed via the landing page URL\<br>- Must be stored and included in the postback\<br>- Must be updated on new clicks\<br>- Required for affiliate attribution | Alphanumeric | Required when known |
\| \*\*EVENTTIME\*\* | Specifies the event timestamp in the call. \<br>\<br>\*\*Two valid formats:\*\*\<br>\<br>\*\*Local time with UTC offset\*\*:  \<br>\`yyyy-mm-ddThh:mm:ss+/-hh:mm\`\<br>Ex: \`eventTime=2021-05-25T15%3A53%3A00%2D07%3A00\`\<br>\<br>\*\*UTC time with Z-suffix\*\*:\<br>\`yyyy-mm-ddThh:mm:ss.Z\`\<br>Ex: \`eventTime=2021-05-25T17%3A06%3A50%2E000Z\`\<br>\<br>Must be URL-encoded | ISO 8601 format | Mandatory |
\| \*\*OID\*\* | Unique Order ID (alphanumeric, max 96 characters).\<br>Should not include PII or special characters.\<br>Used to deduplicate and validate the transaction. | Alphanumeric | Mandatory |
\| \*\*CURRENCY\*\* | Currency of the transaction amount (AMOUNT or AMTx). Must use the ISO 4217 alpha-3 code (e.g., USD, EUR).\<br>Blank values will cause errors. | ISO 4217 code | Mandatory |
\| \*\*COUPON\*\* | Used to enable coupon-related reporting and rules.\<br>Supports multiple codes separated by commas.\<br>Allowed characters: letters, numbers, dashes, and underscores. | Alphanumeric | Mandatory |
\| \*\*DISCOUNT\*\* | Total discount applied to the order.\<br>If not applicable, use \`DISCOUNT=0\` or remove the parameter entirely.\<br>Passing an empty value (e.g., \`DISCOUNT=\`) will cause an error. | Numeric | Mandatory |
\| \*\*AMOUNT\*\* | Pre-tax, pre-shipping order amount.\<br>Do not include discounts if DISCOUNT is passed separately. | Numeric | Mandatory |