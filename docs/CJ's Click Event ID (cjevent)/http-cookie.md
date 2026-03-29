---
title: HTTP Cookie — Server-Side Implementation
deprecated: false
hidden: true
icon: far fa-cookie
link:
  new_tab: false
metadata:
  title: Server-Side Cookie Implementation | CJ Integration Guide
  description: >-
    Learn how to implement the CJ server-side cje cookie. Covers required cookie
    attributes, 13-month expiration, and code examples in PHP and Java.
  keywords:
    - cje cookie
    - server-side cookie
    - cjevent parameter
    - CJ click ID
    - cookie attributes
    - PHP cookie implementation
    - Java cookie filter
    - affiliate tracking cookie
  robots: index
---
<Cjevent />

***

## Cookie Attributes

Set the following attributes when writing the `cje` cookie. All
attributes are required unless noted.

* **name** — Must be cje. Required by Google Tag Manager.
* **value** — The Click ID value from the cjevent URL parameter.
* **expires** — Set to 13 months (33696000 seconds) to cover the full CJ attribution window.
* **domain** — Your root domain with a leading dot (e.g., .yoursite.com) so the cookie is available across all subdomains. Omitting the leading dot restricts the cookie to the exact subdomain only.
* **path** — Set to / to make the cookie available across your entire site.
* **secure** — Set to true. The cookie is only transmitted over HTTPS.
* **httponly** — Must be false. The conversion tag reads this cookie value via JavaScript. Setting this to true will prevent the Universal Tag from reading the cookie and break conversion tracking.
* **samesite** — Set to Lax. Ensures the cookie is sent on affiliate link redirects.
  Sonnet 4.6

***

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
```java Java
public class CJCookieServletFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        try {
            if (response instanceof HttpServletResponse) {
                HttpServletResponse httpServletResponse = (HttpServletResponse)response;
                String cjevent = getCJEventValue(request);
                if (cjevent != null && !cjevent.isEmpty()) {
                    long expirationInSeconds = 395L * 24 * 60 * 60;
                    StringBuilder cookieString = new StringBuilder("cjevent_sc=" + cjevent + "; ");
                    appendToCookie(cookieString, "Path", "/");
                    appendToCookie(cookieString, "Domain", "localhost"); // use your domain, for instance ".example.com"
                    appendToCookie(cookieString, "Expires", getExpirationDate(expirationInSeconds * 1000));
                    appendToCookie(cookieString, "Max-Age", String.valueOf(expirationInSeconds));
                    cookieString.append("Secure; SameSite=None");
                    httpServletResponse.addHeader("Set-Cookie", cookieString.toString());
                }
            }
        } catch(Throwable ignored) {
        }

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
        Date expirationDate= new Date();
        expirationDate.setTime (expirationDate.getTime() + expirationInMilliseconds);
        DateFormat df = new SimpleDateFormat("EEE, dd MMM yyyy HH:mm:ss zzz", java.util.Locale.US);
        df.setTimeZone(TimeZone.getTimeZone("GMT"));
        return df.format(expirationDate);
    }

    @Override
    public void init(FilterConfig filterConfig) { }

    @Override
    public void destroy() { }
}
```
```xml Web.xml
<web-app xmlns="http://java.sun.com/xml/ns/javaee"
         version="2.5">

    <filter>
        <filter-name>CJCookieServletFilter</filter-name>
        <filter-class>CJCookieServletFilter</filter-class>
    </filter>

    <filter-mapping>
        <filter-name>CJCookieServletFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

</web-app>
```

<br />
