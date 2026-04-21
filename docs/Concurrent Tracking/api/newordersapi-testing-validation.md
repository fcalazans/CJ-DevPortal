---
title: Testing & Validation
deprecated: false
hidden: true
metadata:
  robots: index
---
# CJ Test Link

<GetTestLink />

# Testing Scenarios

<TestingScenarios />

# New Orders API Processing

After placing a test order using a CJ Test Link, the best way to confirm a successful createOrders API call was sent, is to confirm that a submissionId value is returned on the API response.

```Text createOrders Reponse
```

# Order Processing and Validation

When CJ receives a successful API request, it passes to the order processing system for validation before any record is created or updated. The checks below run on every request — new orders, restatements, and cancellations.

***

## Validation Rules

When your Tracking API request is sent successfully, that request is sent to our order processing system that will validate whether your new order or order change can be processed. This system validates things like the following:

<SectionWhite>
  **Order existence**:
  For new orders, the system applies the duplicate order ID logic configured for your program. For restatements and cancellations, the order must already exist in the system and be commissionable.

  **Order status**:
  The order must not be locked or closed. Restatements and cancellations submitted against locked or closed orders will not be processed.

  **Action ID ownership**:
  The Action ID in the request must belong to the same account as the Enterprise ID. Mismatched IDs will fail validation.

  **Change validity**
  Restatements cannot change a commissionable order to non-commissionable, and cannot transfer a commission to a different publisher.

  **Open-ended locking cycle**
  If the order has an open-ended locking cycle, a `Status` field is required on every restatement and cancellation request. Requests without it will not be processed.
</SectionWhite>

<Callout icon="📋" theme="default">
  **Processing time**

  Order processing can take up to an hour or longer. Successful requests appear in the Commission Detail report and API once processing is complete.
</Callout>

***

## Checking Your Results

After submitting requests, use the Commission Detail report or API to confirm changes appear as expected. Requests that passed initial submission but failed during processing will not appear in reporting.

If you're unable to see changes in Commission Detail after the processing window, contact your CJ team member — they can pull additional detail on what occurred during processing.
