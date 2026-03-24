---
title: Copy of Testing & Troubleshooting
deprecated: false
hidden: true
metadata:
  description: How to testing Magento plugin setup and troubleshooting
  keywords:
    - magento
    - testing
    - setup
    - testing setup
    - troubleshooting
    - issue
    - issues
    - help
  robots: index
---
# Important Limitations

<div
  style={{
    background: "rgba(255, 235, 238, 0.6)",
    border: "1px solid rgba(255, 107, 107, 0.2)",
    borderLeft: "3px solid #ff6b6b",
    borderRadius: "6px",
    padding: "14px 16px",
    margin: "8px 0 36px",
    display: "flex",
    flexDirection: "column",
    gap: "12px",
  }}
>
  <div>
    <div style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", marginBottom: "8px" }}>
      Before testing, be aware of these Magento-specific constraints:
    </div>
    <ul style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0, paddingLeft: "20px" }}>
      <li><strong>Cart-based discounts</strong>: Cannot be attributed to specific parameters due to Magento restrictions</li>
      <li><strong>Item-level discounts</strong>: May cause commission calculation discrepancies</li>
      <li><strong>Whole order discounts</strong>: Function normally (e.g., "5% off entire order")</li>
    </ul>
  </div>
  <div style={{ display: "flex", gap: "12px", alignItems: "flex-start", marginTop: "12px" }}>
    <span style={{ fontSize: "20px", flexShrink: 0, marginTop: "1px" }}>📘</span>
    <div>
      <div style={{ fontSize: "11px", fontWeight: 700, color: "#047857", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: "5px" }}>
        Note
      </div>
      <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0 }}>
        Contact your CJ Client Integration Engineer if you need item-level discount tracking.
      </p>
    </div>
  </div>
</div>

<br />

# Pre-Testing Setup

<br />

1. Notify your **CJ Client Integration Engineer** that you're ready to test.
2. Clear browser data: Delete all cookies and cache, or use incognito mode.
3. Use the test link: Navigate to the provided testing URL.

<br />

# Troubleshooting: Common Issues

<br />

<h3 style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", margin: "0 0 8px" }}>Module Not Appearing in Admin</h3>

<div style={{ marginBottom: "24px" }}>
  <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "4px" }}>Symptoms:</div>
  <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: "0 0 8px" }}>CJ Affiliate module doesn't show in Module Manager</p>

  <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "4px" }}>Solutions:</div>
  <ul style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0, paddingLeft: "20px" }}>
    <li><span>Verify directory structure: <code>app/code/CjPublicis/UniversalTag</code></span></li>
    <li>
      <span>Re-run installation commands:</span>
      <pre style={{ background: "#f3f4f6", padding: "8px", borderRadius: "4px", fontSize: "12px", margin: "8px 0" }}>
        bin/magento setup:upgrade{"\n"}        bin/magento cache:flush
      </pre>
    </li>
    <li><span>Check file permissions (should be readable by web server user)</span></li>
  </ul>
</div>

<h3 style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", margin: "0 0 8px" }}>Tracking Not Working</h3>

<div style={{ marginBottom: "24px" }}>
  <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "4px" }}>Symptoms:</div>
  <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: "0 0 8px" }}>Conversions not appearing in CJ dashboard</p>

  <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "4px" }}>Solutions:</div>
  <ul style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0, paddingLeft: "20px" }}>
    <li>Confirm Content Security Policy includes required domains</li>
    <li>Verify <code>cjdata</code> parameter acceptance on landing pages</li>
    <li>Check configuration values match those provided by CJ</li>
    <li>Test in incognito mode to rule out browser caching</li>
  </ul>
</div>

<h3 style={{ fontSize: "14px", fontWeight: 600, color: "#0f172a", margin: "0 0 8px" }}>Installation Commands Failing</h3>

<div style={{ marginBottom: "24px" }}>
  <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "4px" }}>Symptoms:</div>
  <p style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: "0 0 8px" }}>Error messages during <code>bin/magento</code> commands</p>

  <div style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", marginBottom: "4px" }}>Solutions:</div>
  <ul style={{ fontSize: "13px", color: "#0f172a", lineHeight: 1.65, margin: 0, paddingLeft: "20px" }}>
    <li>Ensure proper file permissions</li>
    <li>Verify Magento version compatibility (2.0+)</li>
    <li>Check server resources and restart if needed</li>
    <li>Review Magento log files: <code>var/log/system.log</code> and <code>var/log/exception.log</code></li>
  </ul>
</div>

<br />

# Getting Help

<br />

Contact your **CJ Client Integration Engineer** for:

* Custom configuration requirements
* Multiple action tracking setup
* Testing verification and troubleshooting
* Commission calculation questions

<br />