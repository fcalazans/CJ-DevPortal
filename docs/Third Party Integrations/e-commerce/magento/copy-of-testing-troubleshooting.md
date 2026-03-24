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

<SectionWhite anchor="plugin">
  Before testing, be aware of these Magento-specific constraints:

  * **Cart-based discounts**: Cannot be attributed to specific parameters due to Magento restrictions
  * **Item-level discounts**: May cause commission calculation discrepancies
  * **Whole order discounts**: Function normally (e.g., "5% off entire order")

  > 📘 **Note**
  >
  > Contact your CJ Client Integration Engineer if you need item-level discount tracking.
</SectionWhite>

# Pre-Testing Setup

<SectionWhite>
  1. **Notify your CJ Client Integration Engineer** that you're ready to test
  2. **Clear browser data**: Delete all cookies and cache, or use incognito mode
  3. **Use the test link**: Navigate to the provided testing URL
</SectionWhite>

# Troubleshooting: Common Issues

<SectionWhite>
  #### Module Not Appearing in Admin

  **Symptoms**: CJ Affiliate module doesn't show in Module Manager

  **Solutions**:

  * Verify directory structure: `app/code/CjPublicis/UniversalTag`
  * Re-run installation commands:
    ```bash
    bin/magento setup:upgrade
    bin/magento cache:flush
    ```
  * Check file permissions (should be readable by web server user)

  #### Tracking Not Working

  **Symptoms**: Conversions not appearing in CJ dashboard

  **Solutions**:

  * Confirm Content Security Policy includes required domains
  * Verify `cjdata` parameter acceptance on landing pages
  * Check configuration values match those provided by CJ
  * Test in incognito mode to rule out browser caching

  #### Installation Commands Failing

  **Symptoms**: Error messages during `bin/magento` commands

  **Solutions**:

  * Ensure proper file permissions
  * Verify Magento version compatibility (2.0+)
  * Check server resources and restart if needed
  * Review Magento log files: `var/log/system.log` and `var/log/exception.log`
</SectionWhite>

# Getting Help

<SectionWhite>
  Contact your **CJ Client Integration Engineer** for:

  * Custom configuration requirements
  * Multiple action tracking setup
  * Testing verification and troubleshooting
  * Commission calculation questions
</SectionWhite>

<br />