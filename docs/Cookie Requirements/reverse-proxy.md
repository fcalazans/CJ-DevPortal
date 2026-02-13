---
title: Reverse Proxy
deprecated: false
hidden: false
icon: far fa-network-wired
metadata:
  robots: index
---
# Reverse Proxy Configuration

## Overview

CJ's reverse proxy configuration enables tracking to function properly on websites where third-party cookies are blocked by default (Safari, iOS devices, etc.). This solution allows tracking tags to utilize first-party storage solutions in your domain, ensuring accurate conversion tracking and affiliate attribution.

## How It Works

The reverse proxy creates a seamless bridge between your website and CJ's tracking servers:

1. **Tags fire** in the customer's browser and make requests to your web server
2. **Your reverse proxy** automatically forwards these requests to CJ's tracking server
3. **Server responds** with tracking content to your web server
4. **Your proxy passes** the response back to the customer's browser as a first-party cookie

This process makes tracking appear to originate from your domain, bypassing third-party cookie restrictions.

## Prerequisites

* Secure HTTPS connection required for all proxy requests
* Access to configure your web server (Apache or NGINX)
* Ability to modify server configuration files

## Configuration Requirements

### Proxy Path Setup

Configure your reverse proxy to handle requests from:

```
https://www.{YOUR-DOMAIN}.com/proxydirectory/
```

And forward them to CJ's servers:

```
https://www.mczbf.com/
```

> **Note:** The `/proxydirectory/` path is the default. If this conflicts with your existing site structure, contact your Client Integration Engineer (CIE) for alternative directory options.

### Required HTTP Headers

Your proxy configuration must pass the following HTTP headers to ensure proper tracking functionality:

| Header                     | Description                      | Required Value           | Example                                |
| -------------------------- | -------------------------------- | ------------------------ | -------------------------------------- |
| `X-Forwarded-For`          | Customer's IP address            | IPv4 format only         | `192.168.1.100`                        |
| `X-Forwarded-Host`         | Your website's domain            | Domain without protocol  | `www.yourdomain.com`                   |
| `X-Forwarded-Server`       | Server name handling the request | Server hostname          | `web-server-01`                        |
| `X-Forwarded-Request-Host` | Your website's domain            | Same as X-Forwarded-Host | `www.yourdomain.com`                   |
| `X-Forwarded-Request-Path` | Full path of the tag request     | Complete request path    | `/proxydirectory/tags/{TAG_ID}/tag.js` |

> **Important:** The `X-Forwarded-Request-Path` must include the complete path to help CJ identify your proxy directory configuration.

## Implementation Examples

### Apache Configuration

For Apache httpd servers using mod_proxy:

```apache
# Required Modules
LoadModule ssl_module modules/mod_ssl.so
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so

# Proxy Configuration
SSLProxyEngine on;
RequestHeader add "X-Forwarded-Request-Path" "%{REQUEST_URI}s"
RequestHeader add "X-Forwarded-Request-Host" "%{HTTP_HOST}s"
ProxyPass "/proxydirectory/" "https://www.mczbf.com/"
ProxyPassReverse "/proxydirectory/" "https://www.mczbf.com/"
```

**Configuration Notes:**

* Ensure SSL is enabled for secure connections
* `ProxyPass` handles the forward direction
* `ProxyPassReverse` manages response headers from CJ servers

### NGINX Configuration

For NGINX servers:

```nginx
server {
    server_name YOUR_SERVER_HOST_NAME;
    
    location /proxydirectory/ {
        proxy_ssl_server_name on;
        proxy_pass https://www.mczbf.com/;
        
        # Required Headers
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $server_name;
        proxy_set_header X-Forwarded-Request-Host $host;
        proxy_set_header X-Forwarded-Request-Path $request_uri;
    }
}
```

**Configuration Notes:**

* Replace `YOUR_SERVER_HOST_NAME` with your actual server name
* `proxy_ssl_server_name on` ensures proper SSL handling
* All required headers are automatically populated using NGINX variables

## Testing and Verification

### Developer Tools Verification

Use browser developer tools to verify your proxy configuration:

1. **Network Tab**: Look for requests to `/proxydirectory/` paths
2. **Headers**: Confirm all required headers are present in requests
3. **Response**: Verify successful responses from CJ servers

### Verification Tools

**Recommended Tool:** Fiddler

