---
title: Product Feed Data File
deprecated: false
hidden: true
icon: far fa-file-csv
metadata:
  title: Product Feed
  description: >-
    Meta Description: Complete step-by-step guide for setting up CJ product
    feeds. Learn file formats, upload methods, troubleshooting, and best
    practices for affiliate marketing success.
  keywords:
    - product feed
    - feed setup
    - SFTP upload
    - Google Shopping feed format
    - product feed errors
    - feed subscription setup
  robots: index
---
CJ's product feeds functionality allows you to submit feeds of your products and their details to CJ. This enables publishers to find and promote your products on their sites. It also enables you to access rich product-level data about the products you are selling.

<PreflightNote
  items={[
    "Almost all CJ advertisers are eligible to create and submit a product feed. The only advertisers who are not eligible are those who have a gateway without redirect style integration. This integration is uncommon. However, if you are integrated via gateway without redirect and would like to submit a product feed, please contact the CJ Client Integration Team about changing your integration settings.",

  ]}
/>

***

## Registering Your Feed

To register a new product feed, navigate within your CJ account to **Campaigns > AD ASSETS > Product Feeds**. If this is your first product feed, you will see an introduction page. Click **Register Feed** to access the feed registration form. Complete all fields and click **Register Feed** to be taken back to the Feeds page.

<Image align="center" border={true} src="https://files.readme.io/86bf91692be1aa32d880ae16f7c86e91f3f8cf23812caee7da4a22df287979f4-Product_Feed_Screenshot_1.png" className="border" />

<ExpandableParamTable
  params={[
    {
      name: "Product Feed Name",
      description: "Name of your product feed link. Visible to publishers when they subscribe to a product feed export.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. Choose a name that clearly identifies the catalog.",
      },
    },
    {
      name: "Email(s) For Notifications – Registered Users",
      description: "Email addresses for registered users who will receive both import notification emails and (if applicable) CJ SFTP credentials. Select from the drop-down menu.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Email(s) For Notifications – Non-registered Users",
      description: "Email addresses for users not registered on the account who will receive only import notification emails. Include anyone from a third-party vendor who needs import information. Separate multiple addresses with commas.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "Send Notifications When Imports Not Received",
      description: "Receive a reminder email after going a set number of days without submitting a product feed. All email addresses on the feed registration will receive these notices.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "Archive URL",
      description: "The URL where users are directed if they click a product link from this feed after it has been archived.",
      required: "Required",
      expandable: true,
      details: {
        note: "Must start with http:// or https://. Not editable after the feed is created.",
      },
    },
    {
      name: "Mode",
      description: "Feeds in 'live' mode generate import results notifications, save to the CJ search index, and display to publishers. Feeds in 'test' mode generate import results emails but are not saved in your account or displayed to publishers.",
      required: "Required",
      expandable: true,
      details: {
        note: "We recommend submitting your feed in test mode to identify and correct errors before switching to live mode.",
        allowedValues: [{ value: "live" }, { value: "test" }],
      },
    },
  ]}
/>

<Image align="center" border={true} src="https://files.readme.io/33aa4518c3e92bf855845cb65134b49e2b0c6f1af455d6e18d4dd15805d1a629-Product_Feed_Screenshot_2.png" className="border" />

<br />

<ExpandableParamTable
  params={[
    {
      name: "Product Search Results and API",
      description: "Select 'Yes' to make your products available to publishers searching in CJ Account Manager or the Product Search API. Select 'No' to make products unsearchable. Joined publishers can still export your full feed regardless of this setting.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. Selecting 'Yes' makes products visible to both joined and non-joined publishers. Many publishers use product search to discover new advertisers, so 'Yes' is strongly recommended.",
        allowedValues: [{ value: "Yes" }, { value: "No" }],
      },
    },
    {
      name: "Publisher Group with Access to Feed Exports",
      description: "Restrict which publishers can export your feed. Only joined publishers can subscribe to and export your full product feed.",
      required: "Optional",
      expandable: false,
    },
  ]}
/>

