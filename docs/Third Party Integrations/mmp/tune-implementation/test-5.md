---
title: Test v1
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

# Integrating TUNE with Mobile Measurement Partners (MMPs)

This guide explains how to integrate TUNE with leading Mobile Measurement Partners (MMPs) to track mobile app installs, conversions, and post-install events. These integrations enable you to measure campaign performance while maintaining flexible attribution tracking.

<PreflightNote
  items={[
    "Active TUNE account with Network ID.",
    "Access to your MMP dashboard (Adjust, AppsFlyer, Branch, or Kochava).",
    "Mobile app configured in your MMP platform.",
    "When using TUNE with MMP integrations, only simple sale or simple lead actions are supported. Item-based actions can only be used if a single item will be passed.",
  ]}
/>

***

## Available MMP Integrations

TUNE supports integrations with the following Mobile Measurement Partners:

<FeatureGrid>
  <FeatureWhite icon="📊" title="Adjust" description="Enterprise-scale attribution. No IDFA required for iOS 14+. Uses postback tracking." />

  <FeatureWhite icon="🛡️" title="AppsFlyer" description="Fraud prevention focus. Supports Regular & Advanced Privacy modes for iOS 14+. Uses server postback." />

  <FeatureWhite icon="🔗" title="Branch" description="Best for cross-platform campaigns. No IDFA required for iOS 14+. Combines deep linking with attribution." />

  <FeatureWhite icon="📐" title="Kochava" description="Unified measurement platform. No IDFA required for iOS 14+. Uses postback tracking." />
</FeatureGrid>

***

## Integration: TUNE with Adjust

### About iOS 14+

No updates are required for offers tracked with Adjust. TUNE's postback tracking does not rely on IDFA for attribution.

### Step 1 — Create Tracker in Adjust

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Log in to your <strong>Adjust dashboard</strong>.</> },
    { n: "2", body: <>Navigate to your mobile app.</> },
    { n: "3", body: <>Select the <strong>Manage Network Trackers</strong> tab.</> },
    { n: "4", body: <>Choose <strong>TUNE</strong> from the Network list.</> },
    { n: "5", body: <>Give your tracker a descriptive name (e.g., <code>TUNE-[Campaign-Name]</code>).</> },
    { n: "6", body: <>Click <strong>Create</strong>. Your tracking link is now ready to customize.</> },
  ]}
/>

### Step 2 — Customize Your Adjust Tracking Link

Replace the following placeholders in the Adjust tracking link:

* **`NETWORKID`**: Your TUNE tracking domain — the first part of your TUNE URL (e.g., `demo` from `demo.go2cloud.org`)
* **`ENTER_COST_TYPE`**: Your payout model (`CPI`, `CPC`, or `CPM`)

**Example Adjust Tracking Link:**

```
https://app.adjust.com/wh4t7z?campaign={offer_name}&adgroup={affiliate_name}&creative={file_name}&idfa={ios_ifa}&gps_adid={google_aid}&android_id={google_aid}&campaign_id={offer_id}&creative_id={file_id}&affiliate_id={aff_id}&impression_id={transaction_id}&subpublisher_id={aff_sub}&install_callback=http%3A%2F%2Fdemo.go2cloud.org%2Faff_lsr%3Ftransaction_id%3D{transaction_id}&cost_type=CPI&cost_amount={payout}&cost_currency={currency}
```

**Key Parameters:**

| Parameter                                         | Description                       |
| ------------------------------------------------- | --------------------------------- |
| `{offer_name}`, `{affiliate_name}`, `{file_name}` | Automatically populated from TUNE |
| `{transaction_id}`                                | Critical for attribution matching |
| `{payout}`, `{currency}`                          | Tracks cost data                  |

### Step 3 — Configure Offer in TUNE

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Navigate to <strong>Offers &gt; Create Offer</strong> in TUNE.</> },
    { n: "2", body: <>Paste your completed Adjust tracking link into the <strong>Default Offer URL</strong> field.</> },
    { n: "3", body: <>Configure additional offer settings (payout, conversions, etc.).</> },
    { n: "4", body: <>Click <strong>Save</strong> or <strong>Add Offer</strong>.</> },
  ]}
