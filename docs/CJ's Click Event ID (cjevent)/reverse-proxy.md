---
title: Reverse Proxy
deprecated: false
hidden: true
icon: far fa-network-wired
metadata:
  title: Reverse Proxy | CJ Developer Portal
  description: >-
    The reverse proxy configuration enables affiliate tracking to function
    accurately on websites where third-party cookies are blocked by default —
    including Safari and all iOS devices — by routing CJ tag requests through
    your own domain so tracking appears first-party to the browser.
  keywords:
    - reverse proxy
    - CJ affiliate tracking
    - third-party cookie blocking
    - first-party tracking
    - Safari tracking
    - iOS cookie restrictions
    - affiliate tag routing
    - conversion tracking
    - CJ Developer Portal
    - cookie-less tracking
  robots: index
---
<SectionWhite anchor="overview">
  CJ's reverse proxy configuration enables tracking to function properly on websites
  where third-party cookies are blocked by default — including Safari and all iOS devices.
  By routing CJ tag requests through your own domain, tracking appears first-party to the
  browser, ensuring accurate conversion attribution across your entire affiliate program.
</SectionWhite>

<PreflightNote
  items={[
    "Your site must be served over HTTPS. All proxy requests require a secure connection.",
    "You need access to modify your web server configuration files (Apache or NGINX).",
    "The default proxy path is /proxydirectory/ — contact your Client Integration Engineer (CIE) if this conflicts with your existing site structure.",
    "After applying configuration changes, restart your web server before testing.",
    "Schedule a verification session with your CIE before deploying to production."
  ]}
/>

# How It Works

<SectionWhite anchor="how-it-works">
  The reverse proxy creates a seamless bridge between your visitor's browser and CJ's
  tracking servers — without the browser ever making a direct third-party request.

  <FeatureGrid>
    <FeatureWhite icon="🏷️" title="Tags Fire First-Party" description="CJ tracking tags make requests to your domain instead of directly to CJ servers, bypassing third-party cookie restrictions in Safari and iOS." />

    <FeatureWhite icon="🔀" title="Proxy Forwards the Request" description="Your web server automatically forwards the request to CJ's tracking server at mczbf.com with the required attribution headers." />

    <FeatureWhite icon="🍪" title="Response Sets First-Party Cookie" description="CJ's server responds through your proxy, and the browser receives the tracking cookie as a first-party cookie on your domain." />
  </FeatureGrid>
</SectionWhite>

# Implementation

<IntegrationSteps title="Reverse Proxy Setup">
  <Step number="01" title="Configure Proxy Path" description="Set up your web server to forward requests from /proxydirectory/ on your domain to https://www.mczbf.com/." badge="Required" />

  <Step number="02" title="Add Required HTTP Headers" description="Configure your proxy to pass the five required X-Forwarded headers so CJ can correctly identify the originating request." badge="Required" />

  <Step number="03" title="Enable SSL Proxy" description="Enable SSL proxy support so your server can securely forward requests to CJ's HTTPS endpoint." badge="Required" />

  <Step number="04" title="Verify Configuration" description="Use browser DevTools or Fiddler to confirm tag requests are routing through your domain with the correct headers and responses." badge="Required" />

  <Step number="05" title="Update Tag Implementation" description="Ensure your CJ tracking tags are pointed to your proxy path rather than directly to CJ servers." badge="Required" />
</IntegrationSteps>

# Proxy Path Setup

<SectionWhite anchor="proxy-path">
  Configure your reverse proxy to intercept requests at your proxy directory and
  forward them to CJ's tracking server.

  <ExpandableParamTable
    params={[
      {
        name: "Incoming Path",
        description: "The path on your domain that receives CJ tag requests from the browser.",
        required: "Required",
        expandable: true,
        details: {
          type: "String",
          examples: [{ value: "https://www.yourdomain.com/proxydirectory/" }],
          note: "The /proxydirectory/ path is the default. If it conflicts with your existing URL structure, contact your CIE for an alternative.",
        },
      },
      {
        name: "Forwarding Target",
        description: "CJ's tracking server that receives the forwarded requests from your proxy.",
        required: "Required",
        expandable: false,
        details: {
          type: "String",
          examples: [{ value: "https://www.mczbf.com/" }],
        },
      },
    ]}
  />
</SectionWhite>

# Required HTTP Headers

