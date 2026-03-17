---
title: New Publisher Email
deprecated: false
hidden: true
metadata:
  robots: index
next:
  pages:
    - slug: cam-onboarding
      title: New Advertiser Onboarding Guide
      type: basic
    - slug: deposit
      title: Deposit
      type: basic
    - slug: global-deposits
      title: Global Deposits
      type: basic
    - slug: network-profile
      title: Network Profile
      type: basic
    - slug: test-general-page
      title: Program Settings
      type: basic
    - slug: branded-sign-up-pages
      title: Branded Signup Pages
      type: basic
    - slug: creative
      title: 'Creative '
      type: basic
    - slug: text-links
      title: Text Links
      type: basic
    - slug: banners
      title: Banners
      type: basic
    - slug: new-publihser-email
      title: New Publisher Email
      type: basic
    - slug: program-terms
      title: 'Program Terms '
      type: basic
    - slug: clone-terms
      title: Clone Terms
      type: basic
---
## New Publisher Message

<SectionWhite>
  This automated welcome email is sent automatically when a publisher joins your program or you're accepted into theirs, this message sets the tone for the partnership. Use this opportunity to make a strong impression. Introduce your brand, highlight your core offerings, and share key audience insights.

  Include standout promotions, important guidelines, relevant links, and your promotional calendar to help them hit the ground running. Personalize the message using variable fields, and **ensure both HTML and plain text formats are provided for broad deliverability.**
</SectionWhite>

<Image align="center" border={true} width="700px" src="https://files.readme.io/2c9990f67333a9963cdca4bf4073ab9e49e4a2876900ddf0cadd64f61523ee57-NPE_Location.png" className="border" />

## HTML Example

```html
Dear {RECIPIENT_NAME},<p> <b>The "About us" Section can mirror your Program Description "About Us" section</b>

Welcome to the Company Name Affiliate Program! We want to thank you for your interest in promoting our products and we look forward to a long and successful relationship.<p>

<b>About Company Name:</b><br>  

Company Name specializes in custom designed furniture solutions for the home, cabin, lodge or cottage. We offer a wide variety of styles including Rustic, Western, Mission, Cottage, Coastal and outdoor furniture not typically sold through furniture outlets. Our web site offers 2,500 different products with an average order size of $359. Orders range from $59 to $4999.<p>

<b>Program Overview: <i>Please update the below with information relevant to the company</i></b>

<ul>
<li>State Commission Rate
<li>State referral cookie duration
<li>State Datafeed availability
<li>Target Demographic Audience  
<li>State Promotional Coupon Code availability or Special Offers</ul><p>

<b>Search Policy:</b><br> (This is an example of common search policy language, please update to reflect the Company's search policy)

We encourage affiliates to use generic keywords in their search engine optimization. However, affiliates may not use our trademark name, our domain name or misspellings or variations of these.<p>

<b>Contact Us:</b><br>

Company Name<br>

<a href="mailto:affiliates@companyname.com">affiliates@companyname.com</a><br>
Company Phone<br> <a href=www.Company.com>www.Company.com</a><p>

<hr height="1">

<!-- Text Links and Banners: Should be Evergreen Links, not promos--> 
<p><strong>
<u>TEXT LINKS</u></strong>
<br /><br />
{LINK_}
<br />
{LINK_}
</p> <hr height="1"> 

<p><strong> 
<u>BANNERS</u><br /><em>More sizes and styles in your CJ account</em></strong><br />

{LINK_}
<br />
{LINK_}
```

## Text Example:

<SectionWhite>
  **Note:** Do not include any Links or HTML in the Text version

  Depending on the email client or particular settings your recipients are using, an HTML message may or may not be able to be displayed. If HTML is recognized, your recipient will see the email with images, text, and designs all displayed. If the HTML is not recognized (which may happen if the recipient is opening the email on a mobile phone, for example), it is important to have a plain text version of your email as a default.
</SectionWhite>

```
Dear {RECIPIENT_NAME},

Welcome to Company Name Affiliate Program! We want to thank you for your interest in promoting our products and we look forward to a long and successful relationship.

About Company Name:

Company Name specializes in custom designed furniture solutions for the home, cabin, lodge, or cottage. We offer a wide variety of styles including Rustic, Western, Mission, Cottage, Coastal and outdoor furniture not typically sold through furniture outlets. Our web site offers 2,500 different products with an average order size of $359. Orders range from $59 to $4999.

Program Overview: (Please update the below with information relevant to the company)
• State Commission Rate
• State referral cookie duration
• State Datafeed availability
• Target Demographic Audience
• State Promotional Coupon Code availability or Special Offers

Search Policy: (This is an example of common search policy languages, please update to reflect the Company's search policy)

We encourage affiliates to use generic keywords in their search engine optimization. However, affiliates may not use our trademark name, our domain name or misspellings or variations of these.

Contact Us:
Company Name
affiliates@companyname.com
Company Phone
www.CompanyName.com
```