/>

### Step 4 — Share with Partners

Distribute this offer to your affiliate partners. Traffic will route through Adjust to measure installs while TUNE tracks affiliate attribution.

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>💡</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Tip</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Test your integration with a small traffic sample before full deployment.</div>
</div>

***

## Integration: TUNE with AppsFlyer

### iOS 14+ Privacy Considerations

AppsFlyer offers two data sharing modes for iOS 14+:

| Mode                       | Description                      | TUNE Configuration                   |
| -------------------------- | -------------------------------- | ------------------------------------ |
| **Regular Mode (Default)** | Full attribution data shared     | Standard setup — no changes required |
| **Advanced Privacy Mode**  | Limited data for opted-out users | Disable "Enforce Tracking Protocol"  |

<div style={{ borderRadius: "12px", border: "1px solid #d9770633", borderLeft: "4px solid #d97706", background: "#d977060d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>⚠️</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#d97706", textTransform: "uppercase", letterSpacing: "0.08em" }}>Important</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Confirm which mode your advertiser uses before launching offers.</div>
</div>

### Step 1 — Enable Integration in AppsFlyer

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Log in to your <strong>AppsFlyer dashboard</strong>.</> },
    { n: "2", body: <>Navigate to <strong>Configuration &gt; Integrated Partners</strong>.</> },
    { n: "3", body: <>Search for <strong>"TUNE"</strong> in the search field.</> },
    { n: "4", body: <>Click <strong>Edit</strong> to open TUNE's configuration window.</> },
    { n: "5", body: <>Toggle the <strong>Activate Partner</strong> switch to ON. Keep this enabled while using the integration.</> },
    { n: "6", body: <>Enter your <strong>TUNE Network ID</strong> in the <code>Custom_TUNE_tracking_domain</code> field. Example: if your TUNE URL is <code>https://demo.go2cloud.org</code>, enter <code>demo</code>.</> },
    { n: "7", body: <>Click <strong>Save Integration</strong>.</> },
  ]}
/>

### Step 2 — Generate Attribution Link

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Click the <strong>Attribution Link</strong> tab.</> },
    { n: "2", body: <>Confirm the <strong>Click-Through Lookback Window</strong> (default: 7 days). Adjust if your campaign requires a different attribution window.</> },
    { n: "3", body: <>Click <strong>Copy</strong> in the Click Attribution Link field to copy to clipboard.</> },
  ]}
/>

### Step 3 — Configure Advanced Privacy Mode (If Applicable)

