---
title: Google Tag Manager
deprecated: false
hidden: true
icon: fab fa-google
metadata:
  robots: index
---
# Overview

<SectionWhite>
  CJ Affiliate’s integration through Google Tag Manager requires three tags to be hosted within your GTM container. The first tag is a hardcoded Custom HTML container that calls our tracking server. The second two tags leverage CJ’s tag template to map your data objects and variables to our tracking parameters for both site pages and the confirmation page. The instructions below outline the steps required to set up all three tags.
</SectionWhite>

For a more detailed walkthrough, please watch the following video:

<Embed typeOfEmbed="youtube" url="https://www.youtube.com/watch?v=n8DlG1c7YVs" html="%3Ciframe%20class%3D%22embedly-embed%22%20src%3D%22%2F%2Fcdn.embedly.com%2Fwidgets%2Fmedia.html%3Fsrc%3Dhttps%253A%252F%252Fwww.youtube.com%252Fembed%252Fn8DlG1c7YVs%253Ffeature%253Doembed%26display_name%3DYouTube%26url%3Dhttps%253A%252F%252Fwww.youtube.com%252Fwatch%253Fv%253Dn8DlG1c7YVs%26image%3Dhttps%253A%252F%252Fi.ytimg.com%252Fvi%252Fn8DlG1c7YVs%252Fhqdefault.jpg%26type%3Dtext%252Fhtml%26schema%3Dyoutube%22%20width%3D%22854%22%20height%3D%22480%22%20scrolling%3D%22no%22%20title%3D%22YouTube%20embed%22%20frameborder%3D%220%22%20allow%3D%22autoplay%3B%20fullscreen%3B%20encrypted-media%3B%20picture-in-picture%3B%22%20allowfullscreen%3D%22true%22%3E%3C%2Fiframe%3E" href="https://www.youtube.com/watch?v=n8DlG1c7YVs" providerUrl="https://www.youtube.com/" providerName="YouTube" />

<br />

# Tag #1 - Custom HTML

