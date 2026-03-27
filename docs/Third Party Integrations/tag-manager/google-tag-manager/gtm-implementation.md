---
title: Implementation
deprecated: false
hidden: true
metadata:
  title: Google Tag Manager Integration Implementation | CJ Developer Portal
  description: >-
    A step-by-step implementation guide for setting up CJ Affiliate's three GTM
    tags — a Custom HTML tag, a Site Page Tag for tracking page visits, and a
    Conversion Tag that fires on the order confirmation page to report completed
    transactions.
  keywords:
    - GTM implementation
    - CJ Affiliate setup
    - Custom HTML tag
    - Site Page Tag
    - Conversion Tag
    - order confirmation tracking
    - Customer Journey Tool
    - Google Tag Manager configuration
    - affiliate conversion tracking
    - GTM tag firing rules
  robots: index
---
# Pre-requisites

<PreflightNote
  items={[
    "Please ensure you have avaialble all CJ specific IDs required to proceed with implementation. Specifically, you will need the Company ID, Tag ID, and Action Tracker ID.",
    "Code examples are provided for reference only and may not be compatible with all shopping carts or platforms. CJ does not guarantee their accuracy for your specific setup."
  ]}
/>

# Tag #1 - Custom HTML

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Within the Tags tab, click <strong>New</strong>.</> },
    { n: "2", body: <>Under <strong>Tag Configuration</strong>, click the pencil icon and
      select <strong>Custom HTML Tag</strong>.</> },
    { n: "3", body: <>Paste the script tag below into the HTML field. If <strong>(tagId)</strong> is showing in the script, please ensure to replace with your account's Tag ID.</> },
    { n: "4", body: <>Do not add any triggers to this Custom HTML container. Click <strong>Save</strong></> },
  ]}
/>

<DynamicCodeBlock
  label="JavaScript"
  language="javascript"
  snippet={`<script type="text/javascript">
(function(a,b,c,d){
a='https://www.mczbf.com/tags/{{tagId}}/tag.js';
b=document;c='script';d=b.createElement(c);d.src=a;
d.type='text/java'+c;d.async=true;
d.id='cjapitag';
a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
})();
</script>`}
  params={[
    { key: "tagId", fallback: "(tagId)" },
  ]}
/>

# Tag #2 - Site Page Tag

This tag fires on all pages of your site <strong>except</strong> the order
confirmation page. It sends page visit data to CJ's Customer Journey Tool.

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Within the <strong>Tags</strong> tab, click <strong>New</strong>.</> },
    { n: "2", body: <>Click Tag Configuration.</> },
    { n: "3", body: <>Select <strong>Discover more tag types in the Community Template Gallery</strong>.</> },
    { n: "4", body: <>Click the search icon and search for <strong>CJ Affiliate - Universal Tag</strong>.</> },
  ]}
/>

<Image align="center" border={true} width="100% " src="https://files.readme.io/6d9826a89e9faa76a9f3192db622eacb0844301b1d9da23d2f46d040cbaae8f4-GTM-Tag2-step4.png" className="border" />

<StepList
  color="#293990"
  steps={[
    { n: "5", body: <>Click on the tag template and select <strong>Add to workspace</strong>.</> },
    { n: "6", body: <>Under <strong>Data Type</strong>, enable the toggle for <strong>Page Data</strong>.</> },
    { n: "7", body: <>Map the Site Page Tag parameters to your own data layer variables. Please reference the below table for additional details.</> },
  ]}
/>

