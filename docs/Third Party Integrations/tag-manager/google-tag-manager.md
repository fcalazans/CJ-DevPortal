---
title: Google Tag Manager
deprecated: false
hidden: true
icon: fab fa-google
metadata:
  robots: index
---
# Overview

<div style={{ fontFamily: "'IBM Plex Sans', sans-serif", maxWidth: "820px" }}>
  {/* ── Lead paragraph ───────────────────────────────────────────────────── */}

  <p style={{ fontSize: "14px", color: "#374151", lineHeight: 1.75, margin: "0 0 20px" }}>
    CJ Affiliate's integration through Google Tag Manager requires three tags
    hosted within your GTM container. The first is a hardcoded Custom HTML tag
    that calls CJ's tracking server. The second two use CJ's GTM tag template
    to map your data layer variables to CJ's tracking parameters — one for all
    site pages, and one for the order confirmation page.
  </p>

  {/* ── Metadata pills ───────────────────────────────────────────────────── */}

  <div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginBottom: "32px" }}>
    {[
                                              { label: "GTM Container Access", color: "#0369a1" },
                                              { label: "3 Tags Required",      color: "#047857" },
                                              { label: "CJ Credentials",       color: "#92400e" },
                                            ].map(({ label, color }) => (
                                              <span key={label} style={{
                                                fontFamily: "'IBM Plex Mono', monospace",
                                                fontSize: "11px", fontWeight: 500,
                                                color, background: `${color}18`, border: `1px solid ${color}30`,
                                                padding: "3px 10px", borderRadius: "4px", letterSpacing: "0.03em",
                                              }}>
                                                {label}
                                              </span>
                                            ))}
  </div>

  {/* ── What you are building ────────────────────────────────────────────── */}

  <h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "0 0 10px", letterSpacing: "-0.01em" }}>
    What You're Building
  </h2>

  <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 16px" }}>
    Three GTM tags work together to give CJ complete visibility from the first
    page visit through to order confirmation.
  </p>

  {/* 📷 Visual Aid: Embed the GTM setup video walkthrough here */}
</div>

For a more detailed walkthrough, please watch the following video:

<Embed typeOfEmbed="youtube" url="https://www.youtube.com/watch?v=n8DlG1c7YVs" html="%3Ciframe%20class%3D%22embedly-embed%22%20src%3D%22%2F%2Fcdn.embedly.com%2Fwidgets%2Fmedia.html%3Fsrc%3Dhttps%253A%252F%252Fwww.youtube.com%252Fembed%252Fn8DlG1c7YVs%253Ffeature%253Doembed%26display_name%3DYouTube%26url%3Dhttps%253A%252F%252Fwww.youtube.com%252Fwatch%253Fv%253Dn8DlG1c7YVs%26image%3Dhttps%253A%252F%252Fi.ytimg.com%252Fvi%252Fn8DlG1c7YVs%252Fhqdefault.jpg%26type%3Dtext%252Fhtml%26schema%3Dyoutube%22%20width%3D%22854%22%20height%3D%22480%22%20scrolling%3D%22no%22%20title%3D%22YouTube%20embed%22%20frameborder%3D%220%22%20allow%3D%22autoplay%3B%20fullscreen%3B%20encrypted-media%3B%20picture-in-picture%3B%22%20allowfullscreen%3D%22true%22%3E%3C%2Fiframe%3E" href="https://www.youtube.com/watch?v=n8DlG1c7YVs" providerUrl="https://www.youtube.com/" providerName="YouTube" />

<br />

<FeatureGrid>
  <TrackingMethod icon="📡" title="Tag #1 — Custom HTML" description="A hardcoded script tag that loads CJ's tracking server. Configured once with your unique Tag ID — fires on all pages." />

  <TrackingMethod icon="📄" title="Tag #2 — Site Page Tag" description="Uses CJ's Community Template to send page visit data to CJ. Fires on all pages except the order confirmation page." />

  <TrackingMethod icon="🛒" title="Tag #3 — Conversion Tag" description="Uses CJ's Community Template to report completed transactions. Fires exclusively on your order confirmation page." />
</FeatureGrid>

{/* ── Setup at a glance ────────────────────────────────────────────────── */}

