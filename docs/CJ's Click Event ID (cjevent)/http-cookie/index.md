---
title: HTTP Cookie — Server-Side Implementation
deprecated: false
hidden: true
icon: far fa-cookie
metadata:
  robots: index
---
<Cjevent />

***

## Cookie Attributes

Set the following attributes when writing the `cje` cookie. All
attributes are required unless noted.

* name — Must be cje. Required by Google Tag Manager.
* value — The Click ID value from the cjevent URL parameter.
* expires — Set to 13 months (33696000 seconds) to cover the full CJ attribution window. In 
* Node.js, multiply by 1000 since it expects milliseconds.
  domain — Your root domain with a leading dot (e.g., .yoursite.com) so the cookie is available across all subdomains. Omitting the leading dot restricts the cookie to the exact subdomain only.
* path — Set to / to make the cookie available across your entire site.
* secure — Set to true. The cookie is only transmitted over HTTPS.
* httponly — Must be false. The conversion tag reads this cookie value via JavaScript. Setting this to true will prevent the Universal Tag from reading the cookie and break conversion tracking.
* samesite — Set to Lax. Ensures the cookie is sent on affiliate link redirects.
  Sonnet 4.6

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
