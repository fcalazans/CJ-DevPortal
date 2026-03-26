---
title: Testing & Validation
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  robots: index
---
# Validating and Troubleshooting Server-to-Server (S2S) Tracking

## Overview

Server-to-Server (S2S) tracking allows your server to send transaction or lead data directly
to CJ's servers without relying on a browser pixel. It can be used as a standalone or
supplementary tracking method depending on your program's needs.

***

## How Concurrent S2S Tracking Works

Concurrent tracking runs alongside your default frontend integration. If a transaction is
missed due to browser restrictions or technical errors, the S2S call ensures it is still
recorded by CJ.

<PreflightNote
  items={[
    "The cjevent value must be stored server-side and passed with every S2S call.",
    "Your server should send S2S calls in real time, or daily with all attributed CJ transactions.",
    "CJ automatically deduplicates transactions by Order ID (OID): if the OID already exists for that action, the transaction is ignored; if it does not exist within the past 120 days, it is processed as new.",
    "On day 121, any duplicate OID will be treated as a new transaction."
  ]}
/>

***

## Components of an S2S Call

An S2S call is a server-to-server HTTP request containing parameters that CJ uses to
attribute and process transactions. The request is sent as a query string to CJ's endpoint.

<DynamicCodeBlock
  label="Simple Action (no item-level data)"
  language="http"
  snippet={`method=S2S&DISCOUNT=5.00&AMOUNT=10&CID={{CID}}&signature={{signature}}&cjevent={{cjevent}}&TYPE={{TYPE}}&eventTime=2025-10-29T12%3A59%3A11%2B00%3A00&CURRENCY=USD&OID={{OID}}&COUPON=FIVEOFF`}
  params={[
    { key: "CID",       fallback: "1234567" },
    { key: "signature", fallback: "9ee39f394d21a7f4848ab78a78da00c3" },
    { key: "cjevent",   fallback: "06c9d7f9b4c611f082dd00ff0a1ajepwm" },
    { key: "TYPE",      fallback: "12345" },
    { key: "OID",       fallback: "654321" },
  ]}
/>

<DynamicCodeBlock
  label="Advanced Action (includes item-level data)"
  language="http"
  snippet={`method=S2S&DISCOUNT=5.00&AMOUNT=1391.07&CID={{CID}}&signature={{signature}}&cjevent={{cjevent}}&TYPE={{TYPE}}&eventTime=2025-10-29T12%3A59%3A11%2B00%3A00&CURRENCY=USD&OID={{OID}}&COUPON=FIVEOFF&item2=50167465&qty2=1&item1=50167464&qty1=1&amt2=686.61&dcnt2=132.22&amt1=704.46&dcnt1=135.64`}
  params={[
    { key: "CID",       fallback: "1234567" },
    { key: "signature", fallback: "9ee39f394d21a7f4848ab78a78da00c3" },
    { key: "cjevent",   fallback: "06c9d7f9b4c611f082dd00ff0a1ajepwm" },
    { key: "TYPE",      fallback: "12345" },
    { key: "OID",       fallback: "654321" },
  ]}
/>

***

## S2S Call Parameters

<ExpandableParamTable
  params={[
    {
      name: "method",
      description: "Identifies the call as an S2S request. Must always be set to S2S.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        format: "Fixed value",
      },
    },
    {
      name: "CID",
      description: "Your CJ Advertiser ID. A static value unique to your CJ account.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        format: "Numeric string",
      },
    },
    {
      name: "TYPE",
      description: "The Action Tracker ID for the action being reported. Provided by CJ.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        format: "Numeric string",
      },
    },
    {
      name: "OID",
      description: "A unique identifier for the order or lead. Used by CJ to deduplicate transactions.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, dashes, and underscores only",
        examples: [
          { value: "ORDER-00123" },
          { value: "INV_987654" },
        ],
        note: "Truncated after 96 characters. Do not include PII. Spaces and special characters are not permitted. Transactions with the same OID within 120 days are deduplicated.",
      },
    },
    {
      name: "AMOUNT",
      description: "The order total in the currency specified. Do not include shipping or tax.",
      required: "Required",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: "89.99" },
          { value: "1391.07" },
        ],
      },
    },
    {
      name: "cjevent",
      description: "The CJ Event ID stored server-side from the user's affiliate click. Used to attribute the transaction to the correct CJ event.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        note: "Read this value from your server-side cookie. If the value is not present, omit the parameter entirely — do not pass an empty string.",
      },
    },
    {
      name: "signature",
      description: "An HMAC-SHA256 signature used to authenticate the S2S request. Generated using your shared secret key.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Hexadecimal string",
        note: "Provided by CJ. Contact your Client Integration Engineer for your signature key and generation instructions.",
      },
    },
    {
      name: "eventTime",
      description: "The timestamp of the transaction in ISO 8601 format.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 8601 (URL-encoded)",
        examples: [
          { value: "2025-10-29T12%3A59%3A11%2B00%3A00" },
        ],
        note: "URL-encode the timestamp before passing it. Defaults to the time CJ receives the call if omitted.",
      },
    },
    {
      name: "CURRENCY",
      description: "Three-letter ISO 4217 currency code for the transaction amount.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217",
        examples: [
          { value: "USD" },
          { value: "GBP" },
          { value: "EUR" },
        ],
        note: "Defaults to your account's functional currency if omitted.",
      },
    },
    {
      name: "DISCOUNT",
      description: "Discount amount applied to the whole order.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numeric, max 2 decimal places",
        examples: [
          { value: "5.00" },
          { value: "10" },
        ],
      },
    },
    {
      name: "COUPON",
      description: "The coupon or voucher code applied to the transaction.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: "FIVEOFF" },
          { value: "SAVE20" },
        ],
        note: "Leave empty or omit if no coupon was used.",
      },
    },
  ]}
/>

***

## Testing Your Integration

<GetTestLink />

<CommissionableSubtotal />

<PreflightNote
  items={[
    "Clear all browser cookies before starting a test session.",
    "Disable any Ad Blockers that may interfere with tracking requests.",
    "Use Incognito Mode with Developer Tools open (F12 → Network tab).",
    "Have your test URL ready — provided by your CIE or generated via Account → Tag Testing."
  ]}
  />


<Callout icon="✅">
  CJ's servers will send a `received` response upon a successful S2S call.
</Callout>
