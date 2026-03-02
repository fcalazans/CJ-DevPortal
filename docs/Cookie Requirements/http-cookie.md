---
title: HTTP Cookie
deprecated: false
hidden: true
icon: far fa-cookie
metadata:
  robots: index
---
<SectionWhite anchor="plugin">
  This guide explains how to implement an HTTP cookie to capture CJ's Click ID during redirects, which ensures accurate tracking and conversion reporting.
</SectionWhite>

# Overview

<SectionWhite anchor="plugin">
   <FeatureGrid>
    <FeatureWhite icon="📡" title="Standalone S2S Tracking" description="Replaces browser-based tracking entirely when client-side tracking is unreliable or infeasible" />

    <FeatureWhite
      icon="♾️"
      title="Concurrent S2S Tracking (Recommended)"
      description="
Maintains existing frontend tracking and adds server-side backup for missed conversions"
    />
  </FeatureGrid>


  HTTP cookies provide a reliable mechanism for capturing and storing the Click ID when users are redirected from affiliate links to your website. This method is especially valuable for:

  * Maintaining tracking across redirects
  * Handling scenarios where client-side JavaScript might not execute reliably
  * Supporting conversion attribution in multi-step purchase flows
</SectionWhite>

# Implementation Steps

<SectionWhite anchor="plugin">
  1. **Capture the CJEVENT parameter**

  When users arrive at your domain from a CJ affiliate link, they'll have a URL parameter containing the CJ's Event ID named **cjevent**. First, extract this parameter in your server-side code:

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

  Once you've captured the Click ID, set a cookie with appropriate attributes:

  ```php PHP
  // Example using PHP
  if ($clickId) {
      setcookie('cje', $clickId, [
          'expires' => time() + (13 * 30 * 24 * 60 * 60), // 13 months
          'path' => '/',
          'domain' => '.yoursite.com', // Include subdomain with leading dot
          'secure' => true,
          'httponly' => false,
          'samesite' => 'Lax'
      ]);
  }
  ```
  ```node Node.js
  // Example using Node.js/Express
  if (clickId) {
      res.cookie('cje', clickId, {
          maxAge: 13 * 30 * 24 * 60 * 60 * 1000, // 13 months in milliseconds
          path: '/',
          domain: '.yoursite.com', // Include subdomain with leading dot
          secure: true,
          httpOnly: true,
          sameSite: 'lax'
      });
  }
  ```
  ```python Python
  // Example using Python/Flask
  if click_id:
      response = make_response(redirect(url_for('home')))  # Or your appropriate response
      response.set_cookie(
          'cje',
          click_id,
          max_age=13 * 30 * 24 * 60 * 60,  # 13 months in seconds
          path='/',
          domain='.yoursite.com',  # Include subdomain with leading dot
          secure=True,
          httponly=True,
          samesite='Lax'
      )
      return response
  ```

  3. **Retrieve cookie value during conversion**

  When a conversion occurs, retrieve the Click ID from the HTTP cookie:

  ```php PHP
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

  ```javascript Universal Tag (frontend)
  <script type="text/javascript">
      cj.order({
          // Other conversion parameters
    			...
          'cjeventOrder': '<cjeCookie>' // Dynamic server-side value
      }
  )
  </script>
  ```
  ```Text API (backend)
  ```
  ```Text Data File (backend)
  ```
</SectionWhite>

# Cookie Specifications

<SectionWhite anchor="plugin">
  * **Name**: `cje` (recommended) / Required if using **Google Tag Manager**
  * **Value**: The Click ID value from the `cjevent` URL parameter
  * **Expiration**: 13 months (recommended)
  * **Domain**: Your main domain with leading dot to include subdomains (e.g., `.yoursite.com`)
  * **Path**: `/` (to make the cookie available across entire site)
  * **Secure**: Set to `true`
  * **HttpOnly**: Set to `false`
</SectionWhite>

# Important Considerations

<SectionWhite anchor="plugin">
  * **GDPR/CCPA Compliance**: Ensure your cookie implementation and data processing comply with applicable privacy regulations
  * **First-Party Context**: These cookies are set in your first-party context
  * **Cookie Size**: Click IDs are typically under 100 characters, well within cookie size limits
  * **Cross-Domain Tracking**: For multi-domain scenarios, additional implementation may be required
</SectionWhite>

# Troubleshooting

<SectionWhite anchor="plugin">
  If tracking isn't working properly:

  ✅  Verify the Click ID is present in incoming URLs

  ✅  Confirm the cookie is being set correctly (check browser dev tools)

  ✅  Ensure the cookie value is successfully retrieved during conversion

  ✅  Check that the cookie hasn't expired before conversion
</SectionWhite>

# Additional Resources

<SectionWhite anchor="plugin">
  For implementation questions or advanced configurations, please contact CJ support through your account manager.
</SectionWhite>
