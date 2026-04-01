---
title: Test
deprecated: false
hidden: true
metadata:
  robots: index
---
# Branch–CJ Affiliate Integration

Integrate CJ affiliate tracking with Branch's mobile measurement platform (MMP) to attribute app installs and in-app events through the CJ network using Branch deep linking.

---

## Overview

This integration connects CJ's affiliate network to Branch's attribution and deep linking platform via server-to-server (S2S) postbacks. Once complete, CJ publishers receive accurate credit for app installs and downstream in-app events, and commission payouts are calculated from verified, deduplicated data.

Three assets drive the integration:

- **CJ Enterprise ID** — your unique advertiser identifier within the CJ network
- **Action IDs** — event-level identifiers that map Branch events to CJ commission rules
- **Branch Attribution Links** — deep links shared with publishers that carry CJ tracking parameters

> 📘 **Before You Begin**
>
> Coordinate with your assigned **CJ Integration Engineer (CIE)** before starting. They provision the IDs in Step 1 and validate postback delivery in Step 6. Most integrations complete in **2–3 business days** including testing.

---

## Integration at a Glance

```jsx
<IntegrationSteps title="Branch–CJ Integration at a Glance">
  <Step
    number="01"
    title="Request IDs from CJ"
    description="Contact your CIE to receive your CJ Enterprise ID and Action IDs for each trackable event."
    badge="Start Here"
    badgeColor="#34d399"
  />
  <Step
    number="02"
    title="Access the CJ Affiliate Template in Branch"
    description="Navigate to Ads > Partner Management in your Branch dashboard and select the CJ Affiliate template."
    badge="Required"
    badgeColor="#34d399"
  />
  <Step
    number="03"
    title="Configure Integration Settings"
    description="Enter your CJ Enterprise ID. If you integrated before November 2020, reset and re-enable the template first."
    badge="Required"
    badgeColor="#34d399"
  />
  <Step
    number="04"
    title="Configure Postback Settings"
    description="Enable event postbacks and enter the CIE-provided Action ID for each event type you want to track."
    badge="Required"
    badgeColor="#34d399"
  />
  <Step
    number="05"
    title="Create Attribution Links"
    description="Generate Branch attribution links and provide them to your CIE for publisher distribution."
    badge="Required"
    badgeColor="#34d399"
  />
  <Step
    number="06"
    title="Test the Integration"
    description="Run install and in-app event tests on iOS and Android. Confirm postback receipt with your CIE."
    badge="Required"
    badgeColor="#34d399"
  />
  <Step
    number="07"
    title="Go Live and Monitor"
    description="Launch with production links and monitor postback delivery rate, attribution accuracy, and revenue data."
    badge="Required"
    badgeColor="#34d399"
  />
</IntegrationSteps>
```

---

## Prerequisites

| Requirement | Detail |
|---|---|
| **Branch Account** | Admin access to your Branch dashboard |
| **CJ Network Account** | Active CJ advertiser account with CIE support assigned |
| **Mobile App** | iOS and/or Android app with Branch SDK installed |
| **Commission Structure** | Defined commission rates for installs and in-app events |

---

## Step 1 — Request IDs from CJ

Contact your CIE and provide the following:

**Events for commissioning**
- App installs
- Specific in-app events (e.g., purchases, registrations, subscriptions)

**Attribution requirements**
- Attribution windows per event type
- Commission rules for new vs. returning users

Your CIE will return:
- **CJ Enterprise ID** — your unique company identifier in the CJ network
- **Action IDs** — one per trackable event type

> 🔒 **Security Note**
>
> Treat your CJ Enterprise ID as a credential. Limit access to team members who administer the Branch dashboard.

---

## Step 2 — Access the CJ Affiliate Template in Branch

Navigate to the CJ Affiliate partner in your Branch dashboard.

```jsx
<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Log into your <strong>Branch dashboard</strong>.</> },
    { n: "2", body: <>Navigate to <strong>Ads &gt; Partner Management</strong>.</> },
    { n: "3", body: <>Search for <code className="step-list__code">CJ Affiliate</code> in the partner directory.</> },
    { n: "4", body: <>Select <strong>CJ Affiliate Template</strong> from the available partner options.</> },
    { n: "5", body: <>Enter your CIE-provided <strong>CJ Enterprise ID</strong> in the designated field and verify it matches exactly.</> },
  ]}
/>
```

