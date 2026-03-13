---
title: Overview
excerpt: >-
  Server-to-Server (S2S) tracking provides a reliable solution for capturing
  affiliate conversions when browser-based tracking fails due to privacy
  restrictions, ad blockers, or cookie limitations. This guide helps backend
  developers implement S2S tracking either as a standalone solution or alongside
  existing browser-based tracking. 
deprecated: false
hidden: true
metadata:
  robots: index
---
# What is Server-to-Server

<SectionWhite anchor="what">
  The Inbound Server-to-Server (S2S) Postback is a server-side tracking method that sends conversion data directly from your server to CJ's tracking servers at the moment a commissionable event occurs. Unlike browser-based tracking, S2S does not rely on a JavaScript tag firing in the user's browser — making it resilient to ad blockers, browser restrictions, and cookie limitations.

  When a qualifying conversion happens, your server fires an HTTP GET request to CJ's tracking endpoint with the order details embedded as query string parameters. CJ receives the call, attributes the event to the correct publisher, and records the commission.
</SectionWhite>

<br />

<IntegrationSteps title="S2S Postback Integration">
  <Step title="Server-Side Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration." />

  <Step title="Construct Postback URL" description="Build out postback URL with CJ-provided static values CID and TYPE along with mapping other dynamic parameters to your data layer." />

  <Step title="Automate Postback fires" description="Ensure CJ referred transactions will fire this postback request automatically." />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that the postback is firing correctly and dynamic values are accurate." badge="Final Step" badgeColor="#60a5fa" />
</IntegrationSteps>
