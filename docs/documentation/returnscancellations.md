---
title: Returns and Cancellations
deprecated: false
hidden: false
metadata:
  robots: index
---
# Order Restatement

The Order Restatements solution is part of CJ's Data Transfer system that allows advertisers to modify existing orders by changing or adding attributes to commissionable orders or leads. Key points include:

* Restatements completely overwrite the current state of an order with new information provided
* Only applicable to commissionable orders that are not already locked or closed
* Can be used for orders reported through any method (Universal Tag, batch file, server-to-server)
* Cannot change key identifying fields like Enterprise ID, Order ID, or Action ID
* For orders with open-ended locking, must include Status field value of "Pending" or "Accepted"
* Cannot be sent with update times in the future
* Cannot change whether an order is commissionable or which publisher receives commission
* If attributes would make a commissionable order non-commissionable, the restatement will fail
* Non-commissionable orders that need to become commissionable must be sent as new orders

This solution enables advertisers to update order details within the CJ affiliate system while maintaining data integrity and commission structure.

# Order Cancellation

The Order Cancellations solution is part of CJ's Data Transfer system that allows advertisers to cancel existing orders previously accepted in the CJ system. Here are the key points:

* It's equivalent to what CJ traditionally called a "full correction" in their batch corrections process
* When an order is cancelled, the system zeros out the sale amount, item quantities, publisher commission, and CJ fee
* For orders using open-ended locking, an order status of 'Declined' must be included
* Optional Correction Reason can be included with a cancellation request
* Cancellations cannot be processed for orders already in Locked or Closed status
* If order attributes need to be changed before cancellation, they must first be restated
* For orders with open-ended locking cycle, the Status field must always be passed in Order Cancellation files (supporting status of 'Declined')

This solution allows advertisers to properly cancel orders within the CJ affiliate tracking system, ensuring accurate reporting and commission calculations.