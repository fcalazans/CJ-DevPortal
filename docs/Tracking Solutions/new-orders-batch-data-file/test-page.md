---
title: Test Page
deprecated: false
hidden: true
metadata:
  robots: index
---
# Building Your New Orders Data File

<PreflightNote
  items={[
    "Each order requires a unique combination of actionTrackerId, enterpriseId, subscriptionId, and orderId to be processed.",
    "Replace all placeholder values with your actual data. Brackets are for illustration only and should not appear in your final file.",
    "Orders must use past dates — future event times are not accepted.",
    "Only CSV (Comma Separated Values) format is accepted. Do not include commas within field values, as they will break parsing."
  ]}
/>

## Header Row

The first row of your file must contain the field names you intend to submit. Only include fields you are populating — unused fields do not need to appear in the header. The order of columns in the header determines the order of values in every data row.
