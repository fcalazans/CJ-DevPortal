---
title: 'Action Data File Legacy: Overview'
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

CJ's Action Data File (ADF) is a legacy data transfer method that enables advertisers to report publisher-referred actions to CJ on a scheduled basis. Rather than tracking conversions in real time via the Universal Tag or server-to-server postback, you build a structured flat file containing your completed transactions and deliver it to CJ at regular intervals. CJ processes the file and credits the appropriate publishers.

This page covers what you need to understand before setting up your data transfer subscription: how CJ passes tracking parameters through click URLs, how the action referral period works, and which file formats are supported.

***

<PreflightNote
  items={[
  "Your system must capture and store the AID, PID, and SID parameters from every CJ click-through URL before a commissionable action is recorded.",
  "You must have an active advertiser account with at least one published action (sale or lead) configured in CJ Account Manager.",
  "A data transfer subscription must be set up with CJ before you can submit files. Contact your CJ account team to obtain your Subscription ID (SUBID).",
  "Your system must be able to match a completed transaction back to the original click parameters to attribute it to the correct publisher."
]}
/>

***

## How CJ Tracking Works

When a publisher places one of your links on their site, CJ injects tracking parameters into the destination URL at click time. Your system receives these parameters on the landing page and must store them for the duration of the referral period.

The following shows the progression from a link in CJ Account Manager to the URL your landing page receives:

**Advertiser destination URL (as configured in CJ Account Manager)**

```
http://[YOUR DOMAIN]
```

**Publisher link code pulled from CJ Account Manager**

```
<a href="http://[CLICK DOMAIN]/click-1122567-98766543?sid=shopperid8675309">
```

**Resulting URL after the user clicks the link**

```
http://[YOUR DOMAIN]?AID=9876543&PID=1122567&SID=shopperid8675309
```

Your system must be able to read and store the AID, PID, and SID values from this destination URL. Configure every page in your domain to accept these parameters, not just the landing page, to give publishers the greatest linking flexibility.

***

## Tracking Parameters

CJ passes the following parameters to your destination URL on every click. All three must be handled by your system.

<ExpandableParamTable
  params={[
  {
    "name": "aid",
    "label": "AID",
    "type": "Numeric",
    "required": "Required",
    "description": "The unique Link/Ad ID that CJ assigns when you create a link. The value maps to the specific ad the customer clicked on. Your system must capture and store this value to include in the data file.",
    "example": "9876543",
    "allowedValues": "Up to 15 numeric characters"
  },
  {
    "name": "pid",
    "label": "PID",
    "type": "Numeric",
    "required": "Required",
    "description": "The website ID of the publisher that referred the traffic. Your system must capture and store this value to include in the data file.",
    "example": "1122567",
    "allowedValues": "Up to 10 numeric characters"
  },
  {
    "name": "sid",
    "label": "SID",
    "type": "Alphanumeric",
    "required": "Conditional",
    "description": "A publisher-defined Shopper ID that some publishers pass through their links. If present in the click URL, your system must accept and store it. The value is case-sensitive. If no SID was passed, include an empty placeholder in your data file.",
    "example": "ShoPPerid8675309",
    "allowedValues": "Up to 64 characters, alphanumeric, case-sensitive. CJ truncates values beyond 64 characters."
  }
]}
/>

***

## Action Referral Period

The action referral period is the window of time during which a publisher receives credit for a user they referred to your site. When a user clicks a publisher link and arrives at your site, CJ sets a tracking cookie on that user's browser. If the user completes a commissionable action (purchase, lead submission, etc.) within the referral period, the referring publisher is credited.

The standard referral period is 45 days, but it can be configured between 1 and 120 days. You set this value when adding an action to your Program Terms in CJ Account Manager.

Your system is responsible for maintaining the association between a session and the original click parameters for the full duration of the referral period. For example, if a user arrives via a publisher link, lands on a unique destination page where you capture CJ parameters, and then returns 20 days later via your homepage, your system must still recognize them as a publisher-referred user. You can achieve this using a first-party cookie set on the initial landing, or by persisting the session data in your database.

The referral period setting also controls the number of times you will pay a publisher for repeat conversions from the same cookie (action referral occurrences). Both settings are configured in CJ Account Manager under Program Terms.

***

## Supported File Formats

CJ accepts action data files in the following formats. All formats share the same header and body field structure; only the syntax and delimiter differ.

* **Comma-delimited (CSV):** Values separated by commas. Quoted values required when a comma appears within a field.
* **Tab-delimited:** Values separated by tab characters. No tab characters may appear within field values.
* **Pipe-delimited:** Values separated by pipe characters ( | ). No pipe characters may appear within field values.
* **XML:** A well-formed XML document conforming to the CJ-provided DTD.

See the Implementation page for field definitions and format-specific requirements, including complete file examples.

***

