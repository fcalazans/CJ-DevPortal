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
<br />

<br />

# Important Limitations

<PreflightNote
  items={[
    "Cart-based discounts cannot be attributed to specific parameters due to Magento restrictions.",
    "Item-level discounts may cause commission calculation discrepancies.",
    "Whole order discounts function normally (e.g., 5% off entire order).",
    "Contact your CJ Client Integration Engineer if you need item-level discount tracking."
  ]}
/>

# Pre-Testing Setup

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Notify your <strong>CJ Client Integration Engineer</strong> that you are ready to test.</> },
    { n: "2", body: <><strong>Clear browser data</strong>: Delete all cookies and cache, or use incognito mode.</> },
    { n: "3", body: <><strong>Use the test link</strong>: Navigate to the provided testing URL.</> },
  ]}
/>

# Troubleshooting: Common Issues

## Module Not Appearing in Admin

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <><strong>Symptoms</strong>: CJ Affiliate module does not show in Module Manager.</> },
    { n: "2", body: <>Verify directory structure: <code>app/code/CjPublicis/UniversalTag</code></> },
    { n: "3", body: <>Re-run the installation commands below.</> },
    { n: "4", body: <>Check file permissions (should be readable by web server user).</> },
  ]}
/>

<DynamicCodeBlock label="Bash" language="bash" snippet={`bin/magento setup:upgrade\nbin/magento cache:flush`} />

## Tracking Not Working

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <><strong>Symptoms</strong>: Conversions not appearing in CJ dashboard.</> },
    { n: "2", body: <>Confirm Content Security Policy includes required domains.</> },
    { n: "3", body: <>Verify <code>cjdata</code> parameter acceptance on landing pages.</> },
    { n: "4", body: <>Check configuration values match those provided by CJ.</> },
    { n: "5", body: <>Test in incognito mode to rule out browser caching.</> },
  ]}
/>

## Installation Commands Failing

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <><strong>Symptoms</strong>: Error messages during <code>bin/magento</code> commands.</> },
    { n: "2", body: <>Ensure proper file permissions.</> },
    { n: "3", body: <>Verify Magento version compatibility (2.0+).</> },
    { n: "4", body: <>Check server resources and restart if needed.</> },
    { n: "5", body: <>Review Magento log files: <code>var/log/system.log</code> and <code>var/log/exception.log</code></> },
  ]}
/>

# Getting Help

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Contact your <strong>CJ Client Integration Engineer</strong> for custom configuration requirements.</> },
    { n: "2", body: <>Multiple action tracking setup.</> },
    { n: "3", body: <>Testing verification and troubleshooting.</> },
    { n: "4", body: <>Commission calculation questions.</> },
  ]}
/>
