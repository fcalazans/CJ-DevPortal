---
title: Testing & Validation
deprecated: false
hidden: true
metadata:
  robots: index
---
## How to check if your API request processed

All successful new orders, restatements, and cancellations will be available as a new line item for that order in our Commission Detail report. You may access this information using our Commission Detail API or Commission Detail reporting in the CJ Account Manager.

### Verifying Your Request Processed

Successful cancellation appear in Commission Detail reporting as two new line items tied to the original order:

* A **zero record** — a full reversal of the prior order state
* A **cancellation record** — the new state of the order with all zeroed out values. 

You can access this in CJ Account Manager under Commission Detail reporting, or via the Commission Detail API. Processing can take up to an hour. If your cancellation does not appear after that window, contact your CJ team member for assistance.
