---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
CJ's REST APIs use the standard HTTP Authorization header to pass authentication information.  You must provide your Developer Key or <Anchor label="Personal Access Token" target="_blank" href="https://developers.cj.com/account/personal-access-tokens">Personal Access Token</Anchor> to authenticate. See the <Anchor label="Authentication Overview" target="_blank" href="https://developers.cj.com/authentication/overview">Authentication Overview</Anchor> for information on how to authenticate API calls.

Some languages may have built-in utility methods for encoding URIs based on RFC 1738. Unfortunately, these utility methods may not properly encode white space character and "+" character. Specifically, white space character should be encoded to "+" character, and "+" character should be encoded to "%2B".

## APIs for Advertisers

The <Anchor label="Publisher Lookup API" target="_blank" href="https://docs.cj.com/docs/publisher-lookup">Publisher Lookup API</Anchor> is a REST API that enables you to get detailed information about the publishers that are joined to your program. Use this API to get detailed information about the publishers you're working with.

The <Anchor label="Commission Detail API (Legacy)" target="_blank" href="https://docs.cj.com/docs/commission-detail-legacy">Commission Detail API (Legacy)</Anchor> is a REST API that enables you to access real-time commission and item-detail data.

<Callout icon="❗️" theme="error">
  **Deprecated:** The REST Commission Detail API has been deprecated and will be removed on June 1, 2019. Please us the GraphQL Commission Detail API instead.
</Callout>

## APIs For Publishers

The <Anchor label="Link Search API" target="_blank" href="https://docs.cj.com/docs/link-search">Link Search API</Anchor> is a REST API that enables you to find links in the CJ network based on desired criteria. Use this API to search for links by keywords, country, category, targeted area, relationship status (with the advertiser) or link type.

The <Anchor label="Advertiser Lookup API" target="_blank" href="https://docs.cj.com/docs/advertiser-lookup">Advertiser Lookup API</Anchor> is a REST API that enables you to find detailed information regarding advertisers in the CJ Network. Use this API to find advertisers both joined and not joined with you, and find details about their programs.

The <Anchor label="Commission Detail API (Legacy)" target="_blank" href="https://docs.cj.com/docs/commission-detail-legacy">Commission Detail API (Legacy)</Anchor> is a REST API that enables you to access real-time commission and item-detail data.

<div class="deprecation-reason-box">
  <div><span class="deprecation-reason-label">Deprecated:</span> The REST Commission Detail API has been deprecated and will be removed on June 1, 2019. Please us the <a href="https://developers.cj.com/graphql/reference/Commission%20Detail">GraphQL Commission Detail API</a> instead.</div>
</div>

The [Automated Offer Feed](https://developers.cj.com/docs/rest-apis/automated-offer-feed) via our Link Search API is a REST API that enables you to access specific credit card content, links and images from our financial advertisers.

## REST Errors For All APIs

The HTTP Response Code for the following errors is **401**.

| Message                                                                           | Description                     |
| :-------------------------------------------------------------------------------- | :------------------------------ |
| None                                                                              | Incorrect resource URL          |
| "You must specify a developer key."                                               | No developer key specified      |
| "Not Authenticated: xxxxxx" (where xxxxxx is the echo of the developer key used). | Invalid developer key specified |
