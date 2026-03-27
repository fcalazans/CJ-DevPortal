---
title: Testing & Validation
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  title: Testing & Validating S2S Tracking | CJ Integration Docs
  description: >-
    Learn how to test, validate, and troubleshoot Server-to-Server (S2S)
    tracking with CJ. Covers S2S call parameters, concurrent tracking setup,
    deduplication logic, and step-by-step test link generation.
  keywords:
    - S2S tracking
    - server-to-server tracking
    - CJ affiliate tracking
    - cjevent parameter
    - concurrent tracking
    - order deduplication
    - commissionable subtotal
    - tag testing
    - S2S call parameters
    - affiliate conversion tracking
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

## S2S Call Examples

An S2S call is a server-to-server HTTP request containing parameters that CJ uses to
attribute and process transactions. The request is sent as a query string to CJ's endpoint.

```text Simple Action / Single Order
https://www.emjcd.com/u?CID={{cid}}&TYPE={{type}}&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-03-15T14%3A30%3A00Z&OID=Order-145683&CURRENCY=USD&COUPON=SAVE20&ITEM1=productA&AMT1=49.99&QTY1=1&DISCOUNT=0&CUST_STATUS=New
```
```text Multi-Item Order w/ discounts
https://www.emjcd.com/u?CID={{cid}}&TYPE={{type}}&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-03-15T14%3A30%3A00Z&OID=Order-145684&CURRENCY=USD&COUPON=SPRING25&ITEM1=sku-001&AMT1=29.99&QTY1=2&DCNT1=5.00&ITEM2=sku-002&AMT2=14.99&QTY2=1&DCNT2=0&DISCOUNT=10.00&CUST_STATUS=Return
```
```Text Lead Action (No Item Data)
https://www.emjcd.com/u?CID={{cid}}&TYPE={{type}}&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-03-15T14%3A30%3A00Z&OID=Lead-78901&CURRENCY=USD&ITEM1=lead&AMT1=0&QTY1=1
```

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

<Callout icon="✅">
  CJ's servers will send a `received` response upon a successfully transmitted S2S call.
</Callout>


<PreflightNote
  items={[
    "Clear all browser cookies before starting a test session.",
    "Disable any Ad Blockers that may interfere with tracking requests.",
    "Use Incognito Mode with Developer Tools open (F12 → Network tab).",
    "Have your test URL ready — provided by your CIE or generated via Account → Tag Testing."
  ]}
/>

<br />