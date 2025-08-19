---
title: Tealium
deprecated: false
hidden: false
metadata:
  title: CJ Universal Tag Integration with Tealium | Developer Guide
  description: >-
    Complete guide for implementing CJ Affiliate tracking with Tealium tag
    management. Includes server setup, variable mapping, and conversion tracking
    configuration.
  keywords:
    - CJ Universal Tag Tealium
    - Commission Junction Tealium integration
    - CJ affiliate tracking Tealium
    - Tealium CJ tag implementation
    - CJ Universal Tag setup
    - Affiliate tracking tag management
    - Commission Junction tag manager
    - CJ Tealium configuration
    - How to integrate CJ Universal Tag with Tealium
    - Commission Junction Tealium implementation guide
    - CJ affiliate tracking setup Tealium
    - Tealium CJ Universal Tag configuration
    - CJ reverse proxy setup Tealium
    - Commission Junction conversion tracking Tealium
  robots: index
---
# CJ Universal Tag Integration with Tealium

## Overview

This guide helps frontend developers implement CJ Affiliate tracking using the Tealium tag management system. The CJ Universal Tag enables accurate tracking of customer shopping and purchasing events across devices while maintaining privacy compliance, providing the foundation for affiliate commissioning and real-time program transparency.

> **⚠️ Important**: Do not remove or modify existing CJ tracking solutions during integration unless explicitly instructed by your Client Integration Engineer. Changes to production tracking can negatively impact your affiliate program.

## Integration Architecture

The CJ Universal Tag integration consists of five key components:

1. **Server-side infrastructure** (Reverse Proxy and HTTP Response Cookie)
2. **Page Visit Tags** on all site pages
3. **Conversion Page Tag** on order confirmation pages
4. **Concurrent Tracking** setup
5. **Testing and validation**

## Prerequisites

Before beginning implementation, ensure your site can:

* Accept the `cjdata` URL parameter on all landing pages for GDPR compliance
* Support Content Security Policy additions for CJ domains
* Implement server-side cookie handling for the `cjevent` parameter

### Content Security Policy Configuration

Add these domains to your CSP allowed list:

* `mczbf.com`
* `sjwoe.com`
* `cj.dotomi.com`
* `emjcd.com`
* `idsync.rlcdn.com`
* `.cj.com`

## Server-Side Requirements

### Reverse Proxy Setup

Modern browsers block third-party cookies by default. To ensure tracking accuracy, implement a reverse proxy that routes requests from your domain to CJ's servers.

**Configuration Example:**

```
Source: https://www.yourdomain.com/proxydirectory/
Target: https://www.mczbf.com/
```

**Required HTTP Headers:**

| Header                       | Description                                               | Notes                                                                                |
| ---------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **X-Forwarded-For**          | Customer's IP address                                     | Required to be IPv4 value                                                            |
| **X-Forwarded-Host**         | Your website's domain                                     | Protocol not required<br />Ex: `www.yourdomain.com`                                  |
| **X-Forwarded-Server**       | Name of the computer/server the proxied request came from | Helps with troubleshooting when multiple servers are used                            |
| **X-Forwarded-Request-Host** | Your website's domain                                     | Additional to X-Forwarded-Host in case request bounces through multiple hosts        |
| **X-Forwarded-Request-Path** | Full path of the tag request                              | Allows CJ to identify proxy directory<br />Ex: `/proxydirectory/tags/<TAGID>/tag.js` |

> **💡 Visual Aid Opportunity**: Include a network diagram showing the request flow from browser → your domain → CJ servers

### HTTP Response Cookie Implementation

CJ passes a unique click ID via the `cjevent` URL parameter. Your server must capture this and set an HTTP cookie with these exact specifications:

| Attribute    | Value             | Notes                             |
| ------------ | ----------------- | --------------------------------- |
| **Name**     | `cje`             | Exact name required               |
| **Duration** | 13 months         | Aligns with other storage methods |
| **Domain**   | `.yourdomain.com` | Top-level domain                  |
| **Secure**   | `true`            | Required                          |
| **HttpOnly** | `false`           | Must be readable by JavaScript    |
| **SameSite** | `None`            | If cross-site access needed       |

**Example URL with click ID:**

```
https://www.yourdomain.com?cjevent=656e8fa049ec11ea8237023d0a240612
```

## Tealium Implementation

### Step 1: Add CJ Universal Tag Template

1. Navigate to **Tags** tab in Tealium
2. Click **+ Add Tag**
3. Search for "CJ Universal Tag"
4. Click **+ Add** to install the template

> **💡 Visual Aid Opportunity**: Screenshot of Tealium interface showing tag search and selection

### Step 2: Configure Tag Settings

Complete these required fields:

