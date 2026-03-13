---
title: test
deprecated: false
hidden: true
icon: far fa-cookie
metadata:
  robots: index
---
<br />

<SectionWhite anchor="overview">
  This guide explains how to implement an HTTP cookie to capture CJ's Click ID
  (cjevent) during redirects — ensuring accurate tracking and conversion reporting
  across your entire affiliate program.
</SectionWhite>

<PreflightNote
  items={[
    "You must have server-side access to read URL parameters and set HTTP response cookies.",
    "Replace .yoursite.com with your actual domain in all cookie configuration examples.",
    "The cookie name cje is required if you are using Google Tag Manager.",
    "Ensure your cookie implementation complies with applicable privacy regulations (GDPR/CCPA)."
  ]}
/>

# Overview

<SectionWhite anchor="overview-detail">
  When a user arrives at your site from a CJ affiliate link, CJ appends a
  <code>cjevent</code> parameter to the URL. Capturing this value server-side
  and storing it in an HTTP cookie gives you a reliable, JavaScript-independent
  method for attribution — even across redirects and multi-step purchase flows.

  <FeatureGrid>
    <FeatureWhite icon="🔄" title="Redirect-Safe Tracking" description="Captures the Click ID at the server level before any client-side scripts execute, so tracking survives complex redirect chains." />

    <FeatureWhite icon="🛒" title="Multi-Step Purchase Support" description="Persists the Click ID across your entire funnel — from landing page through checkout — using a 13-month cookie window." />

    <FeatureWhite icon="🔒" title="First-Party Cookie" description="Set in your own domain context, making it more durable than third-party tracking methods and compatible with modern browser restrictions." />
  </FeatureGrid>
</SectionWhite>

# Implementation

<IntegrationSteps title="Server-Side Cookie Implementation">
  <Step number="01" title="Capture the cjevent Parameter" description="Extract the CJ Click ID from the incoming URL when a user arrives from an affiliate link." badge="Required" />

  <Step number="02" title="Set the HTTP Cookie" description="Store the Click ID in a server-side cookie with the correct name, expiration, and domain attributes." badge="Required" />

  <Step number="03" title="Retrieve Cookie at Conversion" description="Read the stored Click ID from the cookie when a purchase or conversion event occurs." badge="Required" />

  <Step number="04" title="Pass to Conversion Tracking" description="Include the Click ID value in your Universal Tag, API, or Data File conversion call." badge="Required" />
</IntegrationSteps>

## Step 1 — Capture the cjevent Parameter

<SectionWhite anchor="step-capture">
  When a user arrives from a CJ affiliate link, extract the <code>cjevent</code> URL parameter in your server-side code before any redirect occurs.

  <DynamicCodeBlock label="PHP" language="php" snippet={`$clickId = $_GET['cjevent'] ?? null;`} params={[]} />

  <DynamicCodeBlock label="Node.js" language="javascript" snippet={`const clickId = req.query.cjevent || null;`} params={[]} />

  <DynamicCodeBlock label="Python" language="python" snippet={`click_id = request.args.get('cjevent')`} params={[]} />
</SectionWhite>

## Step 2 — Set the HTTP Cookie

<SectionWhite anchor="step-set-cookie">
  Once you have the Click ID, set a cookie with the required attributes. See the
  Cookie Specifications table below for a full breakdown of each attribute.

  <DynamicCodeBlock
    label="PHP"
    language="php"
    snippet={`if ($clickId) {
    setcookie('cje', $clickId, [
        'expires'  => time() + (13 * 30 * 24 * 60 * 60),
        'path'     => '/',
        'domain'   => '.yoursite.com',
        'secure'   => true,
        'httponly' => false,
        'samesite' => 'Lax'
    ]);
}`}
    params={[]}
  />

  <DynamicCodeBlock
    label="Node.js"
    language="javascript"
    snippet={`if (clickId) {
    res.cookie('cje', clickId, {
        maxAge:   13 * 30 * 24 * 60 * 60 * 1000,
        path:     '/',
        domain:   '.yoursite.com',
        secure:   true,
        httpOnly: false,
        sameSite: 'lax'
    });
}`}
    params={[]}
  />

  <DynamicCodeBlock
    label="Python"
    language="python"
    snippet={`if click_id:
    response = make_response(redirect(url_for('home')))
    response.set_cookie(
        'cje',
        click_id,
        max_age  = 13 * 30 * 24 * 60 * 60,
        path     = '/',
        domain   = '.yoursite.com',
        secure   = True,
        httponly = False,
        samesite = 'Lax'
    )
    return response`}
    params={[]}
  />
</SectionWhite>

## Step 3 — Retrieve the Cookie at Conversion

<SectionWhite anchor="step-retrieve">
  When a conversion occurs, read the stored Click ID from the cookie so you can
  pass it to your conversion tracking method.

  <DynamicCodeBlock label="PHP" language="php" snippet={`$storedClickId = $_COOKIE['cje'] ?? null;`} params={[]} />

  <DynamicCodeBlock label="Node.js" language="javascript" snippet={`const storedClickId = req.cookies.cje || null;`} params={[]} />

  <DynamicCodeBlock label="Python" language="python" snippet={`stored_click_id = request.cookies.get('cje')`} params={[]} />
