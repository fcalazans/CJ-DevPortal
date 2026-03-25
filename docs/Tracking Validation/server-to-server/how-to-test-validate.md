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

<SectionWhite anchor="overview">
  Server-to-Server (S2S) tracking allows your server to send transaction or lead data directly
  to CJ's servers without relying on a browser pixel. It can be used as a standalone or
  supplementary tracking method depending on your program's needs.
</SectionWhite>

<IntegrationSteps title="When to Use S2S Tracking">
  <Step number="01" title="Primary Tracking" description="Use S2S as your sole tracking method when you prefer backend tracking over a client-side pixel." badge="Standalone" badgeColor="#38bdf8" />

  <Step number="02" title="Concurrent Tracking" description="Run S2S alongside your frontend pixel as a backup to capture transactions missed due to browser restrictions (e.g., ITP)." badge="Recommended" badgeColor="#fbbf24" />

  <Step number="03" title="In-App Tracking" description="Use S2S for mobile apps or environments where frontend pixels cannot fire." badge="Mobile" badgeColor="#a78bfa" />
</IntegrationSteps>

***

## How Concurrent S2S Tracking Works

<SectionWhite anchor="how-concurrent-works">
  Concurrent tracking runs alongside your default frontend integration. If a transaction is
  missed due to browser restrictions or technical errors, the S2S call ensures it is still
  recorded by CJ.
</SectionWhite>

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

<SectionWhite anchor="components">
  An S2S call is a server-to-server HTTP request containing parameters that CJ uses to
  attribute and process transactions. The request is sent as a query string to CJ's endpoint.
</SectionWhite>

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

<SectionWhite anchor="testing">
  Testing confirms that your integration is functioning correctly before launch. Your Client
  Integration Engineer (CIE) will assist you throughout this process. You can create a test
  link in your CJ Account Manager under <strong>Account → Tag Testing</strong>, or ask your
  CIE to provide one for your staging or production environment.
</SectionWhite>

<PreflightNote
  items={[
    "Clear all browser cookies before starting a test session.",
    "Disable any Ad Blockers that may interfere with tracking requests.",
    "Use Incognito Mode with Developer Tools open (F12 → Network tab).",
    "Have your test URL ready — provided by your CIE or generated via Account → Tag Testing."
  ]}
/>

<IntegrationSteps title="Steps to Place a Test Order">
  <Step number="01" title="Open the Test URL" description="Open your test link in an incognito browser window with the Network tab visible." badge="Required" badgeColor="#34d399" />

  <Step number="02" title="Build a Representative Cart" description="Add multiple items with varying quantities (e.g., 1 of X, 2 of Y, 3 of Z). Include sale items and coupon codes to verify discount logic." badge="Required" badgeColor="#34d399" />

  <Step number="03" title="Complete the Purchase" description="Proceed to checkout and complete the transaction. Once redirected to the confirmation page, search for 'emjcd' in the Network tab." badge="Required" badgeColor="#34d399" />

  <Step number="04" title="Verify the Network Request" description="Confirm that the request to emjcd.com returns a 200 response. This indicates a successful pixel fire." badge="Required" badgeColor="#34d399" />

  <Step number="05" title="Share Results with Your CIE" description="Share the confirmation page URL or a Network tab screenshot with your CIE. They will look up the order in CJ's system and confirm it was received and processed." badge="Required" badgeColor="#34d399" />
</IntegrationSteps>

### Testing for Lead Actions

<SectionWhite anchor="lead-testing">
  If you track leads instead of sales, replicate the user flow that triggers your lead tag
  and provide the Order ID (OID) or lead identifier generated when the tag fires. Your CIE
  will confirm successful receipt on CJ's end.
</SectionWhite>

***

## Validating S2S Calls

<SectionWhite anchor="validating">
  When validating concurrent S2S tracking, compare the S2S server call and the frontend pixel
  call for the same Order ID. Both should report matching order-level data, confirming that
  the two methods are in agreement and attributing the same transaction correctly.
</SectionWhite>

<PreflightNote
  items={[
    "Compare the S2S call and the frontend pixel call for the same Order ID.",
    "Order-level fields — AMOUNT, CURRENCY, COUPON — should match across both calls.",
    "S2S calls will include additional backend-specific parameters such as method=S2S and eventTime that do not appear in the frontend pixel.",
    "Consistent data across both calls confirms parity and correct attribution."
  ]}
/>

***

## Tracking Additional Parameters

<SectionWhite anchor="additional-parameters">
  CJ supports many vertical-specific parameters that can be used for custom reporting or
  commissioning. Your CIE will recommend which parameters best suit your program, provide
  expected parameter names and accepted value formats, and confirm that CJ's system is
  receiving and recording the values correctly after test orders are placed.
</SectionWhite>

<br />
