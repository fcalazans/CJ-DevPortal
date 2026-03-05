---
title: Implementation (test)
deprecated: false
hidden: true
metadata:
  robots: index
---
# Implementing S2S Postback

This page covers the two parts of the S2S integration: setting up server-side cjevent capture, and building and firing the conversion postback call.

<PreflightNote
  items={[
    "Obtain your Company ID (CID) and Action Tracker ID (TYPE) from your CJ Client Integration Engineer before starting. These are static values that can be hard-coded.",
    "The cjevent URL parameter must be captured on every landing page of your site — not just your homepage. A visitor can arrive on any page via an affiliate link.",
    "Store the cjevent value in a server-side HTTP cookie (Set-Cookie header), not via JavaScript. JavaScript-set cookies are subject to Apple ITP duration limits.",
    "The cje cookie must be updated each time a new cjevent parameter appears in the page URL — always use the most recent click value.",
    "Do not remove or modify any existing CJ tracking while integrating S2S unless explicitly instructed to by your CJ Client Integration Engineer.",
    "Replace all placeholder values with your actual data. Brackets are for illustration only and should not appear in your final code."
  ]}
/>

# Part 1: Server-Side Cookie Setup

## Why Server-Side?

First-party cookies created using JavaScript or `localStorage` are subject to Apple ITP and similar browser restrictions, which can cap cookie duration to as little as 7 days. A cookie set via the HTTP `Set-Cookie` response header from your server is not affected by these restrictions and can persist for the full 13-month referral window.

## Required Cookie Attributes

<ExpandableParamTable
  params={[
    {
      name: "Name",
      description: "The cookie must be named exactly cje. This name is required by CJ's attribution system.",
      required: "Required",
      expandable: false,
      details: { type: "String", examples: [{ value: "cje" }] },
    },
    {
      name: "Value",
      description: "The cjevent token captured from the affiliate link URL. Must be updated each time a new cjevent appears in the landing page URL.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, up to 64 characters",
        examples: [{ value: "656e8fa049ec11ea8237023d0a240612" }],
        note: "Always overwrite the existing cookie value when a new cjevent is present in the URL. The most recent click value takes precedence.",
      },
    },
    {
      name: "Duration",
      description: "The cookie must be set to last 13 months (395 days). This aligns with CJ's referral attribution window.",
      required: "Required",
      expandable: false,
      details: {
        type: "Integer (seconds)",
        examples: [{ value: "86400 * 395  // 395 days in seconds" }],
      },
    },
    {
      name: "Domain",
      description: "Set to your top-level domain so the cookie is accessible across all subdomains of your site.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        examples: [{ value: ".example.com" }],
        note: "Include the leading dot to ensure the cookie is valid across subdomains (e.g., .example.com covers www.example.com and shop.example.com).",
      },
    },
    {
      name: "Path",
      description: "Set to root so the cookie is accessible on all pages of your site.",
      required: "Required",
      expandable: false,
      details: { type: "String", examples: [{ value: "/" }] },
    },
    {
      name: "Secure",
      description: "The Secure attribute must be set. This ensures the cookie is only transmitted over HTTPS.",
      required: "Required",
      expandable: false,
    },
    {
      name: "HttpOnly",
      description: "The HttpOnly attribute must NOT be set. The cookie must remain readable by JavaScript so it can be accessed on the client side if needed.",
      required: "Required",
      expandable: false,
      details: {
        note: "Omit HttpOnly entirely. Setting it would prevent JavaScript from reading the cookie value.",
      },
    },
    {
      name: "SameSite",
      description: "Set to None if the cookie needs to be accessed cross-site. Required when your tracking setup spans multiple domains.",
      required: "Conditionally Required",
      expandable: false,
      details: {
        allowedValues: [
          { label: "Cross-site tracking", value: "SameSite=None" },
          { label: "Same-site only", value: "Omit or SameSite=Lax" },
        ],
        note: "SameSite=None requires the Secure attribute to also be set.",
      },
    },
  ]}
/>

## PHP Implementation

Add the following script to **all pages** of your site except the order confirmation page. It detects the `cjevent` URL parameter and sets the `cje` server-side cookie.

<DynamicCodeBlock
  label="PHP"
  language="php"
  snippet={`<?php
  $cookie_name = "cje";
  $domain = ".{{domain}}"; // Your top-level domain, e.g. ".example.com"

  // Normalize parameter keys to lowercase to handle any casing
  $_GET_lower = array_change_key_case($_GET, CASE_LOWER);
  $cjevent = $_GET_lower["cjevent"];

  if ($cjevent) {
    // 86400 seconds/day * 395 days = 13-month duration
    setcookie($cookie_name, $cjevent, time() + (86400 * 395), "/", $domain, true, false);
  }
?>`}
  params={[
    { key: "domain", fallback: "example.com" },
  ]}
