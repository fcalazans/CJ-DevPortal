---
title: HTTP Cookie — Server-Side Implementation
deprecated: false
hidden: true
icon: far fa-cookie
metadata:
  robots: index
---
When a user clicks an affiliate link and lands on your site, CJ passes  a Click ID in the URL as the `cjevent` parameter. Capturing that value  in a server-side HTTP cookie ensures accurate attribution — even when  JavaScript hasn't executed yet or the user moves through a multi-step  purchase flow before converting.  > **Why server-side?** Client-side cookies set via JavaScript can be  > blocked by browsers, ad blockers, or ITP (Intelligent Tracking  > Prevention). A server-set HTTP cookie is more durable and is the  > recommended approach for reliable conversion attribution.

<PreflightNote
  items={[
    "The cookie name must be cje. If you use Google Tag Manager for conversion tracking, this name is required — do not use an alternative.",
    "Set the cookie domain with a leading dot (e.g., .yoursite.com) so it is accessible across all subdomains.",
    "HttpOnly must be set to false. The conversion tag needs to read this cookie value from JavaScript.",
    "The cjevent parameter is only present in the URL when the user arrives from a CJ affiliate link. Always check for its presence before attempting to set the cookie.",
    "For multi-domain setups, additional configuration is required. Contact your CJ integration engineer before implementing."
  ]}
/>

## How It Works

<IntegrationSteps title="Implementation Overview">
  <Step title="Capture the cjevent parameter" description="When a user lands on your site from a CJ affiliate link, extract the cjevent value from the URL query string on the server side." />

  <Step title="Set the HTTP cookie" description="Write the cjevent value into a cookie named cje with the required attributes: 13-month expiry, domain with leading dot, Secure true, HttpOnly false." />

  <Step title="Retrieve the cookie at conversion" description="When a purchase or lead conversion occurs, read the cje cookie value server-side and pass it into your conversion tracking call." />

  <Step title="Pass to conversion tracking" description="Include the retrieved Click ID as the cjeventOrder value in your Universal Tag, API call, or Data File submission." />
</IntegrationSteps>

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

<br />
