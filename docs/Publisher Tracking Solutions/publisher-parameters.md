---
title: Publisher Tag Overview
deprecated: false
hidden: false
icon: far fa-user-tag
metadata:
  description: >+
    Implement CJ's Publisher Tag for enhanced affiliate tracking accuracy.
    Features privacy-compliant tracking, reduced latency, and automatic
    fallback. Complete setup guide with On-Load and On-Click options.

  keywords:
    - CJ Publisher Tag
    - affiliate tracking solution
    - cookie-less tracking
    - JavaScript tracking integration
    - publisher monetization
    - tracking accuracy
    - privacy-compliant affiliate marketing
    - On-Click implementation
    - On-Load implementation
    - affiliate link optimization
  robots: index
---
## Introduction

The privacy landscape has transformed how digital tracking technologies operate, with much of the industry focus on advertiser integration updates. The CJ Publisher Tag solution addresses publisher needs by delivering control, compliance, and future-proofed tracking accuracy through innovative platform enhancements.

This JavaScript-based tag complements standard CJ tracking links to strengthen tracking integrity. It enables direct browser navigation to advertiser sites without server-side redirects while preserving essential click and attribution data. The tag operates seamlessly without affecting page load times or interfering with other site elements, automatically reverting to traditional tracking methods if needed.

## Key Benefits

### Enhanced Tracking Accuracy

* **Privacy-compliant tracking** - Maintains attribution accuracy as browsers phase out third-party cookies
* **Improved user experience** - Reduces redirect latency by navigating users directly to advertiser sites
* **Reliable performance** - Automatically falls back to traditional tracking methods when necessary

### Complete Publisher Control

* **Self-service management** - Create, edit, and update tags directly from the CJ Account dashboard
* **Flexible implementation options** - Choose between On-Load or On-Click integration based on site architecture
* **Zero site interference** - Operates independently without conflicts with existing page elements

## How the Technology Works

The Publisher Tag creates a JavaScript function that:

1. Captures click and attribution data when users interact with affiliate links
2. Attempts direct navigation to preserve tracking information
3. Falls back to server-side redirects if client-side navigation fails
4. Ensures consistent tracking across all browser environments

## Publisher Implementation Models

### Direct Link Placement (On-Load Tag)

**Ideal for**: Bloggers, content sites, review platforms

* Tracking links exist directly in page HTML
* Tag activates when page loads
* Enhances all existing affiliate links automatically

### Dynamic Link Generation (On-Click Tag)

**Ideal for**: Comparison sites, deal aggregators, interstitial pages

* Links generated dynamically via JavaScript
* Tag activates during user interaction
* Supports complex routing and dynamic content

## Tag Creation and Management

### Creating a New Tag

1. Navigate to **Account > TRACKING > Publisher Tags** (if you do not see it, please contact CJ to have this feature activated for your account)
2. Click **Create Tag**
3. Configure tag settings:
   * **Tag Name**: Choose a descriptive identifier
   * **Tag Type Selection**:
     * **On-Click**: For dynamic content where links are served via JavaScript (interstitial pages, AJAX-loaded content)
     * **On-Load**: For static pages where tracking links exist in the HTML (blog posts, product reviews)
4. Click **Save**
5. Select the three dots (⋮) next to the new tag
6. Click **Get Tag** to retrieve the code
7. Implement according to tag type specifications

### Managing Existing Tags

**To Re-generate Tag Code**:

1. Navigate to **Account > TRACKING > Publisher Tags**
2. Find the tag and click the three dots (⋮)
3. Select **Generate Code**
4. Copy and implement the updated code

**To Edit Tag Settings**:

1. Navigate to **Account > TRACKING > Publisher Tags**
2. Click the three dots (⋮) for the desired tag
3. Select **Edit**
4. Update settings and click **Save**
5. Re-generate and implement the new code

## Technical Requirements

* **Domain ownership**: Tags must be implemented on publisher-owned domains
* **URL limitations**: Click URLs cannot exceed 2,000 characters
* **Link transparency**: Affiliate links must remain unmasked and identifiable

## Implementation Best Practices

### Maximize Site Coverage

For On-Load implementations, install the tag across **all website pages**, not just those with current affiliate links. This approach:

* Enables immediate link monetization on any page
* Eliminates future re-integration requirements
* Ensures consistent tracking site-wide
* Reduces ongoing maintenance

### Maintain Tag Performance

Re-validate tag functionality after significant site modifications:

* Content management system migrations
* Tag manager updates or changes
* Theme or template replacements
* Major structural HTML modifications
* JavaScript framework updates

### Regular Testing Protocol

* Verify tag loads correctly using browser developer tools
* Test sample affiliate links for proper tracking
* Monitor browser console for error messages
* Confirm tracking data flows to CJ reporting