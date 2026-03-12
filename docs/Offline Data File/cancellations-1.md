---
title: Cancellations
deprecated: false
hidden: true
icon: far fa-eraser
metadata:
  robots: index
---
<NewOrdersDataFile />

# Cancellation Guide - Bulk File Upload

Use bulk file upload to cancel orders in CJ by submitting a formatted
CSV file manually through the UI or automatically via SFTP. This method
is best suited for high-volume, scheduled, or batch cancellation workflows.

> **Looking for a different cancellation method?**
>
> * [Cancellation API](/docs/cancellation-api) — Cancel orders
>   programmatically via GraphQL mutation
> * [UI Cancellations](/docs/ui-cancellations) — Cancel individual
>   orders manually in CJ Account Manager

<br />

<PreflightNote
  items={[
    "Each file may contain only one subscriptionId and enterpriseId combination. Split orders across multiple files if needed.",
    "Future dates in the updateTime field are not accepted. Use the current date or a past date only.",
    "Place your file in the root of the SFTP directory — subdirectories are not supported.",
    "Replace all placeholder values before uploading. Brackets are for illustration only.",
    "Your subscriptionId is provided by your CJ Client Integration team and is unique to your cancellations data feed.",
    "Code and file examples are for reference only. CJ does not guarantee compatibility with all platforms or setups."
  ]}
/>

Managing affiliate program transactions includes handling order cancellations for various reasons such as returns or refunds. CJ Affiliate provides three distinct methods for processing order cancellations, each designed to meet different operational needs and technical capabilities.

## When to Use Bulk File Upload

Bulk file upload is the right choice when you:

* Process cancellations in high volume or on a recurring schedule
* Have automated systems that generate cancellation files
* Run scheduled reconciliation processes (daily, weekly, or monthly)
* Prefer batch processing over real-time API calls

### File Format Requirements

CJ accepts cancellation files in **CSV format only**. Each file must
follow the column structure below.

**Required Columns:**

<br />

<ExpandableParamTable
  params={[
    {
      name: "companyId",
      description: "Advertiser Company ID (CID) assigned by CJ.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [{ value: "123456" }]
      }
    },
    {
      name: "subscriptionId",
      description: "The Subscription ID for the Cancellations data file, provided by CJ. Only one subscriptionId and enterpriseId combination is accepted per file.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [{ value: "224468" }]
      }
    },
    {
      name: "orderId",
      description: "Advertiser-supplied Order ID identifying the transaction. Maximum 96 alphanumeric characters.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        format: "Alphanumeric, max 96 characters. No spaces.",
        examples: [{ value: "Order1234" }, { value: "ORD-20250618-001" }]
      }
    },
    {
      name: "actionTrackerId",
      description: "The CJ-assigned Action Tracker ID for the commissionable sale or lead.",
      required: "Required",
      expandable: false,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [{ value: "56346" }]
      }
    },
    {
      name: "updateTime",
      description: "The timestamp of the cancellation event. Must use ISO 8601 format. Future dates are not accepted.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "ISO 8601: yyyy-mm-ddThh:mm:ss±hh:mm or Z for UTC",
        examples: [
          { value: "2025-06-18T14:00:00Z" },
          { value: "2025-06-18T12:13:14-05:00" },
          { value: "2025-06-18" }
        ],
        note: "Future dates are rejected. Use the current date or a past date only."
      }
    },
    {
      name: "enterpriseId",
      description: "Advertiser account number provided by CJ. Include this field when your account uses multiple enterprise IDs.",
      required: "Optional",
      expandable: false,
      details: {
        type: "String",
        format: "Numeric string",
        examples: [{ value: "2532539" }]
      }
    },
    {
      name: "status",
      description: "Required when the order uses open-ended commission locking. Set the value to Declined.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [{ value: "Declined" }],
        note: "Only required for programs with open-ended locking cycles. Omit for standard orders."
      }
    },
    {
      name: "correctionReason",
      description: "The reason for cancelling the order. Optional but recommended for accurate reporting and compliance.",
      required: "Optional",
      expandable: true,
      details: {
        type: "String",
        allowedValues: [
          { label: "Credit card declined or invalid", value: "InvalidCreditCard" },
          { label: "Lead did not meet qualification criteria", value: "UnqualifiedLead" },
          { label: "Item out of stock at time of order", value: "CannotShipSoldOut" },
          { label: "Same order submitted more than once", value: "DuplicateOrder" },
          { label: "Customer returned the item", value: "ReturnedMerchandise" },
          { label: "Any reason not listed above", value: "Other" }
        ]
      }
    }
  ]}