<Image align="center" border={true} src="https://files.readme.io/bf4eed9d585a008662310f409d5bf15627b34439e811b4e352db95bf123aaffd-Product_Feed_Screenshot_3.png" className="border" />

<ExpandableParamTable
  params={[
{
      name: "Delivery Method",
      description: "The method you will use to send your feed to CJ.",
      required: "Required",
      expandable: true,
      details: {
        allowedValues: [
          { value: "POST to CJ SFTP" },
          { value: "Fetch from your FTP" },
          { value: "Fetch from your SFTP" },
          { value: "Fetch from HTTP/S" },
        ],
        note: "See 'Transferring Your File' in the Errors & Troubleshooting page for details on each method.",
      },
},
{
      name: "File Name",
      description: "The exact name of the file you will submit. CJ uses your file name to identify which incoming file belongs to your account.",
      required: "Required",
      expandable: true,
      details: {
        note: "Must include the file extension (e.g. filename.csv or filename.xml). Case sensitive. Must remain consistent — do not include changing values like timestamps.",
      },
    },

  ]}
/>

<Image align="center" border={true} src="https://files.readme.io/889142327da488ae9acc3628b3659d73a40189d1a7eb612f25bb162745e28bb4-Product_Feed_Screenshot_4.png" className="border" />

<ExpandableParamTable
  params={[
    {
      name: "Format",
      description: "The format of the feed you will be submitting.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. See 'Choosing the Right Feed Spec' below.",
        allowedValues: [
          { value: "Shopping (Google Format)" },
          { value: "CJ Travel and Experiences" },
          { value: "Finance" },
        ],
      },
    },
    {
      name: "Field to Use for Item Level Commissioning",
      description: "Identifies which column to use to populate product lists for item level commissioning. Only use this field if you already have product lists established in your account.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "Target Country",
      description: "The primary country where your products are available for sale or to be shipped to. Note if you have multiple target countries you must create a seperate product feed for each country",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created.",
      },
    },
    {
      name: "Currency",
      description: "The currency that the prices in your feed are displayed in.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created.",
        examples: [{ value: "USD" }, { value: "EUR" }, { value: "GBP" }],
      },
    },
    {
      name: "Content Language",
      description: "The language that the content of your file is presented in.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. See the 'Languages' section in Errors & Troubleshooting for supported values.",
      },
    },
    {
      name: "Data Format",
      description: "The format you will use to send your product feed.",
      required: "Required",
      expandable: true,
      details: {
        allowedValues: [
          { value: "CSV" },
          { value: "Pipe delimited" },
          { value: "Tab delimited" },
          { value: "XML" },
        ],
      },
    },
    {
      name: "Quoted Values (delimited files only)",
      description: "Selecting 'Yes' treats all quotation marks as field enclosures — separating values or columns. Selecting 'No' treats quotation marks as literal characters in field content.",
      required: "Optional",
      expandable: true,
      details: {
        note: "Only select 'No' if you use quotation marks only in field content, never to separate values. If you use quotes in content AND to separate values, select 'Yes.' Most files should select 'Yes.'",
      },
    },
    {
      name: "Price Field Currency Format",
      description: "The punctuation format used in price fields. Select the format that matches how you use commas and periods to separate thousands and decimals.",
      required: "Required",
      expandable: true,
      details: {
        note: "If you submit a price in a format other than the one you selected, pricing will be incorrect for publishers.",
      },
    },
  ]}
/>

<br />

<br />

<br />

<br />

## Choosing the Right Feed Spec (TWO CHOICES FOR KEVIN)

CJ accepts three feed formats. Choose the one that matches your product type:

| Feed                          | Best For                                                                              | Examples                                                               |
| ----------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Shopping (Google Format)**  | Retail advertisers selling physical products with unique SKUs that ship to a customer | Apparel, electronics, housewares, car parts, cosmetics, software       |
| **CJ Travel and Experiences** | Advertisers selling products that depend on a time and/or location                    | Hotels, vacations, cruises, concert tickets, restaurants, local events |
| **Finance**                   | Finance vertical advertisers                                                          | Credit cards, mortgages, deposits                                      |