<h2 style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "8px 0 14px", letterSpacing: "-0.01em" }}>
  Setup at a Glance
</h2>

<IntegrationSteps title="Google Tag Manager — 3 Tags">
  <Step title="Tag #1 — Custom HTML" description="Create a Custom HTML tag with CJ's hardcoded tracking script and your account Tag ID." badge="Step 1" badgeColor="#6b7280" href="#tag-1" />

  <Step title="Tag #2 — Site Page Tag" description="Install CJ's Community Template tag for all site pages and map your data layer variables." badge="Step 2" badgeColor="#6b7280" href="#tag-2" />

  <Step title="Tag #3 — Conversion Tag" description="Install CJ's Community Template tag for the confirmation page and map your order data variables." badge="Step 3" badgeColor="#6b7280" href="#tag-3" />

  <Step title="Test & Validate" description="Place test orders with your CJ Client Integration Engineer to confirm all three tags fire correctly." badge="Complete" badgeColor="#047857" />
</IntegrationSteps>

# Tag #1 - Custom HTML

<p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 20px" }}>
  This tag contains the hardcoded script that makes the network call to CJ's
  tracking server. It must be present on every page of your site.
</p>

{/* Step 1 */}

<div style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
  <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
    <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(4,120,87,0.08)", border: "1px solid rgba(52,211,153,0.25)", display: "flex", alignItems: "center", justifyContent: "center" }}>
      <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#047857" }}>1</span>
    </div>

    <div style={{ width: "1px", flex: 1, background: "rgba(4,120,87,0.08)", marginTop: "6px" }} />
  </div>

  <div style={{ flex: 1, paddingTop: "5px" }}>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>
      Within the <strong>Tags</strong> tab of your GTM container, click{" "}
      <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>New</code>.
    </p>
  </div>
</div>

{/* Step 2 */}

<div style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
  <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
    <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(4,120,87,0.08)", border: "1px solid rgba(52,211,153,0.25)", display: "flex", alignItems: "center", justifyContent: "center" }}>
      <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#047857" }}>2</span>
    </div>

    <div style={{ width: "1px", flex: 1, background: "rgba(4,120,87,0.08)", marginTop: "6px" }} />
  </div>

  <div style={{ flex: 1, paddingTop: "5px" }}>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>
      Under <strong>Tag Configuration</strong>, click the pencil icon and
      select <strong>Custom HTML Tag</strong>.
    </p>
  </div>
</div>

{/* Step 3 — code block */}

