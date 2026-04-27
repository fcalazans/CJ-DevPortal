---
title: Overview
deprecated: false
hidden: true
icon: far fa-compass
metadata:
  robots: index
---
# How cancellations work

Order Cancellations allow you to cancel an existing order previously accepted into the CJ system. This concept is similar to what CJ has traditionally called a "full correction" for Advertisers using our batch corrections process.

<PreflightNote
  items={[
    "When you request to cancel an order, CJ will process the cancellation and adjust the sale amount, item quantities, publisher commission, and CJ fee to '0'.",
    "If the order you intend to cancel uses open-ended locking, you must pass an order status of 'Declined' in the cancelOrders request.",
    "You may pass an optional Correction Reason with an order cancellation request."
  ]}
/>

# Rules for using cancellations

**What you can cancel**:

* Commissionable orders only
* Orders that are not locked or closed
* Orders from any original tracking method

**What you cannot cancel**:

* If you need to change any other order attributes before cancelling an order, you must do so by restating the orders first.
* Order Cancellations do not allow you to change any order attributes directly, rather you identify the order you want to cancel and CJ's system processes the cancellation

# How to send cancellations

<CancellationOptions />

# Open Ended Lifecycle

<OpenEndedLifecycle />

<br />
