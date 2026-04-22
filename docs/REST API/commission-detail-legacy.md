---
title: Commission Detail (Legacy)
deprecated: false
hidden: true
metadata:
  robots: index
---
<div className="deprecation-reason-box">
  <div><span className="deprecation-reason-label">Deprecated:</span> This API has been deprecated and will be removed on June 1, 2019. Please us the <a href="https://developers.cj.com/graphql/reference/Commission%20Detail">GraphQL Commission Detail API</a> instead.</div>
</div>

<Callout icon="❗️">
  **Deprecated:** This API has been deprecated and will be removed on June 1, 2019. Please us the GraphQL Commission Detail API instead.
</Callout>

## Overview

Advertisers and publishers can use the Commission Detail API to access nearly real-time commission data from their accounts. This is useful for anyone who wants the freshest commission data available, or for anyone who needs commission data updated on a regular basis. The Commission Detail is a REST API available to both advertisers and publishers to access real-time commission data using a variety of criteria including dates and action-specific details.

> Important: All information available at the time of the request is sent in the response. Not all advertisers report commissions on a real-time basis, which may result in the response not containing all commissions specified in the request.

## Limits

**Call limit:** 25 times per minute.

## Commissions Resource Request

> GET https{'<no-link>'}://commission-detail.api.cj.com/v3/commissions

### Sample Request