</SectionWhite>

## Step 4 — Pass to Conversion Tracking

<SectionWhite anchor="step-conversion">
  Include the retrieved Click ID in your conversion call. The method depends on
  your integration type.

  <DynamicCodeBlock
    label="Universal Tag (Frontend)"
    language="javascript"
    snippet={`cj.order({
    enterpriseId:  'YOUR_ENTERPRISE_ID',
    orderId:       'ORDER_ID',
    currency:      'USD',
    cjeventOrder:  '<YOUR_CJE_COOKIE_VALUE>'  // Server-rendered cookie value
});`}
    params={[]}
  />
</SectionWhite>

# Cookie Specifications

<SectionWhite anchor="cookie-specs">
  Use the table below as your reference when configuring the cookie in any
  server-side language or framework.

  <ExpandableParamTable
    params={[
      {
        name: "name",
        description: "The cookie name. Use cje — this value is required if you are using Google Tag Manager.",
        required: "Required",
        expandable: false,
        details: {
          type: "String",
          examples: [{ value: "cje" }],
        },
      },
      {
        name: "value",
        description: "The Click ID captured from the cjevent URL parameter on the incoming affiliate link.",
        required: "Required",
        expandable: false,
        details: {
          type: "String",
        },
      },
      {
        name: "expiration",
        description: "How long the cookie persists. CJ recommends 13 months to cover long consideration cycles.",
        required: "Required",
        expandable: true,
        details: {
          type: "Integer (seconds)",
          examples: [
            { value: "13 * 30 * 24 * 60 * 60  // PHP / Python" },
            { value: "13 * 30 * 24 * 60 * 60 * 1000  // Node.js (ms)" },
          ],
          note: "A 13-month window ensures the Click ID persists through long consideration and purchase cycles.",
        },
      },
      {
        name: "domain",
        description: "Your root domain with a leading dot so the cookie is accessible across all subdomains.",
        required: "Required",
        expandable: true,
        details: {
          type: "String",
          examples: [{ value: ".yoursite.com" }],
          note: "The leading dot is required. Without it, the cookie will not be shared across subdomains.",
        },
      },
      {
        name: "path",
        description: "Set to / so the cookie is available on every page of your site.",
        required: "Required",
        expandable: false,
        details: {
          type: "String",
          examples: [{ value: "/" }],
        },
      },
      {
        name: "secure",
        description: "Must be set to true. The cookie will only be transmitted over HTTPS connections.",
        required: "Required",
        expandable: false,
        details: {
          type: "Boolean",
          examples: [{ value: "true" }],
        },
      },
      {
        name: "httpOnly",
        description: "Set to false. The CJ tag scripts require client-side JavaScript access to read the cookie value.",
        required: "Required",
        expandable: true,
        details: {
          type: "Boolean",
          allowedValues: [
            { label: "Required", value: "false" },
          ],
          note: "Setting httpOnly to true will block the CJ Universal Tag from reading the cookie, breaking conversion attribution.",
        },
      },
      {
        name: "sameSite",
        description: "Set to Lax to allow the cookie to be sent on top-level navigations from affiliate links.",
        required: "Required",
        expandable: true,
        details: {
          type: "String",
          allowedValues: [
            { label: "Recommended", value: "Lax" },
            { label: "Avoid", value: "Strict — blocks cross-site affiliate redirects" },
            { label: "Avoid", value: "None — requires additional Secure configuration" },
          ],
        },
      },
    ]}
  />
</SectionWhite>

# Troubleshooting

<SectionWhite anchor="troubleshooting">
  If conversions are not being attributed correctly, work through the following
  checks in order.

  <ExpandableParamTable
    params={[
      {
        name: "cjevent missing from URL",
        description: "The incoming affiliate link does not contain a cjevent parameter. No cookie will be set.",
        required: "Check",
        expandable: true,
        details: {
          note: "Confirm the publisher's affiliate link includes the cjevent parameter. Test by clicking a live link and inspecting the landing URL in your browser.",
        },
      },
      {
        name: "Cookie not appearing in browser",
        description: "The cookie is not being set after the user lands on your site.",
        required: "Check",
        expandable: true,
        details: {
          note: "Open browser DevTools → Application → Cookies. Verify the cje cookie is present with the correct domain, path, and expiry. Check your server logs for errors during the cookie-setting step.",
        },
      },
      {
        name: "Cookie value empty at conversion",
        description: "The cookie exists but returns null or undefined when read during the conversion event.",
        required: "Check",
        expandable: true,
        details: {
          note: "Confirm the domain attribute includes the leading dot and matches the domain serving the conversion page. A mismatch will prevent the cookie from being read.",
        },
      },
      {
        name: "Cookie expired before conversion",
        description: "The cookie was set correctly but expired before the user completed a conversion.",
        required: "Check",
        expandable: true,
        details: {
          note: "Verify your expiration is set to 13 months. Check that your server time is accurate, as clock drift can cause cookies to expire earlier than expected.",
        },
      },
    ]}
  />
</SectionWhite>

<br />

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
