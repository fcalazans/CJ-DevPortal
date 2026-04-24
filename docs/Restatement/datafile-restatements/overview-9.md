---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
## Overview

Order restatements allow you to update or correct commission-eligible transactions that have already been tracked in the system. When you need to modify order details like amounts, item information, or other transaction attributes, restatements provide a structured way to ensure accurate commission calculations.

> **Important:** Resta stements completely overwrite existing order data. The updated information you provide will replace **all** current order details — no delta calculation is performed.

***

## When to Use Order Restatements

* **Correct transaction amounts** — adjust order totals after returns, exchanges, or pricing corrections to keep commission calculations accurate.
* **Update item-level details** — modify SKUs, quantities, or unit prices for multi-item orders when the original submission contained incorrect data.
* **Fix data entry errors** — correct mistakes in previously submitted orders, such as wrong amounts, incorrect custom parameters, or missing fields.
* **Add missing information** — supplement existing transactions with data that wasn't available at the time of the original submission.

***

## Restatement Rules and Limitations

**What you can do:**

* Update any order that is not locked or closed.
* Modify orders originally submitted through any tracking method — Universal Tag, batch file, or server-to-server.
* Change order amounts, item details, and custom parameters.
* Update orders with a status of Pending or Accepted.

**What you cannot do:**

* Change key identifying fields: Enterprise ID, Order ID, or Action ID.
* Modify which publisher receives commission.
* Convert a non-commissionable order to commissionable — submit it as a new order instead.
* Use future dates in the `updateTime` field.
* Include attributes that would make a commissionable order non-commissionable (e.g. excluded coupon codes). The entire restatement will fail if such attributes are present.

***

## How to Upload Your File

<DataFileUpload />
