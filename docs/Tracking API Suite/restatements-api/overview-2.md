---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
## How Restatements Work

A restatement is not a delta update. Whatever you send in the `restateOrders` mutation becomes the new state of the order. Fields you omit will be removed, fields you include will replace what was previously on the order.

For every restatement that successfully processes, Commission Detail reports will include two new records with two unique commission IDs — one as a full reversal of the prior state, and one representing the new state of the order.

## Rules for Restatements

<br />

### How restatements work

Restatements **overwrite** the existing order—CJ does not calculate deltas. Fields you omit will be removed, fields you include will replace what was previously on the order. You can restate orders originally reported through any method (Universal Tag, API, Data File, or S2S).

### What you can restate

* Commissionable orders only
* Orders that are not locked or closed
* Orders from any original tracking method

### What you cannot change

* **Key identifiers** — Enterprise ID, Order ID, or Action ID
* **Commissionable status** — A non-commissionable order cannot become commissionable via restatement; submit it as a new order instead
* **Publisher attribution** — You can include a `cjevent` value, but the system ignores it if changed from the original

### Constraints

* Update times cannot be in the future
* Open-ended locking orders must include `Status` = `Pending` or `Accepting`

> ⚠️ **Failure condition:** If a restatement includes attributes that would make a commissionable order non-commissionable (e.g., an excluded coupon code), the restatement fails and the order remains unchanged.

## API Endpoints

<APIEndpoints />

## API Token

<ApiSetup />

<br />

<br />
