---
title: Product Feed API
deprecated: false
hidden: true
icon: far fa-bolt-lightning
metadata:
  title: Product Feed API Implementation Guide | CJ Developer Portal
  description: >-
    Learn how to use CJ's GraphQL Product Feed API to import and manage
    products, search product catalog data, and subscribe to full product feed
    streams across Shopping, Travel, and Finance verticals.
  keywords:
    - CJ Product Feed API
    - GraphQL product feed CJ
    - affiliate product catalog API
    - CJ product import API
    - product feed subscription CJ
    - CJ advertiser product feed
    - product search API CJ
    - shopping feed GraphQL CJ
    - CJ Developer Portal API
    - affiliate product data feed
  robots: index
---
# Overview

This documentation provides technical specifications for CJ's GraphQL Product API that enables you to access specific product information from an advertiser's product feed (product catalog).

This API has three capabilities: **Product Import (Mutation)**, **Product Search (Query)** & **Product Feed (Subscription)**.

# Product Feed API

**Base URL:** `https://ads.api.cj.com/query`

CJ's GraphQL Product Feed API gives advertisers and publishers programmatic access to product catalog data. Use it to import and manage products, search for product details, and subscribe to full product feed streams.

***

## API Overview

The API has three capabilities:

<IntegrationSteps title="API Capabilities at a Glance">
  <Step title="Product Import (Mutation)" description="Advertisers can create, update, and delete products in their CJ product feed. This option is available for Shopping and Finance feeds only." badge="Advertiser Only" badgeColor="#34d399" href="#product-import" />

  <Step title="Product Search (Query)" description="Advertisers and publishers query product feed summaries and product details across Shopping, Travel, and Finance verticals." badge="All Users" badgeColor="#60a5fa" href="#product-search" />

  <Step title="Product Feed (Subscription)" description="Publishers stream an entire product feed in a single HTTP response. One feed at a time." badge="Publisher Only" badgeColor="#fbbf24" href="#product-feed-subscription" />
</IntegrationSteps>

> **Note:** Product feeds designated as private in the CJ Account Manager are not accessible through the Product Search API.

***

## API Token

<ApiSetup />