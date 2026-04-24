---
title: Cancellations API
deprecated: false
hidden: true
icon: far fa-bolt-lightning
metadata:
  title: >-
    CJ Order Cancellations API: Automate & Manage Commission Refunds | CJ
    Developer Portal
  description: >-
    Learn how to use CJ's Order Cancellation API to programmatically cancel
    orders, prevent commission charges, and manage transactions. Complete guide
    with GraphQL examples, testing procedures, and troubleshooting tips for
    developers and marketers.
  keywords:
    - CJ cancellation API
    - order cancellation
    - cancelOrders mutation
    - commission correction
    - GraphQL cancellation
    - CJ tracking API
    - order management
    - commission reversal
    - how to cancel CJ orders
    - CJ API order cancellation guide
    - troubleshoot CJ cancellation errors
  robots: index
---
## How cancellations work

The cancelOrders mutation allows you to tell CJ that you want to cancel an existing order and do not want to pay a commission or fee for that order. This concept is similar to what we traditionally call a "full correction" for advertisers using our batch corrections process.

### Requirements

* Orders must be unlocked and unclosed
* Open-ended locking orders must include `status` = Declined in the request
* To change order attributes before canceling, use restateOrders first

<Callout icon="⚠️" theme="warn">
  **Failure condition:** If a restatement includes attributes that would make a commissionable order non-commissionable (e.g., an excluded coupon code), the restatement fails and the order remains unchanged.
</Callout>

### Optional

* Include a correctionReason to document why the order was canceled

### Considerations

**Order modification limits**: There's no limit to how many times you can modify an individual order. However, each change creates two additional records in Commission Detail reporting and publisher reports—plan accordingly.
**Submission limits**: Limit requests to a maximum of 10,000 orders per submission.

## API Endpoints

<APIEndpoints />

## API Tokens

<ApiSetup />