<ExpandableParamTable
  params={[
          {
            name: "Page Type",
            description: "Identifies the type of page where the tag is firing. Must match one of the accepted values in the pageType table below.",
            required: "Recommended",
            expandable: true,
            details: { type: "String",
                       allowedValues: [
                { value: "homepage" },
                { value: "searchResults" },
                { value: "productDetail" },
                { value: "searchResults" },
              ],
                       note: "Mismatched values will skew funnel attribution reporting in CJ." },
          },
          {
            name: "Company ID",
            description: "Your CJ Enterprise ID. A static value provided by CJ.",
            required: "Required",
            expandable: false,
          },
          {
            name: "Order Subtotal",
            description: "Subtotal of the shopping cart. Populate only on cart page types. Do not include taxes or shipping costs.",
            required: "Optional",
            expandable: true,
            details: { type: "Decimal", note: "Only send this value when pageType is cart. Exclude taxes, shipping, and discounts." },
          },
          {
            name: "Referring Channel",
            description: "The marketing channel the user was referred by before arriving at your site. Populate only on the first landing page. Required for CJ Cross Channel Journey insights.",
            required: "Recommended",
            expandable: true,
            details: {
              type: "String",
              allowedValues: [
                { value: "Affiliate" },
                { value: "Display" },
                { value: "Social" },
                { value: "Search" },
                { value: "Email" },
                { value: "Direct_Navigation" },
              ],
              note: "Only populate on the first landing page of the session. Do not populate on subsequent page views.",
            },
          },
        ]}
/>

<FilterableParamTable
  description="All values are supported across verticals. The list below reflects the most common usage per vertical."
  columns={[
    { key: "value", label: "Page Type", isCode: true },
    { key: "verticals", label: "Advertiser Vertical" },
    { key: "notes", label: "Notes" },
  ]}
  filters={[
    {
      key: "verticals",
      label: "Vertical",
      options: ["Retail", "Finance", "Travel", "Network Services"],
    },
  ]}
  searchKeys={["value", "notes"]}
  rows={[
    { value: "homepage", verticals: "Retail, Network Services, Finance, Travel", notes: "The main landing page and homepage of your site." },
    { value: "department", verticals: "Retail, Network Services, Finance", notes: "Department-level pages sitting above category pages in the site hierarchy." },
    { value: "category", verticals: "Retail, Network Services, Finance", notes: "Category listing pages showing a group of products or services." },
    { value: "subCategory", verticals: "Retail, Network Services, Finance", notes: "" },
    { value: "productDetail", verticals: "Retail, Network Services, Finance", notes: "Individual product detail pages." },
    { value: "cart", verticals: "Retail, Network Services, Finance, Travel", notes: "Pass all items in the cart, if possible. Follow the format outlined in the Site Tag code example" },
    { value: "searchResults", verticals: "Retail, Network Services, Finance, Travel", notes: "Search results pages." },
    { value: "storeLocator", verticals: "Retail, Network Services", notes: "" },
    { value: "accountSignup", verticals: "Retail, Network Services, Finance, Travel", notes: "Account registration and signup pages." },
    { value: "accountCenter", verticals: "Retail, Network Services, Finance, Travel", notes: "Any pages within the account center after the user has logged in" },
    { value: "conversionConfirmation", verticals: "Retail, Network Services, Finance, Travel", notes: "The conversion confirmation page." },
    { value: "information", verticals: "Travel", notes: "" },
    { value: "propertyResults", verticals: "Travel", notes: "" },
    { value: "propertyDetail", verticals: "Travel", notes: "" },
    { value: "applicationStart", verticals: "Finance", notes: "The beginning of an application flow." },
    { value: "branchLocator", verticals: "Finance", notes: "Pages that help users find a physical branch location." },
  ]}
/>

<StepList
  color="#293990"
  steps={[
    { n: "8", body: <>Click on the <strong>Additional Tag Settings</strong> drop down.</> },
    { n: "9", body: <>Select <strong>Cross Journey Tracking</strong> and return a referringChannel parameter. The expected values for referringChannel are listed in the table above. <strong>Required for Cross Journey Tracking</strong>.</> },
    { n: "10", body: <>Click on the drop down for Advanced Settings to view additional options.</> },
    { n: "11", body: <>Click on the drop down for Tag Sequencing. Select the option "Fire a tag after [your current tag name] fires". Select the CJ Universal Tag Container tag (custom HTML) that contains the script.</> },
    { n: "12", body: <>Under Triggering, select a trigger that fires the tag on all pages <strong>except</strong> the confirmation page.</> },
    { n: "13", body: <>Click <strong>Add Exception</strong>.</> },
    { n: "14", body: <>Select the same trigger that will be used for the <strong>Conversion Tag</strong>. We do not want the Site Page tag to fire on the same event the Conversion Tag fires on.</> },
    { n: "15", body: <>Click <strong>Save</strong>.</> },
  ]}