/>

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Field
      </th>

      <th>
        Descriptions & Requirements
      </th>

      <th>
        Example
      </th>

      <th>
        Required
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        companyId
      </td>

      <td>
        Advertiser Company ID (CID) provided by CJ.
      </td>

      <td>
        123456
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        subscriptionId
      </td>

      <td>
        The Subscription ID for the Cancellations data file. This ID is provided by CJ. Only one Subscription ID and Enterprise ID combination is accepted per file.
      </td>

      <td>
        224468
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        orderId
      </td>

      <td>
        Advertiser-supplied Order ID (OID) identifying the transaction. Limit 96 alphanumeric characters.
      </td>

      <td>
        Order1234
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        actionTrackerId
      </td>

      <td>
        The CJ-assigned Action ID for the commissionable sale or lead.
      </td>

      <td>
        56346
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        updateTime
      </td>

      <td>
        **Update time format requirements:** Use ISO 8601 format: yyyy-mm-dd Thh:mm:ss±hh:mm or with Z for UTC. **Note: Future dates are not accepted.**
      </td>

      <td>
        Examples: • 1970-03-27T12:13:14-05:00 • 1970-03-27T12:18:14Z • 1970-03-27
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        enterpriseId
      </td>

      <td>
        Advertiser account number provided by CJ.
      </td>

      <td>
        2532539
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        status
      </td>

      <td>
        Cancellations for orders with open-ended locking must contain a Status field value Declined
      </td>

      <td>
        Declined
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        correctionReason
      </td>

      <td>
        This value states the reason for cancelling the order
      </td>

      <td>
        * InvalidCreditCard - UnqualifiedLead - CannotShipSoldOut - DuplicateOrder - ReturnedMerchandise - Other
      </td>

      <td>
        No
      </td>
    </tr>
  </tbody>
</Table>

<br />

### Sample CSV File

<DynamicCodeBlock
  label="CSV"
  language="text"
  snippet={`companyId,subscriptionId,orderId,actionTrackerId,updateTime
{{companyId}},34526,Order1234,765432,2025-06-18T14:00:00Z
{{companyId}},34526,Order1235,765432,2025-06-18T14:05:00Z`}
  params={[
    { key: "companyId", fallback: "123456" }
  ]}
/>

> **Note:** `orderId` values must not contain spaces. The field supports
> alphanumeric characters only, up to 96 characters.

| companyId | subscriptionId | orderId   | actionTrackerId | updateTime           |
| --------- | -------------- | --------- | --------------- | -------------------- |
| 123456    | 34526          | Order123  | 765432          | 2025-06-18T14:00:00Z |
| 123456    | 34526          | Order 124 | 765432          | 2025-06-18T14:00:00Z |

<br />

## Manual Upload

To upload a cancellation file directly through the CJ interface:

1. Log in to **CJ Account Manager**
2. Navigate to **Reports > Transactions > Corrections**
3. Select **Upload Cancellation File**
4. Choose your formatted CSV file and submit

Processing begins immediately upon upload. You will receive a
confirmation email when the file has been received and again when
processing is complete.

## SFTP File Upload Process

<br />

Use SFTP to automate file delivery on a schedule without manual
intervention.

<IntegrationSteps title="SFTP Upload Process">
  <Step title="Request SFTP Access" description="Contact CJ support to request SFTP credentials. You will receive a hostname, username, password, and port number." href="/docs/contact-support" />

  <Step title="Configure Your SFTP Client" description="Connect using any secure FTP client. Test your connection and verify you can write to the root directory before scheduling transfers." />

  <Step title="Generate and Transfer Your File" description="Place your formatted CSV in the root SFTP directory. Use a consistent naming convention that includes a date-time stamp, for example: cancellations_20250618_140000.csv" />

  <Step title="Confirm Processing" description="CJ sends a status email upon file receipt and again after processing completes. Review any error reports for failed rows and resubmit them in a separate file." badge="Automated" badgeColor="#38bdf8" />
