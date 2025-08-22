---
title: Overview
deprecated: false
hidden: false
metadata:
  title: SEO Metadata for Understanding Order Cancellations
  description: >-
    Learn how to cancel affiliate transactions with order cancellations.
    Complete guide covering SFTP files and API methods for removing
    commission-eligible orders from your affiliate program.
  keywords:
    - Order cancellations
    - Affiliate transaction removal
    - Commission cancellations
    - Cancel affiliate orders
    - Transaction cancellations
    - Affiliate order removal
    - Commission Junction cancellations
    - Order cancellation process
    - How to cancel affiliate transactions
    - Order cancellation vs order restatement
    - Affiliate commission removal process
    - SFTP order cancellations setup
    - API order cancellations implementation
    - Commission Junction order removal
    - Affiliate program cancellation policy
    - Cancel commission eligible orders
    - Affiliate Marketing
    - Commission Management
    - Order Processing
    - Transaction Management
    - API Integration
    - File Processing
    - Data Management
    - Affiliate Program Management
  robots: index
---
# Cancellations Overview

## What Are Order Cancellations?

Order cancellations remove affiliate transactions from commission calculations when orders are canceled or returned by customers. Unlike order restatements that update existing transaction details, cancellations entirely eliminate the commission-eligible status of an order to ensure accurate affiliate payouts. When customers cancel their orders or return products for full refunds, these orders should be cancelled from your affiliate program to maintain commission accuracy.

**Key Point**: Cancellations completely remove orders from commission calculations. Use restatements when you need to modify order details rather than eliminate them entirely.

## Common Business Scenarios

### For Marketers and Account Managers

Your affiliate program generates sales, but customer behavior often requires order removals:

**Customer Service Scenarios:**

* Full product returns resulting in complete refunds - these should be cancelled
* Orders canceled or returned by customers within return policy timeframes
* Fraudulent transactions discovered after initial tracking
* Payment failures that cannot be resolved
* Customer requests for full refunds within cancellation policy

**Campaign Management:**

* Eliminating orders that don't meet program terms and conditions
* Quality assurance corrections for campaign performance metrics

### For Developers and Technical Teams

You need systematic ways to maintain commission accuracy:

**Data Quality Issues:**

* Test environment data accidentally tracked in production
* System errors requiring transaction removal

## Prerequisites and Setup Requirements

### Account Configuration

Before processing cancellations, verify you have:

* **System Access**: Data Transfer SFTP system credentials from your Client Integration Engineer, your authentication API token if using the API method
* **Account Identifiers**: Your Company ID, Enterprise ID, and Subscription ID
* **Order Tracking**: Access to original Order IDs and Action Tracker IDs that need cancellation

### Technical Readiness

**For File-Based Processing:**

* CSV file generation capability
* File transfer access (SFTP or web upload)

**For API Integration:**

* Development resources for GraphQL API implementation
* Error handling and retry logic capabilities
* Real-time processing requirements assessment

### Order Eligibility

You can only cancel orders that meet these criteria:

* Commission-eligible transactions already in the system
* Orders not yet locked or closed in commission calculations
* Any tracking method origin (Universal Tag, batch files, server-to-server)
* Orders within your program's cancellation policy timeframe

## Choosing Your Implementation Method

### Manual Cancellations: Best for Individual Orders

**Recommended When You:**

* Need to cancel individual transactions quickly
* Process occasional cancellations without technical setup
* Want immediate visual confirmation of cancellation status
* Need to review transaction details before canceling

**Business Benefits:**

* No technical setup or development required
* Immediate processing through interface
* Visual confirmation of cancellation status
* Built-in safeguards against accidental cancellations

**How It Works:** Manual cancellations can be performed directly in the transaction reports interface, where individual orders can be manually cancelled with a few clicks.

### SFTP File Imports: Best for Bulk Cancellations

**Recommended When You:**

* Process hundreds or thousands of cancellations monthly
* Run scheduled cancellation batches (daily, weekly)
* Prefer file-based workflows your team already uses
* Have limited API development resources

**Business Benefits:**

* Handles large-scale cancellations efficiently
* Integrates with existing file-based processes
* Provides email notifications for processing status

### Cancellations API: Best for Real-Time Updates

**Recommended When You:**

* Need immediate transaction cancellations
* Process individual or small batches of cancellations
* Have robust development team capabilities
* Require programmatic integration with existing systems

**Business Benefits:**

* Real-time commission accuracy
* Seamless system integration possibilities
* Immediate error feedback and resolution
* Automated workflow integration potential

## Getting Started

### Step 1: Assess Your Needs

* Estimate monthly cancellation volume
* Identify timing requirements (batch vs. real-time)
* Evaluate available technical resources

### Step 2: Choose Your Method

* High volume + scheduled updates = SFTP or API approach
* Low volume + immediate needs = SFTP or Manual
* Mixed requirements = Consider hybrid implementation

### Step 3: Implementation Planning

* Review detailed documentation for your chosen method
* Plan testing with small data sets before full deployment
* Reach out to your Client Integration Engineer for assistance with validation

## Next Steps

Ready to implement order cancellations? Choose your path:

* [**SFTP File Format Guide**](https://developers.cj.com/docs/data-imports/order-cancellations-data) - Complete CSV formatting and upload instructions
* [**Cancellations API Documentation**](https://developers.cj.com/docs/advertiser-api-tracking/cancellations) - REST API endpoints and integration examples#