/>

# Tag #3 - Conversion Tag

This tag fires <strong>only on the order confirmation page</strong> and
reports completed transactions to CJ. It uses the same CJ Universal Tag
Template as Site Page Tag, but with <strong>Order Data</strong> enabled instead
of Page Data.

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>Within the <strong>Tags</strong> tab, click <strong>New</strong>.</> },
    { n: "2", body: <>Click <strong>Tag Configuration</strong>.</> },
    { n: "3", body: <>Select <strong>CJ Affiliate - Universal Tag</strong> in the Custom section.</> },
    { n: "4", body: <>Under <strong>Data Type</strong>, enable the toggle for <strong>Order Data</strong>.</> },
    { n: "5", body: <>Enter your account-specific fields and order parameters. Contact your CJ team member if you do not have these values.</> },
  ]}
/>

<ExpandableParamTable
  params={[
    {
      name: "Company ID",
      description: "Set to your CJ Enterprise ID. This is a static value provided by CJ.",
      required: "Required",
      expandable: false,
    },    
    {
      name: "Action Tracker ID",
      description: "A static value provided by CJ. Each action will have a unique actionTrackerId value.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Currency",
      description: "Identifies the currency used for the order amount. If no value is provided, product prices default to your functional currency. If the field is defined but contains no value, a transaction error will occur.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "ISO Currency Code",
        examples: [
          { value: "USD" },
          { value: "EUR" },
          { value: "GBP" },
        ],
        note: "You can enter a static currency code or use a dynamic variable that captures the correct value from your site. For a full list of supported currencies visit the CJ Support Center.",
      },
    },
   {
      name: "Order Subtotal",
      description: "Subtotal of the shopping cart. This should only be populated when the user is on a shopping cart page. It should not include taxes or shipping costs.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [
          { value: 100 },
          { value: 1409.00 },
        ],
        note: "Recommended to return the subtotal pre-tax and shipping.",
      },
   },
   {
      name: "Coupon",
      description: "The coupon or voucher code used in the transaction.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "String",
        examples: [
          { value: "SAVE20" },
          { value: "WELCOME10" },
        ],
        note: "Pass an empty string if no coupon was applied. Omitting this field entirely may cause attribution issues for coupon-based publishers.",
      },
    },
    {
      name: "Order ID",
      description: "A unique identifier such as an order number or invoice number. Used to reconcile orders in your system with CJ to validate each sale or lead. Transactions will be deduped based on the Order ID and Action Tracker ID values.",
      required: "Required",
      expandable: true,
      details: {
        type: "Alphanumeric",
        examples: [
          { value: "Order-145683" },
          { value: "INV-2024-001" },
        ],
        note: "Value will be truncated after the 96th character. Only alphanumeric characters, dashes, and underscores are allowed. CJ prohibits personally identifiable information such as full or partial email addresses in this field.",
      },
    },
    {
      name: "Whole Order Discount",
      description: "Whole order discount associated with the transaction, in the currency specified in the currency parameter.",
      required: "Recommended",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [
          { value: 50 },
          { value: 20.49 },
        ],
        note: "",
      },
    },
  ]}
/>

