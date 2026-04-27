---
title: Transferring Your Feed
deprecated: false
hidden: true
icon: far fa-up
metadata:
  robots: index
---
CJ supports three methods of transferring your Product Feed Data File: <b>POST</b>, FETCH and manual upload

### POST to CJ SFTP

Use the POST method to send your file directly to CJ's SFTP server.

**Passwords**

All CJ SFTP subscriptions on your account share the same password.

* **New password:** If you select this method and have no other SFTP subscriptions in your CJ account, an SFTP account and password will be generated for you. This information will be emailed to the addresses you indicated when you registered your feed.
* **Forgot password:** CJ cannot retrieve SFTP passwords. To reset, click **Reset Password** on the Feeds page. All registered users on all of your SFTP subscriptions (including non-product-feed subscriptions) will receive the new credentials.

> **Warning:** Resetting your SFTP password resets the password for **all** subscriptions using SFTP — not just product feeds. Review all subscriptions under **Account > ADMIN > Subscriptions** before resetting. Resetting cannot be undone.

**Submitting Your Feed**

Your product feed will update every time you submit it. Deliver your files to the root directory. Do not create new folders or deliver to a different directory — your file will not process.

Publishers who subscribe to receive an export of your feed may receive a new copy each time you submit one.

<DataFileUpload />

<PreflightNote
  title="Important notes before uploading"
  items={[
   "If your feed file is larger than 4 GB, zip the file in `.zip` format before submitting. CJ does not accept files over 20 GB.",
    "No matter which transfer method you select, you must indicate the exact name of your product feed file when registering your feed. CJ uses this filename to identify your file in the data transfer system.",
"The filename is **case sensitive** and must include the full file extension (e.g. `myfeed.csv` or `myfeed.xml`).",
"Your filename must remain consistent — do not include changing values such as date stamps.",
"If you are using HTTP/S, the filename does not need to appear in the URL. However, it must match the name of the file available at that URL.",
"If the filename of the file you submit does not match the filename on your registration, your file will not be recognized and you will receive no import confirmation or results notification.",
  ]}
/>

<br />

***

## Registering Your Feed

To register a new product feed, navigate within your CJ account to **Campaigns > Ad Assets> Product Feeds**. If this is your first product feed, you will see an introduction page. If you have already registered other feeds, you'll see them here. Click **Register Feed** to access the feed registration form. Complete all fields and click **Register Feed** to be taken back to the Feeds page.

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
  title="Important notes before uploading"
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