<SectionWhite anchor="required-headers">
  Your proxy must pass the following five headers with every forwarded request.
  Missing or malformed headers will cause tracking to fail or attribution to be
  incorrect.

  <ExpandableParamTable
    params={[
      {
        name: "X-Forwarded-For",
        description: "The customer's originating IP address. Must be IPv4 format only.",
        required: "Required",
        expandable: true,
        details: {
          type: "String",
          format: "IPv4",
          examples: [{ value: "192.168.1.100" }],
          note: "IPv6 addresses are not supported. Ensure your server extracts and forwards the IPv4 address only.",
        },
      },
      {
        name: "X-Forwarded-Host",
        description: "Your website's domain, without the protocol prefix.",
        required: "Required",
        expandable: true,
        details: {
          type: "String",
          examples: [{ value: "www.yourdomain.com" }],
        },
      },
      {
        name: "X-Forwarded-Server",
        description: "The hostname of the server handling the proxy request.",
        required: "Required",
        expandable: true,
        details: {
          type: "String",
          examples: [{ value: "web-server-01" }],
        },
      },
      {
        name: "X-Forwarded-Request-Host",
        description: "Your website's domain. Should match the value of X-Forwarded-Host.",
        required: "Required",
        expandable: true,
        details: {
          type: "String",
          examples: [{ value: "www.yourdomain.com" }],
          note: "This header must match X-Forwarded-Host exactly. A mismatch may cause CJ to reject the request.",
        },
      },
      {
        name: "X-Forwarded-Request-Path",
        description: "The full path of the incoming tag request, including the proxy directory. This helps CJ identify your proxy directory configuration.",
        required: "Required",
        expandable: true,
        details: {
          type: "String",
          examples: [{ value: "/proxydirectory/tags/TAG_ID/tag.js" }],
          note: "This must be the complete request path. Passing only the proxy directory root will cause CJ to misidentify the request.",
        },
      },
    ]}
  />
</SectionWhite>

# Server Configuration

## Apache

<SectionWhite anchor="apache-config">
  The following configuration uses <code>mod\_proxy</code> and <code>mod\_proxy\_http</code>.
  Confirm both modules are available before applying.

  <DynamicCodeBlock
    label="Apache httpd"
    language="apache"
    snippet={`# Required Modules
LoadModule ssl_module          modules/mod_ssl.so
LoadModule proxy_module        modules/mod_proxy.so
LoadModule proxy_http_module   modules/mod_proxy_http.so

# SSL Proxy Support
SSLProxyEngine on

# Required Headers
RequestHeader add "X-Forwarded-Request-Path" "%{REQUEST_URI}s"
RequestHeader add "X-Forwarded-Request-Host" "%{HTTP_HOST}s"

# Proxy Forwarding
ProxyPass        "/proxydirectory/" "https://www.mczbf.com/"
ProxyPassReverse "/proxydirectory/" "https://www.mczbf.com/"`}
    params={[]}
  />

  <ExpandableParamTable
    params={[
      {
        name: "SSLProxyEngine",
        description: "Enables SSL support for outbound proxy connections to CJ's HTTPS server.",
        required: "Required",
        expandable: false,
      },
      {
        name: "ProxyPass",
        description: "Forwards incoming requests from /proxydirectory/ to CJ's tracking server.",
        required: "Required",
        expandable: false,
      },
      {
        name: "ProxyPassReverse",
        description: "Rewrites response headers from CJ's server so they correctly reference your domain on the way back to the browser.",
        required: "Required",
        expandable: false,
      },
    ]}
  />
</SectionWhite>

## NGINX

<SectionWhite anchor="nginx-config">
  The following configuration uses NGINX's built-in <code>proxy\_pass</code> directive.
  Replace <code>YOUR\_SERVER\_HOST\_NAME</code> with your actual server hostname before
  deploying.

  <DynamicCodeBlock
    label="NGINX"
    language="nginx"
    snippet={`server {
    server_name YOUR_SERVER_HOST_NAME;

    location /proxydirectory/ {
        proxy_ssl_server_name on;
        proxy_pass https://www.mczbf.com/;

        # Required Headers
        proxy_set_header X-Forwarded-For          $remote_addr;
        proxy_set_header X-Forwarded-Host         $host;
        proxy_set_header X-Forwarded-Server       $server_name;
        proxy_set_header X-Forwarded-Request-Host $host;
        proxy_set_header X-Forwarded-Request-Path $request_uri;
    }
}`}
    params={[]}
  />

  <ExpandableParamTable
    params={[
      {
        name: "proxy_ssl_server_name",
        description: "Enables SNI for outbound SSL connections so NGINX can correctly establish a secure connection to mczbf.com.",
        required: "Required",
        expandable: false,
      },
      {
        name: "proxy_pass",
        description: "Forwards the request to CJ's tracking server. The trailing slash is required to correctly strip the /proxydirectory/ prefix.",
        required: "Required",
        expandable: true,
        details: {
          note: "Do not remove the trailing slash from https://www.mczbf.com/ — it tells NGINX to strip /proxydirectory/ from the forwarded path.",
        },
      },
    ]}
  />