<StepList
  color="#047857"
  steps={[
    { n: "6", body: <><strong>If your action requires item-level parameters,</strong> complete
       the following sub-steps.</> },
    { n: "6a", body: <>Click on the drop down for Advanced Settings.</> },
    { n: "6b", body: <>Under <strong>Advanced Tracking</strong>, select
       "<strong>I would like to track item level data</strong>".</> },
    { n: "6c", body: <>Set the <strong>Product Array</strong> field to the custom GTM
        variable that houses your Product Data Layer. If one does not exist, please create and define the GTM variable. </> },
    { n: "6d", body: <>In the fields — <strong>SKU/Product ID</strong>,{" "}
        <strong>Product Price</strong>, <strong>Product Quantity</strong>,{" "}
        <strong>Product Discount</strong> — type the key of the key:value
        pair for each field. Do not include quote marks around the string.</> },
  ]}
/>

<h3 style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", margin: "0 0 8px" }}>Item-Level Parameters</h3>

<ExpandableParamTable
  params={[
          {
            name: "SKU / Product ID",
            description: "Identifier for the item purchased. Maximum 100 characters. Alphanumeric characters, dashes, and underscores only — spaces and other characters are not permitted. Maximum of 100 line items per order.",
            required: "Required",
            expandable: true,
            details: {
              type: "Alphanumeric",
              format: "Max 100 chars — alphanumeric, dashes, underscores only",
              note: "A maximum of 100 sets of item-based values is supported per order.",
            },
          },
          {
            name: "Product Price",
            description: "Price per individual item. Numeric only — no dollar signs or commas. Do not multiply by quantity (e.g. for two items at $3.00 each, send 3.00 not 6.00). Max 100 line items per order.",
            required: "Required",
            expandable: true,
            details: { type: "Decimal", note: "The system multiplies unitPrice by quantity to calculate the line total. Do not pre-multiply." },
          },
          {
            name: "Product Quantity",
            description: "Quantity of each item in the order. Multiplied by Product Price to determine the line total. Must be a whole number — decimal amounts are not recognised (e.g. 1.0 is read as 10).",
            required: "Required",
            expandable: true,
            details: { type: "Integer", note: "Must be a whole number. Decimal values will be misread by the system." },
          },
          {
            name: "Product Discount",
            description: "Discount for the line item. Spread across all units: (unitPrice − (discount ÷ quantity)) × quantity. Example: unitPrice=10, quantity=2, discount=5 → per-item amount = 7.50, subtotal = 15.00.",
            required: "Recommended",
            expandable: true,
            details: { type: "Decimal", note: "The discount applies to the total line, not per unit." },
          },
        ]}
/>

<StepList
  color="#047857"
  steps={[
    { n: "7", body: <>Click on the drop down for Advanced Settings to view additional options.</> },
    { n: "8", body: <>Click on the drop down for Tag Sequencing. Select the option "Fire a tag after [your current tag name] fires". Select the CJ Universal Tag Container tag (custom HTML) that contains the script.</> },
    { n: "9", body: <>Under Triggering, select the trigger that fires on the confirmation page of your site.</> },
    { n: "10", body: <>Fire this tag on <strong>DOM Ready</strong> to ensure it triggers promptly and prevents tracking loss if a customer leaves the confirmation page before the tag fires.</> },
    { n: "11", body: <>Select <strong>Save</strong>.</> },
  ]}
/>

<Image align="center" src="https://files.readme.io/d7679eef8c9394d639951f40cb985ad7756c1e4b224b82bdc2885f3c0e45cb36-GTM-Tag3-step11.png" />

<div
  style={{
    background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)",
    borderLeft: "3px solid #047857", borderRadius: "6px",
    padding: "14px 16px", margin: "8px 0 36px",
    display: "flex", gap: "12px", alignItems: "flex-start",
  }}
>
  <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>🎉</span>

  <div>
    <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
      All Three Tags Configured
    </div>

    <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
      Work with your <strong>CJ Client Integration Engineering team</strong>{" "}
      to place test orders and confirm the integration is working correctly
      end-to-end before activating live affiliate traffic.
    </p>
  </div>
</div>