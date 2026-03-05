---
title: Universal Tag Edits (3/5/26)
excerpt: >-
  Page to track all requested edits to the readme content for Tracking Solutions
  - UT
deprecated: false
hidden: true
metadata:
  robots: index
---
# Tracking Solutions - Universal Tag

## Riaz

* [ ] Edit to Page Visit Tracking — Placed on all pages from the homepage through to the shopping cart
* [ ] "Cross Channel Journey Measure all touchpoints before purchase — Affiliate, Search, Social, Email, Display, and Direct — to understand how affiliate fits your marketing mix." 

  Thoughts on wording it as "how affiliate benefits your marketing mix? 
* [ ] "Automatically handles GDPR and other regulations via the cjdata URL parameter. No additional effort from your team required." 

  Thoughts on having the wording call out it handles consent for CJ. The wording currently could sound like clients don't need to do any consent gathering on site, we'd do it all for them? 
* [ ] "Integration Steps" 

  Call out that page visit tag should not be on confirmation page 

## Ed

* [ ] As an overall recommendation since all cookies are client-side text files, I think we should change references of ’server-side cookie’ to ‘server-side method’ or ‘HTTP cookie’. ed
* [ ] UT Overview - Make concurrent tracking Required rather the Recommended. This better aligns with CJ’s tracking standard (to be reinforced). ed
* [ ] UT Overview - Concurrent tracking is listed as a reason to run Universal Tag, but it’s a separate solution. ed
* [ ] CSP Whitelist - CSP Whitelist: we can remove sjwoe.com and idsync.rlcdn.com
* [ ] "Are we separating site page and conversion page content?"
* [ ] "Do we want to fill out descriptions for pageType variations?"
* [ ] "No coloration of the Conversion Page Tag like there is for Site Page Tag. Maybe the code type needs to be set?"

## Owen

* [ ] Integration Steps - Can we take this table and align the Required and Recommended so they all line up in a row.  It looks weird to me that recommended is further left
* [ ] "The concurrent tracking section and why universal tag section will these buttons eventually link out?"
* [ ] Under the what is universal tag can we have more of a benefits section before explaining it’s just a tag something like this below.  Just giving an example not married to the exact content but I want it to be a little sales/marketing focused too. "CJ's Universal Tag is a modern, privacy-compliant, first-party cookie tracking solution for advertisers to monitor consumer shopping behavior, manage commissions (including Situational Commissioning), and ensure data accuracy across all browsers. It serves as a single, future-proof integration point, enabling advanced reporting, partner integrations, and cross-channel customer journey tracking."
* [ ] Implementation - On the Site Page Tag Parameters can we make cartSubtotal Recommended instead of optional.
* [ ] Implementation - Love the examples section but can we make Homepage, Product Page, Cart page different colored tabs so it’s evident you should click on them.  They get lost in all gray.
  Also can you match the font and size with the site tag and conversion page tag
* [ ] Conversion Page Tag code window.  Please make the script multicolored like you did with the site page tag and examples.
* [ ] Conversion Tag Parameters - Make discount and coupon recommended not optional. Same for item level parameters.
* [ ] Examples - Match font and size with other code examples for uniformity

## David

* [ ] In the "Integration at a Glance" section, specifically the "Server-Side Cookie", I would say that the wording is incorrect. The click ID is not really captured from an "affilaite link", but rather from the destination URL.
* [ ] Concurrent tracking - would it be possible to highlight the GraphQL API as recommended? It is the best method after all, much nicer to work with than the others.
* [ ] CSP Whitelist - could we add some detail, for which specific policies these actually need to be whitelisted? for example from the docs VIV has been using. maybe there could be like some help text on hover with this information, not to mess up the design or something? especially since it tends to get relevant only once one is actually interested in it / needs that information, which will not be everyone

  ![](https://files.readme.io/705d5fd93fe1e32e13dea73acbfd65820fd586141ce3ac58ba4ac51b2b174f8a-image.png)

<Image align="center" width="0px" src="https://files.readme.io/4112e5a6cbb3b12f251dedc914ec7309bbcd4be1ba8aa1a32e1637e109310b50-image.png" />

* [ ] Implementation / Site Page Tag - The note about contacting a CIE is understandable, but if I try to read it from a viewpoint of a developer, who just got a link to the dev portal from an advertiser, without any contact info, I am now in a situation where I do not know where I should actually got looking for a contact for that person. Also "a" CIE sounds like I can contact any CIE I have contact for from before. Or whom I can find on Linkedin 😄 "contact Client Integration Engineer assgined to you" would be more specific. Nothing major, but cought my eye.
* [ ] pageType - first of all, I love that table, with the option to click on the tabs and get the appropriate data. With that being said, would it be possible to somehow highlight or mark the most commonly used? Like homepage / category / productDetail / cart for Retail? I am honestly not even sure what I would use "department" for, so I can imagine some of these being a source of confusion for people, especially if they think that they need to map all of these.

  That actually leads me to one more thought. Would it make sense to actually write there, that it is better not to provide the pageType value, than providing an incorrect one? Meaning, they should not try to label some page with a type, just for the sake of labeling it. If they do, it actually should fit.
* [ ] Site Page Examples - the referringChannel is actually in the example for all three page types, including Cart. I would probably look at the examples and assume, that since it is provided in all of them, I should actually provide the referringChannel on all page, not just the initial entry page. At the very least, I would not expect to have this in the shopping cart example, since while some publishers might send people there, it will not be a majority. And there is a space missing before the first unitPrice 😄
* [ ] For the Item-Level Parameters, would it make sense to actually provide a formula for the calculation? for example we do have the following in the documentation VIV has been using

![](https://files.readme.io/10a7e4be90ef4969a35abe9411fa221b9aaaf5b58c64a3c35f46a012bd94d934-image.png)

*