If your advertiser uses **Advanced Privacy Mode**:

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>In TUNE, navigate to your offer settings.</> },
    { n: "2", body: <>Locate the <strong>"Enforce Tracking Protocol"</strong> setting.</> },
    { n: "3", body: <><strong>Disable</strong> this setting to allow both tracking methods: Transaction ID tracking (for opted-in users) and Partner ID tracking (for opted-out users).</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔔</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Note</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Advanced Privacy Mode doesn't pass click IDs in postbacks for opted-out users, requiring a fallback tracking method. Disabling "Enforce Tracking Protocol" enables this fallback.</div>
</div>

### Step 4 — Create Offer in TUNE

<StepList
  color="#293990"
  steps={[
    { n: "1", body: <>Navigate to <strong>Offers &gt; Create Offer</strong> in TUNE.</> },
    { n: "2", body: <>Paste the AppsFlyer attribution link into the <strong>Default Offer URL</strong> field.</> },
    { n: "3", body: <>Select tracking and conversion settings.</> },
    { n: "4", body: <>Click <strong>Add Offer</strong>.</> },
  ]}
/>

***

## Integration: TUNE with Branch

### About iOS 14+

No updates are required for offers tracked with Branch. TUNE's postback tracking does not rely on IDFA for attribution. Branch offers powerful deep linking capabilities alongside attribution, making it ideal for cross-platform campaigns and user retention strategies.

### Step 1 — Enable Integration in Branch

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>Visit the <strong>Ads</strong> page in your Branch dashboard.</> },
    { n: "2", body: <>Select <strong>Partner Management</strong> from the sidebar.</> },
    { n: "3", body: <>Search for <strong>"HasOffers"</strong> (TUNE's legacy name).</> },
    { n: "4", body: <>In the <strong>Domain</strong> field, enter your TUNE Network ID. Example: if your TUNE URL is <code>https://demo.hasoffers.com</code>, enter <code>demo</code>.</> },
    { n: "5", body: <>Click <strong>Save</strong>.</> },
  ]}
/>

### Step 2 — Create Ad Link in Branch

#### Choose Your Ad Format

Select the format that matches your campaign objective:

| Format                     | Use Case                                          |
| -------------------------- | ------------------------------------------------- |
| **App Only**               | App install or app engagement campaigns           |
| **Cross-Platform Search**  | Search campaigns with web fallback                |
| **Cross-Platform Display** | Display campaigns with web fallback               |
| **Product Links**          | Shopping or dynamic remarketing with deep linking |

#### Configure Your Link

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>Name your link descriptively (e.g., <code>TUNE-Holiday-Campaign-iOS</code>). Use names that help you identify the link later.</> },
    { n: "2", body: <>Verify <strong>Ad Format</strong> and <strong>Ad Partner</strong> are pre-filled correctly.</> },
    { n: "3", body: <>Choose one: click <strong>Configure Options</strong> to add analytics tags (recommended), or click <strong>Create Link Now</strong> to generate immediately.</> },
    { n: "4", body: <>Copy the generated Branch link.</> },
  ]}
/>

### Step 3 — Create Offer in TUNE

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>Navigate to <strong>Offers &gt; Create Offer</strong> in TUNE.</> },
    { n: "2", body: <>Paste the Branch link in the <strong>Default Offer URL</strong> field.</> },
    { n: "3", body: <>Select <strong>"Server Postback w/ Transaction ID"</strong> from the Conversion Tracking dropdown.</> },
  ]}
/>

#### Optional: Configure Post-Install Event Tracking

To track events beyond installs (e.g., purchases, registrations):

<StepList
  color="#b45309"
  steps={[
    { n: "1", body: <>Scroll to the <strong>Goals</strong> section.</> },
    { n: "2", body: <>Select <strong>"Enabled"</strong> from the Multiple Conversion Goals dropdown.</> },
    { n: "3", body: <>Name your default goal (typically "Install").</> },
    { n: "4", body: <>Add additional goals as needed for post-install events.</> },
    { n: "5", body: <>Complete remaining offer details (payout, description, etc.) and click <strong>Add Offer</strong>.</> },
  ]}
/>

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>💡</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Best Practice</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Set up post-install goals to measure user quality and lifetime value.</div>
</div>

***

## Integration: TUNE with Kochava

### About iOS 14+

No updates are required for offers tracked with Kochava. TUNE's postback tracking does not rely on IDFA for attribution.

### Step 1 — Enable Integration in Kochava

<StepList
  color="#7c3aed"
  steps={[
    { n: "1", body: <>Log in to your <strong>Kochava dashboard</strong>.</> },
    { n: "2", body: <>Select the desired <strong>Account</strong> and <strong>App</strong>.</> },
    { n: "3", body: <>Navigate to <strong>Apps & Assets &gt; Partner Configuration</strong>.</> },
    { n: "4", body: <>Click <strong>Add a Configuration</strong>.</> },
    { n: "5", body: <>Type <strong>"TUNE"</strong> as the Media Partner and select it from the dropdown.</> },
    { n: "6", body: <>Click <strong>Go</strong>.</> },
  ]}
/>

### Step 2 — Configure Install Tracking

