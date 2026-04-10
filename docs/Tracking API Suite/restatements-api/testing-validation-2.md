---
title: Testing & Validation
deprecated: false
hidden: true
metadata:
  robots: index
---
## How to check if your API request processed

All successful new orders, restatements, and cancellations will be available as a new line item for that order in our Commission Detail report. You may access this information using our Commission Detail API or Commission Detail reporting in the CJ Account Manager.

For every order restatement that successfully processes, Commission Detail reports will include two new records with two unique commission IDs for the restatement. One record will appear as a "zero" record, and will be a full reversal of the order. The subsequent record will represent the new state of the order and include all information provided in the order restatement.
