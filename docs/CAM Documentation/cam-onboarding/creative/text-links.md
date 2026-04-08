---
title: Text Links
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
<Image align="center" border={true} width="500px" src="https://files.readme.io/b022efd53f94e40de1a8a7445ecc24c9c51275dfa98d1a2d8b28ffcd4fb1a757-Links_location.png" className="border" />

<Image align="center" border={true} src="https://files.readme.io/96dd9d9cd230bc65e4ff841a2e95eb178a88a90629cd4fdd5ce904252f1b1c57-2025-06-27_09-08-46.png" className="border" />

## Creating Text Links

<br />

<FilterableParamTable
  columns={[
    { key: "field", label: "Field" },
    { key: "description", label: "Description" },
    { key: "required", label: "Required" }
  ]}
  filters={[
    {
      key: "required",
      label: "Status",
      options: ["Required", "Optional"]
    }
  ]}
  rows={[
    {
      field: "Logo",
      description: "Upload a 150×40 JPG, PNG, or GIF file. A logo must be uploaded before you can save any other changes to Program Settings.",
      required: "Required"
    },
    {
      field: "Website",
      description: "The URL of your company homepage. Only a single URL is supported here. If your program covers multiple websites, list the additional URLs in your Program Description.",
      required: "Required"
    },
    {
      field: "Publisher Info Website",
      description: "A URL to a page on your site that describes your CJ program. If you don't have a dedicated affiliate page, enter your main website URL.",
      required: "Required"
    },
    {
      field: "Primary Language",
      description: "The main language used on your website and in the ad links you provide to publishers. Publishers can search for your program by language.",
      required: "Required"
    },
    {
      field: "Program Category",
      description: "The primary category for your affiliate program, selected from the dropdown. Choose the category that best represents all products and services you offer — publishers search and browse by category.",
      required: "Required"
    },
    {
      field: "Social Media Presence",
      description: "Your company's X, Facebook, Blog, or LinkedIn pages. These help publishers learn more about your brand before joining your program. If your Company has other Social Media platforms that are not included in CJ, you may still add in place of available platform fields",
      required: "Optional"
    },
    {
      field: "Keywords",
      description: "Words and phrases publishers use to find your program within CJ. Up to 400 characters, comma-separated. Include your brand name, nicknames, and popular product categories. You may not use another company's trademarked name as a keyword.",
      required: "Required"
    },
    {
      field: "Secondary Language",
      description: "Additional languages supported by your affiliate program or website. Listing all supported languages maximizes your discoverability in publisher searches.",
      required: "Optional"
    },
    {
      field: "Currencies",
      description: "All currencies accepted on your websites. Publishers can filter advertisers by currency, so list every currency you support to maximize visibility.",
      required: "Required"
    },
    {
      field: "Serviceable Areas",
      description: "All countries where you provide goods and services, selected via dropdown. This surfaces your profile in geographic searches and shows publishers exactly where you operate.",
      required: "Required"
    }
  ]}
  searchKeys={["field", "description"]}
/>

<SectionWhite>
  • **Quantity**: 5 text links & 5 banners are required prior to program launch.

  • **Name**: Specify a unique and descriptive name for the link. This is visible to both you and your publishers and enables you to search for a specific link.

  • **Ad Copy**: *Only applicable for text links* Enables you to enter the text you want to be displayed on publisher sites. Text links contain a maximum length of 200 characters. The `<link>` and `</link>` tags are required. The text inside of them will be the clickable portion of the link. Example: "Get Free Shipping on orders $49 or more or at `<link>`Brand Co.`</link>`"

  • **Link Description**: Additional information about the link, the campaign, product category etc., which is visible to the publisher.

  • **Search Keywords**: Use the same keywords from your Network Profile, including your company name.

  • **Destination URL**: Where the link will direct the user.

  • **Archive URL**: Your site homepage is recommended.

  • **Link Scheduling**: Select "Promotional" if the link includes a coupon code, discount, etc. Select the type of promotion and the dates it will be available.
</SectionWhite>


<Image align="center" border={true} width="600px" src="https://files.readme.io/d06e6a0120d5e29d810b41d51974cbcd9d34df1d0149ebc473c30318d51af56d-2025-06-27_09-44-12.png" className="border" />
