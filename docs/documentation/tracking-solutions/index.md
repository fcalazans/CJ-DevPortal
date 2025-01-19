---
title: Tracking solutions
excerpt: List of Tracking solutions available on CJ
deprecated: false
hidden: false
metadata:
  robots: index
next:
  description: Test Test
---
# Front-end tracking solutions

<Cards columns={3}>
  <Card title="Universal Tag" href="/docs/overview#/" icon="fa-u">
    CLICK HERE FOR UT
  </Card>

  <Card title="Google Tag Manager" href="/docs/google-tag-manager#/" icon="fa-google">
    *Lorem ipsum dolor sit amet, consectetur adipiscing elit*
  </Card>

  <Card title="Tealium" href="/docs/tealium#/" icon="fa-t">
    > Ut enim ad minim veniam, quis nostrud ullamco
  </Card>
</Cards>

# Back-end tracking solutions

<Cards columns={3}>
  <Card title="Server-to-Server" href="/docs/overview#/" icon="fa-home">
    CLICK HERE FOR UT
  </Card>

  <Card title="API" icon="fa-user">
    *Lorem ipsum dolor sit amet, consectetur adipiscing elit*
  </Card>

  <Card title="New Orders Batch" icon="fa-star">
    > Ut enim ad minim veniam, quis nostrud ullamco
  </Card>
</Cards>

## Server-to-Server (S2S)

## API

## New Orders Batch data file

# Five Steps to CJ Integration

1. Capture \[CJ's click ID (cjevent)] (../cj's-click-id-(cjevent)/overview).
2. Add \[Site Page tags] (../advertiser-site-tracking/universal-tag-(site-page)) on all pages except the confirmation page.
3. Add a \[Conversion tag] (../advertiser-site-tracking/universal-tag-(order)) on your confirmation page.
4. Setup a back-end Concurrent Tracking solution.
5. Test that your web pages’ integrity is maintained and the dynamic values you have inserted are correct in the tag.

If additional assistance is needed, you can contact a member of the Client Development team directly or create a case in the Support Center for further support.

!!! info\
This is an info message.

## Capturing cjevent

1. Setup a Reverse Proxy

   Please reach out to your respective CJ contact or submit a Support Ticket for further details.

2. Setup a \[HTTP Response Cookie] (../cj's-click-id-(cjevent)/http-response-cookie)

## Site Page tag

To ensure accurate tracking and commissioning - the Site Page tag will need to be on all pages, excluding the confirmation page.

Please refer to \[Universal Tag (Site Page)] (../advertiser-site-tracking/universal-tag-(site-page)) for detailed guidance on implementing the Site Page tag.

## Conversion Tag

Please refer to \[Universal Tag (Order)] (../advertiser-site-tracking/universal-tag-(order)) for detailed guidance on implementing the Conversion tag.

If there are multiple Conversion Tags required on single page, please refer to \[Universal Tag (Orders)] (../advertiser-site-tracking/universal-tag-(orders)).

We recommend incorporating these \[additional vertical parameters] (../advertiser-site-tracking/vertical-parameters) to provide deeper insights into your reports and greater flexibility in your commission structure.

Please reference the \[validation] (../advertiser-site-tracking/validating-universal-tag) page on how to verify a successful implementation.

## Concurrent Tracking

Will be updating in future with links to specific pages.

***

### CONTENT SECURITY POLICY

If your website has a Content Security Policy Directive, you will need to add “mczbf.com”, “sjwoe.com”, “cj.dotomi.com”, “emjcd.com”, “idsync.rlcdn.com”, and “.cj.com” to the allowed list. The CJ Universal Tag uses this endpoint to retrieve the customer's location country, in order to comply with the GDPR and other regulations.

### ACCEPTING THE CJDATA URL PARAMETER

As part of CJ’s compliance with the GDPR, we will pass a URL parameter on your landing page called "cjdata". This parameter will be used to pass through information regarding GDPR consent, so the Universal Tag can behave in compliance with the regulation. Please ensure you can accept this URL parameter on all landing pages where an affiliate may drive traffic to your website.

Example landing page: [https://www.cj.com?cjdata=mx87hgm](https://www.cj.com?cjdata=mx87hgm)