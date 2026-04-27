---
title: Registering Your Feed
deprecated: false
hidden: true
icon: far fa-layer-plus
metadata:
  robots: index
---
To register a new product feed, navigate within your CJ account to **Campaigns > Ad Assets> Product Feeds**. If this is your first product feed, you will see an introduction page. If you have already registered other feeds, you'll see them here. Click **Register Feed** to access the feed registration form. Complete all fields and click **Register Feed** to be taken back to the Feeds page.

<Image align="center" src="https://files.readme.io/e4e560dc6cce22ec2581f70acf56c6c144de1e3ee0c82ee1c378ace037462d10-Product_Feed_Screenshot_1.png" />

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
      description: "Email addresses for registered users who will receive both import notification emails and (if applicable) CJ SFTP credentials. Select available user addresses from the drop-down menu.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Email(s) For Notifications – Non-registered Users",
      description: "Email addresses for users not registered on the account who will receive only import notification emails. Include your CJ team, or anyone from your third-party feed vendor who needs import information. Separate multiple addresses with commas.",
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

<Image align="center" src="https://files.readme.io/c1b4a4d9b60041c768ed1cc0b082af7ab7b018101fdf2a0035c198b5f1999e69-Product_Feed_Screenshot_2.png" />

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

<Image align="center" src="https://files.readme.io/99550b7757e81c69cb4ea700e60c42298971d3c5149a0734d9f77ba2d99442d4-Product_Feed_Screenshot_3.png" />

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
        note: "See 'Transferring Your Feed' for details on each method.",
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

<Image align="center" src="https://files.readme.io/07db0efebebb4f450c73f78f30f0b749f6c5d5eb4207f1b521355b5e51589222-Product_Feed_Screenshot_4.png" />

<br />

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
  ]}
/>

<br />

## Sample Feed Files

Download and reference these sample files when building your feed:

| Feed                                 | Download                                                                                                                                        |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Shopping Feed (all fields)           | [ShoppingFeedSample_csv.csv](https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/ShoppingFeedSample_csv.csv)                                 |
| Shopping Feed (required fields only) | [Shopping Feed Sample – Required Fields.csv](https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/Shopping+Feed+Sample+-+Required+Fields.csv) |
| Travel Experiences Feed              | [TravelExperiencesFeedSample_csv.csv](https://image.hi.cj.com/lib/fe2d11747364047f7c1272/m/1/TravelExperiencesFeedSample_csv.csv)               |
