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
CJ's reverse proxy routes affiliate tag requests through your own domain so the browser treats tracking as first-party. This keeps conversion attribution accurate on Safari and all iOS devices, where third-party cookies are blocked by default.

<PreflightNote
  items={[
    "Your site must be served over HTTPS. All proxy requests require a secure connection.",
    "You need access to modify your web server configuration files (Apache or NGINX).",
    "The default proxy path is /proxydirectory/ — contact your CIE if this conflicts with your existing URL structure.",
    "Restart your web server after applying any configuration changes before testing.",
    "Schedule a verification session with your CIE before deploying to production."
  ]}
/>

# How It Works

The reverse proxy intercepts tag requests from the browser and forwards them to CJ's tracking server — without the browser ever making a direct third-party request.

<FeatureGrid>
  <FeatureWhite
    icon={<i className="fa-regular fa-tag" style={{fontSize:"26px", color:"#656565"}} />}
    title="Tags Fire First-Party"
    description="CJ tracking tags request your domain instead of CJ servers directly, bypassing third-party cookie restrictions in Safari and iOS."
  />
  <FeatureWhite
    icon={<i className="fa-regular fa-arrows-rotate" style={{fontSize:"26px", color:"#656565"}} />}
    title="Proxy Forwards the Request"
    description="Your web server forwards the request to CJ's tracking server at mczbf.com with the required attribution headers."
  />
  <FeatureWhite
    icon={<i className="fa-regular fa-cookie" style={{fontSize:"26px", color:"#656565"}} />}
    title="Cookie Set as First-Party"
    description="CJ's server responds through your proxy, and the browser receives the tracking cookie as a first-party cookie on your domain."
  />
</FeatureGrid>

# Implementation

<IntegrationSteps title="Reverse Proxy Setup">
  <Step number="01" title="Configure Proxy Path" description="Set up your web server to forward requests from /proxydirectory/ on your domain to https://www.mczbf.com/." badge="Required" />
  <Step number="02" title="Add Required HTTP Headers" description="Configure your proxy to pass the five required X-Forwarded headers so CJ can correctly identify the originating request." badge="Required" />
  <Step number="03" title="Enable SSL Proxy" description="Enable SSL proxy support so your server can securely forward requests to CJ's HTTPS endpoint." badge="Required" />
  <Step number="04" title="Update Tag Implementation" description="Ensure your CJ tracking tags point to your proxy path rather than directly to CJ servers." badge="Required" />
  <Step number="05" title="Verify Configuration" description="Use browser DevTools or Fiddler to confirm tag requests route through your domain with the correct headers and a 200 response." badge="Required" />
</IntegrationSteps>

# Proxy Path Setup

Configure your reverse proxy to intercept requests at your proxy directory and forward them to CJ's tracking server.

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
      expandable: true,
      details: {
        type: "String",
        examples: [{ value: "https://www.mczbf.com/" }],
        note: "The trailing slash is required. Removing it will cause the proxy to forward the full path including /proxydirectory/ to CJ's server.",
      },
    },
  ]}
/>

# Required HTTP Headers

Your proxy must pass the following five headers with every forwarded request. Missing or malformed headers will cause tracking to fail or attribution to be incorrect.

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
      description: "Your website's domain. Must match the value of X-Forwarded-Host exactly.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        examples: [{ value: "www.yourdomain.com" }],
        note: "A mismatch between X-Forwarded-Request-Host and X-Forwarded-Host may cause CJ to reject the request.",
      },
    },
    {
      name: "X-Forwarded-Request-Path",
      description: "The full path of the incoming tag request, including the proxy directory.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        examples: [{ value: "/proxydirectory/tags/TAG_ID/tag.js" }],
        note: "Pass the complete request path — not just the proxy directory root. Passing only /proxydirectory/ will cause CJ to misidentify the request.",
      },
    },
  ]}
/>

# Server Configuration

## Apache

This configuration uses `mod_proxy` and `mod_proxy_http`. Confirm both modules are enabled on your server before applying.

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

## NGINX

This configuration uses NGINX's built-in `proxy_pass` directive. Replace `YOUR_SERVER_HOST_NAME` with your actual server hostname before deploying.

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
      description: "Forwards the request to CJ's tracking server. The trailing slash strips /proxydirectory/ from the forwarded path.",
      required: "Required",
      expandable: true,
      details: {
        note: "Do not remove the trailing slash from https://www.mczbf.com/ — without it, NGINX forwards the full /proxydirectory/ path to CJ's server, which will break tracking.",
      },
    },
  ]}
/>

# Testing & Verification

Before going live, confirm your proxy is forwarding requests and setting cookies correctly.

<FeatureGrid>
  <FeatureWhite
    icon={<i className="fa-regular fa-browser" style={{fontSize:"26px", color:"#656565"}} />}
    title="Browser DevTools"
    description="Open the Network tab and filter for /proxydirectory/ requests. Confirm all five X-Forwarded headers are present and responses return HTTP 200."
  />
  <FeatureWhite
    icon={<i className="fa-regular fa-magnifying-glass" style={{fontSize:"26px", color:"#656565"}} />}
    title="Fiddler"
    description="Use Fiddler for deeper inspection across multiple browsers. Ideal for validating header passthrough and cookie responses. Available at telerik.com/fiddler."
  />
  <FeatureWhite
    icon={<i className="fa-regular fa-circle-check" style={{fontSize:"26px", color:"#656565"}} />}
    title="What to Confirm"
    description="Tag calls on all pages route through your domain. Confirmation pages show emjcd.com calls. Response cookies are set as first-party under your domain."
  />
</FeatureGrid>

# Troubleshooting

Work through the checks below if tracking is not functioning after configuration.

<ExpandableParamTable
  params={[
    {
      name: "Headers not passing through",
      description: "CJ is not receiving the required X-Forwarded headers from your proxy.",
      required: "Optional",
      expandable: true,
      details: {
        note: "Verify your server configuration syntax is correct. For Apache, confirm mod_proxy and mod_proxy_http are both loaded. For NGINX, confirm proxy_set_header directives are inside the correct location block. Restart your web server after any changes.",
      },
    },
    {
      name: "SSL / HTTPS errors",
      description: "Your server cannot establish a secure connection to CJ's tracking endpoint.",
      required: "Optional",
      expandable: true,
      details: {
        note: "For Apache, confirm SSLProxyEngine is set to on. For NGINX, confirm proxy_ssl_server_name is set to on. Also verify your server's own SSL certificate is valid and not expired.",
      },
    },
    {
      name: "Path conflict with existing routes",
      description: "The /proxydirectory/ path is already in use on your site.",
      required: "Optional",
      expandable: true,
      details: {
        note: "Contact your CIE to request an alternative proxy directory path. Do not attempt to share the path with existing application routes.",
      },
    },
    {
      name: "Tags not routing through proxy",
      description: "CJ tag requests are still going directly to CJ servers rather than through your proxy.",
      required: "Optional",
      expandable: true,
      details: {
        note: "Confirm your CJ tracking tags have been updated to point to your proxy path. The tag implementation and proxy configuration must reference the same directory path.",
      },
    },
    {
      name: "First-party cookies not being set",
      description: "The proxy is forwarding correctly but no cookies appear under your domain.",
      required: "Optional",
      expandable: true,
      details: {
        note: "Confirm ProxyPassReverse (Apache) or equivalent response header rewriting is configured. Without it, the browser may reject cookies that reference mczbf.com instead of your domain.",
      },
    },
  ]}
/>

<NeedHelp />
