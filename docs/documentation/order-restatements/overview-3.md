---
title: Overview
deprecated: false
hidden: false
metadata:
  title: Order Restatements Guide | Update Affiliate Transaction Data
  description: >-
    Learn how to update affiliate transaction data with order restatements.
    Complete guide covering SFTP files and API methods for correcting
    commission-eligible orders.
  keywords:
    - Order restatements
    - Affiliate transaction updates
    - Commission adjustments
    - Order corrections affiliate
    - Transaction restatements
    - Affiliate order modifications
    - Commission Junction restatements
    - Order data corrections
    - How to update affiliate transaction data
    - Order restatement vs original transaction
    - Affiliate commission correction process
    - SFTP order restatements setup
    - API order restatements implementation
    - Commission Junction order corrections
    - Affiliate tracking data updates
  robots: index
next:
  pages:
    - slug: transfer-methods
      title: Transfer Methods
      type: basic
---
# Understanding Order Restatements

## What Are Order Restatements?

Order restatements update affiliate transaction data after you've already tracked the original order. Think of them as "edit" buttons for commission-eligible transactions—they completely replace existing order details with corrected information to ensure accurate affiliate payouts.

> **Key Point**: Restatements overwrite all existing data. You send the complete, corrected order information, not just the changes.

## Common Business Scenarios

### For Marketers and Account Managers

Your marketing campaigns generate affiliate sales, but business needs often require updates:

**Customer Service Scenarios:**

* A customer returns 2 out of 5 items from their $200 order
* You discover a promotional discount wasn't applied correctly
* Product exchanges change the final order value
* Customer cancellations after initial commission calculation

**Campaign Management:**

* Tracking parameter corrections for attribution analysis
* Custom field updates for segmentation reporting
* Order categorization adjustments for performance metrics

### For Developers and Technical Teams

You need programmatic ways to maintain data accuracy:

**Data Quality Issues:**

* API integration errors requiring transaction corrections
* Database sync problems between systems
* Missing or incorrect product SKU information
* Timestamp or currency formatting mistakes

## Prerequisites and Setup Requirements

### Account Configuration

Before you can process restatements, verify you have:

* **System Access**: Data Transfer system credentials from your Client Integration Engineer
* **Account Identifiers**: Your Company ID, Enterprise ID, and Subscription ID
* **Order Tracking**: Access to original Order IDs and Action Tracker IDs

### Technical Readiness

**For File-Based Processing:**

* CSV file generation capability
* Understanding of ISO 8601 timestamp format (`2021-05-12T03:04:05.6-07:00`)
* File transfer access (SFTP or web upload)

**For API Integration:**

* Development resources for REST API implementation
* Error handling and retry logic capabilities
* Real-time processing requirements assessment

### Order Eligibility

You can only restate orders that meet these criteria:

* Commission-eligible transactions
* Orders not yet locked or closed in the system
* Any tracking method origin (Universal Tag, batch files, server-to-server)

## Choosing Your Implementation Method

### SFTP File Imports: Best for Bulk Operations

**Recommended When You:**

* Process hundreds or thousands of corrections monthly
* Run scheduled correction batches (daily, weekly)
* Prefer file-based workflows your team already uses
* Need detailed audit trails through file archives
* Have limited API development resources

**Business Benefits:**

* Handles large-scale corrections efficiently
* Integrates with existing file-based processes
* Provides email notifications for processing status
* Supports complex multi-item order corrections

**Example Use Case:** An e-commerce company processes weekly return batches affecting 500+ affiliate transactions, requiring systematic commission adjustments.

### Restatements API: Best for Real-Time Updates

**Recommended When You:**

* Need immediate transaction corrections
* Process individual or small batches of updates
* Have robust development team capabilities
* Require programmatic integration with existing systems
* Need instant confirmation of processing results

**Business Benefits:**

* Real-time commission accuracy
* Seamless system integration possibilities
* Immediate error feedback and resolution
* Automated workflow integration potential

**Example Use Case:** A SaaS platform automatically adjusts affiliate commissions when customers upgrade or downgrade subscriptions in real-time.

## Decision Framework

| Factor          | SFTP File Imports    | Restatements API         |
| --------------- | -------------------- | ------------------------ |
| **Volume**      | High-volume batches  | Individual transactions  |
| **Timing**      | Scheduled processing | Immediate updates        |
| **Resources**   | Minimal development  | API development required |
| **Integration** | File-based systems   | Application integration  |
| **Monitoring**  | Email notifications  | Real-time responses      |

## Getting Started

### Step 1: Assess Your Needs

* Estimate monthly restatement volume
* Identify timing requirements (batch vs. real-time)
* Evaluate available technical resources

### Step 2: Choose Your Method

* High volume + scheduled updates = SFTP approach
* Low volume + immediate needs = API approach
* Mixed requirements = Consider hybrid implementation

### Step 3: Implementation Planning

* Contact your Client Integration Engineer for setup assistance
* Review detailed documentation for your chosen method
* Plan testing with small data sets before full deployment

## Next Steps

Ready to implement order restatements? Choose your path:

* **[SFTP File Format Guide](order-restatements-file-guide)** - Complete CSV formatting and upload instructions
* **[Restatements API Documentation](restatements-api-reference)** - GraphQL API endpoints and integration examples
* **[Testing and Validation](restatement-testing-guide)** - Best practices for validating your implementation

***

_Need help choosing the right approach? Contact your Client Integration Engineer for personalized guidance based on your specific use case and technical requirements._