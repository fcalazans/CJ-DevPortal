---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
CJ's Data Transfer system enables advertisers to track qualified publisher-referred leads and orders on their system and transfer this data to CJ on a scheduled basis. The CJ Data Import System supports New Orders, Order Restatements, and Order Cancellations files. This page covers the detailed steps involved in transferring Order Restatements data to CJ Affiliate.

***

## What Are Order Restatements?

Order Restatements allow you to change or add attributes to a commissionable order or lead that is not already locked or closed. When you send a restatement, you are sending a **full overwrite** of the order in its current state — CJ's system will completely replace the existing order with the information provided. No delta calculation is performed.

***

## Rules for Restatements

* Restatements overwrite the existing order details; CJ's system will not calculate deltas on restatements.
* Restatements can only be sent for commissionable orders.
* Restatements can only be sent for orders that are not locked or closed.
* Restatements can be sent for orders that were originally reported through any method — including the Universal Tag, batch file, or server-to-server.
* Restatements cannot change key identifying fields: Enterprise ID, Order ID, or Action ID.
* Restatements for orders with open-ended locking must contain a `status` field value of `Pending` or `Accepted` in order to process.
* Restatements cannot be sent with update times in the future.
* Restatements do not allow for changing whether an order is or is not commissionable, nor changing which publisher gets paid a commission. You can send a `cjEvent` value with a restatement, but CJ's system will not use that value if it differs from the original order.
* If you want to change a non-commissionable order to commissionable, you must submit it to CJ as a new order.
* If a restatement is sent with any attributes that would make a commissionable order non-commissionable (e.g. an excluded or exclusive coupon code), the restatement will fail and the order will not be changed.

***

## How to Upload Your File

<DataFileUpload />
