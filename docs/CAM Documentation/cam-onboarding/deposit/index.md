---
title: Deposit
deprecated: false
hidden: true
metadata:
  robots: index
next:
  pages:
    - slug: global-deposits
      title: Global Deposits
      type: basic
    - slug: cam-onboarding
      title: New Advertiser Onboarding Guide
      type: basic
    - slug: network-profile
      title: Network Profile
      type: basic
    - slug: test-general-page
      title: Program Settings
      type: basic
    - slug: program-terms
      title: 'Program Terms '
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
### Deposit Funds - US

<SectionWhite>
  To avoid launch delays, **please plan to make the initial Deposit within 7 days of the onboarding kickoff**. Deposits can be made via Wire Transfer, ACH, or Check. Please note, Deposits may take up to 1-2 weeks to process.
</SectionWhite>

<Image align="center" border={true} width="700px" src="https://files.readme.io/00ac55cc741f916cfc8956b9f051e6a3b8c70553acfa3ff3207ab57faed14caa-2025-06-13_12-58-14.png" className="border" />

<br />

### Currency-Specific Remittance Information

<SectionWhite>
  **US Advertisers Accepted Payment Methods:**

  <FeatureGrid>
    <FeatureWhite title="U.S. Bank ACH (fastest processing)" description="Deposit via ACH directly through your CJ Account." />

    <FeatureWhite title="Check (1-2 weeks processing time)" description="Mail a Check to CJ." />

    <FeatureWhite title="Wire Transfer (1-2 weeks processing time)" description="Initiate a Wire Transfer from your Bank to CJ" />
  </FeatureGrid>

  <br />

  **USD:** <Anchor label="https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/CJ_Remittance_Information_USD_Current.pdf" target="_blank" href="https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/CJ_Remittance_Information_USD_Current.pdf">https\://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/CJ\_Remittance\_Information\_USD\_Current.pdf</Anchor>

  <br />

  **CAD:** <Anchor label="https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/CJ_Remittance_Information_CAD.pdf" target="_blank" href="https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/CJ_Remittance_Information_CAD.pdf">https\://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/CJ\_Remittance\_Information\_CAD.pdf</Anchor>
</SectionWhite>

### To Deposit Funds Online

<SectionWhite>
  * Click your name and account ID at the top right of the page and click "Deposit" from the dropdown menu.
  * Enter the minimum amount shown of the deposit and select from the available payment options and click the Continue button.
  * You will be redirected via a secure connection to Cybersource to complete your transaction.
  * After completing the deposit, a receipt will be sent to the email address provided in the Billing Information in Cybersource.
</SectionWhite>

### If Your Account is Pre Pay

<SectionWhite>
  Once your Program is live, the Advertiser Order Form (AOF) is an automated statement you can generate on demand or have sent to you automatically on a monthly basis. The statement will prompt you to make a deposit to ensure proper funding for a specified period of time. We generally recommend 30-45 days. The prompted amount is based on your historical daily activity for your selected number of days as well as your current balance and any Value-Added Services you may be responsible for. Please note, the automated AOF will only be sent to the SuperUser of the account.

  * <Anchor label="Click here" target="_blank" href="https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/Auto+Deposit+GTM+One+Sheeter.pdf">Click here</Anchor>  to learn more about our Auto Deposit feature.
</SectionWhite>

**W-9 Form**

If you need a copy of the CJ 2025 W-9 form for your internal accounting, you can access one

<Embed typeOfEmbed="pdf" url="https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/CJ%20W9%202025.pdf" html="%3Ciframe%20src%3D%22https%3A%2F%2Fdrive.google.com%2Fviewerng%2Fviewer%3Furl%3Dhttps%253A%2F%2Fimage.hi.cj.com%2Flib%2Ffe2d11747364047f7c1272%2Fm%2F1%2FCJ%252520W9%2525202025.pdf%26embedded%3Dtrue%22%20width%3D%22600%22%20height%3D%22780%22%20style%3D%22border%3A%20none%3B%22%3E%3C%2Fiframe%3E" href="https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/CJ%20W9%202025.pdf" providerUrl="https://image.hi.cj.com" providerName="Cj" />

<br />

<IntegrationSteps>
  <Step title="Global Deposits" description="How to do deposit" href="https://docs.cj.com/docs/http-cookie" />

  <Step title="Page Visit Tags" description="Add the CJ page visit tag to all pages but the confirmation page to track browsing activity." href="https://docs.cj.com/docs/universal-tag-implementation#site-page-tag" />

  <Step title="Conversion Tag" description="Add the CJ conversion tag to your order confirmation page to report completed transactions." href="https://docs.cj.com/docs/universal-tag-implementation#conversion-page-tag" />

  <Step title="Concurrent Tracking" description="Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag." badge="Required" badgeColor="#fbbf24" href="https://docs.cj.com/docs/concurrent-tracking-overview" />

  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate." href="https://docs.cj.com/docs/testing-validation" />
</IntegrationSteps>
