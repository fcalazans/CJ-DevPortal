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

```Text PHP
// Example using PHP
$clickId = $\_GET\['cjevent'] ?? null;
```
```Text Node.js
// Example using Node.js/Express\
const clickId = req.query.cjevent || null;
```
```python Python
// Example using Python/Flask\
click\_id = request.args.get('cjevent')\`
```

2. **Set the HTTP cookie**

Once you've captured the click ID, set a cookie with appropriate attributes: