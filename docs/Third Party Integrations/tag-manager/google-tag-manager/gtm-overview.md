---
title: Overview
deprecated: false
hidden: true
metadata:
  robots: index
---
<div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginBottom: "32px" }}>
  {[{ label: "GTM Container Access", color: "#0369a1" },{ label: "3 Tags Required",      color: "#047857" },{ label: "CJ Credentials",       color: "#92400e" },].map(({ label, color }) => (<span key={label} style={{fontFamily: "'IBM Plex Mono', monospace",fontSize: "11px", fontWeight: 500,color, background: `${color}18`, border: `1px solid ${color}30`,padding: "3px 10px", borderRadius: "4px", letterSpacing: "0.03em",}}>{label}
                                                                                      </span>))}
</div>

***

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

<br />

<Embed typeOfEmbed="youtube" url="https://www.youtube.com/watch?v=n8DlG1c7YVs" />

<div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginBottom: "32px" }}>
  {[{ label: "GTM Container Access", color: "#0369a1" },{ label: "3 Tags Required",      color: "#047857" },{ label: "CJ Credentials",       color: "#92400e" },].map(({ label, color }) => (<span key={label} style={{fontFamily: "'IBM Plex Mono', monospace",fontSize: "11px", fontWeight: 500,color, background: `${color}18`, border: `1px solid ${color}30`,padding: "3px 10px", borderRadius: "4px", letterSpacing: "0.03em",}}>{label}
                                                                                      </span>))}
</div>
