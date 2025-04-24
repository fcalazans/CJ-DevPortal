---
title: HTTP (Response) Cookie setup for tracking
deprecated: false
hidden: false
metadata:
  robots: index
---
This guide explains how to implement a HTTP cookie to capture CJ's Click ID during redirects ensuring accurate tracking and reporting of conversions.

## Overview

HTTP cookies provide a reliable mechanism for capturing and storing CJ's Click ID when users are redirected from affiliate links to your website. This method is especially valuable for:

* Maintaining tracking across redirects
* Handling scenarios where client-side JavaScript might not execute reliably
* Supporting conversion attribution in multi-step purchase flows

## Implementation Steps

1. **Capture the Click ID parameter**

When users arrive at your domain from a CJ affiliate link, they'll have a URL parameter containing the click ID named **cjevent**. First, extract this parameter in your server-side code:

```php PHP
// Example using PHP
$clickId = $\_GET\['cjevent'] ?? null;
```
```node Node.js
Example using Node.js/Express
const clickId = req.query.cjevent || null;
```
```python Python
// Example using Python/Flask\
click\_id = request.args.get('cjevent')\`
```

2. **Set the HTTP cookie**

Once you've captured the click ID, set a cookie with appropriate attributes:

```php PHP
// Example using PHP
if ($clickId) {
    setcookie('cje', $clickId, [
        'expires' => time() + (30 * 24 * 60 * 60), // 30 days
        'path' => '/',
        'domain' => '.yoursite.com', // Include subdomain with leading dot
        'secure' => true,
        'httponly' => true,
        'samesite' => 'Lax'
    ]);
}
```
```Text Node.js
// Example using Node.js/Express
if (clickId) {
    res.cookie('cje', clickId, {
        maxAge: 30 * 24 * 60 * 60 * 1000, // 30 days in milliseconds
        path: '/',
        domain: '.yoursite.com', // Include subdomain with leading dot
        secure: true,
        httpOnly: true,
        sameSite: 'lax'
    });
}
```
```python Python
```

3. **Retrieve cookie value during conversion**

When a conversion occurs, retrieve the Click ID from the HTTP cookie:

```Text PHP
// Example using PHP
$storedClickId = $_COOKIE['cje'] ?? null;
```
```node Node.js
// Example using Node.js/Express
const storedClickId = req.cookies.cje || null;
```
```python Python
// Example using Python/Flask
stored_click_id = request.cookies.get('cje')
```

4. **Include in Conversion Tracking**

Include the retrieved Click ID in your conversion tracking call:

```javascript JavaScript
<script type="text/javascript">
    cj.order({
        // Other conversion parameters
  			...
        'cjeventOrder': '<cjeCookie>' // Dynamic server-side value
    }
)
</script>
```