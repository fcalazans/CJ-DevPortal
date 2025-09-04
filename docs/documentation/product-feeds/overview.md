---
title: Overview
deprecated: false
hidden: false
metadata:
  robots: index
---
**Product Feeds Overview**

**What Are Product Feeds?**

Product feeds are structured data files that contain detailed

information about your products, services, or financial offerings,

formatted specifically for CJ's affiliate marketing platform. Unlike

individual product listings, feeds provide comprehensive catalog data

that enables CJ publishers to access, search, and promote your entire

inventory through automated systems and marketing tools.

Product feeds serve as the primary data pipeline between your business

and CJ's network of publishers, ensuring real-time access to accurate

product information, pricing, and availability across all affiliate

marketing channels.

**Key Point**: Product feeds automate affiliate marketing by providing

publishers with searchable, up-to-date catalog data. Use feeds to scale

affiliate promotion beyond individual product placements.

**Prerequisites and Setup Requirements**

**Account Configuration**

Before implementing product feeds, verify you have:

* **System Access**: Data Transfer SFTP system credentials from your

Client Integration Engineer, your authentication API token if using

the API method

* **Product Data**: Access to complete product catalog with required

fields

**Technical Readiness**

**For File-Based Processing:**

* File generation capability (Google Shopping format)

* File transfer access (SFTP, web upload, or HTTP/HTTPS hosting)

**For API Integration:**

* Development resources for GraphQL API implementation

* Real-time data synchronization capabilities

* Error handling and retry logic for feed processing

**Data Eligibility**

Your product catalog must meet these criteria:

* Complete required field data for all products

* Consistent product identifiers and categorization

* High-quality product images and descriptions

* Current pricing and availability information

* Compliance with CJ's data quality standards

**Feed Categories and Data Types**

**Product Feeds (Retail)** Standard e-commerce inventory including:

* Physical products with SKUs and variants

* Digital products and software downloads

* Subscription services and memberships

* Product bundles and promotional packages

**Travel and Experiences Feeds** Location and booking-based services

including:

* Hotel accommodations and vacation rentals

* Flight bookings and transportation services

* Tours, activities, and experience packages

* Event tickets and entertainment bookings

**Finance Feeds** Financial products and services including:

* Credit cards and lending products

* Insurance policies and coverage options

* Investment services and trading platforms

* Banking products and financial tools

**Choosing Your Implementation Method**

**SFTP File Transfer: Best for Scheduled Updates**

**Recommended When You:**

* Process large product catalogs (1000+ products)

* Update inventory on scheduled intervals (daily, weekly)

* Have established file-based workflow processes

* Need enterprise-grade security and reliability

**Business Benefits:**

* Handles unlimited file sizes efficiently

* Integrates with existing automated systems

* Provides email notifications for processing status

* Supports scheduled, unattended operations

**How It Works:** SFTP enables secure, automated file transfers where

your system uploads feed files to CJ's servers on predetermined

schedules, ensuring publisher access to current product information.

**Web Upload: Best for Small Catalogs**

**Recommended When You:**

* Manage catalogs under 100MB file size

* Update products manually or infrequently

* Prefer browser-based management interfaces

* Need immediate upload confirmation

**Business Benefits:**

* No technical setup or development required

* Immediate processing through web interface

* Visual confirmation of upload status

* Perfect for testing and small-scale operations

**HTTP/HTTPS Pull: Best for Dynamic Inventories**

**Recommended When You:**

* Maintain real-time inventory management systems

* Host product feeds on your own infrastructure

* Need immediate inventory updates reflected in affiliate channels

* Have reliable web hosting and bandwidth capabilities

**Business Benefits:**

* Real-time inventory synchronization

* Reduces manual upload processes

* Integrates with existing web infrastructure

* Automatic scheduled retrieval by CJ systems

**GraphQL API: Best for Real-Time Integration**

**Recommended When You:**

* Need immediate product updates and synchronization

* Process individual or batch product modifications

* Have robust development team capabilities

* Require programmatic integration with existing systems

**Business Benefits:**

* Real-time product data accuracy

* Seamless system integration possibilities

* Immediate error feedback and resolution

* Advanced query capabilities for complex catalogs

**When to Use API vs. Batch Files**

**Use the API when:**

* You have frequent, small updates (\< 1,000 products at a time)

* You need real-time synchronization

* You're building automated systems

* You want to update specific products without affecting others

**Use batch file uploads when:**

* You have a large catalog (> 10,000 products)

* You're doing initial catalog setup

* You need to replace your entire catalog

**⚠️ Important**: Avoid using both API and batch files simultaneously as

this may cause data conflicts.

**Getting Started**

**Step 1: Assess Your Requirements**

* Determine product catalog size and complexity

* Identify update frequency needs (real-time vs. scheduled)

* Evaluate available technical resources and capabilities

**Step 2: Choose Your Implementation Method**

* Large catalogs + scheduled updates = SFTP or HTTP/HTTPS approach

* Small catalogs + manual management = Web Upload

* Real-time requirements + development resources = GraphQL API

**Step 3: Implementation Planning**

* Review detailed technical documentation for your chosen method

* Plan testing with sample product data before full deployment

* Coordinate with your CJ team for validation assistance

* Establish monitoring and error handling procedures

**Feed Performance and Publisher Integration**

**Publisher Access Capabilities**

Once your feed is active, CJ publishers can:

* Browse your complete product catalog through CJ's search interface

* Generate affiliate tracking links automatically for any product

* Access promotional assets including images, descriptions, and

specifications

* Create product widgets and comparison tools for website integration

* Set up automated campaigns based on product categories or

performance metrics

**Performance Monitoring**

CJ provides comprehensive analytics including:

* Product-level click-through and conversion rates

* Publisher engagement metrics by product category

* Commission tracking and attribution reporting

* Feed health monitoring and data quality assessments

**SEO Metadata for Understanding Product Feeds**

**Meta Description**

Complete guide to CJ product feeds for affiliate marketing. Learn feed

types (product, travel, finance), transfer methods including GraphQL

API, required data fields, and setup process to connect with CJ's

publisher network.

**SEO Title**

Product Feeds Guide | Affiliate Marketing Automation | CJ Affiliate

**Primary Keywords**

* Product feeds

* Affiliate marketing feeds

* CJ product feeds

* Product catalog affiliate

* Feed setup CJ

* Affiliate product data

* CJ Affiliate feeds

* Product feed integration

**Long-tail Keywords**

* How to set up CJ product feeds

* Product feed vs individual affiliate links

* CJ Affiliate product catalog setup

* GraphQL API product feeds implementation

* SFTP product feed configuration

* Travel and finance feed setup

* Affiliate marketing product automation

* CJ publisher product access

**Content Tags**

* Affiliate Marketing

* Product Management

* Feed Integration

* Catalog Management

* API Integration

* File Processing

* Data Automation

* Publisher Tools
