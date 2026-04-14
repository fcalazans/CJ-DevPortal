---
title: Tracking Standards - Owen
deprecated: false
hidden: true
icon: far fa-standard-definition
metadata:
  robots: index
---
# CJ's Tracking Standards: What Clients Need to Know

A healthy affiliate program begins with strong tracking. Accurate tracking protects performance insights, ensures publishers are paid correctly, and empowers brands to make informed decisions based on accurate data.

<SectionWhite title="When your tracking meets CJ's standards, you can:">
  * Make smarter, data-driven decisions
  * Capture conversions that would otherwise go missing
  * Ensure publishers receive proper credit
  * Gain a competitive advantage with more complete performance data
  * Demonstrate the full business value you and your team deliver
  * Unlock CJ's full reporting capabilities for deeper insights
</SectionWhite>

***

## Core Components of CJ's Tracking Standards

Below are the key elements every brand should have in place to properly track affiliate conversions.

<IntegrationSteps title="Core Components of CJ's Tracking Standards">
  <Step title="Universal Tag" description="The foundation of compliant, modern affiliate tracking for web events. Gives brands real-time visibility into affiliate performance." badge="Required" />

  <Step title="Concurrent Tracking" description="A backup tracking method that runs alongside the Universal Tag to capture conversions missed by ad blockers, browser limitations, or outages." badge="Required" />

  <Step title="Mobile App Tracking" description="Tracks affiliate-driven conversions that occur inside your mobile app to ensure publishers receive proper credit." badge="If Applicable" />

  <Step title="Proper CMP Configuration" description="Ensures your Consent Management Platform correctly classifies affiliate cookies so tracking remains functional when consent is given." badge="Required" />

  <Step title="Corrections" description="Reconciles order records in CJ when customers cancel or return purchases after the original transaction is recorded." badge="If Applicable" />

  <Step title="Product Feed" description="A structured catalog of your products and attributes that publishers use to research and promote your offerings." badge="If Applicable" />
</IntegrationSteps>

***

## 1. Universal Tag

CJ's Universal Tag (UT) is the foundation of compliant, modern affiliate tracking for web events. It gives brands real-time, comprehensive visibility into affiliate performance so they can optimize more quickly and efficiently. A primary tracking method is established for each action over a given period of time.

> **Why It Matters**
>
> * Provides full-funnel tracking rather than only a conversion record
> * Offers built-in failsafes for greater accuracy and protection
> * Minimizes impact from browser restrictions compared to legacy integrations

**Implementation Options**

UT can be implemented directly on your site or through:

<MethodCard icon="🛒" title="eCommerce Platform Apps" description="Native app integrations that deploy the Universal Tag without custom development." tags={["Shopify", "WooCommerce", "Magento", "PrestaShop"]} bestFor="Brands running on a major eCommerce platform who want a low-code deployment path." />

<MethodCard icon="🏷️" title="Tag Manager Templates" description="Pre-built tag templates that configure and fire the Universal Tag through your existing tag management layer." tags={["Google Tag Manager", "Tealium iQ"]} bestFor="Brands already using a tag manager who want to centralize all tracking deployments." />

<MethodCard icon="🔒" title="Server-Side Methods" description="Store cjevent server-side to preserve tracking accuracy even with Apple ITP and browser-based cookie restrictions." tags={["Server-side", "ITP-resistant"]} bestFor="Brands with engineering resources who need the highest level of tracking durability." />

***

## 2. Concurrent Tracking

Even with UT in place, some conversions may still be missed due to ad blockers, browser limitations, or technical outages. Concurrent tracking acts as a backup to fill these gaps. An offline tracking method runs alongside your Universal Tag and helps safeguard your program.

**Options**

<MethodCard icon="🔗" title="Advertiser Tracking API (GraphQL)" description="Submit referred action events server-side via CJ's GraphQL API in real time." tags={["Real-time", "GraphQL"]} bestFor="High-volume, API-first stacks that need real-time event submission — especially teams using an API integration platform or CDP such as Tealium EventStream with CJ's built-in connector." href="https://docs.cj.com/docs/neworders-api-overview" />

<MethodCard icon="📂" title="New Orders Data File Import" description="Batch import order data directly into CJ's platform on a scheduled basis." tags={["Scheduled", "CSV", "SFTP"]} bestFor="Brands that already use data exports or prefer SFTP-based file sharing for order data." href="https://docs.cj.com/docs/neworders-datafile-overview" />

<MethodCard icon="🔁" title="Server-to-Server Postback (S2S)" description="Send conversion data directly from your server to CJ's servers in real time. CJ partners Stape and Addingwell offer server-side services that greatly simplify the S2S implementation for Google Tag Manager users." tags={["Real-time", "HTTP POST"]} bestFor="Stacks with an existing server-side event pipeline." href="https://docs.cj.com/docs/s2s-overview" />

***

## 3. Mobile App Tracking

If your customers convert inside a mobile app, those actions must also be tracked through CJ to ensure fair compensation for your partners. With more shoppers preferring apps for speed, stored payment info, and personalization, mobile tracking is critical to capturing all customer journey paths.

> **Without app tracking, affiliate-driven conversions in your app will not be credited.**

**Integration Options**

<MethodCard icon="📱" title="Mobile Measurement Platform (MMP)" description="Leverage your existing MMP to pass mobile conversion events to CJ without a separate integration." tags={["MMP", "Low-lift"]} bestFor="Brands already using an MMP who want to avoid a parallel CJ-specific mobile integration." />