export const DataFileUpload = () => (
  <div style={{ fontFamily: "'DM Sans', sans-serif", padding: "0 0 2rem" }}>

    <style>{`
      .dfu-section-label {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #64748b;
        margin: 0 0 12px;
      }
      html[data-color-mode="dark"] .dfu-section-label {
        color: #94a3b8;
      }

      .dfu-divider {
        border: none;
        border-top: 1px solid #e2e8f0;
        margin: 24px 0;
      }
      html[data-color-mode="dark"] .dfu-divider {
        border-top-color: rgba(51, 65, 85, 0.5);
      }

      .dfu-wrap {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        padding: 20px 24px;
      }
      html[data-color-mode="dark"] .dfu-wrap {
        background: #1e293b;
        border-color: rgba(51, 65, 85, 0.5);
      }

      .dfu-grid {
        display: grid;
        grid-template-columns: 1fr 24px 1fr 24px 1fr 24px 1fr;
        row-gap: 0;
      }

      .dfu-step {
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
        gap: 8px;
      }

      .dfu-num {
        width: 32px;
        height: 32px;
        border-radius: 50%;
        background: #3d2c7d;
        color: #fff;
        font-family: DM Mono, monospace;
        font-size: 12px;
        font-weight: 600;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
      }
      html[data-color-mode="dark"] .dfu-num {
        background: #a0bff5;
        color: #ffffff;
      }

      .dfu-text {
        font-size: 13px;
        color: #475569;
        line-height: 1.4;
      }
      html[data-color-mode="dark"] .dfu-text {
        color: #94a3b8;
      }

      .dfu-arrow {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding-top: 6px;
        color: #cbd5e1;
        font-size: 16px;
      }
      html[data-color-mode="dark"] .dfu-arrow {
        color: #475569;
      }

      .dfu-breadcrumb {
        display: inline-flex;
        align-items: center;
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 500;
        color: #3d2c7d;
        background: #f2f0f9;
        border: 1px solid #dddddd;
        padding: 2px 7px;
        border-radius: 4px;
        white-space: nowrap;
      }
      html[data-color-mode="dark"] .dfu-breadcrumb {
        color: #a0bff5;
        background: rgba(61, 44, 125, 0.2);
        border-color: rgba(160, 191, 245, 0.3);
      }

      .dfu-sftp {
        background: #ffffff;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        overflow: hidden;
      }
      html[data-color-mode="dark"] .dfu-sftp {
        background: #0f172a;
        border-color: rgba(51, 65, 85, 0.5);
      }

      .dfu-sftp-step {
        display: grid;
        grid-template-columns: 44px 1fr;
        border-bottom: 1px solid #e2e8f0;
        background: #ffffff;
        transition: background 0.15s ease;
      }
      .dfu-sftp-step:last-child { border-bottom: none; }
      .dfu-sftp-step:hover { background: #f8fafc; }
      html[data-color-mode="dark"] .dfu-sftp-step {
        background: #0f172a;
        border-bottom-color: rgba(51, 65, 85, 0.5);
      }
      html[data-color-mode="dark"] .dfu-sftp-step:hover {
        background: #1e293b;
      }

      .dfu-sftp-num-col {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding: 15px 0 0;
        background: #f8fafc;
        border-right: 1px solid #e2e8f0;
      }
      html[data-color-mode="dark"] .dfu-sftp-num-col {
        background: #1e293b;
        border-right-color: rgba(51, 65, 85, 0.5);
      }

      .dfu-sftp-num {
        font-family: DM Mono, monospace;
        font-size: 11px;
        font-weight: 600;
        color: #3d2c7d;
        background: #f2f0f9;
        border: 1px solid #dddddd;
        border-radius: 4px;
        padding: 2px 6px;
        line-height: 1;
      }
      html[data-color-mode="dark"] .dfu-sftp-num {
        color: #a0bff5;
        background: rgba(61, 44, 125, 0.2);
        border-color: rgba(160, 191, 245, 0.3);
      }

      .dfu-sftp-content {
        padding: 13px 18px;
        display: flex;
        flex-direction: column;
        gap: 4px;
      }

      .dfu-sftp-title {
        font-size: 13px;
        font-weight: 600;
        color: #0f172a;
        line-height: 1.4;
      }
      html[data-color-mode="dark"] .dfu-sftp-title {
        color: #f1f5f9;
      }

      .dfu-sftp-desc {
        font-size: 12px;
        color: #64748b;
        line-height: 1.6;
        margin: 0;
      }
      html[data-color-mode="dark"] .dfu-sftp-desc {
        color: #94a3b8;
      }

      .dfu-sftp-tag {
        display: inline-flex;
        align-items: center;
        margin-top: 6px;
        font-size: 11px;
        font-weight: 500;
        color: #475569;
        background: #f1f5f9;
        border: 1px solid #e2e8f0;
        padding: 3px 8px;
        border-radius: 4px;
        width: fit-content;
      }
      html[data-color-mode="dark"] .dfu-sftp-tag {
        color: #94a3b8;
        background: rgba(51, 65, 85, 0.3);
        border-color: rgba(71, 85, 105, 0.5);
      }

      .dfu-sftp-link {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        margin-top: 8px;
        font-size: 11px;
        font-weight: 600;
        color: #1966da;
        background: #f4f8ff;
        border: 1px solid #dddddd;
        padding: 5px 10px;
        border-radius: 5px;
        text-decoration: none !important;
        width: fit-content;
        transition: background 0.15s ease, border-color 0.15s ease;
      }
      .dfu-sftp-link:hover {
        background: #e8f0fd;
        border-color: #1966da;
        color: #1966da;
      }
      html[data-color-mode="dark"] .dfu-sftp-link {
        color: #a0bff5;
        background: rgba(25, 102, 218, 0.15);
        border-color: rgba(25, 102, 218, 0.3);
      }
      html[data-color-mode="dark"] .dfu-sftp-link:hover {
        background: rgba(25, 102, 218, 0.25);
        border-color: #a0bff5;
        color: #a0bff5;
      }

      .dfu-sftp-code {
        font-family: DM Mono, monospace;
        font-size: 11px;
        color: #3d2c7d;
        background: #f2f0f9;
        border: 1px solid #dddddd;
        padding: 2px 6px;
        border-radius: 3px;
      }
      html[data-color-mode="dark"] .dfu-sftp-code {
        color: #a0bff5;
        background: rgba(61, 44, 125, 0.2);
        border-color: rgba(160, 191, 245, 0.3);
      }
    `}</style>

    {/* Manual Upload */}
    <p className="dfu-section-label">Manual upload</p>
    <div className="dfu-wrap">
      <div className="dfu-grid">

        <div className="dfu-step">
          <div className="dfu-num">01</div>
          <div className="dfu-text">Log into<br />CJ Account Manager</div>
        </div>
        <div className="dfu-arrow">→</div>

        <div className="dfu-step">
          <div className="dfu-num">02</div>
          <div className="dfu-text">Navigate to<br />Subscriptions</div>
          <span className="dfu-breadcrumb">Account › Subscriptions</span>
        </div>
        <div className="dfu-arrow">→</div>

        <div className="dfu-step">
          <div className="dfu-num">03</div>
          <div className="dfu-text">Click<br />Upload File</div>
        </div>
        <div className="dfu-arrow">→</div>

        <div className="dfu-step">
          <div className="dfu-num">04</div>
          <div className="dfu-text">Choose your file<br />and select Upload</div>
        </div>

      </div>
    </div>

    <hr className="dfu-divider" />

    {/* SFTP Upload */}
    <p className="dfu-section-label">SFTP upload</p>
    <div className="dfu-sftp">

      <div className="dfu-sftp-step">
        <div className="dfu-sftp-num-col"><span className="dfu-sftp-num">01</span></div>
        <div className="dfu-sftp-content">
          <div className="dfu-sftp-title">Connect to CJ's SFTP server</div>
          <p className="dfu-sftp-desc">Use your SFTP credentials to connect. If you need your credentials or need to reset them, submit a support ticket to the CJ team.</p>
          <a className="dfu-sftp-link" href="https://docs.cj.com/docs/submit-a-support-ticket" target="_blank" rel="noopener noreferrer">Need credentials? Submit a support ticket →</a>
        </div>
      </div>

      <div className="dfu-sftp-step">
        <div className="dfu-sftp-num-col"><span className="dfu-sftp-num">02</span></div>
        <div className="dfu-sftp-content">
          <div className="dfu-sftp-title">Upload the file to the root directory</div>
          <p className="dfu-sftp-desc">Once logged in, place the file in the <span className="dfu-sftp-code">/</span> root directory. Do not upload to a subdirectory.</p>
        </div>
      </div>

      <div className="dfu-sftp-step">
        <div className="dfu-sftp-num-col"><span className="dfu-sftp-num">03</span></div>
        <div className="dfu-sftp-content">
          <div className="dfu-sftp-title">Watch for confirmation emails</div>
          <p className="dfu-sftp-desc">If processed successfully, CJ will send two emails — one confirming receipt and a second with the processing status.</p>
          <span className="dfu-sftp-tag">Email 1: receipt confirmation &nbsp;·&nbsp; Email 2: processing status</span>
          <a className="dfu-sftp-link" href="https://docs.cj.com/docs/neworders-datafile-validation" target="_blank" rel="noopener noreferrer">How to validate your processing status email →</a>
        </div>
      </div>

    </div>

  </div>
);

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

## Resetting SFTP Password

> **Warning:** Resetting your SFTP password resets the password for all subscriptions using SFTP — not just product feeds. Review all subscriptions under **Account > ADMIN > Subscriptions** before resetting. Resetting cannot be undone and passwords cannot be retrieved by CJ. All registered users on all of your SFTP subscriptions will receive an email with the new credentials.

<br />

<ExpandableParamTable
  params={[
    {
      name: "Product Feed Name",
      description: "Name of your product feed link. Visible to publishers when they subscribe to a product feed export.",
      required: "Required",
      expandable: true,
      details: {
        note: "Not editable after the feed is created. Choose a name that clearly identifies the catalog, like 'Widgets -Canada Feed'.",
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
      description: "Restrict which publishers can export your feed. Only publishers joined to your program will be able to subscribe to and export your full product feed.",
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
