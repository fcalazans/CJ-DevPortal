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

## API Endpoints

<APIEndpoints />

## API Token

<ApiSetup />

<br />

<br />