/>

## Java / JEE Implementation

In a Java/JEE environment, add the following `Filter` to **all URL paths** in your application. Register it in `web.xml` as shown below.

<DynamicCodeBlock
  label="Java"
  language="java"
  snippet={`public class CJCookieServletFilter implements Filter {

  @Override
  public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
      throws IOException, ServletException {
    try {
      if (response instanceof HttpServletResponse) {
        HttpServletResponse httpServletResponse = (HttpServletResponse) response;
        String cjevent = getCJEventValue(request);

        if (cjevent != null && !cjevent.isEmpty()) {
          long expirationInSeconds = 395L * 24 * 60 * 60; // 13 months
          StringBuilder cookieString = new StringBuilder("cje=" + cjevent + "; ");
          appendToCookie(cookieString, "Path", "/");
          appendToCookie(cookieString, "Domain", ".example.com"); // Your domain
          appendToCookie(cookieString, "Expires", getExpirationDate(expirationInSeconds * 1000));
          appendToCookie(cookieString, "Max-Age", String.valueOf(expirationInSeconds));
          cookieString.append("Secure; SameSite=None");
          httpServletResponse.addHeader("Set-Cookie", cookieString.toString());
        }
      }
    } catch (Throwable ignored) {}
    chain.doFilter(request, response);
  }

  private String getCJEventValue(ServletRequest request) {
    for (Map.Entry<String, String[]> entry : request.getParameterMap().entrySet()) {
      if ("cjevent".equals(entry.getKey().toLowerCase())) {
        if (entry.getValue().length > 0) {
          return entry.getValue()[0];
        }
      }
    }
    return null;
  }

  private void appendToCookie(StringBuilder cookie, String key, String value) {
    cookie.append(key + "=" + value + "; ");
  }

  private String getExpirationDate(long expirationInMilliseconds) {
    Date expirationDate = new Date();
    expirationDate.setTime(expirationDate.getTime() + expirationInMilliseconds);
    DateFormat df = new SimpleDateFormat("EEE, dd MMM yyyy HH:mm:ss zzz", java.util.Locale.US);
    df.setTimeZone(TimeZone.getTimeZone("GMT"));
    return df.format(expirationDate);
  }

  @Override public void init(FilterConfig filterConfig) {}
  @Override public void destroy() {}
}`}
  params={[]}
/>

<DynamicCodeBlock
  label="web.xml"
  language="xml"
  snippet={`<web-app xmlns="http://java.sun.com/xml/ns/javaee" version="2.5">
  <filter>
    <filter-name>CJCookieServletFilter</filter-name>
    <filter-class>CJCookieServletFilter</filter-class>
  </filter>
  <filter-mapping>
    <filter-name>CJCookieServletFilter</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>
</web-app>`}
  params={[]}
/>

***

# Part 2: Conversion Postback Call

## Postback URL Structure

When a conversion occurs, your server reads the `cje` cookie and fires the following HTTP GET request:

<DynamicCodeBlock
  label="S2S Postback URL"
  language="bash"
  snippet={`https://www.emjcd.com/u?CID={{cid}}&TYPE={{type}}&METHOD=S2S&CJEVENT=[cje_cookie_value]&eventTime=[ISO8601_timestamp]&OID=[order_id]&CURRENCY=USD&COUPON=[coupon_code]&ITEM1=[sku_1]&AMT1=[unit_price_1]&QTY1=[quantity_1]&DCNT1=[item_discount_1]&DISCOUNT=[order_discount]&CUST_STATUS=[New|Return|Lapsed]`}
  params={[
    { key: "cid",  fallback: "YOUR_CID" },
    { key: "type", fallback: "YOUR_ACTION_ID" },
  ]}
/>

## Parameter Reference

