---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
This guide walks you through the required test scenarios for your vertical before going live with CJ tracking. Each vertical has different conversion events and discount structures — use the scenarios below to confirm your implementation is firing correctly and that the data CJ receives matches what your platform generates.

<Callout icon="🚧" theme="warn">
  The scenarios on this page represent commonly tested situations for each vertical. They are not exhaustive — your account may have additional action trackers, custom parameters, or program-specific requirements that require further testing. Contact your CJ Integration Engineer for a complete list of scenarios specific to your account setup.
</Callout>

## Getting a Test Link

Before you can test, you need a CJ test link. This generates a unique `cjevent` value that ties your test conversion back to a tracked click.

<GetTestLink />

### Choose your vertical

* [Retail](/docs/testing-scenarios-retail) — Product purchases, cart tracking, SKU-level validation
* [Finance](/docs/testing-scenarios-finance) — Credit card applications, account openings, leads
* [Travel](/docs/testing-scenarios-travel) — Bookings, reservations, itinerary-based conversions
* [Network Services](/docs/testing-scenarios-network-services) — Subscriptions, activations, service signups

## How the Commissionable Subtotal is Calculated

Once your test conversions are firing, use the formula below to confirm CJ is calculating the commissionable subtotal the same way your platform does.

<CommissionableSubtotal />
