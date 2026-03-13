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

***

## Step 1 — Capture the cjevent Parameter

When a user arrives from a CJ affiliate link, their URL will contain a
`cjevent` query parameter. Extract this value server-side before the
page renders.

<DynamicCodeBlock label="PHP" language="php" snippet={`$clickId = $_GET['cjevent'] ?? null;`} params={[]} />

<DynamicCodeBlock label="Node.js" language="javascript" snippet={`const clickId = req.query.cjevent ?? null;`} params={[]} />

<DynamicCodeBlock label="Python" language="python" snippet={`click_id = request.args.get('cjevent', None)`} params={[]} />

> The `cjevent` parameter is only present when the user arrives from a
> CJ affiliate link. Always check for `null` or empty before proceeding.

***

## Step 2 — Set the HTTP Cookie

Once you have the Click ID, write it to a cookie named `cje` with the
attributes below. Set this cookie as early in the request lifecycle as
possible — before any redirects occur.

<DynamicCodeBlock
  label="PHP"
  language="php"
  snippet={`if ($clickId) {
    setcookie('cje', $clickId, [
        'expires'  => time() + (13 * 30 * 24 * 60 * 60), // 13 months
        'path'     => '/',
        'domain'   => '.{{domain}}',
        'secure'   => true,
        'httponly' => false,
        'samesite' => 'Lax'
    ]);
}`}
  params={[
    { key: "domain", fallback: "yoursite.com" }
  ]}
/>

<DynamicCodeBlock
  label="Node.js"
  language="javascript"
  snippet={`if (clickId) {
    res.cookie('cje', clickId, {
        maxAge:   13 * 30 * 24 * 60 * 60 * 1000, // 13 months in ms
        path:     '/',
        domain:   '.{{domain}}',
        secure:   true,
        httpOnly: false,
        sameSite: 'Lax'
    });
}`}
  params={[
    { key: "domain", fallback: "yoursite.com" }
  ]}
/>

<DynamicCodeBlock
  label="Python (Django)"
  language="python"
  snippet={`if click_id:
    response.set_cookie(
        'cje',
        click_id,
        max_age = 13 * 30 * 24 * 60 * 60,  # 13 months in seconds
        path    = '/',
        domain  = '.{{domain}}',
        secure  = True,
        httponly = False,
        samesite = 'Lax'
    )`}
  params={[
    { key: "domain", fallback: "yoursite.com" }
  ]}
/>

***

## Step 3 — Retrieve the Cookie at Conversion

When a conversion event occurs (purchase confirmation, lead submission,
etc.), read the `cje` cookie value server-side so you can pass it into
your tracking call.

<DynamicCodeBlock label="PHP" language="php" snippet={`$storedClickId = $_COOKIE['cje'] ?? null;`} params={[]} />

<DynamicCodeBlock label="Node.js" language="javascript" snippet={`const storedClickId = req.cookies['cje'] ?? null;`} params={[]} />

<DynamicCodeBlock label="Python" language="python" snippet={`stored_click_id = request.COOKIES.get('cje', None)`} params={[]} />

***

## Step 4 — Pass to Conversion Tracking

Include the retrieved Click ID as the `cjeventOrder` value in your
conversion tracking method.

<DynamicCodeBlock
  label="Universal Tag (Frontend)"
  language="javascript"
  snippet={`<script type="text/javascript">
    cj.order({
        enterpriseId:  '{{enterpriseId}}',
        orderId:       'ORDER_ID',
        amount:        'ORDER_AMOUNT',
        cjeventOrder:  '<cjeCookie>'  // Server-rendered cje cookie value
    });
</script>`}
  params={[
    { key: "enterpriseId", fallback: "YOUR_ENTERPRISE_ID" }
  ]}
/>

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

<br />

> **`<cjeCookie>`** is a placeholder. Your server must render the actual
> cookie value dynamically into the script before the page is sent to
> the browser. Do not pass the literal string `<cjeCookie>`.

For API-based or Data File-based conversion tracking, pass the cookie
value in the equivalent `cjeventOrder` field of your request. See
[Conversion Tracking Methods](/docs/conversion-tracking) for details.

## Cookie Specifications

<ExpandableParamTable
  params={[
    {
      name: "name",
      description: "The cookie name. Must be cje. Required by Google Tag Manager.",
      required: "Required",
      expandable: false
    },
    {
      name: "value",
      description: "The Click ID captured from the cjevent URL parameter. Typically under 100 characters.",
      required: "Required",
      expandable: false
    },
    {
      name: "expires / max_age",
      description: "How long the cookie persists. Set to 13 months to cover the full CJ attribution window.",
      required: "Required",
      expandable: true,
      details: {
        type: "Integer",
        format: "Seconds from now",
        examples: [
          { value: "33696000  (13 months in seconds)" }
        ],
        note: "A shorter expiry risks losing attribution if the user converts after the cookie expires."
      }
    },
    {
      name: "domain",
      description: "Your root domain with a leading dot so the cookie is shared across all subdomains.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: ".yoursite.com" },
          { value: ".shop.yoursite.com" }
        ],
        note: "Omitting the leading dot restricts the cookie to the exact subdomain only, which breaks attribution on other subdomains."
      }
    },
    {
      name: "path",
      description: "Set to / so the cookie is available across your entire site.",
      required: "Required",
      expandable: false
    },
    {
      name: "secure",
      description: "Must be true. The cookie is only sent over HTTPS connections.",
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
        note: "Setting this to true will prevent the Universal Tag from reading the cookie and will break conversion tracking."
      }
    },
    {
      name: "samesite",
      description: "Controls cross-site cookie behavior. Lax is recommended for affiliate tracking.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { label: "Recommended — sent on top-level navigations", value: "Lax" },
          { label: "Not recommended — may block cookie in redirect flows", value: "Strict" },
          { label: "Use only if cross-site POSTs are required", value: "None" }
        ],
        note: "SameSite=None requires Secure=true and may be blocked in some browser configurations."
      }
    }
  ]}
/>

***

***

## Privacy and Compliance

The `cje` cookie is a first-party cookie set on your own domain.
It stores only the CJ Click ID — no personally identifiable information.

**Your responsibilities:**

* Disclose affiliate tracking cookies in your cookie policy and
  consent banner as required by GDPR, CCPA, or other applicable
  regulations in your markets
* If you use a consent management platform (CMP), ensure the `cje`
  cookie is categorized appropriately (typically "Analytics" or
  "Marketing") and is only set after consent is obtained where required
* CJ does not prescribe a specific consent implementation — consult
  your legal team for guidance specific to your audience and markets

***

<br />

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