</SectionWhite>

# Testing & Verification

<SectionWhite anchor="testing">
  Before going live, verify your proxy is forwarding requests and setting cookies
  correctly using the steps below.

  <FeatureGrid>
    <FeatureWhite icon="🌐" title="Browser DevTools" description="Open the Network tab and look for requests to /proxydirectory/ paths. Confirm all five required headers are present and responses return a 200 status." />

    <FeatureWhite icon="🔍" title="Fiddler" description="Use Fiddler for deeper request inspection across multiple browsers. Available at telerik.com/fiddler — ideal for validating header passthrough and cookie responses." />

    <FeatureWhite icon="✅" title="What to Confirm" description="Tag calls on all pages should route through your domain. Confirmation pages should show emjcd.com calls. Response cookies should be set as first-party." />
  </FeatureGrid>
</SectionWhite>

# Troubleshooting

<SectionWhite anchor="troubleshooting">
  Work through the following checks if tracking is not functioning after
  configuration.

  <ExpandableParamTable
    params={[
      {
        name: "Headers not passing through",
        description: "CJ is not receiving the required X-Forwarded headers from your proxy.",
        required: "Check",
        expandable: true,
        details: {
          note: "Verify your server configuration syntax is correct. For Apache, confirm mod_proxy and mod_proxy_http are loaded. For NGINX, confirm the proxy_set_header directives are inside the correct location block. Restart your web server after any changes.",
        },
      },
      {
        name: "SSL / HTTPS errors",
        description: "Your server cannot establish a secure connection to CJ's tracking endpoint.",
        required: "Check",
        expandable: true,
        details: {
          note: "For Apache, confirm SSLProxyEngine is set to on. For NGINX, confirm proxy_ssl_server_name is set to on. Verify your server's own SSL certificate is valid and not expired.",
        },
      },
      {
        name: "Path conflict with existing routes",
        description: "The /proxydirectory/ path is already in use on your site.",
        required: "Check",
        expandable: true,
        details: {
          note: "Contact your Client Integration Engineer (CIE) to request an alternative proxy directory path. Do not attempt to share the path with existing application routes.",
        },
      },
      {
        name: "Tags not routing through proxy",
        description: "CJ tag requests are still going directly to CJ servers rather than through your proxy.",
        required: "Check",
        expandable: true,
        details: {
          note: "Confirm your CJ tracking tags have been updated to point to your proxy path. The tag implementation and proxy configuration must reference the same directory path.",
        },
      },
      {
        name: "First-party cookies not being set",
        description: "The proxy is forwarding correctly but no cookies are appearing under your domain.",
        required: "Check",
        expandable: true,
        details: {
          note: "Confirm ProxyPassReverse (Apache) or equivalent response header rewriting is configured. Without this, the browser may reject cookies that reference mczbf.com instead of your domain.",
        },
      },
    ]}
  />
</SectionWhite>

# Additional Resources

<SectionWhite anchor="resources">
  <FeatureGrid>
    <FeatureWhite icon="📄" title="Apache mod_proxy Docs" description="Official Apache documentation covering forward and reverse proxy configuration, including all ProxyPass directives and options." />

    <FeatureWhite icon="📄" title="NGINX HTTP Proxy Module" description="Complete reference for NGINX proxy_pass, proxy_set_header, and SSL proxy configuration options." />

    <FeatureWhite icon="🛠️" title="Fiddler Web Debugger" description="Download Fiddler at telerik.com/fiddler for detailed multi-browser inspection of proxy requests, headers, and cookie responses." />
  </FeatureGrid>
</SectionWhite>