---
title: Test
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

Enable the native CJ Affiliate Module in Adjust for a simplified, no-encode affiliate tracking setup.

<PreflightNote
  items={[
    "Have your CJ-specific IDs ready before you begin: Enterprise ID (CID) and Action ID(s). These are provided by your CJ Client Integration Engineering (CIE) team.",
    "Obtain the Adjust tracker URL from the advertiser before starting (e.g., https://app.adjust.com/a1b2c3d4).",
    "Event tokens are required for any in-app events beyond install, session, reattribution, rejected install, or click. Confirm these with the advertiser.",
    "CJ cannot provide legal guidance on privacy compliance. Consult your legal team for jurisdiction-specific requirements, particularly for iOS ATT.",
  ]}
/>

***

## CJ Affiliate Module in Adjust

Adjust's CJ-specific module simplifies integration by eliminating manual S2S callback encoding.

**Benefits:**

* No manual S2S callback encoding
* Better sales tracking support
* Toggle activation from the Adjust dashboard
* Native CJ support out of the box

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Contact your <strong>Adjust support rep or account manager</strong> to request activation.</> },
    { n: "2", body: <>Request the <strong>CJ Affiliate Module</strong> be enabled on your account.</> },
    { n: "3", body: <>Provide your <strong>CJ Enterprise ID (CID)</strong> to Adjust.</> },
    { n: "4", body: <>Configure the module settings in your <strong>Adjust dashboard</strong>.</> },
    { n: "5", body: <>Test and validate tracking end-to-end with your CJ CIE team.</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔔</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Note</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Full documentation for the CJ Affiliate Module is available at <a href="https://help.adjust.com/en/partner-setup/cjaffiliate">help.adjust.com/en/partner-setup/cjaffiliate</a>.</div>
</div>

***

## iOS App Tracking Transparency

iOS 14 and later requires apps to request user permission before tracking via the App Tracking Transparency (ATT) framework. When a user denies permission, their IDFA is hidden, which can affect attribution.

Review Adjust's ATT documentation to understand how this impacts your integration and what fallback attribution methods are available.

**Adjust ATT Documentation:** [help.adjust.com — ATT Framework](https://help.adjust.com/en/article/app-tracking-transparency-att-framework)

***

## Official Resources

<FeatureGrid>
  <FeatureWhite icon="📘" title="CJ Integration Guide" description="Partner setup documentation for the CJ Affiliate Module in Adjust." href="https://help.adjust.com/en/partner-setup/cjaffiliate" />

  <FeatureWhite icon="⚙️" title="Attribution Settings" description="Configure attribution windows and settings in Adjust." href="https://help.adjust.com/en/article/attribution-settings" />

  <FeatureWhite icon="📱" title="ATT Framework" description="iOS App Tracking Transparency setup guide for Adjust." href="https://help.adjust.com/en/article/app-tracking-transparency-att-framework" />

  <FeatureWhite icon="🏷️" title="Tracker Setup" description="Basic tracker setup and multi-platform tracker URLs." href="https://help.adjust.com/en/article/basic-tracker-setup" />
</FeatureGrid>

***

<div style={{ borderRadius: "12px", border: "1px solid #02545033", borderLeft: "4px solid #025450", background: "#0254500d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔧</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#025450", textTransform: "uppercase", letterSpacing: "0.08em" }}>Need Help?</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Contact your <strong>CJ Client Integration Engineer</strong> for assistance with callback construction, placeholder mapping, or end-to-end testing. You can also reach the integrations team at <a href="mailto:integrationsupport@cj.com">[integrationsupport@cj.com](mailto:integrationsupport@cj.com)</a>.</div>
</div>
