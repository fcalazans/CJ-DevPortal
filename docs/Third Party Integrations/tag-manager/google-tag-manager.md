---
title: Google Tag Manager
deprecated: false
hidden: true
icon: fab fa-google
metadata:
  robots: index
---
<div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginBottom: "32px" }}>
  {[{ label: "GTM Container Access", color: "#0369a1" },{ label: "3 Tags Required",      color: "#047857" },{ label: "CJ Credentials",       color: "#92400e" },].map(({ label, color }) => (<span key={label} style={{fontFamily: "'IBM Plex Mono', monospace",fontSize: "11px", fontWeight: 500,color, background: `${color}18`, border: `1px solid ${color}30`,padding: "3px 10px", borderRadius: "4px", letterSpacing: "0.03em",}}>{label}
                                                                        </span>))}
</div>

# Overview

CJ Affiliate's integration through Google Tag Manager requires three tags
hosted within your GTM container. The first is a hardcoded Custom HTML tag
that calls CJ's tracking server. The second two use CJ's GTM tag template
to map your data layer variables to CJ's tracking parameters — one for all
site pages, and one for the order confirmation page.

Three GTM tags work together to give CJ complete visibility from the first
page visit through to order confirmation.

# Setup at a Glance

<IntegrationSteps title="Google Tag Manager — 3 Tags">
  <Step title="Custom HTML" description="Create a Custom HTML tag with CJ's hardcoded tracking script and your account's Tag ID." badge="Step 1" badgeColor="#6b7280" href="#tag-1" />

  <Step title="Site Page Tag" description="Install CJ's Community Template tag for all site pages and map your data layer variables." badge="Step 2" badgeColor="#6b7280" href="#tag-2" />

  <Step title="Conversion Tag" description="Install CJ's Community Template tag for the confirmation page and map your order data variables." badge="Step 3" badgeColor="#6b7280" href="#tag-3" />

  <Step title="Test & Validate" description="Place test orders with your CJ Client Integration Engineer to confirm all three tags fire correctly." badge="Complete" badgeColor="#047857" />
</IntegrationSteps>

# Video Walkthrough

For a more detailed walkthrough, please watch the following video

<Embed typeOfEmbed="youtube" url="https://www.youtube.com/watch?v=n8DlG1c7YVs" html="%3Ciframe%20class%3D%22embedly-embed%22%20src%3D%22%2F%2Fcdn.embedly.com%2Fwidgets%2Fmedia.html%3Fsrc%3Dhttps%253A%252F%252Fwww.youtube.com%252Fembed%252Fn8DlG1c7YVs%253Ffeature%253Doembed%26display_name%3DYouTube%26url%3Dhttps%253A%252F%252Fwww.youtube.com%252Fwatch%253Fv%253Dn8DlG1c7YVs%26image%3Dhttps%253A%252F%252Fi.ytimg.com%252Fvi%252Fn8DlG1c7YVs%252Fhqdefault.jpg%26type%3Dtext%252Fhtml%26schema%3Dyoutube%22%20width%3D%22854%22%20height%3D%22480%22%20scrolling%3D%22no%22%20title%3D%22YouTube%20embed%22%20frameborder%3D%220%22%20allow%3D%22autoplay%3B%20fullscreen%3B%20encrypted-media%3B%20picture-in-picture%3B%22%20allowfullscreen%3D%22true%22%3E%3C%2Fiframe%3E" href="https://www.youtube.com/watch?v=n8DlG1c7YVs" providerUrl="https://www.youtube.com/" providerName="YouTube" />

# Tag #1 - Custom HTML

This tag contains the hardcoded script that makes the network call to CJ's tracking server. It must be present on every page of your site.

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Within the Tags tab, click New.</> },
    { n: "2", body: <>Under <strong>Tag Configuration</strong>, click the pencil icon and
      select <strong>Custom HTML Tag</strong>.</> },
    { n: "3", body: <>Paste the script tag below into the HTML field.</> },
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
    { key: "tagId", fallback: "{tagId}" },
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
    { n: "5", body: <>Click on the tag template and select <strong>Add to workspace</strong>.</> },
    { n: "6", body: <>Under <strong>Data Type</strong>, enable the toggle for <strong>Page Data</strong>.</> },
    { n: "7", body: <>Map the <strong>Page Type</strong> field to a variable that identifies
      the current page. Apply all accepted values below that are relevant to your site.</> },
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

