---
title: Copy of Installation Guide
deprecated: false
hidden: true
metadata:
  robots: index
---
# Installation Guide

Install and configure the CJ Affiliate plugin directly from your WordPress admin. No file uploads or custom code are required. The plugin activates conversion tracking automatically once your CJ credentials are entered.

---

## Steps at a Glance

> 📷 **Visual Suggestion:** Place a compact progress-indicator graphic here showing all 4 step labels in a horizontal timeline. This gives users an immediate orientation before diving into detail. A short screen-capture video (30–45 sec) of the full install flow — from Plugins → Add New through the Settings save — would also pair well here.

```jsx
<StepList
  color="#025450"
  steps={[
    {
      n: "1",
      body: (
        <>
          <strong>Access WordPress Admin</strong> — Open{" "}
          <code className="step-list__code">
            https://[yourstore.com]/wp-admin/
          </code>{" "}
          and log in as an <strong>Administrator</strong>.
        </>
      ),
    },
    {
      n: "2",
      body: (
        <>
          <strong>Navigate to Plugins</strong> — Click{" "}
          <code className="step-list__code">Plugins</code> in the sidebar,
          then select <code className="step-list__code">Add New</code>.
        </>
      ),
    },
    {
      n: "3",
      body: (
        <>
          <strong>Search &amp; Install</strong> — Search for{" "}
          <code className="step-list__code">CJ Affiliate</code> and install{" "}
          <strong>CJ Affiliate Network Integration</strong>.
        </>
      ),
    },
    {
      n: "4",
      body: (
        <>
          <strong>Activate &amp; Configure</strong> — Click{" "}
          <code className="step-list__code">Activate</code>, then enter your
          Action ID, Tag ID, and Enterprise ID in the plugin settings.
        </>
      ),
    },
  ]}
/>
```

---

## Installation Steps

### Step 1 — Access WordPress Admin

Open your web browser and navigate to your store's WordPress admin panel. You must be logged in as an **Administrator** to install plugins.

```
https://[yourstore.com]/wp-admin/
```

> ℹ️ **Admin Access Required**
> Only the **Administrator** role can install and activate plugins. Editor and Shop Manager roles do not have this permission by default.

> 📷 **Visual Suggestion:** Screenshot of the WordPress admin login screen with the URL bar visible, annotated to highlight the `/wp-admin/` path.

---

### Step 2 — Navigate to Plugins

From the WordPress admin sidebar, open the plugin installation screen.

1. In the left sidebar, click `Plugins`
2. Select `Add New` from the submenu

> 📷 **Visual Suggestion:** Screenshot of the WordPress sidebar with `Plugins → Add New` highlighted.

---

### Step 3 — Search & Install the Plugin

Use the WordPress plugin directory search bar to find the official CJ Affiliate plugin.

1. In the search bar, type `CJ Affiliate`
2. Locate the plugin: **CJ Affiliate Network Integration**
3. Click `Install Now` next to the correct plugin

> ⚠️ **Verify the Publisher**
> Confirm the plugin publisher is **CJ Affiliate** before installing. Several third-party plugins use similar names. The official plugin slug is `cj-affiliate-network-integration`.

> 📷 **Visual Suggestion:** Screenshot of the WordPress plugin search results page with the correct CJ Affiliate plugin card highlighted, including the publisher name and Install Now button.

---

### Step 4 — Activate the Plugin

After installation completes, activate the plugin to enable it on your store.

1. Click the `Activate` button
2. A **CJ Affiliate** menu item now appears in your WordPress admin sidebar

> ✅ **Plugin Active**
> Go to `Plugins → Installed Plugins` and confirm the CJ Affiliate plugin status shows **Active** before proceeding to configuration.

---

## Plugin Configuration

After activating the plugin, enter your CJ credentials in the plugin settings screen. All three values are required — conversion tracking will not function without them.

> 🔎 **Where to Find Your Credentials**
> Log in to **cj.com** and navigate to **Account Settings → Tracking Setup**. If you cannot locate these values, contact your **CJ Client Integration Engineer**.

> 📷 **Visual Suggestion:** Annotated screenshot of the CJ Affiliate plugin settings screen inside WordPress, with arrows pointing to each of the three credential fields (Action ID, Tag ID, Enterprise ID).

### Configuration Parameters

| Parameter | Description | Required |
|---|---|---|
| `Action ID` | Your CJ purchase action ID. Identifies the conversion event reported to CJ for each completed WooCommerce order. **Type:** Integer. Find it under **Account Settings → Tracking Setup** in your CJ account. | ✅ Required |
| `Tag ID` | Your CJ tracking tag ID. Used by the Universal Tag to attribute affiliate-driven traffic to your store. **Type:** Integer. | ✅ Required |
| `Enterprise ID` | Your CJ advertiser enterprise ID. Scopes all tracking activity to your specific advertiser account. **Type:** Integer. | ✅ Required |

> 💡 **Tip:** All three values are integers. If you receive a validation error after saving, confirm you have not included spaces, letters, or special characters in any field.

---

## Next Steps

Once the plugin is installed and configured, validate your setup before going live.

```jsx
<StepList
  color="#025450"
  steps={[
    {
      n: "1",
      body: (
        <>
          <strong>Validate Your Installation</strong> — Follow the{" "}
          <a href="/docs/how-to-validate-woocommerce-plugin-installation">
            WooCommerce plugin validation guide
          </a>{" "}
          to confirm tags are firing correctly.
        </>
      ),
    },
    {
      n: "2",
      body: (
        <>
          <strong>Troubleshooting &amp; QA</strong> — Encounter an issue?
          See the{" "}
          <a href="/docs/troubleshooting-qa-3">Troubleshooting &amp; QA</a>{" "}
          page for common solutions.
        </>
      ),
    },
  ]}
/>
```

---

## Component Definition

Paste the following into your readme.io **Custom Components** panel before using `<StepList>` on this page:

```jsx
export const StepList = ({ steps, color = "#92400e" }) => (
  <div className="step-list">
    {steps.map(({ n, body }, i, arr) => (
      <div key={n} className="step-list__item">
        <div className="step-list__indicator">
          <div
            className="step-list__circle"
            style={{
              background: `${color}14`,
              border: `1px solid ${color}33`,
            }}
          >
            <span className="step-list__number" style={{ color: color }}>
              {n}
            </span>
          </div>
          {i < arr.length - 1 && (
            <div
              className="step-list__connector"
              style={{ background: `${color}14` }}
            />
          )}
        </div>
        <div className="step-list__body">{body}</div>
      </div>
    ))}
  </div>
);
```
