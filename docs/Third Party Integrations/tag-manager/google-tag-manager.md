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

<h2 id="tag-1" style={{ fontSize: "18px", fontWeight: 700, color: "#0f172a", margin: "36px 0 6px", letterSpacing: "-0.01em", scrollMarginTop: "80px" }}>
    Tag #1 — Custom HTML
  </h2>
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
        <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", border: "1px solid #e2e8f0", borderRadius: "4px", padding: "2px 6px", color: "#047857" }}>&lt;tagId&gt;</code>{" "}
        with the <strong>Tag ID</strong> specific to your account.
      </p>

      {/* 📷 Visual Aid: Screenshot of the GTM Custom HTML tag editor with this script pasted in */}

      <div style={{ borderRadius: "6px", overflow: "hidden", border: "1px solid #e2e8f0", marginBottom: "12px" }}>
        <div style={{ padding: "8px 14px", background: "#f1f5f9", borderBottom: "1px solid #e2e8f0", fontFamily: "'IBM Plex Mono', monospace", fontSize: "10px", fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#6b7280" }}>
          JavaScript
        </div>
        <pre style={{ margin: 0, padding: "14px 16px", background: "#f8fafc", overflowX: "auto", fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", lineHeight: 1.7, color: "#0f172a", whiteSpace: "pre" }}>{`<script type='text/javascript'>
  (function(a,b,c,d){
    a='https://www.mczbf.com/tags/<tagId>/tag.js';
    b=document;c='script';d=b.createElement(c);d.src=a;
    d.type='text/java'+c;d.async=true;
    d.id='cjapitag';
    a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
  })();
</script>`}</pre>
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

<div style={{ background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'20px 24px', marginBottom:'24px' }}>
  <p style={{ fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7', margin:'0' }}>
    This section contains example code for your Site Page Tag that will go on all pages of your site that are not transaction confirmation or purchase confirmation pages. This section also contains the list of required and optional parameters you can send in your Site Page Tag.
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
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Click <strong>Tag Configuration</strong>.
      </p>
    </div>
  </div>

  {/* Step 3 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>3</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Select <strong>Discover more tag types in the Community Template Gallery</strong>.
      </p>
    </div>
  </div>

  {/* Step 4 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>4</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 16px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Click the search icon and search for <strong>CJ Affiliate - Universal Tag</strong>.
      </p>

      <Image align="center" border={true} src="https://files.readme.io/aefa3296c8720b974e52dd44e5989d7b41c7f0cf6ee65cd0ffb6a00ce9670620-GTM-Tag2-step4.png" />
    </div>
  </div>

  {/* Step 5 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>5</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Click on the tag template and select <strong>Add to workspace</strong>.
      </p>
    </div>
  </div>

  {/* Step 6 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>6</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Under <strong>Data Type</strong>, enable the toggle for <strong>Page Data</strong>.
      </p>
    </div>
  </div>

  {/* Step 7 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>7</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 16px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Map the <strong>Page Type</strong> field to a variable that identifies the current page. For example, use <code style={{ fontFamily:'monospace', fontSize:'12px', background:'#F1F5F9', color:'#0F5499', padding:'1px 6px', borderRadius:'4px', border:'1px solid #DDE4EE' }}>homepage</code> for the home page or <code style={{ fontFamily:'monospace', fontSize:'12px', background:'#F1F5F9', color:'#0F5499', padding:'1px 6px', borderRadius:'4px', border:'1px solid #DDE4EE' }}>cart</code> for the shopping cart. Apply as many accepted values below as are applicable to your site.
      </p>

      <div style={{ border:'1px solid #E2E8F0', borderRadius:'10px', overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.07)' }}>
        <div style={{ display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 18px', background:'#F8FAFB', borderBottom:'1px solid #E2E8F0' }}>
          <span style={{ fontSize:'13px', fontWeight:'600', color:'#3D3D3D' }}>pageType Accepted Values</span>
          <span style={{ fontSize:'12px', color:'#6B7280' }}>16 page types</span>
        </div>

        <div style={{ background:'#025450', display:'grid', gridTemplateColumns:'1fr 1fr 1fr', padding:'12px 18px', gap:'16px' }}>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Page Type</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Advertiser Vertical</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Additional Notes</span>
        </div>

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
    </div>
  </div>

  {/* Step 8 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>8</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 12px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Map the remaining attributes in the template to your own variables.
      </p>

      <div style={{ display:'flex', flexDirection:'column', gap:'10px', marginBottom:'16px' }}>
        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F0F9FF', border:'1px solid #BAE6FD', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>🗺️</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#0C4A6E', lineHeight:'1.6' }}>
            To receive <strong>Cross Channel Journey</strong> reporting from CJ, map all attributes in the Site Page Tag Parameters table below. Detailed descriptions for Cross Channel Tracking are in the Referring Channel section of this page.
          </p>
        </div>

        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>📋</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            Detailed descriptions for <strong>Advanced Tracking</strong> attributes are in the Item Level Details section of this page.
          </p>
        </div>

        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>🔗</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            Descriptions for optional attributes in the Additional Parameters section are available on <a href="https://developers.cj.com/docs/advertiser-site-tracking/vertical-parameters" style={{ color:'#025450', fontWeight:'600' }}>this page</a>.
          </p>
        </div>
      </div>

      <div style={{ border:'1px solid #E2E8F0', borderRadius:'10px', overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.07)' }}>
        <div style={{ display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 18px', background:'#F8FAFB', borderBottom:'1px solid #E2E8F0' }}>
          <span style={{ fontSize:'13px', fontWeight:'600', color:'#3D3D3D' }}>Site Page Tag Parameters</span>
          <span style={{ fontSize:'12px', color:'#6B7280' }}>6 parameters</span>
        </div>

        <div style={{ background:'#025450', display:'grid', gridTemplateColumns:'1fr 1fr 2fr', padding:'12px 18px', gap:'16px' }}>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Parameter</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Type</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Description</span>
        </div>

        <AdvancedTable
          columns={[
            { key: "parameter",   label: "Parameter" },
            { key: "type",        label: "Type" },
            { key: "description", label: "Description" }
          ]}
          data={[
            { parameter: "Company ID",        type: "ID",                      description: "This value is set to your CJ Enterprise ID, which is a static value provided by CJ." },
            { parameter: "Page Type",         type: "See 'Page Type' table",   description: "See 'Page Type' table for a list of accepted values." },
            { parameter: "User ID",           type: "String",                  description: "Unique user ID you have assigned to the customer (i.e. membership ID, customer ID). This should not contain any Personally Identifiable Information." },
            { parameter: "Email Hash",        type: "String",                  description: "SHA-256 hash of customer's email address. Remove leading/trailing spaces and convert the email address to lowercase before hashing." },
            { parameter: "Referring Channel", type: "String",                  description: "Marketing channel the user was referred by before arriving at your site. Only populate on the landing page where the user first arrives. Required for CJ's Cross Channel Journey insights. Expected values: Affiliate, Display, Social, Search, Email, Direct_Navigation." },
            { parameter: "Order Subtotal",    type: "Decimal",                 description: "Subtotal of the shopping cart. Only populate when the user is on a shopping cart page. Do not include taxes or shipping costs." }
          ]}
        />
      </div>
    </div>
  </div>

  {/* Step 9 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>9</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Click the <strong>Advanced Settings</strong> dropdown to view additional options.
      </p>
    </div>
  </div>

  {/* Step 10 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>10</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Select <strong>Tag Sequencing</strong> and set <strong>Fire a tag after \[your current tag name] fires</strong> to <strong>CJ Universal Tag Container</strong>.
      </p>
    </div>
  </div>

  {/* Step 11 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>11</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Under <strong>Triggering</strong>, select a trigger that fires the tag on all pages <strong>except</strong> the confirmation page.
      </p>
    </div>
  </div>

  {/* Step 12 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>12</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Choose the <strong>Add Exception</strong> option under Triggering.
      </p>
    </div>
  </div>

  {/* Step 13 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>13</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Choose or create an exception that does not fire the page tag on the confirmation page.
      </p>
    </div>
  </div>

  {/* Step 14 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>14</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 16px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Select <strong>Save</strong>.
      </p>

      <Image align="center" border={true} src="https://files.readme.io/6456926095f12c76ee0c78e34bd8765428b8c4b7f51b9c48b52e2fe0d5109edc-GTM-Tag2-step14.png" />
    </div>
  </div>
</div>

<br />

# Tag #3 — Conversion Tag

<div style={{ background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'20px 24px', marginBottom:'24px' }}>
  <p style={{ fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7', margin:'0' }}>
    This section contains steps for your CJ Conversion Tag that will report transactions that occur on your website to CJ. This section also contains the list of required and optional parameters you will send in your conversion tag.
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
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Click <strong>Tag Configuration</strong>.
      </p>
    </div>
  </div>

  {/* Step 3 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>3</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Select <strong>Discover more tag types in the Community Template Gallery</strong>.
      </p>
    </div>
  </div>

  {/* Step 4 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>4</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Click the search icon and search for <strong>CJ Affiliate - Universal Tag</strong>.
      </p>
    </div>
  </div>

  {/* Step 5 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>5</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Click on the tag template and select <strong>Choose Template</strong>.
      </p>
    </div>
  </div>

  {/* Step 6 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>6</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Under <strong>Data Type</strong>, enable the toggle for <strong>Order Data</strong>.
      </p>
    </div>
  </div>

  {/* Step 7 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>7</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 12px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Enter your account-specific fields below. Contact your CJ team member if you do not have these values.
      </p>

      <div style={{ display:'flex', flexDirection:'column', gap:'10px', marginBottom:'16px' }}>
        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>🏢</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            <strong>Company ID</strong> — Contact your CJ team member to receive this value.
          </p>
        </div>

        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>🔑</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            <strong>Action Tracker ID</strong> — Contact your CJ team member to receive this value.
          </p>
        </div>
      </div>

      <Image align="center" border={true} src="https://files.readme.io/128574299c2eb88c546754e179042bd6e2d2f9dec3ae82c492d0100ef4e97c6b-GTM-Tag3-step7.png" />

      <div style={{ border:'1px solid #E2E8F0', borderRadius:'10px', overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.07)', marginTop:'16px' }}>
        <div style={{ display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 18px', background:'#F8FAFB', borderBottom:'1px solid #E2E8F0' }}>
          <span style={{ fontSize:'13px', fontWeight:'600', color:'#3D3D3D' }}>Conversion Tag Parameters</span>
          <span style={{ fontSize:'12px', color:'#6B7280' }}>10 parameters</span>
        </div>

        <div style={{ background:'#025450', display:'grid', gridTemplateColumns:'1fr 3fr 1fr 1fr', padding:'12px 18px', gap:'16px' }}>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Tag Property</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Description and Examples</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Expected Format</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Requisite</span>
        </div>

        <AdvancedTable
          columns={[
            { key: "tagProperty",    label: "Tag Property" },
            { key: "description",    label: "Description & Examples" },
            { key: "expectedFormat", label: "Expected Format" },
            { key: "requisite",      label: "Requisite" }
          ]}
          data={[
            { tagProperty: "Action Tracker ID",    description: "A static value provided by CJ. Each action has a unique actionTrackerId value. Example: `actionTrackerId: '123456'`",                                                                                                                                                                                                                     expectedFormat: "Numeric",          requisite: "Mandatory" },
            { tagProperty: "Company ID",           description: "This value is set to your CJ Enterprise ID, which is a static value provided by CJ.",                                                                                                                                                                                                                                                    expectedFormat: "Numeric",          requisite: "Mandatory" },
            { tagProperty: "Order ID",             description: "A unique identifier, such as an order identifier or invoice number, required for each action. Used to reconcile orders in your system with CJ to validate each sale or lead. Truncated after the 96th character. Only alphanumeric characters, dashes, and underscores are permitted. CJ prohibits personally identifiable information in this field, such as a full or partial email address.", expectedFormat: "Alphanumeric",      requisite: "Mandatory" },
            { tagProperty: "Order Subtotal",       description: "Do not include shipping or tax. CJ assumes the amount is in the currency specified in the currency parameter. If you specify a different currency, the system converts the amount to your functional currency using a current conversion rate.",                                                                                             expectedFormat: "Decimal",          requisite: "Mandatory" },
            { tagProperty: "Whole Order Discount", description: "Discount associated with the order in the currency parameter.",                                                                                                                                                                                                                                                                           expectedFormat: "Decimal",          requisite: "Optional" },
            { tagProperty: "Currency",             description: "Identifies the currency used to determine the order amount. This three-letter code is static and can be hard-coded into the cj.order object. If omitted, product prices display in your functional currency. A blank value will cause a transaction error. For supported currencies and codes, visit the Support Center.",                  expectedFormat: "ISO Currency Code", requisite: "Mandatory" },
            { tagProperty: "Coupon",               description: "The coupon or voucher code used in the transaction.",                                                                                                                                                                                                                                                                                     expectedFormat: "String",           requisite: "Recommended where applicable" },
            { tagProperty: "Page Type",            description: "Must always be 'conversionConfirmation' on transaction and conversion confirmation pages.",                                                                                                                                                                                                                                               expectedFormat: "Alphanumeric",      requisite: "Mandatory" },
            { tagProperty: "User ID",              description: "Unique user ID you have assigned to the customer (e.g., membership ID, customer ID). Must not contain any Personally Identifiable Information.",                                                                                                                                                                                          expectedFormat: "String",           requisite: "Optional" },
            { tagProperty: "Email Hash",           description: "SHA-256 hash of the customer's email address. Remove leading/trailing spaces and convert to lowercase before hashing.",                                                                                                                                                                                                                   expectedFormat: "String",           requisite: "Optional" }
          ]}
        />
      </div>
    </div>
  </div>

  {/* Step 8 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>8</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 12px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Map the remaining attributes in the template to your own variables.
      </p>

      <div style={{ display:'flex', flexDirection:'column', gap:'10px', marginBottom:'16px' }}>
        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>📦</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            If your action requires item-level parameters, create a custom GTM variable that calls the product array level in your data layer.
          </p>
        </div>

        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>✅</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            Under <strong>Advanced Tracking</strong>, check <strong>I would like to track item level data</strong>. If your action does not require item-level parameters, contact your Client Integration Engineer.
          </p>
        </div>

        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>🔗</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            Call the custom variable you created in the <strong>Product Array</strong> field.
          </p>
        </div>

        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>⌨️</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            In the subsequent fields — <strong>Product Array</strong>, <strong>SKU/Product ID</strong>, <strong>Product Price</strong>, <strong>Product Quantity</strong>, <strong>Product Discount</strong> — type the key of the key:value pair for each field. Do not include quotes around the string.
          </p>
        </div>

        <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F8FAFB', border:'1px solid #E2E8F0', borderRadius:'8px', padding:'12px 16px' }}>
          <span style={{ fontSize:'16px', flexShrink:'0' }}>📋</span>

          <p style={{ margin:'0', fontSize:'13px', color:'#3D3D3D', lineHeight:'1.6' }}>
            Descriptions for optional attributes in the Additional Parameters section are available on <a href="https://developers.cj.com/docs/advertiser-site-tracking/vertical-parameters" style={{ color:'#025450', fontWeight:'600' }}>this page</a>.
          </p>
        </div>
      </div>

      <Image align="center" border={true} src="https://files.readme.io/66207df756638dad14ca42de8287c17c001eb4bdb289c27622e76e69b335e83f-GTM-Tag3-step8.png" />

      <div style={{ border:'1px solid #E2E8F0', borderRadius:'10px', overflow:'hidden', boxShadow:'0 1px 4px rgba(0,0,0,0.07)', marginTop:'16px' }}>
        <div style={{ display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 18px', background:'#F8FAFB', borderBottom:'1px solid #E2E8F0' }}>
          <span style={{ fontSize:'13px', fontWeight:'600', color:'#3D3D3D' }}>Item-Level Details</span>
          <span style={{ fontSize:'12px', color:'#6B7280' }}>4 parameters</span>
        </div>

        <div style={{ background:'#025450', display:'grid', gridTemplateColumns:'1fr 3fr 1fr 1fr', padding:'12px 18px', gap:'16px' }}>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Tag Property</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Description and Examples</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Expected Format</span>
          <span style={{ fontSize:'11px', fontWeight:'600', letterSpacing:'0.07em', textTransform:'uppercase', color:'rgba(255,255,255,0.9)' }}>Requisite</span>
        </div>

        <AdvancedTable
          columns={[
            { key: "tagProperty",    label: "Tag Property" },
            { key: "description",    label: "Description & Examples" },
            { key: "expectedFormat", label: "Expected Format" },
            { key: "requisite",      label: "Requisite" }
          ]}
          data={[
            { tagProperty: "SKU/Product ID",   description: "Identifier for the item purchased. A maximum of 100 sets of item-based values is supported per order. The system supports an alphanumeric string with dashes or underscores only — spaces and other characters are not permitted. Item SKU values must be 100 characters or fewer.",                                                                                                                                                                                                                                           expectedFormat: "Alphanumeric", requisite: "Mandatory" },
            { tagProperty: "Product Price",    description: "Amount corresponding to each individual item in the transaction. Values must be numeric and may include a decimal point — no dollar signs or commas. A maximum of 100 sets of item-based values is supported per order. If the currency parameter is omitted or empty, products default to the program's functional currency. The system assumes unitPrice is in the currency specified in the currency parameter and converts if needed. Do not adjust the amount when quantity is greater than one (e.g., do not provide `unitPrice=6.00` for two items at 3.00 each).", expectedFormat: "Decimal",       requisite: "Mandatory" },
            { tagProperty: "Product Quantity", description: "Quantity corresponding to each item in the transaction. Multiplied by unitPrice to determine the item total (e.g., quantity 2 at unitPrice 3.00 = 6.00 recorded). A maximum of 100 sets of item-based values is supported per order. Decimal amounts are not recognized — for example, `quantity=1.0` is read as `quantity=10`.",                                                                                                                                                                                          expectedFormat: "Integer",      requisite: "Mandatory" },
            { tagProperty: "Product Discount", description: "Discount corresponding to each itemId in the transaction. The item-level discount is spread across all units to produce a new individual item amount, which is then multiplied by quantity to get the subtotal: `(unitPrice - (discount/quantity)) * quantity`. For example, if `unitPrice=10`, `quantity=2`, and `discount=5`, the new per-item amount is 7.50 and the subtotal is 15.00.",                                                                                                                                    expectedFormat: "Decimal",      requisite: "Mandatory where applicable" }
          ]}
        />
      </div>
    </div>
  </div>

  {/* Step 9 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>9</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Click the <strong>Advanced Settings</strong> dropdown to view additional options.
      </p>
    </div>
  </div>

  {/* Step 10 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>10</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Select <strong>Tag Sequencing</strong> and set <strong>Fire a tag after \[your current tag name] fires</strong> to <strong>CJ Universal Tag Container</strong>.
      </p>
    </div>
  </div>

  {/* Step 11 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>11</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0 0 12px 0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Under <strong>Triggering</strong>, select the trigger used on <strong>the confirmation page</strong> of your site for this action.
      </p>

      <div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#F0FDF4', border:'1px solid #BBF7D0', borderRadius:'8px', padding:'12px 16px', marginBottom:'16px' }}>
        <span style={{ fontSize:'16px', flexShrink:'0' }}>💡</span>

        <p style={{ margin:'0', fontSize:'13px', color:'#14532D', lineHeight:'1.6' }}>
          We recommend firing this tag on <strong>DOM Ready</strong> to ensure it triggers promptly and prevents tracking loss if a customer leaves the confirmation page before the tag fires.
        </p>
      </div>

      <Image align="center" border={true} src="https://files.readme.io/ca427aad957760c6f516c896461c1f6ca6506c56e453194f7508037be2eeadde-GTM-Tag3-step11.png" />
    </div>
  </div>

  {/* Step 12 */}

  <div style={{ display:'flex', gap:'16px', alignItems:'flex-start' }}>
    <div style={{ minWidth:'32px', height:'32px', borderRadius:'50%', background:'#025450', color:'#ffffff', fontSize:'13px', fontWeight:'700', display:'flex', alignItems:'center', justifyContent:'center', flexShrink:'0', marginTop:'2px' }}>12</div>

    <div style={{ flex:'1', border:'1px solid #E2E8F0', borderRadius:'10px', padding:'16px 20px', background:'#ffffff' }}>
      <p style={{ margin:'0', fontSize:'14px', color:'#3D3D3D', lineHeight:'1.7' }}>
        Select <strong>Save</strong>.
      </p>
    </div>
  </div>
</div>

<div style={{ display:'flex', gap:'12px', alignItems:'flex-start', background:'#E9F4F4', border:'1px solid #C7E7DE', borderRadius:'10px', padding:'16px 20px', marginTop:'24px' }}>
  <span style={{ fontSize:'20px', flexShrink:'0' }}>🎉</span>

  <div>
    <p style={{ margin:'0 0 4px 0', fontSize:'14px', fontWeight:'700', color:'#025450' }}>All three tags are configured</p>

    <p style={{ margin:'0', fontSize:'13px', color:'#025450', lineHeight:'1.6' }}>
      Work with your CJ Client Integration Engineering team to place test orders and confirm the integration is working correctly end-to-end.
    </p>
  </div>
</div>

<br />
