---
title: HTTP Cookie — Server-Side Implementation
deprecated: false
hidden: true
icon: far fa-cookie
metadata:
  robots: index
---
**Capture CJ's Click ID and store it in a server-side HTTP cookie to ensure accurate conversion attribution across redirects and multi-step purchase flows.**

***

## What is cjevent?

When a user clicks a CJ affiliate link and lands on your site, CJ
appends a `cjevent` parameter to the URL containing a unique Click ID.
This value identifies the affiliate click that drove the visit and must
be captured and stored to attribute any resulting conversion back to
the correct publisher.

**Example URL:**

```
https://www.yoursite.com/?cjevent=abc123xyz
```

Capture this value as soon as the user lands, before any redirects
occur. Store it in a cookie named `cje` so it persists through the
user's session and is available when a conversion is recorded.

***

## Cookie Attributes

Set the following attributes when writing the `cje` cookie. All
attributes are required unless noted.

<ExpandableParamTable
  params={[
    {
      name: "name",
      description: "Must be cje. Required by Google Tag Manager.",
      required: "Required",
      expandable: false
    },
    {
      name: "value",
      description: "The Click ID value from the cjevent URL parameter.",
      required: "Required",
      expandable: false
    },
    {
      name: "expires",
      description: "Set to 13 months to cover the full CJ attribution window.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        format: "Seconds from now",
        examples: [{ value: "33696000  (13 × 30 × 24 × 60 × 60)" }],
        note: "Node.js expects milliseconds — multiply by 1000."
      }
    },
    {
      name: "domain",
      description: "Your root domain with a leading dot so the cookie is available across all subdomains.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        examples: [{ value: ".yoursite.com" }],
        note: "Omitting the leading dot restricts the cookie to the exact subdomain only."
      }
    },
    {
      name: "path",
      description: "Set to / to make the cookie available across your entire site.",
      required: "Required",
      expandable: false
    },
    {
      name: "secure",
      description: "Set to true. The cookie is only transmitted over HTTPS.",
      required: "Required",
      expandable: false
    },
    {
      name: "httponly",
      description: "Must be false. The conversion tag reads this cookie value via JavaScript.",
      required: "Required",
      expandable: true,
      details: {
        type: "Boolean",
        allowedValues: [
          { label: "Required — allows JavaScript to read the cookie", value: "false" }
        ],
        note: "Setting this to true will prevent the Universal Tag from reading the cookie and break conversion tracking."
      }
    },
    {
      name: "samesite",
      description: "Set to Lax. Ensures the cookie is sent on affiliate link redirects.",
      required: "Required",
      expandable: false
    }
  ]}
/>

***

<br />

## Implementation Examples

The examples below show how to capture the `cjevent` parameter and
set the `cje` cookie. Replace `.yoursite.com` with your actual domain.

<DynamicCodeBlock
  label="PHP | Java | web.xml"
  language="php"
  snippet={`// ─── PHP ────────────────────────────────────────────────
<?php
$clickId = $_GET['cjevent'] ?? null;

if ($clickId) {
    setcookie('cje', $clickId, [
        'expires'  => time() + 33696000,
        'path'     => '/',
        'domain'   => '.{{domain}}',
        'secure'   => true,
        'httponly' => false,
        'samesite' => 'Lax'
    ]);
}
?>


// ─── Java (Servlet) ──────────────────────────────────────
String clickId = request.getParameter("cjevent");

if (clickId != null && !clickId.isEmpty()) {
    Cookie cjeCookie = new Cookie("cje", clickId);
    cjeCookie.setMaxAge(33696000);
    cjeCookie.setPath("/");
    cjeCookie.setDomain(".{{domain}}");
    cjeCookie.setSecure(true);
    // HttpOnly is false by default in Java Servlet API
    response.addCookie(cjeCookie);
}


// ─── web.xml ─────────────────────────────────────────────
<!-- Add to your web.xml to enforce Secure and SameSite globally -->
<session-config>
    <cookie-config>
        <name>cje</name>
        <domain>.{{domain}}</domain>
        <path>/</path>
        <secure>true</secure>
        <http-only>false</http-only>
        <max-age>33696000</max-age>
    </cookie-config>
</session-config>

<!-- Note: SameSite is not natively supported in web.xml.
     Set it programmatically in your servlet filter instead. -->`}
  params={[
    { key: "domain", fallback: "yoursite.com" }
  ]}
/>

<br />

```php
<?php
    $cookie_name = "cje";
    $domain = ".example.com"; // use your domain, for instance ".example.com"
    $_GET_lower = array_change_key_case($_GET, CASE_LOWER);
    $cjevent = $_GET_lower["cjevent"];
    if ($cjevent) {
        setcookie($cookie_name, $cjevent, time() + (86400 * 395), "/", $domain, true, false);
    }
?>
```
```Text Java
String clickId = request.getParameter("cjevent");



if (clickId != null && !clickId.isEmpty()) {
    Cookie cjeCookie = new Cookie("cje", clickId);
    cjeCookie.setMaxAge(33696000);
    cjeCookie.setPath("/");
    cjeCookie.setDomain(".{{domain}}");
    cjeCookie.setSecure(true);
    // HttpOnly is false by default in Java Servlet API
    response.addCookie(cjeCookie);
}

```
```Text Web.xml
<!-- Add to your web.xml to enforce Secure and SameSite globally -->
<session-config>
    <cookie-config>
        <name>cje</name>
        <domain>.{{domain}}</domain>
        <path>/</path>
        <secure>true</secure>
        <http-only>false</http-only>
        <max-age>33696000</max-age>
    </cookie-config>
</session-config>
```

<br />
