---
title: Overview (test)
deprecated: false
hidden: true
metadata:
  robots: index
---
# S2S Postback

<SectionWhite anchor="what">
  The Inbound Server-to-Server (S2S) Postback is a server-side tracking method that sends conversion data directly from your server to CJ's tracking servers at the moment a commissionable event occurs. Unlike browser-based tracking, S2S does not rely on a JavaScript tag firing in the user's browser — making it resilient to ad blockers, browser restrictions, and cookie limitations.

  When a qualifying conversion happens, your server fires an HTTP GET request to CJ's tracking endpoint with the order details embedded as query string parameters. CJ receives the call, attributes the event to the correct publisher, and records the commission.
</SectionWhite>

# Why Use S2S Postback?

<SectionWhite anchor="why">
  <FeatureGrid>
    <FeatureWhite icon="🔒" title="No Browser Dependency" description="Tracking fires from your server — not the user's browser. Ad blockers, JavaScript errors, and slow page loads cannot interrupt the conversion call." />

    <FeatureWhite icon="🍪" title="Cookie-Restriction Proof" description="Works independently of browser cookies. Pairing S2S with server-side cjevent storage ensures attribution survives Apple ITP, Firefox ETP, and user-deleted cookies." />

    <FeatureWhite icon="⚡" title="Real-Time Attribution" description="Fire the postback immediately upon order confirmation on your server — no waiting for a page to render or a tag to execute." />

    <FeatureWhite icon="🔁" title="Concurrent Tracking" description="Run S2S alongside the Universal Tag or Data File Import for redundant coverage without replacing your existing setup." />
  </FeatureGrid>
</SectionWhite>

# Tracking Endpoint

<SectionWhite anchor="endpoint">
  All S2S postback calls are sent as HTTP GET requests to the following endpoint:

  ```
  https://www.emjcd.com/u
  ```

  Parameters are passed as a query string. The full structure of the call looks like this:

  ```
  https://www.emjcd.com/u?CID=[CID]&TYPE=[TYPE]&METHOD=S2S&CJEVENT=[CJEVENT]&eventTime=[eventTime]&OID=[OID]&CURRENCY=[CURRENCY]&COUPON=[coupon]&ITEM1=[sku]&AMT1=[unitPrice]&QTY1=[qty]&DCNT1=[itemDiscount]&DISCOUNT=[orderDiscount]&CUST_STATUS=[custStatus]
  ```

  `CID` and `TYPE` are static values provided by CJ. All other parameters must be dynamically populated at the time of conversion.
</SectionWhite>

# Attribution & the cjevent Parameter

<SectionWhite anchor="attribution">
  The `CJEVENT` parameter is the primary attribution signal for S2S tracking. It contains the unique click ID that CJ appended to the affiliate link when the publisher sent the visitor to your site.

  * CJ includes `cjevent` as a URL query parameter on all affiliate links.
  * Your server must capture this value on **every landing page** of your site.
  * Store the value in a **server-side HTTP cookie** named `cje` with a 13-month duration.
  * When a new `cjevent` value arrives (new click), it must **overwrite** the existing cookie value.
  * At conversion, read the `cje` cookie and include its value in the `CJEVENT` parameter of the postback call.
  * If no `CJEVENT` value is available at conversion time, the transaction will not be attributed to a publisher.

  > **Why server-side?** First-party cookies set via JavaScript are subject to Apple ITP and similar browser restrictions, which can reduce cookie lifetime to as little as 7 days. An HTTP cookie set via the `Set-Cookie` response header is not affected by these restrictions.
</SectionWhite>

# Important Implementation Notes

<SectionWhite anchor="notes">
  Review these rules before building your integration:

  * **Do not modify existing tracking** — do not remove or alter any existing CJ tracking solution while integrating S2S unless explicitly instructed by your CJ team. Changes to live tracking can result in missed commissions and require retroactive remediation.
  * **Parameter order doesn't matter** — you can arrange query string parameters in any order.
  * **Parameters are not case-sensitive** — `CJEVENT` and `cjevent` are treated identically.
  * **AMTx is the unit price** — CJ multiplies `AMTx` by `QTYx` to calculate the total for each line item. Do not pass the total.
  * **Do not include shipping or tax** in any amount fields.
  * **OID must be unique** — use alphanumeric characters, dashes, and underscores only. Do not include PII such as email addresses. Values truncate after 96 characters.
  * **Item sets must be sequential** — use `ITEM1`, `ITEM2`, `ITEM3` without gaps. A maximum of 100 item sets per order is supported.
  * **Currency cannot be blank** — passing `CURRENCY=` with no value will cause a transaction error.
  * **DISCOUNT cannot be blank** — if no discount applies, use `DISCOUNT=0` or omit the parameter entirely. Do not pass `DISCOUNT=` with an empty value.
</SectionWhite>
