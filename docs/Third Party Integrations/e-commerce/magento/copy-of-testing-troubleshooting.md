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
    { n: "1", body: "Notify your CJ Client Integration Engineer that you are ready to test." },
    { n: "2", body: "Clear browser data: Delete all cookies and cache, or use incognito mode." },
    { n: "3", body: "Use the test link: Navigate to the provided testing URL." },
  ]}
/>

# Troubleshooting: Common Issues

**Module Not Appearing in Admin**

Symptoms: CJ Affiliate module does not show in Module Manager. Verify directory structure at app/code/CjPublicis/UniversalTag. Check file permissions (should be readable by web server user). Re-run installation commands:

<DynamicCodeBlock
  label="Bash"
  language="bash"
  snippet={`bin/magento setup:upgrade
bin/magento cache:flush`}
/>

**Tracking Not Working**

Symptoms: Conversions not appearing in CJ dashboard. Confirm Content Security Policy includes required domains. Verify the cjdata parameter is accepted on landing pages. Check configuration values match those provided by CJ. Test in incognito mode to rule out browser caching.

**Installation Commands Failing**

Symptoms: Error messages during bin/magento commands. Ensure proper file permissions. Verify Magento version compatibility (2.0+). Check server resources and restart if needed. Review Magento log files at var/log/system.log and var/log/exception.log.

# Getting Help

Contact your **CJ Client Integration Engineer** for custom configuration requirements, multiple action tracking setup, testing verification and troubleshooting, and commission calculation questions.
