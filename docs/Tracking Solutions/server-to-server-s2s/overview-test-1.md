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

# How It Works

<SectionWhite anchor="how">
  S2S tracking relies on two sequential steps: capturing the CJ click ID when a visitor lands on your site, and sending it back to CJ when a conversion occurs.

  <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
    <TrackingMethod icon="🔗" title="1. Capture the Click ID" description="When a publisher sends a visitor to your site, CJ appends a unique cjevent value to the landing page URL. Your server captures this value and stores it in a server-side cookie named cje with a 13-month duration." />

    <TrackingMethod icon="💾" title="2. Persist Across Sessions" description="The cje cookie must be set at the server level (HTTP Set-Cookie header) — not via JavaScript — so it survives Apple ITP and other browser restrictions. Update the value each time a new cjevent appears." />

    <TrackingMethod icon="📤" title="3. Fire on Conversion" description="When the customer completes a purchase, your server reads the cje cookie value and fires an HTTP GET request to CJ's tracking endpoint, including the cjevent, order details, and item data." />

    <TrackingMethod icon="✅" title="4. CJ Attributes the Sale" description="CJ's tracking server receives the call, matches the cjevent to the originating publisher click, records the commission, and returns an HTTP 200 response." />
  </div>
</SectionWhite>

# Integration Steps

<IntegrationSteps title="Getting Started with S2S Postback">
  <Step title="Get Your CID and Action IDs from CJ" description="Obtain your Company ID (CID) and Action Tracker ID (TYPE) from your CJ Client Integration Engineer. These are static values unique to your program." href="/docs/s2s-postback/implementation" />

  <Step title="Implement Server-Side Cookie Capture" description="Add server-side logic to all landing pages that detects the cjevent URL parameter and stores it in an HTTP cookie named cje with a 13-month duration." href="/docs/s2s-postback/implementation#cookie" />

  <Step title="Build the Postback URL" description="Construct the S2S tracking URL with your CID, TYPE, CJEVENT, and order detail parameters. Dynamically populate OID, AMTx, ITEMx, and QTYx at the time of conversion." href="/docs/s2s-postback/implementation#postback-url" />

  <Step title="Fire the Call on Conversion" description="On your order confirmation server logic, read the cje cookie and fire the completed postback URL as an HTTP GET request to CJ's tracking endpoint." href="/docs/s2s-postback/implementation#firing" />

  <Step title="Validate with Your CJ Engineer" description="Work with your CJ Client Integration Engineer to verify that calls are reaching CJ's servers, parameters are populated correctly, and conversions appear in reporting." href="/docs/s2s-postback/implementation#verification" />

  <Step title="Add Concurrent Tracking" description="Pair S2S with the Universal Tag or Data File Import for redundant coverage across browser and server channels." badge="Recommended" badgeColor="#fbbf24" href="/docs/universal-tag/overview" />
</IntegrationSteps>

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