<MethodCard icon="🔧" title="Direct CJ Integration" description="Complete a direct integration with CJ using a server-side method to send app conversion events." tags={["Server-side", "Custom"]} bestFor="Brands without an MMP or who need full control over how app events are sent to CJ." />

<MethodCard icon="🔘" title="Button" description="Use CJ's partner Button to enable mobile app tracking with a managed integration pathway." tags={["Partner", "Managed"]} bestFor="Brands looking for a turnkey mobile tracking solution through a CJ-certified partner." />

***

## 4. Consent Management Platform (CMP) Compatibility

Advertisers may leverage Consent Management Platforms (CMPs) to gather site visitor consent and meet regulatory requirements for data privacy. This may result in a scenario where a consumer referred by a publisher opts out of tracking and CJ is prevented from attributing a commission.

Reviewing **CJ's Services Privacy Policy** and using proper classification of affiliate cookies ensures:

* Tracking remains functional
* User consent is honored
* Regulatory requirements are met
* Advertiser commitments to publishers are met

If your website uses a CMP, review your configuration to understand if it is blocking affiliate tracking through inaccurate classification or failed execution when consent is given.

<MethodCard icon="🛡️" title="CMP Configuration Review" description="Review your Consent Management Platform configuration to understand if it is blocking affiliate tracking through inaccurate classification or failed execution when consent is given. Reviewing CJ's Services Privacy Policy and using proper classification of affiliate cookies ensures tracking remains functional, user consent is honored, regulatory requirements are met, and advertiser commitments to publishers are met." tags={["Compliance", "Privacy"]} bestFor="All brands using a CMP on their site." />

### Loyalty Exemption

CJ supports a loyalty exemption for certain affiliate activities under PECR (Privacy and Electronic Communications Regulations).

Cookies necessary for loyalty or cashback programs do not require explicit user consent, because users knowingly participate to earn rewards.

| Stakeholder    | Benefit                                                    |
| -------------- | ---------------------------------------------------------- |
| **Brands**     | Prevents 20–40% data loss and ensures accurate attribution |
| **Users**      | Ensures rewards and cashback are received                  |
| **Publishers** | Protects revenue through correct attribution               |

<MethodCard icon="🏆" title="Loyalty Exemption" description="Cookies necessary for loyalty or cashback programs do not require explicit user consent under PECR, because users knowingly participate to earn rewards." tags={["PECR", "Loyalty", "Cashback"]} bestFor="Brands with loyalty or cashback publisher partners operating under PECR." />

***

## 5. Corrections

When customers change orders through cancellations or returns, advertisers may modify the order record within CJ to update eligible commissions to publishers. An automated and accurate integration of cancellations and restatements enables advertisers to:

* Prevent unnecessary loss of channel budget for unrealized revenue
* Increase accuracy of channel spend metrics
* Avoid costly mistakes from manual processes

CJ offers solutions to cancel and modify orders through the following methods:

<MethodCard icon="🔗" title="GraphQL API" description="Cancel or modify orders in real time via CJ's GraphQL API directly from your order management system." tags={["Real-time", "GraphQL"]} bestFor="Brands with server-side infrastructure who want automated, real-time correction submission." />

<MethodCard icon="📂" title="Data Transfer" description="Submit correction records in bulk via scheduled data file transfers to reconcile returns and cancellations at scale." tags={["Scheduled", "Batch"]} bestFor="Brands with high correction volume or existing batch reconciliation workflows." />

<MethodCard icon="⚙️" title="In-Platform" description="Apply corrections manually through the CJ Account Manager for one-off adjustments that do not require an automated integration." tags={["Manual", "Account Manager"]} bestFor="Brands with low correction volume or occasional one-off order adjustments." />

***

## 6. Product Feeds

A product feed (product catalog) is a file made up of a list of products and their attributes — such as category, SKU, price, and more. Publishers use the feed to research and promote the types of products an advertiser offers. Presenting information in a standardized, consistent format makes it easier for publishers to find and promote those products.

Advertisers across retail, travel, and finance sectors can leverage API and data transfer methods to automatically update products. Brands that complete this integration can:

* Leverage product-level commissioning at scale and in real time
* Expand partnerships to publishers with feed-based models
* Gain further insight into product-level performance in CJ's platform

<MethodCard icon="🔗" title="API" description="Automatically sync your product catalog with CJ in real time via API, ensuring publishers always have access to current product data and attributes." tags={["Real-time", "Automated"]} bestFor="Brands with large or frequently changing catalogs who need continuous, automated feed updates." />

<MethodCard icon="📂" title="Data Transfer" description="Submit product catalog updates to CJ on a scheduled basis using a structured data file, covering product attributes such as category, SKU, price, and more." tags={["Scheduled", "File-based"]} bestFor="Brands with stable catalogs or existing data export pipelines who prefer batch feed delivery." />

***

## Additional Technical Needs

If your program requires alternative or specialized tracking methods beyond CJ's standard solutions, our integration team can review your setup and explore additional options. These methods may support unique technical environments; however, they are not considered part of CJ's standard tracking framework.

***

## Summary

<PreflightNote
  items={[
  "Universal Tag — primary sitewide tracking",
  "Concurrent Tracking — API, S2S, or batch file backups",
  "Mobile App Tracking — if you have an app",
  "Proper CMP Configuration — including leveraging loyalty exemption when applicable",
  "Corrections — if applicable",
  "Product Feed — if applicable"
]}
/>

Strong tracking protects your investment, ensures publishers are rewarded, and fuels smarter business decisions.

***