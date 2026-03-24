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

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <><strong>Module Not Appearing in Admin</strong> — Verify directory structure: <strong>app/code/CjPublicis/UniversalTag</strong>. Check file permissions (should be readable by web server user).</> },
    { n: "2", body: <><strong>Tracking Not Working</strong> — Confirm Content Security Policy includes required domains. Verify the cjdata parameter is accepted on landing pages. Check configuration values match those provided by CJ. Test in incognito mode to rule out browser caching.</> },
    { n: "3", body: <><strong>Installation Commands Failing</strong> — Ensure proper file permissions. Verify Magento version compatibility (2.0+). Check server resources and restart if needed. Review Magento log files: var/log/system.log and var/log/exception.log.</> },
  ]}
/>

<DynamicCodeBlock
  label="Bash"
  language="bash"
  snippet={`bin/magento setup:upgrade
bin/magento cache:flush`}
/>

# Getting Help

<StepList
  color="#025450"
  steps={[
    { n: "1", body: <>Contact your <strong>CJ Client Integration Engineer</strong> for custom configuration requirements, multiple action tracking setup, testing verification and troubleshooting, and commission calculation questions.</> },
  ]}
/>
