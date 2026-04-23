---
title: Overview
deprecated: false
hidden: true
icon: far fa-compass
metadata:
  robots: index
---
# How restatements work

Restatements **overwrite** the existing order—CJ does not calculate deltas. Fields you omit will be removed, fields you include will replace what was previously on the order. You can restate orders originally reported through any method (Universal Tag, API, Data File, or S2S).

For every restatement that successfully processes, Commission Detail reports will include two new records with two unique commission IDs — one as a full reversal of the prior state, and one representing the new state of the order.

<PreflightNote
  items={[
    "Update times cannot be in the future",
    "Please limit submissions to a maximum of 10,000 orders at a time.",
    "There is no limit to the number of times an advertiser can modify an individual order. Keep in mind that every order change reflects as two additional records tied to that order in Commission Detail reporting and publishers' reporting.",
    "**Open-ended locking** orders must include `Status` = `Pended` or `Accepted`"
  ]}
/>

# Rules for using restatements

**What you can restate**:

* **CJ referred events** - Commissionable events only
* **Must be in lifecycle** - Orders that are not locked or closed

**What you cannot change**:

* **Key identifiers** — Enterprise ID, Order ID, or Action ID
* **Commissionable status** — A non-commissionable order cannot become commissionable via restatement; submit it as a new order instead
* **Publisher attribution** — You can include a `cjevent` value, but the system ignores it if changed from the original

<Callout icon="⚠️" theme="warn">
  **Failure condition:** If a restatement includes attributes that would make a commissionable order non-commissionable (e.g., an excluded coupon code), the restatement fails and the order remains unchanged.
</Callout>

# How to send restatements

<RestatementOptions />

# Open Ended Lifecycle

<Callout icon="❗️" theme="error">
  Only applicable for Travel accounts that have Open Ended Lifecycle enabled.
</Callout>

<OpenEndedLifecycle />

<br />