<div style={{ background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)", borderLeft: "3px solid #047857", borderRadius: "6px", padding: "12px 14px", marginBottom: "8px" }}>
  <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
    🗺️ To receive <strong>Cross Channel Journey</strong> reporting, map
    all attributes in the Site Page Tag Parameters table — including{" "}
    <strong>Referring Channel</strong>.
  </p>
</div>

<StepList
  color="#293990"
  steps={[
    { n: "8", body: <>Map the remaining template attributes to your own data layer variables.</> },
  ]}
/>

<ExpandableParamTable
  params={[
          {
            name: "Company ID",
            description: "Your CJ Enterprise ID. A static value provided by CJ.",
            required: "Required",
            expandable: false,
          },
          {
            name: "Page Type",
            description: "Identifies the type of page where the tag is firing. Must match one of the accepted values in the pageType table above.",
            required: "Recommended",
            expandable: true,
            details: { type: "String", note: "Mismatched values will skew funnel attribution reporting in CJ." },
          },
          {
            name: "User ID",
            description: "A unique identifier you assign to the customer, such as a membership ID or customer ID. Must not contain any Personally Identifiable Information (PII).",
            required: "Optional",
            expandable: false,
          },
          {
            name: "Email Hash",
            description: "A SHA-256 hash of the customer's email address. Remove leading and trailing spaces and convert the email to lowercase before hashing.",
            required: "Optional",
            expandable: true,
            details: { type: "String", format: "SHA-256 hash", note: "Always lowercase and trim the raw email before hashing. Never send the unhashed email address." },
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
          {
            name: "Order Subtotal",
            description: "Subtotal of the shopping cart. Populate only on cart page types. Do not include taxes or shipping costs.",
            required: "Optional",
            expandable: true,
            details: { type: "Decimal", note: "Only send this value when pageType is cart. Exclude taxes, shipping, and discounts." },
          },
        ]}
/>

<StepList
  color="#025450"
  steps={[
    { n: "9", body: <>Click the <strong>Advanced Settings</strong> dropdown to view additional options.</> },
    { n: "10", body: <>Select <strong>Tag Sequencing</strong> and set <em>Fire a tag after [your current tag name] fires</em> to <strong>CJ Universal Tag Container</strong>.</> },
    { n: "11", body: <>Under <strong>Triggering</strong>, select a trigger that fires the tag on all pages <strong>except</strong> the confirmation page.</> },
    { n: "12", body: <>Choose the <strong>Add Exception</strong> option under Triggering.</> },
    { n: "13", body: <>Choose or create a trigger exception that prevents this tag from firing on the confirmation page.</> },
    { n: "14", body: <>Select <strong>Save</strong>.</> },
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
      name: "actionTrackerId",
      description: "A static value provided by CJ. Each action will have a unique actionTrackerId value.",
      required: "Mandatory",
      expandable: true,
      details: {
        type: "Numeric",
        examples: [{ value: "actionTrackerId: '123456'" }],
        note: "This value is provided by your CJ Client Integration team and is unique per action.",
      },
    },
    {
      name: "companyId",
      description: "Set to your CJ Enterprise ID. This is a static value provided by CJ.",
      required: "Mandatory",
      expandable: false,
      details: {
        type: "Numeric",
      },
    },
    {
      name: "orderId",
      description: "A unique identifier such as an order number or invoice number. Used to reconcile orders in your system with CJ to validate each sale or lead.",
      required: "Mandatory",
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
      name: "amount",
      description: "The order subtotal. Should not include shipping or tax. If you specify a currency other than your functional currency, the system converts the amount using a current conversion rate.",
      required: "Mandatory",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [
          { value: "49.99" },
          { value: "199.00" },
        ],
        note: "CJ assumes the amount value is in the currency specified in the currency parameter.",
      },
    },
    {
      name: "discount",
      description: "Whole order discount associated with the transaction, in the currency specified in the currency parameter.",
      required: "Mandatory",
      expandable: true,
      details: {
        type: "Decimal",
        examples: [
          { value: "0.00" },
          { value: "10.00" },
        ],
        note: "Pass 0.00 if no discount was applied. Do not leave this field empty.",
      },
    },
    {
      name: "currency",
      description: "Identifies the currency used for the order amount. If no value is provided, product prices default to your functional currency. If the field is defined but contains no value, a transaction error will occur.",
      required: "Mandatory",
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
      name: "coupon",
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
      name: "pageType",
      description: "Identifies the type of page the tag is firing on. Must always be set to conversionConfirmation on transaction and order confirmation pages.",
      required: "Mandatory",
      expandable: true,
      details: {
        type: "Alphanumeric",
        allowedValues: [
          { label: "Confirmation pages", value: "conversionConfirmation" },
        ],
        note: "This value must be hardcoded as conversionConfirmation on your order confirmation page. Do not use a dynamic variable for this field.",
      },
    },
  ]}
/>

<StepList
  color="#047857"
  steps={[
    { n: "6", body: <><strong>If your action requires item-level parameters,</strong> complete
      the following sub-steps.</> },
    { n: "6a", body: <>Create a custom GTM variable that references the product array in
        your data layer.</> },
    { n: "6b", body: <>Under <strong>Advanced Tracking</strong>, check{" "}
        <strong>I would like to track item level data</strong>.</> },
    { n: "6c", body: <>Set the <strong>Product Array</strong> field to the custom GTM
        variable you created.</> },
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
    { n: "7", body: <>Click the <strong>Advanced Settings</strong> dropdown to view additional options.</> },
    { n: "8", body: <>Select <strong>Tag Sequencing</strong> and set <em>Fire a tag after [your current tag name] fires</em> to <strong>CJ Universal Tag Container</strong>.</> },
    { n: "9", body: <>Under <strong>Triggering</strong>, select the trigger that fires on the confirmation page of your site.</> },
    { n: "10", body: <>Fire this tag on <strong>DOM Ready</strong> to ensure it triggers promptly and prevents tracking loss if a customer leaves the confirmation page before the tag fires.</> },
    { n: "11", body: <>Select <strong>Save</strong>.</> },
  ]}
/>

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

<br />

<div
  style={{
    background: "linear-gradient(135deg, rgba(4,120,87,0.06) 0%, rgba(3,105,161,0.04) 100%)",
    border: "1px solid rgba(4,120,87,0.2)",
    borderRadius: "10px", padding: "20px 24px",
    display: "flex", gap: "16px", alignItems: "flex-start",
  }}
>
  <span style={{ fontSize: "22px" }}>🔧</span>

  <div>
    <div style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", marginBottom: "6px" }}>
      Need Help?
    </div>

    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.65, margin: 0 }}>
      Contact your{" "}
      <strong style={{ color: "#047857" }}>CJ Client Integration Engineer</strong>{" "}
      for assistance with your Tag ID, Action Tracker ID, or any
      configuration questions. You can also{" "}

      <a href="/docs/submitting-a-support-request" style={{ color: "#0369a1", textDecoration: "none" }}>
        submit a support request
      </a>

      {" "}

      via the developer portal.
    </p>
  </div>
</div>