| Field                  | Value                                                           | Description                |
| ---------------------- | --------------------------------------------------------------- | -------------------------- |
| **Title**              | CJ Affiliate Universal Tag                                      | Suggested naming           |
| **Proxy Path**         | `https://www.yourdomain.com/proxydirectory/tags/<TAGID>/tag.js` | Your proxy endpoint        |
| **CJ Hosted Tag ID**   | `<TAGID>`                                                       | Provided by CJ             |
| **Action Tracker ID**  | `<ACTIONTRACKERID>`                                             | Provided by CJ             |
| **CJ Enterprise ID**   | `<ENTERPRISEID>`                                                | Provided by CJ             |
| **Enable Page Visits** | `True`                                                          | Enables site-wide tracking |

### Step 3: Advanced Configuration

Set these critical settings:

* **Bundle Flag**: `No` (prevents disruption of tracking functionality)
* **Tag Timing**: `DOM Ready`
* **Synchronous Load Type**: `No` (recommended)
* **Publish Locations**: Start with `Dev` and `QA` only

## Variable Mapping

Map your site's data to CJ's required parameters using this process:

### For Each Required Variable:

1. Click **Edit** next to **MAPPED VARIABLES**
2. Select **+ Add Variable** from dropdown
3. Create or select your JavaScript/UTAG data object
4. Map to corresponding CJ property:
   * Choose variable from dropdown
   * Click **+ Select Destination**
   * Navigate through categories
   * Select CJ property under **DESTINATION**
5. Click **+ Add Custom Destination** if needed
6. Select **Done** and **Apply**

> **💡 Visual Aid Opportunity**: Step-by-step screenshots of the variable mapping interface

## Required Conversion Properties

### Mandatory Fields

| Property            | Description                           | Format       | Example                  |
| ------------------- | ------------------------------------- | ------------ | ------------------------ |
| **actionTrackerId** | Static value from CJ                  | Numeric      | `12345`                  |
| **subTotal**        | Order amount (excluding tax/shipping) | Decimal      | `99.99`                  |
| **cjeventOrder**    | Click ID from `cje` cookie            | String       | `656e8fa049ec11ea...`    |
| **currency**        | ISO currency code                     | String       | `USD`                    |
| **discount**        | Order-level discount                  | Decimal      | `10.00`                  |
| **enterpriseId**    | Your CJ Enterprise ID                 | Numeric      | `67890`                  |
| **orderId**         | Unique order identifier               | Alphanumeric | `ORD-2024-001`           |
| **pageType**        | Must be `conversionConfirmation`      | String       | `conversionConfirmation` |

## Item-Level Tracking

For each product in the order, provide:

| Property        | Description             | Limits                         |
| --------------- | ----------------------- | ------------------------------ |
| **Product IDs** | Item SKUs/identifiers   | Max 100 items, ≤100 characters |
| **Prices**      | Individual item price   | Decimal format, no symbols     |
| **Quantities**  | Item quantities         | Integer only                   |
| **Discounts**   | Item-specific discounts | Decimal format                 |

**Discount Calculation Example:**

```javascript
// If unitPrice=10, quantity=2, discount=5
// New item price: (10 - (5/2)) = 7.50
// Subtotal: 7.50 × 2 = 15.00
```

## Publishing Process

### Development Phase

1. In tag template view, click **Save/Publish**
2. Select **Dev** and **QA** environments
3. Click **Publish**
4. Test thoroughly before production

### Production Deployment

Only publish to production after:

* ✅ Successful dev/QA testing
* ✅ Client Integration Engineer validation
* ✅ Coordination with Client Integration Engineer

> **💡 Visual Aid Opportunity**: Checklist flowchart for deployment process

## Testing Checklist

Verify these elements before going live:

### Technical Validation

* [ ] `cjevent` parameter captured and stored in `cje` cookie
* [ ] Reverse proxy functioning correctly
* [ ] All required conversion properties mapping correctly
* [ ] Item-level data transmitting accurately
* [ ] Page integrity maintained

### Data Validation

* [ ] Order IDs unique and properly formatted
* [ ] Currency values accurate
* [ ] Discount calculations correct
* [ ] No PII in tracking data

## Troubleshooting

### Common Issues

**Tag Not Firing**

* Check Bundle Flag is set to `No`
* Verify Tag Timing is `DOM Ready`
* Confirm proxy path is accessible

**Missing Conversion Data**

* Ensure `cjeventOrder` contains click ID from cookie
* Verify all mandatory fields are mapped
* Check data layer object structure

**Cookie Issues**

* Confirm server-side cookie implementation
* Verify cookie attributes match specifications
* Test cross-domain functionality if needed

### Getting Help

Contact your Client Integration Engineer for:

* Proxy configuration assistance
* Data validation support
* Testing coordination
* Production deployment guidance

## Next Steps

After successful implementation:

1. **Monitor Performance**: Track conversion attribution accuracy
2. **Optimize Variables**: Add additional vertical parameters for enhanced insights
3. **Scale Implementation**: Apply learnings to additional properties
4. **Stay Updated**: Work with your Client Integration Engineer for ongoing optimization

***

*This documentation supports CJ Universal Tag integration with Tealium. For API-specific implementations or advanced configurations, consult your Client Integration Engineer.*