<StepList
  color="#7c3aed"
  steps={[
    { n: "1", body: <>On the Postback configuration page, locate the <strong>Install Postback</strong> in the menu.</> },
    { n: "2", body: <>Click the dropdown and select <strong>Edit</strong>.</> },
    { n: "3", body: <>Enter your full TUNE tracking domain in the <strong>TUNE Tracking ID</strong> field (e.g., <code>demo.go2cloud.org</code> — include the full domain).</> },
    { n: "4", body: <>Click <strong>Save</strong>. The postback URL is automatically pre-configured by Kochava as part of the TUNE integration.</> },
  ]}
/>

### Step 3 — Create Tracker in Kochava

<StepList
  color="#7c3aed"
  steps={[
    { n: "1", body: <>Navigate to <strong>Campaign Manager</strong> for your app.</> },
    { n: "2", body: <>Click <strong>Add a Tracker</strong>.</> },
    { n: "3", body: <>Select <strong>TUNE</strong> as the Media Partner.</> },
    { n: "4", body: <>Configure tracker settings according to your campaign requirements and click <strong>Save</strong>.</> },
    { n: "5", body: <>Copy the <strong>Click URL</strong> provided.</> },
  ]}
/>

### Step 4 — Configure Offer in TUNE

<StepList
  color="#7c3aed"
  steps={[
    { n: "1", body: <>Log in to your <strong>TUNE platform</strong> and navigate to <strong>Offers &gt; Create Offer</strong>.</> },
    { n: "2", body: <>Paste the Kochava Click URL into the <strong>Default Offer URL</strong> field.</> },
    { n: "3", body: <>Complete offer setup (payout, tracking settings, etc.) and click <strong>Add Offer</strong>.</> },
  ]}
/>

### Step 5 — Launch Campaign

Share this offer with your affiliate partners. Traffic will route through Kochava, which will measure installs and re-engagement while TUNE tracks affiliate attribution.

<div style={{ borderRadius: "12px", border: "1px solid #0369a133", borderLeft: "4px solid #0369a1", background: "#0369a10d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>💡</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#0369a1", textTransform: "uppercase", letterSpacing: "0.08em" }}>Advanced Tip</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Kochava supports re-engagement tracking. Configure post-install goals in TUNE to measure re-engagement campaign performance.</div>
</div>

***

## TUNE with Universal Links

Universal Links (iOS) and App Links (Android) allow users to open your app directly from web links, creating a seamless user experience. TUNE supports universal link generation for Branch and other platforms.

**How it works with Branch:**

<IntegrationSteps title="Universal Link Flow">
  <Step number="01" title="User clicks link" description="Universal link sends the user to the optimal destination — app or web." badge="Automatic" badgeColor="#34d399" />

  <Step number="02" title="Tracking click fires" description="Branch simultaneously fires a tracking click request to the affiliate URL." badge="Automatic" badgeColor="#34d399" />

  <Step number="03" title="Redirect followed" description="The redirect chain is followed to the final destination." badge="Automatic" badgeColor="#34d399" />

  <Step number="04" title="Parameters stored" description="Parameters including transaction_id are stored for conversion postbacks." badge="Required" badgeColor="#60a5fa" />
</IntegrationSteps>

### Configuring Universal Links in TUNE

<StepList
  color="#047857"
  steps={[
    { n: "1", body: <>When creating or editing an offer, navigate to the <strong>Links</strong> section.</> },
    { n: "2", body: <>Select your <strong>Universal Link Platform</strong> from the dropdown menu.</> },
    { n: "3", body: <>Configure the platform according to your setup (e.g., Branch).</> },
  ]}
/>

Once configured, tracking links generated throughout TUNE and via the Affiliate API will automatically use the proper universal link format.

**Benefits:** improved user experience with no browser redirect, higher conversion rates, better attribution accuracy, and support for deferred deep linking.

***

## Testing Your Integration

Before sending traffic to your offers, complete the following pre-launch checklist.