***

<br />

<FeatureGrid>
  <TrackingMethod icon="🛍️" title="Shopping (Google Format)" href="https://docs.cj.com/docs/shopping-google-format" description="Best for retail advertisers selling physical products with unique SKUs that ship to a customer. Examples: apparel, electronics, housewares, car parts, cosmetics, software." />

  <TrackingMethod icon="✈️" title="CJ Travel and Experiences" href="https://docs.cj.com/docs/travel-experiences-feed" description="Best for advertisers selling products that depend on a time and/or location. Examples: hotels, vacations, cruises, concert tickets, restaurants, local events." />

  <TrackingMethod icon="💳" title="Finance" description="Best for finance vertical advertisers. Examples: credit cards, mortgages, deposits." href="https://docs.cj.com/docs/finance-feed/" />
</FeatureGrid>

<PreflightNote
  items={[
   "If your feed file is larger than 4 GB, zip the file in `.zip` format before submitting. CJ does not accept files over 20 GB.",
    "No matter which transfer method you select, you must indicate the exact name of your product feed file when registering your feed. CJ uses this filename to identify your file in the data transfer system.",
"The filename is **case sensitive** and must include the full file extension (e.g. `myfeed.csv` or `myfeed.xml`).",
"Your filename must remain consistent — do not include changing values such as date stamps.",
"If you are using HTTP/S, the filename does not need to appear in the URL. However, it must match the name of the file available at that URL.",
"If the filename of the file you submit does not match the filename on your registration, your file will not be recognized and you will receive no import confirmation or results notification.",
  ]}
/>

## How to Upload

<DataFileUpload />

<br />

## Sample Feed Files

Download and reference these sample files when building your feed:

| Feed                                 | Download                                                                                                                                        |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Shopping Feed (all fields)           | [ShoppingFeedSample_csv.csv](https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/ShoppingFeedSample_csv.csv)                                 |
| Shopping Feed (required fields only) | [Shopping Feed Sample – Required Fields.csv](https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/Shopping+Feed+Sample+-+Required+Fields.csv) |
| Travel Experiences Feed              | [TravelExperiencesFeedSample_csv.csv](https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/TravelExperiencesFeedSample_csv.csv)               |

***

## Managing Your Feeds

<AdvancedTable
  data={[
  { Action: "Edit", Description: "Opens the Edit Feed page. Refer to the registration field table above to determine which fields are editable." },
  { Action: "Delete", Description: "Removes all products in that feed from search results and archives the product feed ad. Publishers may continue to host links from the feed..." },
  { Action: "View Performance", Description: "Directs you to a performance report for that feed's link ID." },
  { Action: "Reset Password", Description: "Resets the CJ SFTP password. All registered users on all of your SFTP subscriptions will receive an email with the new credentials." },
]}
/>

> **Warning:** Resetting your SFTP password resets the password for all subscriptions using SFTP — not just product feeds. Review all subscriptions under **Account > ADMIN > Subscriptions** before resetting. Resetting cannot be undone and passwords cannot be retrieved by CJ.

<br />

<br />

<br />

