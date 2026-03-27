---
title: Shopify
excerpt: >-
  The CJ Shopify Integration Plugin enables seamless affiliate tracking for your
  Shopify store through CJ's Universal Tag technology. This turnkey solution
  allows you to join the CJ Network and start tracking conversions within
  minutes of installation. 
deprecated: false
hidden: true
icon: fab fa-shopify
metadata:
  title: 'CJ Shopify Plugin: Affiliate Tracking Setup Guide & Requirements'
  description: >-
    The CJ Shopify Integration Plugin enables quick, seamless affiliate tracking
    for your Shopify store using CJ’s Universal Tag, allowing you to join the CJ
    Network and start tracking conversions in minutes - without compromising
    data privacy or existing tracking solutions.
  keywords:
    - CJ Shopify plugin
    - affiliate tracking
    - Shopify integration
    - CJ Universal Tag
    - conversion tracking
    - Shopify permissions
    - custom pixels
    - data privacy
    - CJ Network
  robots: index
---
> ⚠️ Important
>
> Do not remove or modify existing tracking solutions during integration unless explicitly instructed by your Client Integration Engineer. Changes to production tracking can negatively impact your affiliate program.

## Prerequisites & Requirements

### Required Information from CJ Team

Contact your CJ Client Integration Engineer (CIE) to obtain:

* **Enterprise ID**
* **Action ID**
* **Tag ID**

### Required Permissions

Before starting the installation, ensure you have the following Shopify permissions:

* **View customer events**
* **Manage and add custom pixels**
* **Install apps**

#### For Shopify Partners or Collaborators

If you're working as a Partner or Collaborator, request these permissions from the store admin:

1. Navigate to **Settings > Users and Permissions**
2. Select your collaborator account
3. Scroll to **Store permissions > Store settings**
4. Enable:
   1. View customer events
   2. Manage and add custom pixels

<Image align="center" width="500px" src="https://files.readme.io/fc0bfaa3a05b372915c2f074663b0674933f901b3ac216752b6624019e408c61-sc-1.png" />

### Browser Setup

* **Recommended browser:** Google Chrome
* **Required settings:** Allow pop-ups and redirects for Shopify Admin
* Check your browser's pop-up blocker settings if the plugin doesn't load

<Image align="center" width="700px" src="https://files.readme.io/4fad9df9bf099c2d5d9dd7bfce07297e9982d61d4e9ce5c78e0bb83a1a99bc22-sc-2.png" />

## Important Notes & Best Practices

### Data Collection & Privacy

* **No personal data storage:** The plugin does not store customer addresses, phone numbers, or other personal information

* **Customer status tracking:** Only uses order count to determine new vs. returning customer status

* **Pseudonymized data:** All tracking uses non-identifiable customer data

### Custom Pixels Requirement

All new plugin installations must use Shopify's Custom Pixels feature. This ensures secure, sandbox-based tracking that complies with Shopify's latest standards.