<IntegrationSteps title="Pre-Launch Checklist">
  <Step number="01" title="Test install flow" description="Click tracking link on a test device, install the app, and verify the install postback fires in TUNE." badge="Required" badgeColor="#f87171" />

  <Step number="02" title="Verify attribution" description="Check that conversions appear in TUNE with correct affiliate attribution and confirm the MMP dashboard shows a matching install count." badge="Required" badgeColor="#f87171" />

  <Step number="03" title="Test multiple scenarios" description="Cover iOS and Android devices, different traffic sources, and post-install events if configured." badge="Recommended" badgeColor="#fbbf24" />

  <Step number="04" title="Monitor initial traffic" description="Start with small volume, monitor discrepancies between TUNE and MMP reporting, and adjust attribution windows if needed." badge="Recommended" badgeColor="#fbbf24" />
</IntegrationSteps>

<div style={{ borderRadius: "12px", border: "1px solid #04785733", borderLeft: "4px solid #047857", background: "#0478570d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🎯</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.08em" }}>Success Metric</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Aim for >95% match rate between TUNE and MMP install counts within attribution windows.</div>
</div>

***

## Troubleshooting Common Issues

### Conversions Not Tracking

<div style={{ borderRadius: "12px", border: "1px solid #64748b33", borderLeft: "4px solid #64748b", background: "#64748b0d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔧</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#64748b", textTransform: "uppercase", letterSpacing: "0.08em" }}>Troubleshooting</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>
    <ul>
      <li>Verify <code>transaction\_id</code> is present in tracking URLs.</li>
      <li>Confirm postback URLs are configured correctly in your MMP.</li>
      <li>Check that "Enforce Tracking Protocol" is disabled if using AppsFlyer Advanced Privacy Mode.</li>
      <li>Test links in incognito/private browsing mode.</li>
    </ul>
  </div>
</div>

### Attribution Mismatches

**Possible causes:** attribution window settings differ between TUNE and MMP, multiple MMPs tracking the same user, or the click ID is not passing correctly.

**Solution:** Align attribution windows and verify parameter passing in test installs.

### Links Not Redirecting Correctly

<div style={{ borderRadius: "12px", border: "1px solid #64748b33", borderLeft: "4px solid #64748b", background: "#64748b0d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔧</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#64748b", textTransform: "uppercase", letterSpacing: "0.08em" }}>Troubleshooting</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>
    <ul>
      <li>Verify TUNE Network ID is correctly entered in MMP configuration.</li>
      <li>Confirm the tracking domain format matches requirements (with/without <code>https\://</code>).</li>
      <li>Check for URL encoding issues in generated links.</li>
    </ul>
  </div>
</div>

***

## Additional Resources

<FeatureGrid>
  <FeatureWhite icon="📖" title="TUNE Support Documentation" description="Full reference guides and support articles for TUNE platform users." href="https://support.tune.com" />

  <FeatureWhite icon="🛠️" title="TUNE API Reference" description="Developer documentation for TUNE's APIs and integrations." href="https://developers.tune.com" />

  <FeatureWhite icon="📱" title="Adjust Help Center" description="Documentation for Adjust dashboard configuration and tracker setup." href="https://help.adjust.com" />

  <FeatureWhite icon="🔍" title="AppsFlyer Support" description="Guides for AppsFlyer integrated partners and attribution configuration." href="https://support.appsflyer.com" />

  <FeatureWhite icon="🌿" title="Branch Help Center" description="Resources for Branch deep linking, ad formats, and partner management." href="https://help.branch.io" />

  <FeatureWhite icon="📐" title="Kochava Support" description="Campaign Manager documentation and partner configuration guides." href="https://support.kochava.com" />
</FeatureGrid>

<div style={{ borderRadius: "12px", border: "1px solid #02545033", borderLeft: "4px solid #025450", background: "#0254500d", padding: "16px 20px", marginBottom: "16px" }}>
  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "8px" }}>
    <span>🔧</span>
    <span style={{ fontSize: "11px", fontWeight: 700, color: "#025450", textTransform: "uppercase", letterSpacing: "0.08em" }}>Need Help?</span>
  </div>

  <div style={{ fontSize: "14px", color: "#374151", lineHeight: 1.7 }}>Contact <strong>TUNE Support</strong> for assistance with installation, configuration, or integration-specific questions.</div>
</div>