> 📷 **Screenshot:** Branch dashboard — Ads > Partner Management search results showing CJ Affiliate.

> 📷 **Screenshot:** CJ Affiliate Template selection screen with the Enterprise ID input field highlighted.

---

## Step 3 — Configure Integration Settings

### First-Time Integration

If this is your first CJ integration in Branch, the template automatically configures S2S postback delivery. Proceed to [Step 4](#step-4--configure-postback-settings).

### Updating a Pre-November 2020 Integration

If you completed the original integration before November 2020, reset the template before proceeding.

> ⚠️ **Warning**
>
> If CJ provided **custom parameter mapping** for your integration (non-standard parameter names or JSON data passing), that configuration will not survive a reset. Contact your CIE before resetting to discuss your options.

```jsx
<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Navigate to <strong>Ads &gt; Partner Management</strong> and search for <code className="step-list__code">CJ Affiliate</code>.</> },
    { n: "2", body: <><strong>Record all currently enabled postbacks</strong> — you will need to re-add them after the reset.</> },
    { n: "3", body: <>Click <strong>Reset all settings</strong> and confirm the action.</> },
    { n: "4", body: <>Click <strong>Save and Enable</strong> to refresh the integration.</> },
    { n: "5", body: <>Re-add each postback from your documented list.</> },
  ]}
/>
```

> 📷 **Screenshot:** Reset integration workflow — Reset all settings confirmation dialog and the Save and Enable button.

---

## Step 4 — Configure Postback Settings

### Supported Event Types

```jsx
<ExpandableParamTable
  params={[
    {
      name: "install",
      description: "App installation event. Fires when a user installs the app through a CJ affiliate link.",
      required: "Required",
      expandable: false,
    },
    {
      name: "purchase",
      description: "In-app purchase transaction. Pass revenue values to enable commission calculation.",
      required: "Required",
      details: {
        type: "String",
        note: "Ensure your Branch event passes the revenue parameter. Missing revenue data breaks commission calculation.",
      },
    },
    {
      name: "sign_up",
      description: "User account creation / registration event.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "subscribe",
      description: "Subscription activation event.",
      required: "Optional",
      expandable: false,
    },
    {
      name: "[custom_name]",
      description: "Business-specific conversion event. Work with your CIE to define the event name and commission rule.",
      required: "Optional",
      expandable: false,
    },
  ]}
/>
```

### Enable Postbacks

```jsx
<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>In the postback configuration screen, <strong>check the checkbox</strong> next to each event you want to send to CJ.</> },
    { n: "2", body: <>For each enabled event, enter the <strong>Action ID</strong> provided by your CIE.</> },
    { n: "3", body: <>Verify each Action ID matches your CIE documentation exactly — mismatches prevent postback delivery.</> },
  ]}
/>
```

> 💡 **Best Practice**
>
> Start with core conversion events — `install` and `purchase` — before enabling additional event types. This limits debugging scope during initial validation.

> 📷 **Screenshot:** Postback configuration screen showing enabled events and Action ID input fields.

---

## Step 5 — Create Attribution Links

### Link Format Options

| Format | Best For |
|---|---|
| **Standard Branch Link** | Default attribution tracking |
| **Custom Domain** | Branded link appearance for publisher campaigns |
| **Universal Link** | iOS-optimized deep linking |

### Create and Share the Link

```jsx
<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Navigate to the <strong>Link Setup</strong> section in Branch.</> },
    { n: "2", body: <>Choose your preferred <strong>link format</strong> from the available options.</> },
    { n: "3", body: <>Enter a <strong>descriptive link name</strong> for tracking purposes.</> },
    { n: "4", body: <>Select <strong>CJ</strong> from the Ad Partner dropdown.</> },
    { n: "5", body: <>Add any additional <strong>analytics parameters</strong> needed for your reporting setup.</> },
    { n: "6", body: <>Click <strong>Create Link</strong> and copy the generated attribution URL.</> },
    { n: "7", body: <><strong>Provide the link to your CIE</strong> for testing, validation, and publisher distribution.</> },
  ]}
/>
```

Generated links follow this format:

```
https://[your-app].app.link/[unique-identifier]?[parameters]
```

**Optional analytics parameters:**

```
campaign=[your_campaign_id]
channel=affiliate_marketing
feature=cj_integration
stage=conversion
```

> 📷 **Screenshot:** Branch link creation form with CJ selected as the Ad Partner and the generated link displayed.

---

## Step 6 — Test the Integration

Complete testing on both iOS and Android before going live. Share results with your CIE for postback validation.

### Pre-Testing Checklist

- [ ] CJ Enterprise ID entered correctly in Branch
- [ ] All required Action IDs configured
- [ ] Attribution links generated and accessible
- [ ] Branch SDK correctly implemented in the app

### Install Testing

```jsx
<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Use the <strong>CJ-provided test link</strong> to initiate a clean app install.</> },
    { n: "2", body: <>Confirm the install event fires and attributes correctly to the CJ partner in Branch.</> },
    { n: "3", body: <>Verify postback delivery with your CIE and confirm revenue attribution if applicable.</> },
  ]}
/>
```

### In-App Event Testing

```jsx
<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Trigger each configured in-app event on the test device.</> },
    { n: "2", body: <>Verify event data reaches CJ systems and revenue values pass accurately.</> },
    { n: "3", body: <>Test events both within and outside attribution windows to confirm window enforcement.</> },
  ]}
/>
```

### Enable Debug Mode

Use Branch's debug mode to capture detailed event logs during testing.

```javascript
// iOS
[Branch setDebug];

// Android
Branch.enableDebugMode();
```

### Document and Submit Test Results

```
Device:         [iOS/Android version]
Test Link:      [CJ test URL used]
Events Tested:  [list of events]
Results:        [pass/fail per event]
Timestamps:     [when each test ran]
Issues:         [any problems encountered]
```

Send this documentation to your CIE. CIE confirms successful postback receipt and approves production launch.

---

## Step 7 — Go Live and Monitor

### Launch Checklist

- [ ] All tests passed and CIE has confirmed postback receipt
- [ ] Production attribution links configured
- [ ] Monitoring alerts active
- [ ] Team trained on dashboard and escalation process

### Post-Launch Monitoring

```jsx
<AdvancedTable
  data={[
    { "Metric": "Postback Delivery Rate", "Frequency": "Daily", "Alert Threshold": "< 95% delivery" },
    { "Metric": "Attribution Accuracy", "Frequency": "Weekly", "Alert Threshold": "Variance > 5%" },
    { "Metric": "Revenue Tracking", "Frequency": "Daily", "Alert Threshold": "Missing revenue data" },
    { "Metric": "Link Performance", "Frequency": "Daily", "Alert Threshold": "Broken or slow links" },
  ]}
/>
```

---

## Troubleshooting

```jsx
<AdvancedTable
  data={[
    {
      "Issue": "No Postbacks Received",
      "Symptoms": "CJ reports no data after 24 hours",
      "Resolution": "Verify Enterprise ID accuracy. Confirm Action IDs match CIE specs. Check Branch SDK implementation."
    },
    {
      "Issue": "Incorrect Attribution",
      "Symptoms": "Events attributed to wrong source",
      "Resolution": "Verify link configuration. Review attribution window settings. Re-check SDK integration."
    },
    {
      "Issue": "Missing Revenue Data",
      "Symptoms": "Events fire but revenue is absent",
      "Resolution": "Confirm revenue parameter passes through Branch event. Check data mapping configuration."
    },
    {
      "Issue": "Link Errors",
      "Symptoms": "Links fail to redirect",
      "Resolution": "Test link functionality. Verify app store configurations. Check deep link handling in-app."
    },
    {
      "Issue": "Lost Custom Mappings After Reset",
      "Symptoms": "Non-standard parameter data no longer passes to CJ",
      "Resolution": "Contact your CIE immediately. Provide your pre-reset configuration backup. A custom integration rebuild may be required."
    },
  ]}
/>
```

### CIE Escalation Guide

| Urgency | Condition | Action |
|---|---|---|
| **Immediate** | No postbacks after 24 hours | Contact CIE now |
| **Priority** | Revenue discrepancies > 10% | Contact CIE same day |
| **Standard** | General configuration questions | Submit via CJ Support |
| **Scheduled** | Performance reviews | Monthly cadence |

---

## Best Practices

**Attribution windows** — Align Branch and CJ attribution periods to prevent discrepancies between platforms.

**Link naming** — Use descriptive, consistent naming conventions (e.g., `cj-[campaign]-[date]`) so links are easy to identify in reports.

**SDK versions** — Keep the Branch SDK updated to the latest stable release. Outdated SDKs are a common source of attribution and postback errors.

**Regular testing** — Run monthly validation tests to catch drift before it affects commission payments.

**Access control** — Limit Branch dashboard access to team members who need it. Treat the Enterprise ID as a credential.

**Data privacy** — Ensure your CJ and Branch configurations comply with GDPR, CCPA, and any other applicable privacy regulations.

---

## Advanced Configuration

For complex event structures, work with your CIE to configure:

- Custom parameter mapping and event data transformation
- Advanced attribution logic and multi-touch attribution models
- Integration with Google Analytics, Facebook Ads, CRM systems, or internal analytics pipelines

---

## Resources

```jsx
<FeatureGrid>
  <FeatureWhite
    icon="🌿"
    title="Branch Universal Links"
    description="Configure iOS Universal Links for seamless app-to-web attribution."
    href="https://help.branch.io/developers-hub/docs/ios-universal-links"
  />
  <FeatureWhite
    icon="📊"
    title="Branch Attribution Methods"
    description="Understand how Branch attributes installs and events across channels."
    href="https://help.branch.io/developers-hub/docs/attribution-methods"
  />
  <FeatureWhite
    icon="📡"
    title="Branch Postback Configuration"
    description="Reference guide for configuring and debugging postback delivery."
    href="https://help.branch.io/developers-hub/docs/postback-configuration"
  />
  <FeatureWhite
    icon="🔧"
    title="CJ Technical Documentation"
    description="CJ developer resources including API references and integration guides."
    href="https://developers.cj.com/"
  />
  <FeatureWhite
    icon="🧪"
    title="Branch Link Validator"
    description="Test and debug attribution links before sharing with publishers."
    href="https://branch.io/resources/tools/link-validator"
  />
  <FeatureWhite
    icon="💬"
    title="CJ Support Center"
    description="Reach CJ support for account, integration, and technical questions."
    href="https://support.cj.com/"
  />
</FeatureGrid>
```

---

## FAQ

**How long does the full integration take?**
Typically 2–3 business days, including CIE coordination, testing, and production approval.

**Can I track both new and existing users?**
Yes. Attribution rules for new vs. returning users depend on your CJ program terms and Branch configuration. Confirm the logic with your CIE.

**What happens if I need to change an Action ID after going live?**
Contact your CIE to update the Action ID in the CJ system, then update the corresponding postback in Branch. Re-testing is strongly recommended before treating new data as reliable.

**Does this integration support deep linking?**
Yes. Branch deep linking works seamlessly alongside CJ affiliate attribution.

**Can I use a custom domain for CJ attribution links?**
Yes. Configure your custom domain in Branch settings before generating CJ links.

**How accurate is the attribution?**
Branch provides industry-leading attribution accuracy when the SDK is correctly implemented and postbacks are validated by the CIE before launch.

---

## Support

| Resource | Link |
|---|---|
| Branch Help Center | [help.branch.io](https://help.branch.io) |
| Branch Developer Docs | [developers.branch.io](https://developers.branch.io) |
| Branch Community | [community.branch.io](https://community.branch.io) |
| CJ Support Center | [support.cj.com](https://support.cj.com) |
| CJ Developer Docs | [developers.cj.com](https://developers.cj.com) |
| Your CIE | Contact your assigned CJ Integration Engineer directly |