<div style={{ background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'20px 24px', marginBottom:'24px' }}>
  <p style={{ fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7', margin:'0' }}>
    This section contains the hardcoded script tag for the network call to CJ's tracking server.
  </p>
</div>

<div style={{ display:'flex', flexDirection:'column', gap:'16px' }}>

  {/* Step 1 */}
  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>1</div>
    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Within the <strong>Tags</strong> tab, click <code style={{ fontFamily:'monospace', fontSize:'12px', background:'#F1F5F9', color:'#0F5499', padding:'1px 6px', borderRadius:'4px', border:'1px solid #DDE4EE' }}>New</code>
      </p>
    </div>
  </div>

  {/* Step 2 */}
  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>2</div>
    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 16px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Under <strong>Tag Configuration</strong>, click the pencil icon and select <strong>Custom HTML Tag</strong>.
      </p>
      <Image align="center" border={true} src="https://files.readme.io/091b0dadd1b3a0303b8c4819da0c59b4c4113ea25955e89f87cfe925817cc90d-GTM-Tag1-step2.png" />
    </div>
  </div>

  {/* Step 3 */}
  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>3</div>
    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 12px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Paste the script tag below. Include the <strong>Tag ID</strong> specific to your account.
      </p>
```javascript
      <script type='text/javascript'>
      (function(a,b,c,d){
        a='https://www.mczbf.com/tags/<tagId>/tag.js';
        b=document;c='script';d=b.createElement(c);d.src=a;
        d.type='text/java'+c;d.async=true;
        d.id='cjapitag';
        a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
      })();
      </script>
```

      <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#FFFBEB', border:'1px solid #FCD9A8', borderRadius:'8px', padding:'12px 16px', marginTop:'12px' }}>
        <span style={{ fontSize:'16px', flexShrink:'0' }}>⚠️</span>
        <div>
          <p style={{ margin:'0 0 4px 0', fontSize:'13px', fontWeight:'700', color:'#B45309' }}>Wait — before you copy and paste</p>
          <p style={{ margin:'0', fontSize:'13px', color:'#92400E', lineHeight:'1.6' }}>
            The <code style={{ fontFamily:'monospace', fontSize:'12px', background:'#FEF3C7', color:'#92400E', padding:'1px 5px', borderRadius:'4px', border:'1px solid #FCD9A8' }}>tagId</code> in the script URL is unique to your account and will be provided by your CJ Client Integration Engineer.
          </p>
        </div>
      </div>

      <div style={{ marginTop:'16px' }}>
        <Image align="center" border={true} src="https://files.readme.io/38c503897a0e9b72d17dc34df2577b78a07a435fd925248f2d9dad9b29dd6aaa-GTM-Tag1-step5.png" />
      </div>
    </div>
  </div>

</div>

# Tag #2 – Site Page Tag

<SectionWhite>
  This section contains example code for your Site Page Tag that will go on all pages of your site that are not transaction confirmation or purchase confirmation pages. This section also contains the list of required and optional parameters you can send in your Site Page Tag.

  1. Within the Tags tab, click “New”

  2. Click Tag Configuration

  3. Select Discover more tag types in the Community Template Gallery

  4. Click on the search icon and search for CJ Affiliate - Universal Tag

  <Image align="center" border={true} src="https://files.readme.io/aefa3296c8720b974e52dd44e5989d7b41c7f0cf6ee65cd0ffb6a00ce9670620-GTM-Tag2-step4.png" />

  1. Click on the tag template and then select Add to workspace

  2. Under Data Type enable the toggle for Page Data

  3. Map the Page Type field to a variable for identifying the page the customer is on. In other words, for the Page Type settings, you need to create different categories based on their functional role. For example, for the home page, you can use 'homepage', for the shopping cart 'cart', etc. Please see below for the full list of accepted Page Type values and apply as many as possible that are applicable to your site.

  <div style={{ border:'1px solid #E2E8F0', borderRadius:'10px', overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.07)', marginBottom:'40px' }}>
    {/* Toolbar */}

    <div style={{ display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 18px', background:'#F8FAFB', borderBottom:'1px solid #E2E8F0' }}>
      <span style={{ fontSize:'13px', fontWeight:'600', color:'#3D3D3D' }}>pageType Accepted Values</span>
      <span style={{ fontSize:'12px', color:'#6B7280' }}>16 page types</span>
    </div>

    {/* Header bar */}

    <div style={{ background:'#025450', display:'grid', gridTemplateColumns:'1fr 1fr 1fr', padding:'12px 18px', gap:'16px' }}>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Page Type</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Advertiser Vertical</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Additional Notes</span>
    </div>

    {/* AdvancedTable unchanged */}

    <AdvancedTable
      columns={[
      { key: "pageType", label: "Page Type" },
      { key: "vertical", label: "Advertiser Vertical" },
      { key: "notes", label: "Additional Notes" }
    ]}
      data={[
      { pageType: "accountCenter",          vertical: "All Verticals",                              notes: "Any pages within the account center after the user has logged in" },
      { pageType: "accountSignup",          vertical: "All Verticals",                              notes: "" },
      { pageType: "applicationStart",       vertical: "Finance Only",                               notes: "" },
      { pageType: "branchLocator",          vertical: "Finance Only",                               notes: "" },
      { pageType: "cart",                   vertical: "Retail, Network Services, and Travel Only",  notes: "Pass all items in the cart, if possible." },
      { pageType: "category",               vertical: "Retail, Network Services, and Finance Only", notes: "" },
      { pageType: "conversionConfirmation", vertical: "All Verticals",                              notes: "" },
      { pageType: "department",             vertical: "Retail, Network Services, and Finance Only", notes: "" },
      { pageType: "homepage",               vertical: "All Verticals",                              notes: "" },
      { pageType: "information",            vertical: "Travel Only",                                notes: "" },
      { pageType: "productDetail",          vertical: "Retail, Network Services, and Finance Only", notes: "" },
      { pageType: "propertyDetail",         vertical: "Travel Only",                                notes: "" },
      { pageType: "propertyResults",        vertical: "Travel Only",                                notes: "" },
      { pageType: "searchResults",          vertical: "All Verticals",                              notes: "" },
      { pageType: "storeLocator",           vertical: "Retail and Network Services Only",           notes: "" },
      { pageType: "subCategory",            vertical: "Retail, Network Services, and Finance Only", notes: "" }
    ]}
    />
  </div>

  8. Map the remaining attributes listed in the template to your own variables.
     1. To receive Cross Channel Journey reporting from CJ, be sure to map all attributes listed in the Site Page Tag Parameters table below. Detailed descriptions of attributes for Cross Channel Tracking are listed in the Referring Channel section of this page.

     2. Detailed descriptions of attributes for Advanced Tracking are listed in the Item Level Details section of this page.

     3. Detailed descriptions of the optional attributes in the Additional Parameters section of the template are available on [this page](https://developers.cj.com/docs/advertiser-site-tracking/vertical-parameters).

  <div style={{ border:'1px solid #E2E8F0', borderRadius:'10px', overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.07)', marginBottom:'40px' }}>
    {/* Toolbar */}

    <div style={{ display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 18px', background:'#F8FAFB', borderBottom:'1px solid #E2E8F0' }}>
      <span style={{ fontSize:'13px', fontWeight:'600', color:'#3D3D3D' }}>Site Page Tag Parameters</span>
      <span style={{ fontSize:'12px', color:'#6B7280' }}>6 parameters</span>
    </div>

    {/* Header bar */}

    <div style={{ background:'#025450', display:'grid', gridTemplateColumns:'1fr 1fr 2fr', padding:'12px 18px', gap:'16px' }}>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Parameter</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Type</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Description</span>
    </div>

    {/* AdvancedTable unchanged */}

    <AdvancedTable
      columns={[
      { key: "parameter", label: "Parameter" },
      { key: "type",      label: "Type" },
      { key: "description", label: "Description" }
    ]}
      data={[
      {
        parameter: "Company ID",
        type: "ID",
        description: "This value is set to your CJ Enterprise ID, which is a static value provided by CJ."
      },
      {
        parameter: "Page Type",
        type: "See 'Page Type' table",
        description: "See 'Page Type' table for a list of accepted values."
      },
      {
        parameter: "User ID",
        type: "String",
        description: "Unique user ID you have assigned to the customer (i.e. membership ID, customer ID). This should not contain any Personally Identifiable Information."
      },
      {
        parameter: "Email Hash",
        type: "String",
        description: "SHA-256 hash of customer's email address. Remove leading/trailing spaces and convert the email address to lowercase before hashing."
      },
      {
        parameter: "Referring Channel",
        type: "String",
        description: "Marketing channel the user was referred by before arriving at your site. Only populate on the landing page where the user first arrives. Required for CJ's Cross Channel Journey insights. Expected values: Affiliate, Display, Social, Search, Email, Direct_Navigation."
      },
      {
        parameter: "Order Subtotal",
        type: "Decimal",
        description: "Subtotal of the shopping cart. Only populate when the user is on a shopping cart page. Do not include taxes or shipping costs."
      }
    ]}
    />
  </div>

  9. Click on the drop down for Advanced Settings to view additional options.
  10. Select Tag Sequencing > Fire a tag after \[your current tag name] fires > CJ Universal Tag Container tag
  11. Under Triggering, select a trigger that fires the tag on all pages **except** the confirmation page
  12. Choose the Add Exception option under Triggering
  13. Choose or create an exception that doesn't fire the page tag on the confirmation page
  14. Select Save

  <Image align="center" border={true} src="https://files.readme.io/6456926095f12c76ee0c78e34bd8765428b8c4b7f51b9c48b52e2fe0d5109edc-GTM-Tag2-step14.png" />

  ##
</SectionWhite>

<br />

# Tag #3 – Conversion Tag

<SectionWhite>
  This section contains steps for your CJ Conversion Tag that will report transactions that occur on your website to CJ. This section also contains the list of required and optional parameters you will send in your conversion tag.

  1. Within the Tags tab, click “New”
  2. Click Tag Configuration
  3. Select Discover more tag types in the Community Template Gallery
  4. Click on the search icon and search for CJ Affiliate - Universal Tag
  5. Click on the tag template and then select Choose Template
  6. Under Data Type enable the toggle for Order Data
  7. Enter your account-specific fields below. These values should be provided by your CJ team member.
     1. Company ID: Please contact your CJ team member to receive the Company ID value.
     2. Action Tracker Id: Please contact your CJ team member to receive the Action Tracker ID value.

  <Image align="center" border={true} src="https://files.readme.io/128574299c2eb88c546754e179042bd6e2d2f9dec3ae82c492d0100ef4e97c6b-GTM-Tag3-step7.png" />

  <div style={{ border:'1px solid #E2E8F0', borderRadius:'10px', overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.07)', marginBottom:'40px' }}>
    {/* Toolbar */}

    <div style={{ display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 18px', background:'#F8FAFB', borderBottom:'1px solid #E2E8F0' }}>
      <span style={{ fontSize:'13px', fontWeight:'600', color:'#3D3D3D' }}>Conversion Tag Parameters</span>
      <span style={{ fontSize:'12px', color:'#6B7280' }}>10 parameters</span>
    </div>

    {/* Header bar */}

    <div style={{ background:'#025450', display:'grid', gridTemplateColumns:'1fr 3fr 1fr 1fr', padding:'12px 18px', gap:'16px' }}>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Tag Property</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Description and Examples</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Expected Format</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Requisite</span>
    </div>

    {/* AdvancedTable unchanged */}

    <AdvancedTable
      columns={[
      { key: "tagProperty",     label: "Tag Property" },
      { key: "description",     label: "Description & Examples" },
      { key: "expectedFormat",  label: "Expected Format" },
      { key: "requisite",       label: "Requisite" }
    ]}
      data={[
      {
        tagProperty: "Action Tracker ID",
        description: "A static value provided by CJ. Each action has a unique actionTrackerId value. Example: `actionTrackerId: '123456'`",
        expectedFormat: "Numeric",
        requisite: "Mandatory"
      },
      {
        tagProperty: "Company ID",
        description: "This value is set to your CJ Enterprise ID, which is a static value provided by CJ.",
        expectedFormat: "Numeric",
        requisite: "Mandatory"
      },
      {
        tagProperty: "Order ID",
        description: "A unique identifier, such as an order identifier or invoice number, required for each action. Used to reconcile orders in your system with CJ to validate each sale or lead. Truncated after the 96th character. Only alphanumeric characters, dashes, and underscores are permitted. CJ prohibits personally identifiable information in this field, such as a full or partial email address.",
        expectedFormat: "Alphanumeric",
        requisite: "Mandatory"
      },
      {
        tagProperty: "Order Subtotal",
        description: "Do not include shipping or tax. CJ assumes the amount is in the currency specified in the currency parameter. If you specify a different currency, the system converts the amount to your functional currency using a current conversion rate.",
        expectedFormat: "Decimal",
        requisite: "Mandatory"
      },
      {
        tagProperty: "Whole Order Discount",
        description: "Discount associated with the order in the currency parameter.",
        expectedFormat: "Decimal",
        requisite: "Optional"
      },
      {
        tagProperty: "Currency",
        description: "Identifies the currency used to determine the order amount. This three-letter code is static and can be hard-coded into the cj.order object. If omitted, product prices display in your functional currency. A blank value will cause a transaction error. For supported currencies and codes, visit the Support Center.",
        expectedFormat: "ISO Currency Code",
        requisite: "Mandatory"
      },
      {
        tagProperty: "Coupon",
        description: "The coupon or voucher code used in the transaction.",
        expectedFormat: "String",
        requisite: "Recommended where applicable"
      },
      {
        tagProperty: "Page Type",
        description: "Must always be 'conversionConfirmation' on transaction and conversion confirmation pages.",
        expectedFormat: "Alphanumeric",
        requisite: "Mandatory"
      },
      {
        tagProperty: "User ID",
        description: "Unique user ID you have assigned to the customer (e.g., membership ID, customer ID). Must not contain any Personally Identifiable Information.",
        expectedFormat: "String",
        requisite: "Optional"
      },
      {
        tagProperty: "Email Hash",
        description: "SHA-256 hash of the customer's email address. Remove leading/trailing spaces and convert to lowercase before hashing.",
        expectedFormat: "String",
        requisite: "Optional"
      }
    ]}
    />
  </div>

  8. Map the remaining attributes listed in the template to your own variables.
     1. If your action requires item-level parameters, create a custom GTM variable that calls the product array level in your data layer.
     2. Under Advanced Tracking, check 'I would like to track item level data'. If your action does not require item-level parameters, please contact your Client Integration Engineer.
     3. Call the custom variable you created in the Product Array field
     4. In the subsequent fields-- Product Array, SKU/Product ID, Product Price, Product Quantity, Product Discount-- type in the key of the key:value pair for each field. Do not include the quotes around the string.
     5. Detailed descriptions of the optional attributes in the Additional Parameters section of the template are available on [this page](https://developers.cj.com/docs/advertiser-site-tracking/vertical-parameters)
     6. Save changes

  <Image align="center" border={true} src="https://files.readme.io/66207df756638dad14ca42de8287c17c001eb4bdb289c27622e76e69b335e83f-GTM-Tag3-step8.png" />

  <div style={{ border:'1px solid #E2E8F0', borderRadius:'10px', overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.07)', marginBottom:'40px' }}>
    {/* Toolbar */}

    <div style={{ display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 18px', background:'#F8FAFB', borderBottom:'1px solid #E2E8F0' }}>
      <span style={{ fontSize:'13px', fontWeight:'600', color:'#3D3D3D' }}>Item-Level Details</span>
      <span style={{ fontSize:'12px', color:'#6B7280' }}>4 parameters</span>
    </div>

    {/* Header bar */}

    <div style={{ background:'#025450', display:'grid', gridTemplateColumns:'1fr 3fr 1fr 1fr', padding:'12px 18px', gap:'16px' }}>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Tag Property</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Description and Examples</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Expected Format</span>
      <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Requisite</span>
    </div>

    {/* AdvancedTable unchanged */}

    <AdvancedTable
      columns={[
      { key: "tagProperty",    label: "Tag Property" },
      { key: "description",    label: "Description & Examples" },
      { key: "expectedFormat", label: "Expected Format" },
      { key: "requisite",      label: "Requisite" }
    ]}
      data={[
      {
        tagProperty: "SKU/Product ID",
        description: "Identifier for the item purchased. A maximum of 100 sets of item-based values is supported per order. The system supports an alphanumeric string with dashes or underscores only — spaces and other characters are not permitted. Item SKU values must be 100 characters or fewer.",
        expectedFormat: "Alphanumeric",
        requisite: "Mandatory"
      },
      {
        tagProperty: "Product Price",
        description: "Amount corresponding to each individual item in the transaction. Values must be numeric and may include a decimal point — no dollar signs or commas. A maximum of 100 sets of item-based values is supported per order. If the currency parameter is omitted or empty, products default to the program's functional currency. The system assumes unitPrice is in the currency specified in the currency parameter and converts if needed. Do not adjust the amount when quantity is greater than one (e.g., do not provide `unitPrice=6.00` for two items at 3.00 each).",
        expectedFormat: "Decimal",
        requisite: "Mandatory"
      },
      {
        tagProperty: "Product Quantity",
        description: "Quantity corresponding to each item in the transaction. Multiplied by unitPrice to determine the item total (e.g., quantity 2 at unitPrice 3.00 = 6.00 recorded). A maximum of 100 sets of item-based values is supported per order. Decimal amounts are not recognized — for example, `quantity=1.0` is read as `quantity=10`.",
        expectedFormat: "Integer",
        requisite: "Mandatory"
      },
      {
        tagProperty: "Product Discount",
        description: "Discount corresponding to each itemId in the transaction. The item-level discount is spread across all units to produce a new individual item amount, which is then multiplied by quantity to get the subtotal: `(unitPrice - (discount/quantity)) * quantity`. For example, if `unitPrice=10`, `quantity=2`, and `discount=5`, the new per-item amount is 7.50 and the subtotal is 15.00.",
        expectedFormat: "Decimal",
        requisite: "Mandatory where applicable"
      }
    ]}
    />
  </div>

  9. Click on the drop down for Advanced Settings to view additional options.

  10. Select Tag Sequencing > Fire a tag after \[your current tag name] fires > CJ Universal Tag Container tag

  11. Under Triggering, select the Trigger used on **the confirmation page** of your site for this action. We recommend firing the tag on DOM ready to ensure it triggers promptly and prevents any loss of traffic from the tag firing too late or the consumer leaving the page before it fires.

  <Image align="center" border={true} src="https://files.readme.io/ca427aad957760c6f516c896461c1f6ca6506c56e453194f7508037be2eeadde-GTM-Tag3-step11.png" />

  12. Select Save.

  Once you have successfully set up all three tags in GTM, please work with the CJ Client Integration Engineering team to place test orders and ensure the integration is working correctly.
</SectionWhite>

<br />