* Multi-browser web debugging proxy
* Available at: [https://www.telerik.com/fiddler](https://www.telerik.com/fiddler)
* Allows detailed inspection of proxy requests and responses

### What to Look For

* Tag calls on all pages should route through your domain
* Confirmation pages should show `emjcd.com` calls
* Request headers should match your configuration
* Response cookies should be set as first-party

## Troubleshooting

### Common Issues

**Headers Not Passing Through:**

* Verify your server configuration syntax
* Check that required modules are loaded (Apache) or enabled (NGINX)
* Restart your web server after configuration changes

**SSL/HTTPS Errors:**

* Ensure `SSLProxyEngine on` (Apache) or `proxy_ssl_server_name on` (NGINX)
* Verify your server's SSL certificate is valid

**Path Conflicts:**

* If `/proxydirectory/` conflicts with existing paths, contact your Client Integration Engineer (CIE)
* Ensure the path in your configuration matches tag implementation

## Next Steps

1. **Implement Configuration**: Apply the appropriate server configuration
2. **Contact Your CIE**: Schedule testing when ready to verify implementation
3. **Deploy Tags**: Ensure tracking tags are updated to use your proxy path
4. **Monitor Performance**: Use verification tools to confirm proper operation

## Additional Resources

### Apache Documentation

* [mod_proxy Forward and Reverse Proxies](http://httpd.apache.org/docs/2.4/mod/mod_proxy.html#forwardreverse)
* [Apache Reverse Proxy Guide](https://httpd.apache.org/docs/2.4/howto/reverse_proxy.html)

### NGINX Documentation

* [Securing HTTP Traffic to Upstream Servers](https://docs.nginx.com/nginx/admin-guide/security-controls/securing-http-traffic-upstream/)
* [HTTP Proxy Module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)

## Support

For implementation questions or custom directory requirements, contact your Client Integration Engineer (CIE).

***

_This documentation enables proper first-party cookie tracking while maintaining affiliate attribution accuracy across all modern browsers and devices._

# SEO Metadata and Keywords

## Metadata Description

### Primary Meta Description (155 characters):

```
Complete guide for backend developers to configure reverse proxy for CJ tracking. Includes Apache/NGINX templates, required headers, and troubleshooting.
```

## SEO Keywords

### Primary Keywords (High Search Volume)

* reverse proxy configuration
* CJ tracking implementation
* first-party cookie tracking
* Apache reverse proxy
* NGINX proxy setup
* HTTP header forwarding
* third-party cookie bypass
* affiliate tracking proxy

### Secondary Keywords (Targeted/Long-tail)

* reverse proxy CJ commission junction
* Apache mod_proxy configuration
* NGINX proxy_pass setup
* X-Forwarded headers configuration
* proxydirectory CJ tracking
* SSL reverse proxy setup
* mczbf.com proxy configuration
* CIE client integration engineer

### Technical Keywords (Developer-focused)

* mod_proxy_http module
* proxy_ssl_server_name
* ProxyPass ProxyPassReverse
* RequestHeader add configuration
* proxy_set_header NGINX
* SSL proxy engine
* HTTP header passthrough
* server name forwarding

### Problem-solving Keywords (User Intent)

* fix third-party cookies blocked
* Safari cookie tracking issues
* iOS tracking implementation
* cookie attribution problems
* affiliate tracking not working
* proxy server troubleshooting
* CJ tag implementation guide
* conversion tracking setup

### Competitive Keywords

* reverse proxy tutorial
* web server proxy configuration
* tracking pixel implementation
* cookie policy compliance
* cross-domain tracking solution
* server-side tracking setup

## Additional SEO Recommendations

### URL Slug Suggestions:

* `/reverse-proxy-configuration`
* `/cj-reverse-proxy-setup`
* `/apache-nginx-proxy-guide`

### Title Tag Variations:

* "CJ Reverse Proxy Configuration Guide - Apache & NGINX Setup"
* "Reverse Proxy Setup for CJ Tracking - Complete Developer Guide"
* "Fix Third-Party Cookie Blocking with CJ Reverse Proxy Configuration"

### Header Tag Structure for SEO:

* **H1:** "Reverse Proxy Configuration for CJ Tracking"
* **H2:** Key sections (Overview, Configuration Requirements, Implementation Examples)
* **H3:** Subsections (Apache Configuration, NGINX Configuration, etc.)