<ExpandableParamTable
  params={[
    {
      name: "Product Feed Name",
      description: "Name of your product feed link. Visible to publishers when they subscribe to a product feed export.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. Choose a name that clearly identifies the catalog.",
      },
    },
    {
      name: "Email(s) For Notifications – Registered Users",
      description: "Email addresses for registered users who will receive both import notification emails and (if applicable) CJ SFTP credentials. Select from the drop-down menu.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Email(s) For Notifications – Non-registered Users",
      description: "Email addresses for users not registered on the account who will receive only import notification emails. Include anyone from a third-party vendor who needs import information. Separate multiple addresses with commas.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "Send Notifications When Imports Not Received",
      description: "Receive a reminder email after going a set number of days without submitting a product feed. All email addresses on the feed registration will receive these notices.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "Archive URL",
      description: "The URL where users are directed if they click a product link from this feed after it has been archived.",
      required: "Required",
      expandable: true,
      details: {
        note: "Must start with http:// or https://. Not editable after the feed is created.",
      },
    },
    {
      name: "Mode",
      description: "Feeds in 'live' mode generate import results notifications, save to the CJ search index, and display to publishers. Feeds in 'test' mode generate import results emails but are not saved in your account or displayed to publishers.",
      required: "Required",
      expandable: true,
      details: {
        note: "We recommend submitting your feed in test mode to identify and correct errors before switching to live mode.",
        allowedValues: [{ value: "live" }, { value: "test" }],
      },
    },
    {
      name: "Product Search Results and API",
      description: "Select 'Yes' to make your products available to publishers searching in CJ Account Manager or the Product Search API. Select 'No' to make products unsearchable. Joined publishers can still export your full feed regardless of this setting.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. Selecting 'Yes' makes products visible to both joined and non-joined publishers. Many publishers use product search to discover new advertisers, so 'Yes' is strongly recommended.",
        allowedValues: [{ value: "Yes" }, { value: "No" }],
      },
    },
    {
      name: "Publisher Group with Access to Feed Exports",
      description: "Restrict which publishers can export your feed. Only joined publishers can subscribe to and export your full product feed.",
      required: "Optional",
      expandable: false,
    },
{
      name: "Delivery Method",
      description: "The method you will use to send your feed to CJ.",
      required: "Required",
      expandable: true,
      details: {
        allowedValues: [
          { value: "POST to CJ SFTP" },
          { value: "Fetch from your FTP" },
          { value: "Fetch from your SFTP" },
          { value: "Fetch from HTTP/S" },
        ],
        note: "See 'Transferring Your File' in the Errors & Troubleshooting page for details on each method.",
      },
    },
    {
      name: "Format",
      description: "The format of the feed you will be submitting.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. See 'Choosing the Right Feed Spec' below.",
        allowedValues: [
          { value: "Shopping (Google Format)" },
          { value: "CJ Travel and Experiences" },
          { value: "Finance" },
        ],
      },
    },
    {
      name: "Field to Use for Item Level Commissioning",
      description: "Identifies which column to use to populate product lists for item level commissioning. Only use this field if you already have product lists established in your account.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "Target Country",
      description: "The primary country where your products are available for sale or to be shipped to.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created.",
      },
    },
    {
      name: "Currency",
      description: "The currency that the prices in your feed are displayed in.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created.",
        examples: [{ value: "USD" }, { value: "EUR" }, { value: "GBP" }],
      },
    },
    {
      name: "Content Language",
      description: "The language that the content of your file is presented in.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. See the 'Languages' section in Errors & Troubleshooting for supported values.",
      },
    },
    {
      name: "Data Format",
      description: "The format you will use to send your product feed.",
      required: "Required",
      expandable: true,
      details: {
        allowedValues: [
          { value: "CSV" },
          { value: "Pipe delimited" },
          { value: "Tab delimited" },
          { value: "XML" },
        ],
      },
    },
    {
      name: "Quoted Values (delimited files only)",
      description: "Selecting 'Yes' treats all quotation marks as field enclosures — separating values or columns. Selecting 'No' treats quotation marks as literal characters in field content.",
      required: "Optional",
      expandable: true,
      details: {
        note: "Only select 'No' if you use quotation marks only in field content, never to separate values. If you use quotes in content AND to separate values, select 'Yes.' Most files should select 'Yes.'",
      },
    },
    {
      name: "Price Field Currency Format",
      description: "The punctuation format used in price fields. Select the format that matches how you use commas and periods to separate thousands and decimals.",
      required: "Required",
      expandable: true,
      details: {
        note: "If you submit a price in a format other than the one you selected, pricing will be incorrect for publishers.",
      },
    },
    {
      name: "File Name",
      description: "The exact name of the file you will submit. CJ uses your file name to identify which incoming file belongs to your account.",
      required: "Required",
      expandable: true,
      details: {
        note: "Must include the file extension (e.g. filename.csv or filename.xml). Case sensitive. Must remain consistent — do not include changing values like timestamps.",
      },
    },
  ]}
/>