<ExpandableParamTable
  params={[
    {
      name: "CID",
      description: "Your CJ-assigned Company ID. This value is static and can be hard-coded for all calls from your program.",
      required: "Required",
      expandable: false,
      details: {
        type: "Integer",
        examples: [{ value: "CID=2539845" }],
        note: "Provided by your CJ Client Integration Engineer. Found in the Action table in your integration instructions.",
      },
    },
    {
      name: "TYPE",
      description: "The CJ-assigned Action Tracker ID identifying the specific commissionable action being tracked. Also referred to as the Action ID in CJ Account Manager.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        examples: [{ value: "TYPE=123456" }],
        note: "Your program may have multiple actions (e.g., a sale and a lead), each with a different TYPE value. Pass the TYPE corresponding to the action being tracked in each call.",
      },
    },
    {
      name: "METHOD",
      description: "Identifies the tracking method. Must always be set to S2S for server-to-server postback calls.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        examples: [{ value: "METHOD=S2S" }],
        note: "This value is static and should be hard-coded in all calls.",
      },
    },
    {
      name: "CJEVENT",
      description: "The unique CJ click ID captured from the affiliate landing page URL and stored in the cje cookie. Required for publisher attribution.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, up to 64 characters",
        examples: [{ value: "CJEVENT=XBMn0HYfI5Ky3Yt6AU7I" }],
        note: "Read from the cje server-side cookie at the time of conversion. Must always reflect the most recent click value — when a new affiliate link is clicked, the cookie value must be overwritten. If CJEVENT is not available at conversion time, the transaction will not be attributed to a publisher.",
      },
    },
    {
      name: "EVENTTIME",
      description: "The date and time the conversion occurred. Allows you to specify an event timestamp rather than relying on CJ's receipt time.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 8601 — must be URL encoded",
        examples: [
          { value: "eventTime=2018-09-15T15%3A53%3A00%2D07%3A00" },
          { value: "eventTime=2020-10-26T17%3A06%3A50%2E000Z" },
        ],
        note: "If omitted, CJ uses the time the call is received. If the value is malformed, the transaction errors. If sent as empty, CJ uses receipt time. Timestamps more than 24 hours in the future will cause a transaction error.",
      },
    },
    {
      name: "OID",
      description: "Your unique Order ID or confirmation identifier for the transaction. Used to cross-reference your system with CJ's records.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, dashes, and underscores only. Max 96 characters.",
        examples: [{ value: "OID=145683" }, { value: "OID=ORD-2024-001234" }],
        note: "Do not include special characters, spaces, or PII such as email addresses. Values are truncated after 96 characters.",
      },
    },
    {
      name: "CURRENCY",
      description: "ISO 4217 three-letter currency code for the transaction. Applies to all AMTx values in the call.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 4217 three-letter code",
        examples: [{ value: "CURRENCY=USD" }, { value: "CURRENCY=GBP" }],
        note: "Do not pass a blank value — CURRENCY= with no value will cause a transaction error. If omitted, CJ records the amount in your program's functional currency. If a currency other than your functional currency is passed, CJ converts the amount using the current exchange rate.",
      },
    },
    {
      name: "COUPON",
      description: "The coupon or promo code applied to the order. Enables coupon-level reporting and lets you control which coupons are commissionable.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        format: "Letters, numbers, dashes, and underscores only. Multiple codes separated by commas.",
        examples: [{ value: "COUPON=SAVE20" }, { value: "COUPON=SPRING25,LOYALTY10" }],
        note: "Omit this parameter if no coupon was applied.",
      },
    },
    {
      name: "DISCOUNT",
      description: "Whole order discount amount applied to the transaction.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [{ value: "DISCOUNT=12.99" }, { value: "DISCOUNT=0" }],
        note: "If no discount applies, use DISCOUNT=0 or omit the parameter. Do not pass DISCOUNT= with an empty value — this will cause a transaction error. For item-level discounts, use DCNTx instead.",
      },
    },
    {
      name: "CUST_STATUS",
      description: "Indicates the customer's purchase history status. Enables segmentation-based commissioning and reporting.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { label: "No purchase in 2+ years", value: "New" },
          { label: "Purchased within 1 year", value: "Return" },
          { label: "No purchase in 1 year", value: "Lapsed" },
        ],
        examples: [{ value: "CUST_STATUS=Return" }],
      },
    },
  ]}
/>

## Item-Level Parameters

Item-level parameters use an indexed naming pattern — `ITEM1`, `AMT1`, `QTY1` for the first item, `ITEM2`, `AMT2`, `QTY2` for the second, and so on. The sequence must be unbroken (no gaps in the numbering). A maximum of 100 item sets is supported per order.

