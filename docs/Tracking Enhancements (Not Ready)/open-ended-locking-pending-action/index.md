---
title: Open Ended Lifecycle (Pending Action)
deprecated: false
hidden: true
metadata:
  robots: index
---
# Open-Ended Locked Actions (Pending Actions)

## Overview

Open-Ended Locked Actions, also known as Pending Actions, provide a specialized tracking solution for advertisers whose tracking requires extended locking periods. Unlike standard CJ transactions that lock within predetermined timeframes, these actions allow advertisers to maintain control over when orders transition from "New" to "Locked" status—accommodating sales or bookings that require up to a year or more to confirm, and permit advertisers to control when orders are locked and paid to publishers.

<br />

## Transaction Lifecycle Flow

The following diagram illustrates how an Open-Ended Locked Action moves from initial tracking through to final resolution:

```mermaid
flowchart TD
    A[Booking Tracked via CJ] --> B[Transaction Status: New / Pending]
    B --> C[Extended Confirmation Period]
    C --> D[Advertiser Automated System Reviews Booking]
    D --> E{Booking Status?}

    E -->|Confirmed| F[Restatement Sent via API]
    E -->|Modified| G[Restatement Sent with Updated Amount]
    E -->|Cancelled| H[Cancellation Sent via API]

    F --> I[Status: Accepted]
    G --> I
    H --> J[Status: Declined]

    I --> K[Transaction Locked]
    K --> L[Commission Paid to Publisher]
    L --> M[Invoiced to Advertiser]

    J --> N[No Commission Paid]

    style A fill:#4A90D9,color:#fff
    style B fill:#F5A623,color:#fff
    style K fill:#7ED321,color:#fff
    style J fill:#D0021B,color:#fff
    style L fill:#7ED321,color:#fff
    style N fill:#D0021B,color:#fff
```

## What Are Open-Ended Locked Actions?

Open-Ended Locked Actions are a flexible transaction management tool that addresses the unique needs of advertisers where:

* **Confirmation periods exceed standard limits** - Travel bookings often require weeks or months to confirm
* **Order values may change** - Final booking amounts can increase or decrease from initial reservations
* **Advertiser control is essential** - Travel companies need to decide when to lock commissions based on booking status

This solution replaces the need for separate tracking actions by consolidating the entire booking lifecycle into a single, pending action.

### Primary Use Case: Travel Advertisers

Open-Ended Locked Actions are specifically designed for travel industry advertisers who track:

* Hotel bookings and reservations
* Vacation package sales
* Flight bookings with extended confirmation periods
* Car rental reservations
* Cruise bookings
* Tour and activity reservations

## Why Use Open-Ended Locked Actions?

### Extended Booking Lifecycles

Travel bookings operate on extended timelines that don't align with traditional e-commerce transaction patterns. Hotel reservations, vacation packages, and other travel services often require:

* Customer confirmation periods
* Payment processing
* Booking modifications or cancellations
* Booking or sale completion

### Financial Accuracy

By allowing advertisers to control when commissions lock, this solution ensures:

* Publishers receive accurate commission payments
* Advertisers avoid paying for cancelled bookings
* Order value adjustments reflect final booking amounts
* Financial reporting aligns with actual business outcomes

### Important Restriction

**This solution should NOT be applied to retail vertical advertisers.** Retail transactions typically have shorter confirmation periods that align with standard CJ transaction lifecycle options.

## Implementation Requirements

### 1. Automated Locking Solutions

Advertisers must implement automated systems to manage booking status:

* **Automated job scheduling** to regularly process pending bookings
* **Systematic locking or cancellation** of bookings based on status
* **No manual file processing** - eliminates human error and ensures consistency

### 2. Start Date Tracking

**Required vertical parameter** that serves multiple purposes:

* Start of item duration (check-in date/time, arrival date/time, contract start date/time, etc.)
* Must be in ISO8601 Timestamp formatting (yyyy-mm-ddThh24:mm:ss.sssZ)
* Example format: 2025-06-24T15:42:07.123Z
* Sets clear expectations with publishers
* Enables proactive booking management

### 3. End Date Time Tracking

**Required vertical parameter** that serves multiple purposes:

* End of item duration (check-out date/time, departure date/time, contract end date/time, etc.)
* Must be in ISO8601 Timestamp formatting (yyyy-mm-ddThh24:mm:ss.sssZ)
* Example format: 2025-06-24T15:42:07.123Z
* Example with timezone offset: 2025-06-24T15:42:07.123-05:00
* Sets clear payment expectations with publishers

**Best Practice**: When booking end dates change, advertisers should provide restatements to publishers to maintain transparent expectations.

### 4. CJ Commission Detail API Integration

Advertisers must utilize CJ's Commission Detail API or export functionality to:

* **Identify all bookings** tracked through CJ's system
* **Avoid reliance** on internal CRM systems alone
* **Ensure comprehensive tracking** of all commission-eligible bookings

### 5. Process Validation and Testing

**Required testing includes**:

* **Submitting an initial test** - Placing a test reservation to initiate the purchase flow
* **Cancellation process validation** - Ensure cancelled bookings return a status of "Declined"
* **Restatement process testing** - Ensure valid bookings return a status of "Accepted"
* **End-to-end workflow testing** - Confirm entire booking lifecycle operates as expected

This validation prevents pending commissions or fees from accumulating on advertiser accounts.

[Commission Detail API Page](https://developers.cj.com/graphql/reference/Commission%20Detail)

## Billing and Payment Structure

### Monthly Invoicing Cycle

Advertisers receive monthly invoices for:

* **Locked actions** processed during the billing period
* **Associated commissions** for confirmed bookings
* **Platform fees** related to locked transactions

### Payment Timing

Invoicing occurs based on when actions transition to "Locked" status, not when bookings were initially tracked. This ensures payment accuracy and aligns with actual booking confirmations.

## Requirements

Before implementing Open-Ended Locked Actions, ensure you meet all the requirements below:

* **Travel vertical verification** - Confirm advertiser operates in travel industry
* **Automated systems development** - Build or configure automated booking management
* **Start Date Time parameter setup** - Implement required tracking parameter
* **End Date Time parameter setup** - Implement required tracking parameter
* **API integration completion** - Connect to CJ Commission Detail API
* **Testing validation** - Complete cancellation and restatement process testing
* **Process documentation** - Document internal procedures for booking management

## Key Benefits Summary

* **Extended booking management** for travel industry requirements
* **Advertiser control** over commission locking timing
* **Flexible order value adjustments** to reflect final booking amounts
* **Automated processing** reduces manual intervention and errors
* **Accurate financial reporting** aligns with actual booking outcomes
* **Publisher transparency** through clear booking status communication

## Next Steps

To implement Open-Ended Locked Actions for travel advertiser clients:

1. **Assess advertiser eligibility** - Verify travel vertical and booking confirmation requirements with your Client Integration Engineer and Client Activation Manager
2. **Review technical requirements** - Evaluate current systems against implementation requirements
3. **Configure automated systems** - Set up booking management automation
4. **Test and validate** - Complete comprehensive testing of all processes
5. **Launch and monitor** - Deploy solution and monitor booking management effectiveness

_For technical implementation details, API documentation, and integration support, refer to the CJ Technical Integration Guide or contact your technical account manager._