This sample request will send you all commissions with a posting date from midnight yesterday up until now. See the [Authentication Overview](https://developers.cj.com/authentication/overview) for information on how to authenticate API calls.

```bash
curl -s XGET "https://commission-detail.api.cj.com/v3/commissions?requestor-cid=4567&date-type=posting" -H "Authorization: Bearer <your-personal-access-token>"
```

### Request Parameters

Use these parameters for accessing commission-level information.

| Parameter Name | CSV Allowed? | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| :------------- | :----------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| requestor-cid  | No           | Specify the CID of company for which you would like to make this request. You must be a member of the specified company.<br /><br />If you are a member of the specified company, you will be authorized to view data that that company is allowed to access.<br /><br />**THIS PARAMETER IS REQUIRED**                                                                                                                                                                                                                |
| date-type      | No           | Use this parameter to specify the date parameter as either the event date or the posting date. Options include the following. <ul><li>event</li><li>posting</li></ul> **THIS PARAMETER IS REQUIRED**                                                                                                                                                                                                                                                                                                                   |
| start-date     | No           | Use this parameter to specify the first date included in your query (1-day minimum, 31 days maximum). <br /> Note: Start-date is inclusive to the date range specified. <br /> **This parameter is required if you are using end-date**                                                                                                                                                                                                                                                                                |
| end-date       | No           | Use this parameter to specify the last date included in your query (1-day minimum, 31 days maximum). <br /> Note: End-date is exclusive to the date range specified. <br /> **This parameter is required if you are using start-date**                                                                                                                                                                                                                                                                                 |
| cids           | Yes          | Use this parameter to specify the CID of the joined advertiser or publisher                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| action-types   | Yes          | Use this parameter to specify a specific type of action. Options include the following: <ul><li>bonus</li><li>click</li><li>impression</li><li>sale</li><li>lead</li><li>advanced sale</li><li>advanced lead</li><li>performance incentive</li></ul>                                                                                                                                                                                                                                                                   |
| aids           | Yes          | Use this parameter to specify IDs for specifics Ad IDs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| action-status  | No           | Use this parameter to specify actions of a particular status. Options include the following. <ul><li>new</li><li>locked</li><li>extended</li><li>closed</li></ul>                                                                                                                                                                                                                                                                                                                                                      |
| commission-id  | No           | Use this parameter to specify the Commission ID. You can initially enter a request for data starting from midnight the previous day, which would look like: <br /><br /> https{'<no-link>'}://commission-detail.api.cj.com/v3/commissions?date-type=posting <br /><br /> This request will send you all data from midnight yesterday up until now. Moving forward after that, send the most recent Commission ID  you have received and our system sends you all new data since that Commission ID (the last request). |
| website-ids    | Yes          | Use this parameter to specify a particular Web site or set of Web sites.                                                                                                                                                                                                                                                                                                                                                                                                                                               |

## Commissions Resource Response

### Response Elements

Note: All currencies are reporting in your functional currency.

| Element Name                        | Description                                                                                                            |
| :---------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| action-status                       | The associated action status for the item.                                                                             |
| action-type                         | The associated action type for the item.                                                                               |
| action-tracker-id                   | The unique identifier of an advertiser’s defined action associated with the particular commission record.              |
| action-tracker-name                 | The name of the action (as specified by the advertiser) associated with the particular commission record.              |
| aid                                 | The associated ad identification number.                                                                               |
| commission-id                       | The associated commission identification number.                                                                       |
| country                             | The country where the associated transaction occurred.                                                                 |
| event-date                          | The associated event date for the item in UTC time zone.                                                               |
| locking-date                        | The associated date on which the commission is locked for extending or correcting.                                     |
| order-id                            | The associated advertiser-assigned ID number for the transaction.                                                      |
| original                            | Displays either a '1' indicating an original transaction or a '0' indicating a non-original or correction transaction. |
| original-action-id                  | The identification number used for correlation between the original transaction and corrections.                       |
| posting-date                        | The associated post date for the item.                                                                                 |
| website-id                          | The associated publisher website identification number.                                                                |
| cid                                 | The associated CID of the joined advertiser or publisher.                                                              |
| advertiser-name                     | The associated advertiser's program name.                                                                              |
| commission-amount                   | (Available to publishers only). The associated publisher commission amount.                                            |
| commission-amount                   | (Available to advertisers only). The associated publisher commission amount plus CJ Fee.                               |
| order-discount                      | The discount associated with the order.                                                                                |
| sid	(Available to publishers only). | The Shopper ID (if implemented by publisher).                                                                          |
| sale-amount                         | The associated advertiser sale amount.                                                                                 |
| is-cross-device                     | Indicates if a transaction was attributed using cross-device tracking with ‘true’ or ‘false’.                          |

## Item-Detail Resource Request

> GET https{'<no-edit>'}://commission-detail.api.cj.com/v3/item-detail/{'{original-action-id}'}

### Sample Request

See the [Authentication Overview](https://developers.cj.com/authentication/overview) for information on how to authenticate API calls.

```bash
curl -s -XGET "https://commission-detail.api.cj.com/v3/item-detail/12345?requestor-cid=4567" -H "Authorization: Bearer <your-personal-access-token>"
```

### Request Path and Query Parameters

Use these parameters to access item-level commission information:

| Parameter Name                           | CVS Allowed? | Description                                                                                                                                                                                                                                                                                                                                                                                 |
| :--------------------------------------- | :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| original-action-id<br />_Path Parameter_ | Yes          | The Original Action ID from the response field of the Commission Detail Service (REST) used to obtain SKU level information and transaction history.<br />If you enter an ID that is not associated with your account, an empty response will be returned.<br />You may enter up to 50 Original Action IDs (comma-separated) in a single request.<br /><br />**THIS PARAMETER IS REQUIRED** |
| requestor-cid<br />_Query Parameter_     | No           | Specify the CID of company for which you would like to make this request. You must be a member of the specified company.<br /><br />If you are a member of the specified company, you will be authorized to view data that that company is allowed to access.<br /><br />**THIS PARAMETER IS REQUIRED**                                                                                     |

## Item-Detail Resource Response

### Response Elements

Note: All currencies are reporting in your functional currency.

| Element Name         | Description                                                               |
| :------------------- | :------------------------------------------------------------------------ |
| sku                  | The SKU identification of the associated item.                            |
| quantity             | The quantity of the specific item for the associated transaction.         |
| posting-date         | The posting date for the item in the associated transaction.              |
| commission-id        | The associated commission identification numbers.                         |
| sale-amount          | The monetary amount associated with the specific item in the transaction. |
| discount             | This discount associated with the item in the associated transaction.     |
| publisher-commission | The associated publisher commission for the SKU and quantity.             |

## Errors

### REST Errors For All APIs

The HTTP Response Code for the following errors is **401**.

| Message                                                                           | Description                     |
| :-------------------------------------------------------------------------------- | :------------------------------ |
| None                                                                              | Incorrect resource URL          |
| "You must specify a developer key."                                               | No developer key specified      |
| "Not Authenticated: xxxxxx" (where xxxxxx is the echo of the developer key used). | Invalid developer key specified |