<ExpandableParamTable
  params={[
    {
      name: "ITEMx",
      description: "The SKU or product identifier for the line item. Must have a corresponding AMTx and QTYx with the same index number.",
      required: "Required per item",
      expandable: true,
      details: {
        type: "String",
        format: "Alphanumeric, dashes, and underscores only. Max 100 characters. No spaces or special characters.",
        examples: [
          { value: "ITEM1=sku-3214" },
          { value: "ITEM2=productB_v2" },
        ],
        note: "SKU values must match the format and values in your CJ product catalog exactly for item-based commissions to function correctly. Do not include 'x' literally — replace it with the item index number (1, 2, 3...).",
      },
    },
    {
      name: "AMTx",
      description: "The pre-tax, pre-shipping unit price for the corresponding ITEMx. CJ multiplies this value by QTYx to calculate the total for that line item.",
      required: "Required per item",
      expandable: true,
      details: {
        type: "Decimal",
        format: "Numbers and decimal point only. No dollar signs, commas, or negative values.",
        examples: [
          { value: "AMT1=13.49" },
          { value: "AMT2=29.99" },
        ],
        note: "Pass the unit price of a single item — not the line total. CJ handles the multiplication. If a discount is applied and you are not using the DISCOUNT parameter, pass the post-discount unit price here. If a particular action always has a zero unit price, you may hard-code AMTx=0.",
      },
    },
    {
      name: "QTYx",
      description: "The quantity purchased for the corresponding ITEMx. Must be a positive whole number.",
      required: "Required per item",
      expandable: true,
      details: {
        type: "Integer",
        format: "Positive integers ≥ 1 only. No decimals or commas.",
        examples: [
          { value: "QTY1=3" },
          { value: "QTY2=1" },
        ],
        note: "Maximum of 100 ITEMx/AMTx/QTYx sets per order.",
      },
    },
    {
      name: "DCNTx",
      description: "Item-level discount applied to the corresponding ITEMx line. Applies to the total for that line item across all units.",
      required: "Optional",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [
          { value: "DCNT1=4.99" },
          { value: "DCNT2=0" },
        ],
        note: "If no item discount applies, use DCNTx=0 or omit the parameter for that item. The discount index must correspond to the ITEMx it applies to. Can be used in combination with the DISCOUNT (whole order) parameter.",
      },
    },
  ]}
/>

## Complete Call Examples

<DynamicCodeBlock
  label="Simple Order — Single Item"
  language="bash"
  snippet={`https://www.emjcd.com/u?CID={{cid}}&TYPE={{type}}&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-03-15T14%3A30%3A00Z&OID=Order-145683&CURRENCY=USD&COUPON=SAVE20&ITEM1=productA&AMT1=49.99&QTY1=1&DISCOUNT=0&CUST_STATUS=New`}
  params={[
    { key: "cid",  fallback: "YOUR_CID" },
    { key: "type", fallback: "YOUR_ACTION_ID" },
  ]}
/>

<DynamicCodeBlock
  label="Multi-Item Order with Discounts"
  language="bash"
  snippet={`https://www.emjcd.com/u?CID={{cid}}&TYPE={{type}}&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-03-15T14%3A30%3A00Z&OID=Order-145684&CURRENCY=USD&COUPON=SPRING25&ITEM1=sku-001&AMT1=29.99&QTY1=2&DCNT1=5.00&ITEM2=sku-002&AMT2=14.99&QTY2=1&DCNT2=0&DISCOUNT=10.00&CUST_STATUS=Return`}
  params={[
    { key: "cid",  fallback: "YOUR_CID" },
    { key: "type", fallback: "YOUR_ACTION_ID" },
  ]}
/>

<DynamicCodeBlock
  label="Lead Action (No Item Data)"
  language="bash"
  snippet={`https://www.emjcd.com/u?CID={{cid}}&TYPE={{type}}&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-03-15T14%3A30%3A00Z&OID=Lead-78901&CURRENCY=USD&ITEM1=lead&AMT1=0&QTY1=1`}
  params={[
    { key: "cid",  fallback: "YOUR_CID" },
    { key: "type", fallback: "YOUR_LEAD_ACTION_ID" },
  ]}
/>

# Verifying Your Integration

<SectionWhite anchor="verify">
  Work with your CJ Client Integration Engineer to validate your S2S setup before going live. During validation, confirm the following:

  **Cookie capture** — confirm the `cje` cookie is being set correctly on landing pages by inspecting the `Set-Cookie` response header. Verify the cookie name, domain, duration, Secure flag, and that it is updated on repeat clicks.

  **Postback call structure** — confirm that all required parameters are present and populated with real values. Check that `CJEVENT` is reading from the `cje` cookie rather than being hard-coded or left empty.

  **CJ receipt** — after firing a test call, confirm that the transaction appears in CJ's Commission Detail report or is acknowledged by your CJ engineer. Processing typically completes within an hour.

  **No duplicate parameters** — verify that your existing CJ tracking solution is still intact and that S2S is running as an additional concurrent method, not a replacement.
</SectionWhite>