<div style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
  <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
    <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(4,120,87,0.08)", border: "1px solid rgba(52,211,153,0.25)", display: "flex", alignItems: "center", justifyContent: "center" }}>
      <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#047857" }}>3</span>
    </div>
  </div>

  <div style={{ flex: 1, paddingTop: "5px" }}>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
      Paste the script tag below into the HTML field. Replace{" "}
      <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>\<tagId></code>{" "}
      with the <strong>Tag ID</strong> specific to your account.
    </p>

    {/* 📷 Visual Aid: Screenshot of the GTM Custom HTML tag editor with this script pasted in */}

    <div style={{ borderRadius: "6px", overflow: "hidden", border: "1px solid #e2e8f0", marginBottom: "12px" }}>
      <div style={{ padding: "8px 14px", background: "#f1f5f9", borderBottom: "1px solid #e2e8f0", fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#6b7280" }}>
        JavaScript
      </div>

      <pre style={{ margin: 0, padding: "14px 16px", background: "#f8fafc", overflowX: "auto", fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", lineHeight: 1.7, color: "#0f172a", whiteSpace: "pre" }}>
        {`<script type='text/javascript'>
                                                                  (function(a,b,c,d){
                                                                    a='https://www.mczbf.com/tags/<tagId>/tag.js';
                                                                    b=document;c='script';d=b.createElement(c);d.src=a;
                                                                    d.type='text/java'+c;d.async=true;
                                                                    d.id='cjapitag';
                                                                    a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
                                                                  })();
                                                                </script>`}
      </pre>
    </div>

    <PreflightNote
      items={[
          "The <tagId> value in the script URL is unique to your account and will be provided by your CJ Client Integration Engineer. Do not use a placeholder value in production.",
        ]}
    />
  </div>
</div>

<br />

# Tag #2 — Site Page Tag

<p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 20px" }}>
  This tag fires on all pages of your site <strong>except</strong> the order
  confirmation page. It sends page visit data to CJ using the Community
  Template from the GTM gallery.
</p>

{/* Steps 1–5 */}

{[
    { n: "1", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Within the <strong>Tags</strong> tab, click <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>New</code>.</p> },
    { n: "2", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Click <strong>Tag Configuration</strong>.</p> },
    { n: "3", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Select <strong>Discover more tag types in the Community Template Gallery</strong>.</p> },
    { n: "4", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Click the search icon and search for <strong>CJ Affiliate - Universal Tag</strong>.</p> },
    { n: "5", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Click on the tag template and select <strong>Add to workspace</strong>.</p> },
    { n: "6", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Under <strong>Data Type</strong>, enable the toggle for <strong>Page Data</strong>.</p> },
  ].map(({ n, body }, i, arr) => (
    <div key={n} style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
      <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
        <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(3,105,161,0.08)", border: "1px solid rgba(3,105,161,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
          <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#0369a1" }}>{n}</span>
        </div>
        {i < arr.length - 1 && <div style={{ width: "1px", flex: 1, background: "rgba(3,105,161,0.1)", marginTop: "6px" }} />}
      </div>
      <div style={{ flex: 1, paddingTop: "5px" }}>{body}</div>
    </div>
  ))}

{/* Step 7 — pageType mapping + AdvancedTable */}

<div style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
  <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
    <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(3,105,161,0.08)", border: "1px solid rgba(3,105,161,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
      <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#0369a1" }}>7</span>
    </div>

    <div style={{ width: "1px", flex: 1, background: "rgba(3,105,161,0.1)", marginTop: "6px" }} />
  </div>

  <div style={{ flex: 1, paddingTop: "5px" }}>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
      Map the <strong>Page Type</strong> field to a variable that identifies
      the current page — for example,{" "}
      <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>homepage</code>{" "}
      or{" "}
      <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>cart</code>.
      Apply all accepted values below that are relevant to your site.
    </p>

    <h3 style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", margin: "0 0 8px" }}>pageType Accepted Values</h3>

    <AdvancedTable
      data={[
          { page_type: "accountCenter",          advertiser_vertical: "All Verticals",                          notes: "Any pages within the account center after the user has logged in." },
          { page_type: "accountSignup",          advertiser_vertical: "All Verticals",                          notes: "" },
          { page_type: "applicationStart",       advertiser_vertical: "Finance Only",                           notes: "" },
          { page_type: "branchLocator",          advertiser_vertical: "Finance Only",                           notes: "" },
          { page_type: "cart",                   advertiser_vertical: "Retail, Network Services, Travel Only",  notes: "Pass all items in the cart if possible." },
          { page_type: "category",               advertiser_vertical: "Retail, Network Services, Finance Only", notes: "" },
          { page_type: "conversionConfirmation", advertiser_vertical: "All Verticals",                          notes: "Required on the order confirmation page." },
          { page_type: "department",             advertiser_vertical: "Retail, Network Services, Finance Only", notes: "" },
          { page_type: "homepage",               advertiser_vertical: "All Verticals",                          notes: "" },
          { page_type: "interstitial",           advertiser_vertical: "All Verticals",                          notes: "" },
          { page_type: "product",                advertiser_vertical: "Retail, Network Services Only",          notes: "" },
          { page_type: "search",                 advertiser_vertical: "All Verticals",                          notes: "" },
          { page_type: "serviceDetail",          advertiser_vertical: "Finance, Network Services Only",         notes: "" },
          { page_type: "travelDetail",           advertiser_vertical: "Travel Only",                            notes: "" },
          { page_type: "travelSearch",           advertiser_vertical: "Travel Only",                            notes: "" },
          { page_type: "other",                  advertiser_vertical: "All Verticals",                          notes: "Use for any page that does not match another accepted value." },
        ]}
    />
  </div>
</div>

{/* Step 8 — map remaining attributes + param table */}

<div style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
  <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
    <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(3,105,161,0.08)", border: "1px solid rgba(3,105,161,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
      <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#0369a1" }}>8</span>
    </div>

    <div style={{ width: "1px", flex: 1, background: "rgba(3,105,161,0.1)", marginTop: "6px" }} />
  </div>

  <div style={{ flex: 1, paddingTop: "5px" }}>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
      Map the remaining template attributes to your own data layer variables.
    </p>

    <div style={{ background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)", borderLeft: "3px solid #047857", borderRadius: "6px", padding: "12px 14px", marginBottom: "8px" }}>
      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        🗺️ To receive <strong>Cross Channel Journey</strong> reporting, map
        all attributes in the Site Page Tag Parameters table — including{" "}
        <strong>Referring Channel</strong>.
      </p>
    </div>

    <div style={{ background: "rgba(3,105,161,0.06)", border: "1px solid rgba(3,105,161,0.2)", borderLeft: "3px solid #0369a1", borderRadius: "6px", padding: "12px 14px", marginBottom: "14px" }}>
      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        📋 Detailed descriptions for <strong>Advanced Tracking</strong>{" "}
        (item-level) attributes are in the Tag #3 section below.
      </p>
    </div>

    <h3 style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", margin: "0 0 8px" }}>Site Page Tag Parameters</h3>

    <ExpandableParamTable
      params={[
          {
            name: "Company ID",
            description: "Your CJ Enterprise ID. A static value provided by CJ — hard-code this into the tag.",
            required: "Required",
            expandable: false,
            details: { type: "Numeric ID", note: "Provided by your CJ Client Integration Engineer. Do not confuse with Action Tracker ID." },
          },
          {
            name: "Page Type",
            description: "Identifies the type of page where the tag is firing. Must match one of the accepted values in the pageType table above.",
            required: "Required",
            expandable: true,
            details: { type: "String", note: "Mismatched values will skew funnel attribution reporting in CJ." },
          },
          {
            name: "User ID",
            description: "A unique identifier you assign to the customer, such as a membership ID or customer ID. Must not contain any Personally Identifiable Information (PII).",
            required: "Optional",
            expandable: false,
            details: { type: "String" },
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
  </div>
</div>

{/* Steps 9–14 */}

{[
    { n: "9",  body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Click the <strong>Advanced Settings</strong> dropdown to view additional options.</p> },
    { n: "10", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Select <strong>Tag Sequencing</strong> and set <em>Fire a tag after [your current tag name] fires</em> to <strong>CJ Universal Tag Container</strong>.</p> },
    { n: "11", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Under <strong>Triggering</strong>, select a trigger that fires the tag on all pages <strong>except</strong> the confirmation page.</p> },
    { n: "12", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Choose the <strong>Add Exception</strong> option under Triggering.</p> },
    { n: "13", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Choose or create a trigger exception that prevents this tag from firing on the confirmation page.</p> },
    { n: "14", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Select <strong>Save</strong>.</p> },
  ].map(({ n, body }, i, arr) => (
    <div key={n} style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
      <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
        <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(3,105,161,0.08)", border: "1px solid rgba(3,105,161,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
          <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#0369a1" }}>{n}</span>
        </div>
        {i < arr.length - 1 && <div style={{ width: "1px", flex: 1, background: "rgba(3,105,161,0.1)", marginTop: "6px" }} />}
      </div>
      <div style={{ flex: 1, paddingTop: "5px" }}>{body}</div>
    </div>
  ))}

<br />

# Tag #3 — Conversion Tag

<p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 20px" }}>
  This tag fires <strong>only on the order confirmation page</strong> and
  reports completed transactions to CJ. It uses the same CJ Community
  Template as Tag #2, but with <strong>Order Data</strong> enabled instead
  of Page Data.
</p>

{/* Steps 1–6 */}

{[
    { n: "1", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Within the <strong>Tags</strong> tab, click <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>New</code>.</p> },
    { n: "2", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Click <strong>Tag Configuration</strong>.</p> },
    { n: "3", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Select <strong>Discover more tag types in the Community Template Gallery</strong>.</p> },
    { n: "4", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Search for <strong>CJ Affiliate - Universal Tag</strong> and select the template.</p> },
    { n: "5", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Click <strong>Choose Template</strong>.</p> },
    { n: "6", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Under <strong>Data Type</strong>, enable the toggle for <strong>Order Data</strong>.</p> },
  ].map(({ n, body }, i, arr) => (
    <div key={n} style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
      <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
        <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(146,64,14,0.08)", border: "1px solid rgba(146,64,14,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
          <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#92400e" }}>{n}</span>
        </div>
        {i < arr.length - 1 && <div style={{ width: "1px", flex: 1, background: "rgba(146,64,14,0.08)", marginTop: "6px" }} />}
      </div>
      <div style={{ flex: 1, paddingTop: "5px" }}>{body}</div>
    </div>
  ))}

{/* Step 7 — credentials */}

<div style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
  <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
    <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(146,64,14,0.08)", border: "1px solid rgba(146,64,14,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
      <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#92400e" }}>7</span>
    </div>

    <div style={{ width: "1px", flex: 1, background: "rgba(146,64,14,0.08)", marginTop: "6px" }} />
  </div>

  <div style={{ flex: 1, paddingTop: "5px" }}>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 10px" }}>
      Enter your account-specific fields. Contact your CJ team member if you
      do not have these values.
    </p>

    <div style={{ background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)", borderLeft: "3px solid #047857", borderRadius: "6px", padding: "10px 14px", marginBottom: "8px" }}>
      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        🏢 <strong>Company ID</strong> — Your CJ Enterprise ID. A static
        value provided by CJ.
      </p>
    </div>

    <div style={{ background: "rgba(4,120,87,0.06)", border: "1px solid rgba(52,211,153,0.2)", borderLeft: "3px solid #047857", borderRadius: "6px", padding: "10px 14px" }}>
      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
        🔑 <strong>Action Tracker ID</strong> — A static value provided by
        CJ. Each action type has a unique Action Tracker ID value.
      </p>
    </div>
  </div>
</div>

{/* Step 8 — map remaining + conversion param table */}

<div style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
  <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
    <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(146,64,14,0.08)", border: "1px solid rgba(146,64,14,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
      <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#92400e" }}>8</span>
    </div>

    <div style={{ width: "1px", flex: 1, background: "rgba(146,64,14,0.08)", marginTop: "6px" }} />
  </div>

  <div style={{ flex: 1, paddingTop: "5px" }}>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 12px" }}>
      Map the remaining template attributes to your own data layer variables.
    </p>

    <h3 style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", margin: "0 0 8px" }}>Conversion Tag Parameters</h3>

    <ExpandableParamTable
      params={[
          {
            name: "Action Tracker ID",
            description: "A static value provided by CJ. Each action type has a unique Action Tracker ID. Example: 123456.",
            required: "Required",
            expandable: true,
            details: { type: "Numeric", note: "Hard-code this value — it does not change per transaction." },
          },
          {
            name: "Company ID",
            description: "Your CJ Enterprise ID. A static value provided by CJ — the same value used in the Site Page Tag.",
            required: "Required",
            expandable: false,
            details: { type: "Numeric" },
          },
          {
            name: "Order ID",
            description: "A unique identifier for each transaction, such as an order number or invoice ID. Used to reconcile orders between your system and CJ. Truncated after 96 characters. Alphanumeric characters, dashes, and underscores only. No PII permitted.",
            required: "Required",
            expandable: true,
            details: {
              type: "Alphanumeric",
              format: "Max 96 chars — alphanumeric, dashes, underscores only",
              note: "CJ prohibits personally identifiable information such as email addresses in this field.",
            },
          },
          {
            name: "Order Subtotal",
            description: "The order subtotal. Do not include shipping or tax. If a different currency is specified, CJ converts the amount using the current conversion rate.",
            required: "Required",
            expandable: true,
            details: { type: "Decimal", note: "Exclude all taxes and shipping costs from this value." },
          },
          {
            name: "Currency",
            description: "Three-letter ISO currency code for the order. Can be hard-coded. If omitted, CJ uses your program's functional currency. A blank value causes a transaction error.",
            required: "Required",
            expandable: true,
            details: {
              type: "String",
              format: "ISO 4217 — e.g. USD, EUR, GBP",
              note: "Visit the CJ Support Center for the full list of supported currency codes.",
            },
          },
          {
            name: "Page Type",
            description: "Must always be set to conversionConfirmation on all transaction and conversion confirmation pages.",
            required: "Required",
            expandable: true,
            details: {
              type: "String",
              allowedValues: [{ value: "conversionConfirmation" }],
            },
          },
          {
            name: "Whole Order Discount",
            description: "Total discount applied to the entire order, expressed in the currency specified by the Currency parameter.",
            required: "Optional",
            expandable: false,
            details: { type: "Decimal" },
          },
          {
            name: "Coupon",
            description: "The coupon or voucher code applied during the transaction.",
            required: "Recommended",
            expandable: false,
            details: { type: "String" },
          },
        ]}
    />
  </div>
</div>

{/* Item-level sub-steps */}

<div style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
  <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
    <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(146,64,14,0.08)", border: "1px solid rgba(146,64,14,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
      <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "9px", fontWeight: 700, color: "#92400e" }}>8b</span>
    </div>

    <div style={{ width: "1px", flex: 1, background: "rgba(146,64,14,0.08)", marginTop: "6px" }} />
  </div>

  <div style={{ flex: 1, paddingTop: "5px" }}>
    <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 10px" }}>
      <strong>If your action requires item-level parameters,</strong> complete
      the following sub-steps.
    </p>

    <ol style={{ margin: "0 0 14px", paddingLeft: "18px", display: "flex", flexDirection: "column", gap: "8px" }}>
      <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
        Create a custom GTM variable that references the product array in
        your data layer.
      </li>

      <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
        Under <strong>Advanced Tracking</strong>, check{" "}
        <strong>I would like to track item level data</strong>. If your
        action does not require item-level data, contact your Client
        Integration Engineer.
      </li>

      <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
        Set the <strong>Product Array</strong> field to the custom GTM
        variable you created.
      </li>

      <li style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6 }}>
        In the fields — <strong>SKU/Product ID</strong>,{" "}
        <strong>Product Price</strong>, <strong>Product Quantity</strong>,{" "}
        <strong>Product Discount</strong> — type the key of the key:value
        pair for each field. Do not include quote marks around the string.
      </li>
    </ol>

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
  </div>
</div>

{/* Steps 9–12 */}

{[
    { n: "9",  body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Click the <strong>Advanced Settings</strong> dropdown to view additional options.</p> },
    { n: "10", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Select <strong>Tag Sequencing</strong> and set <em>Fire a tag after [your current tag name] fires</em> to <strong>CJ Universal Tag Container</strong>.</p> },
    { n: "11", body: <>
        <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: "0 0 10px" }}>
          Under <strong>Triggering</strong>, select the trigger that fires on
          the confirmation page of your site.
        </p>
        <div style={{ background: "rgba(91,33,182,0.06)", border: "1px solid rgba(91,33,182,0.2)", borderLeft: "3px solid #5b21b6", borderRadius: "6px", padding: "12px 14px" }}>
          <div style={{ fontSize: "11px", fontWeight: 700, color: "#5b21b6", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>Recommendation</div>
          <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.6, margin: 0 }}>
            Fire this tag on <strong>DOM Ready</strong> to ensure it triggers
            promptly and prevents tracking loss if a customer leaves the
            confirmation page before the tag fires.
          </p>
        </div>
      </> },
    { n: "12", body: <p style={{ fontSize: "13px", color: "#374151", lineHeight: 1.7, margin: 0 }}>Select <strong>Save</strong>.</p> },
  ].map(({ n, body }, i, arr) => (
    <div key={n} style={{ display: "flex", gap: "16px", marginBottom: "20px" }}>
      <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flexShrink: 0, width: "30px" }}>
        <div style={{ width: "30px", height: "30px", borderRadius: "50%", background: "rgba(146,64,14,0.08)", border: "1px solid rgba(146,64,14,0.2)", display: "flex", alignItems: "center", justifyContent: "center" }}>
          <span style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", fontWeight: 700, color: "#92400e" }}>{n}</span>
        </div>
        {i < arr.length - 1 && <div style={{ width: "1px", flex: 1, background: "rgba(146,64,14,0.08)", marginTop: "6px" }} />}
      </div>
      <div style={{ flex: 1, paddingTop: "5px" }}>{body}</div>
    </div>
  ))}

{/* ── Need help footer ─────────────────────────────────────────────────── */}

<br />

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
