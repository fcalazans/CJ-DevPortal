---
title: Overview
deprecated: false
hidden: true
metadata:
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

<br />
