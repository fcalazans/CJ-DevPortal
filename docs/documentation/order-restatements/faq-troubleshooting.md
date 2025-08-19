---
title: FAQ & Troubleshooting
deprecated: false
hidden: false
metadata:
  robots: index
---
## Troubleshooting Common Issues

### File Upload Failures

* **Special characters**: Remove commas, semicolons (except as field separators), and other formatting characters from data values
* **Date format**: Ensure all timestamps follow ISO 8601 format
* **Required fields**: Verify all mandatory fields are present and properly formatted

### Processing Errors

* **Locked orders**: Cannot restate orders that are locked or closed
* **Invalid Action IDs**: Verify the `actionTrackerId` matches an existing commissionable transaction
* **Future dates**: Update times cannot be in the future
* **Non-commissionable attributes**: Remove any coupon codes or parameters that would make the order non-commissionable