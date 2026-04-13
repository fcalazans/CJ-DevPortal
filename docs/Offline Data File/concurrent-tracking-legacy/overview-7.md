---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

The Concluded Action Data file type enables advertisers to notify CJ when a transaction that was originally booked or initiated online has subsequently completed offline. Rather than crediting a publisher at the time of the original booking, this method holds the commission until CJ receives authenticated concluding data that references the original transaction by its Order ID. Publishers are only paid once CJ confirms the concluding event occurred.

This transfer type is most commonly used in the Travel and Network Services verticals, where a customer books travel or initiates a service on the advertiser website but the trip or service activation happens offline at a later date. It is also used to notify CJ when a free trial has converted to a paid subscription.

***

<PreflightNote
  items={[
  "This is a 2-action program. You must have an initiated action (lead or sale) already configured in CJ Account Manager before you can set up a concluded action.",
  "Concluded action data files do not support item-level transaction data. If your program uses item-based commissions, this transfer type is not compatible.",
  "XML is not a supported file format for concluded action data. Files must be comma-delimited (CSV), tab-delimited, or pipe-delimited.",
  "Each original transaction (OID) can only be concluded one time. Submitting a concluding action against an OID that has already been concluded will be rejected.",
  "The Concluded transaction data set does not require your website to store and pass back referring publisher data. The system matches the concluding action to the original publisher credit via the OID."
]}
/>

***

## How the 2-Action Program Works

Concluded action data is built around a two-step sequence: an original action followed by a concluding action. The relationship between the two is one-to-one.

The original action is an initiated transaction that CJ has already tracked and credited to a referring publisher. This is typically a booking confirmation, a lead submission, or a trial sign-up. CJ records the Order ID (OID) for this transaction.

The concluding action is a subsequent real-world event that the advertiser submits to CJ via a data file. When CJ receives the file, it matches each concluding action to the OID of the original transaction and creates a new commission transaction for the publisher according to the program terms configured for the concluded action.

For example: a travel advertiser tracks flight bookings as the original (initiated) action. After passengers complete their trips, the advertiser submits a concluded action data file referencing the OIDs of the original bookings. Publishers receive their commission only after trip completion is confirmed, not at the time of booking.

***

## The Audit Period

The audit period is the maximum number of days following the original action during which a concluding action can be submitted and still qualify for a commission. The default audit period is 90 days.

If a concluding action occurs more than 90 days after the original action, it will not generate a commission unless you configure a custom audit period. You can override the default by including the `processtype=customized` field in your file header and providing an `audit_period` value in each body record.

Advertisers may configure audit periods of any length. Contact your CJ account representative when setting up your program terms to establish the appropriate audit period for your use case.

***

## Supported Use Cases

Concluded action data is well suited to scenarios where the value of a transaction cannot be confirmed at the time of the original online event:

* **Travel:** A customer books a flight, hotel, or package online. Commission is paid after the trip is completed or the booking is confirmed as fulfilled.
* **Network Services:** A customer initiates service activation online. Commission is paid after the service is confirmed as active.
* **Trial to paid conversion:** A customer signs up for a free trial. Commission is paid after the trial converts to a paid subscription.
* **Adjustable sale amounts:** An advertiser wants to pay commission based on the final transaction amount, which may differ from the amount recorded at booking (for example, after a customer modifies a reservation).

***

## Limitations

The following constraints apply to the Concluded Action Data file type:

* Item-based commission programs are not compatible with this transfer type.
* XML is not a supported file format. Use CSV, tab-delimited, or pipe-delimited only.
* Each OID can be concluded only once. Duplicate concluding submissions against the same OID will be rejected.
* The Concluded transaction data set does not require publisher tracking parameters (AID, PID, SID) to be stored or passed back. The system resolves publisher attribution through the OID of the original action.

***

## Supported File Formats

Concluded Action Data files are accepted in the following formats only:

* **Comma-delimited (CSV)**
* **Tab-delimited**
* **Pipe-delimited**

XML is not supported for this file type.

See the Implementation page for full field definitions, format requirements, and file examples.

***