</IntegrationSteps>

#### Prerequisites for SFTP Access

* SFTP credentials provided by CJ support team
* Secure FTP client software
* Regular file transfer schedule coordination

#### Step 1: SFTP Setup

1. Contact CJ support to request SFTP access
2. Receive credentials and server connection details
3. Test connection and file transfer capabilities

#### Step 2: Automated File Transfer

1. Generate cancellation files in the required CSV format
2. Place files in the root of the SFTP directory
3. Use secure file naming conventions (include date/time stamps)
4. Transfer files to CJ's SFTP server at scheduled times

#### Step 3: File Processing Confirmation

1. Processing status emails are sent upon file receipt and after processing completion.
2. Review error logs for any failed cancellations
3. Implement retry logic for failed transfers

<br />

## After Processing

Once your cancellation file is processed:

* **Commission reversal** — Any publisher commission associated with
  cancelled orders is reversed automatically
* **Reporting** — Cancelled orders appear as updated line items in
  **Commission Detail** reporting, typically within 2 hours of processing
* **Error rows** — Rows that fail processing are listed in the error
  report email. Resubmit only the failed rows in a new file

<br />

## Best Practices

* Validate your CSV format locally before uploading — check column
  names, delimiters, and encoding (UTF-8)
* Use a consistent file naming convention that includes a timestamp:
  `cancellations_YYYYMMDD_HHMMSS.csv`
* Keep backup copies of submitted files until processing is confirmed
* Always include `correctionReason` — it improves reporting accuracy
  and supports compliance audits
* Resubmit only failed rows, not the full file, to avoid duplicate
  cancellation attempts

### File Upload Best Practices

* Validate file format before uploading
* Use consistent naming conventions
* Monitor processing status
* Maintain backup copies of uploaded files

## Troubleshooting Common Issues

### File Upload Issues

**Problem:** File upload rejected

* **Solution:** Verify CSV format matches required column structure
* **Solution:** Check for special characters or formatting issues
* **Solution:** Ensure file size is within limits (typically 10MB maximum)

**Problem:** Partial file processing

* **Solution:** Review error report for specific line-item issues
* **Solution:** Validate data completeness and format consistency
* **Solution:** Resubmit failed transactions in a separate file

<br />

## Troubleshooting

### File Rejected

**Possible causes and fixes:**

* Column names do not match exactly — field names are case-sensitive
* File is not saved as UTF-8 encoded CSV (not XLS or XLSX)
* A required field is missing or empty in one or more rows
* `orderId` contains spaces or unsupported special characters
* File exceeds the 10 MB size limit — split into multiple files

### Partial File Processing

**Possible causes and fixes:**

* One or more rows have invalid `updateTime` formats or future dates
* An `orderId` does not match any order in the CJ system
* A `status` of `Declined` is missing for an order with open-ended
  locking

Review the error report email to identify specific failing rows.
Correct the data and resubmit only those rows in a new file.

## Security and Compliance Considerations

### Data Protection

* Implement secure file transfer protocols for sensitive data
* Use encryption for API communications (HTTPS/TLS)

### Compliance Requirements

* Document cancellation reasons for compliance
* Maintain records of processing dates and user actions
* Regular reconciliation and reporting procedures

## Support and Additional Resources

### Getting Help

* **CJ Developer Portal:** Access technical documentation and submit support tickets, comprehensive API documentation and code examples
* **Account Management:** Contact your dedicated account manager for process guidance

### Additional Documentation

* CJ Affiliate API Reference Guide
* Data Import Specifications
* Transaction Reporting Documentation
* Account Management Best Practices

## Support

<br />

**CJ Client Integration team** — Your assigned integration engineer can
verify your file configuration, review error reports with you, and
confirm your `subscriptionId`. Reach out through your account contact or
the [CJ Developer Portal](/docs/support).

**CJ Account Manager** — Contact your account manager for guidance on
reconciliation processes, locking cycle questions, or commission
reversal timing.

<br />

### Summary

This documentation provides comprehensive guidance for implementing any of CJ's three cancellation methods. Choose the approach that best fits your operational needs and technical capabilities, and don't hesitate to contact CJ support for additional assistance with implementation.
