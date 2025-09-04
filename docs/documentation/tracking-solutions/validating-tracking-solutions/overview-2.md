---
title: Overview
deprecated: false
hidden: false
metadata:
  robots: index
---
<br />

# Testing Phase Overview

## What is the Testing Phase?

The testing phase is a critical validation step that occurs **after** your technical implementation is complete. During this phase, you'll simulate real customer transactions to verify that your tracking integration correctly sends data to CJ's servers.

## Why Testing is Required

Testing ensures that:

* Your tracking implementation captures transaction data accurately
* Commission calculations reflect the correct order values
* Different discount scenarios are handled properly
* Data flows correctly between your system and CJ's tracking servers

## High-Level Testing Process

The testing phase consists of four main steps:

1. **Create a Test Link** - Generate a special testing URL in CJ Account Manager (CJAM)
2. **Complete Test Scenarios** - Execute four different purchase scenarios with varying discount types
3. **Document Results** - Capture screenshots and order details for each test
4. **Submit for Review** - Provide test results to CJ for validation approval

***

# Creating Your Test Link

## Prerequisites

* Active CJ Account Manager (CJAM) access
* Completed technical implementation on your website

## Step-by-Step Instructions

1. **Access CJAM**
   * Log into the CJ Account Manager
   * Navigate to your account dashboard

2. **Navigate to Tag Testing**
   * Go to **Account** → **Tag Testing**
   * Select **"Create Test Link"**

3. **Configure Test Link**
   * **Name**: Enter a descriptive name for your test link (e.g., "Q2 2024 Integration Test")
   * **Destination URL**: Enter the URL where the test link should redirect (typically your homepage or product page)

4. **Generate Link**
   * Click **Create** to generate your test link
   * Copy the generated test link for use in testing scenarios

> ⚠️ **Important Note**: Test links cannot be deleted once created. Choose your naming convention carefully.

## How Test Links Work

Test links mimic live CJ affiliate links by automatically appending necessary tracking parameters to simulate real affiliate traffic. Each click generates a unique click ID for proper attribution testing.

***

# Required Testing Scenarios

## Testing Environment Setup

Before beginning any test scenario:

* **Browser Requirements**: Use a browser without ad-blockers installed
* **Product Requirements**: Each test order must include:
  * Two or more different products
  * At least one product with a quantity of 2 or more
* **Click Protocol**: Click the test link fresh for each new test scenario to generate a unique click ID
* **Order Completion**: You may cancel orders after reaching the confirmation/thank-you page

## Test Scenario 1: No Discount

**Objective**: Validate baseline tracking without any promotional discounts

**Steps**:

1. Click your test link
2. Add 2+ different items to cart (one with quantity 2+)
3. Complete checkout with **no discounts applied**
4. Proceed to confirmation/thank-you page
5. **Capture Screenshot**: Order summary including prices, taxes, shipping costs, and Order ID

## Test Scenario 2: Whole Order Discount

**Objective**: Validate tracking when cart-level discounts are applied

**Steps**:

1. Click your test link (new session)
2. Add 2+ different items to cart (one with quantity 2+)
3. Apply a **cart-level coupon** (affects entire order total)
4. Complete checkout process
5. **Capture Screenshot**: Order summary showing discount application, final totals, and Order ID

## Test Scenario 3: Item-Specific Discount

**Objective**: Validate tracking when individual product discounts are applied

**Steps**:

1. Click your test link (new session)
2. Add 2+ different items to cart (one with quantity 2+)
3. Apply a **product-level coupon** (affects specific items only)
4. Complete checkout process
5. **Capture Screenshot**: Order summary showing item-level discount and Order ID

## Test Scenario 4: Combined Discounts

**Objective**: Validate tracking when both cart-level and item-level discounts are applied simultaneously

**Steps**:

1. Click your test link (new session)
2. Add 2+ different items to cart (one with quantity 2+)
3. Apply **both** a cart-level discount AND an item-level discount
4. Complete checkout process
5. **Capture Screenshot**: Order summary showing both discount types and Order ID

***

# Documentation Requirements

## Required Screenshot Elements

Each test scenario screenshot must clearly show:

* **Product Details**: All items in order with quantities
* **Pricing Breakdown**: Subtotals, discounts applied, taxes, shipping
* **Final Total**: Complete order value after all adjustments
* **Order Identification**: Order ID or confirmation number
* **Discount Information**: Clear indication of which discounts were applied

## Submission Format

Organize your test results as follows:

```
Test 1 - No Discount:
- Screenshot: [order_summary_no_discount.png]
- Order ID: [12345]

Test 2 - Whole Order Discount:
- Screenshot: [order_summary_cart_discount.png]
- Order ID: [12346]
- Discount Type: Cart-level 15% off

Test 3 - Item Specific Discount:
- Screenshot: [order_summary_item_discount.png]
- Order ID: [12347]
- Discount Type: Product-level $10 off specific item

Test 4 - Combined Discounts:
- Screenshot: [order_summary_combined_discounts.png]
- Order ID: [12348]
- Discount Types: Cart-level 10% + Product-level $5 off
```

***

# Testing Checklist

## Before You Begin

* [ ] Technical implementation completed
* [ ] CJAM access confirmed
* [ ] Test link created and copied
* [ ] Browser without ad-blocker ready
* [ ] Products selected for testing (2+ items, one with quantity 2+)

## During Testing

* [ ] Fresh test link click for each scenario
* [ ] Correct product quantities added
* [ ] Appropriate discounts applied per scenario
* [ ] Screenshots captured at confirmation page
* [ ] Order IDs documented

## After Testing

* [ ] All four scenarios completed
* [ ] Screenshots review for clarity and completeness
* [ ] Documentation organized for submission
* [ ] Results submitted to CJ for validation

***

# Next Steps

Once you've completed all testing scenarios and documentation:

1. **Review** your screenshots ensure all required elements are visible
2. **Organize** your results according to the submission format
3. **Submit** your testing documentation to your CJ representative
4. **Await** validation approval from CJ's technical team

Your integration will be approved for live traffic once all test scenarios pass validation.

***

# Troubleshooting

## Common Issues

**Test Link Not Working**

* Verify the destination URL is accessible
* Check that the test link was copied completely
* Ensure you're using a browser without ad-blockers

**Order Not Completing**

* Verify your checkout process is functioning normally
* Check that payment processing is working (you can cancel after confirmation)
* Ensure all required fields are completed

**Missing Order Data**

* Confirm your tracking implementation is active
* Verify the test link generates unique click IDs
* Check that confirmation pages are loading properly

## Support Resources

For technical assistance:

* Contact your CJ Account Manager
* Submit a support ticket through CJAM
* Reference this documentation when describing issues
