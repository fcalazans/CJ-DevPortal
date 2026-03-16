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
