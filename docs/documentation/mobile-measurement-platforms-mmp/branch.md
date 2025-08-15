---
title: Branch
deprecated: false
hidden: false
metadata:
  robots: index
---
# Branch-CJ Integration Guide

## Overview

This guide walks through integrating CJ tracking with Branch's mobile measurement platform (MMP). After completing this integration, you'll be able to track customer app installs and in-app events through CJ's affiliate network using Branch's deep linking and attribution capabilities.

## Prerequisites

Before starting the integration:

* **Branch Account**: Ensure you have admin access to your Branch dashboard
* **CJ Network Account**: Active CJ advertiser account with CIE (CJ Integration Engineer) support
* **Mobile App**: iOS and/or Android app with Branch SDK installed
* **Commission Structure**: Defined commission rates for installs and in-app events

## Step 1: Request Integration IDs from CJ

Contact your CJ Integration Engineer (CIE) with the following information:

1. **Events for Commission**
   * App installs
   * Specific in-app events (e.g., purchases, registrations, subscriptions)

2. **Attribution Requirements**
   * Confirm attribution windows for each event type
   * Define commission structure for new vs. existing users

Your CIE will provide:

* **CJ Enterprise ID**: Your unique company identifier
* **Action IDs**: Specific identifiers for each trackable event type

> **📋 Note**: Keep these IDs secure and readily accessible during the integration process.

## Step 2: Access CJ's Affiliate Template in Branch

### Navigate to Partner Management

1. Log into your Branch dashboard
2. Navigate to **Ads > Partner Management**
3. Search for "CJ Affiliate" in the partner directory
4. Select the CJ Affiliate integration

!INSERT IMAGE HERE: Branch dashboard navigation to Partner Management!

### Choose CJ's Affiliate Template

1. Select **CJ Affiliate Template** from the available partner options
2. Input your CIE-provided **CJ Enterprise ID** in the designated field
3. Verify the Enterprise ID matches exactly what your CIE provided

!INSERT IMAGE HERE: CJ Affiliate Template selection screen with Enterprise ID field!

## Step 3: Configure Integration Settings

### First-Time Integration

If you're enabling CJ for the first time:

* The template automatically configures to send CJ server-to-server (s2s) calls
* Proceed directly to postback configuration

### Existing Integration Updates

If you completed integration before November 2020 and need to update tracking:

> **⚠️ Important**: Follow these steps carefully to avoid losing existing configurations.

1. **Document Current Settings**:
   * Navigate to **Ads > Partner Management**
   * Search for "CJ Affiliate"
   * **Record all enabled postbacks** - you'll need to re-enable them later

2. **Reset Integration**:
   * Click **Reset all settings**
   * Confirm the reset action

3. **Re-enable Integration**:
   * Click **Save and Enable** to refresh the integration
   * Re-add your previously enabled postbacks using your documented list

> **⚠️ Warning**: If CJ provides custom parameter mapping (non-standard parameter names or JSON data passing), this functionality will no longer be available after resetting your template. Contact your CIE before proceeding if you use custom mappings.

!INSERT IMAGE HERE: Reset integration workflow screens!

## Step 4: Configure Postback Settings

### Enable Event Postbacks

1. **Select Events**: Check the checkbox next to each event you want to send to CJ
2. **Input Action IDs**: For each enabled event, enter the CIE-provided Action ID
3. **Verify Configuration**: Double-check that Action IDs match your CIE documentation

!INSERT IMAGE HERE: Postback configuration screen showing enabled events and Action ID fields!

### Supported Event Types

Common events available for CJ tracking:

| Event Type        | Branch Event Name | Description                         |
| ----------------- | ----------------- | ----------------------------------- |
| **Install**       | install           | App installation events             |
| **Purchase**      | purchase          | In-app purchase transactions        |
| **Registration**  | sign\_up          | User account creation               |
| **Subscription**  | subscribe         | Subscription activation             |
| **Custom Events** | \[custom\_name]   | Business-specific conversion events |

> **💡 Best Practice**: Start with core conversion events (installs, purchases) before adding additional tracking events.

!INSERT IMAGE HERE: Event selection interface with Action ID input fields!

## Step 5: Create Attribution Links

### Link Format Selection

1. Navigate to the **Link Setup** section
2. Choose your preferred link format from available options:
   * **Standard Branch Link**: Basic attribution tracking
   * **Custom Domain**: Branded link appearance
   * **Universal Link**: iOS-optimized deep linking

!INSERT IMAGE HERE: Link format selection interface!

### Link Configuration

1. **Create Link Name**: Enter a descriptive name for tracking purposes
2. **Select Ad Partner**: Choose "CJ" from the partner dropdown
3. **Add Analytics Parameters**: Include any additional tracking parameters needed for your analytics setup

!INSERT IMAGE HERE: Link creation form with name field and CJ partner selection!

### Advanced Analytics Parameters

Configure additional parameters to enhance tracking accuracy:

```
Custom Parameters (Optional):
- Campaign ID: [your_campaign_id]
- Channel: [affiliate_marketing]
- Feature: [cj_integration]
- Stage: [conversion]
```

!INSERT IMAGE HERE: Analytics parameters configuration screen!

### Generate and Share Links

1. Click **Create Link** to generate your attribution URL
2. **Copy the generated link**
3. **Provide the link to your CJ Integration Engineer** for testing and validation

The link will follow this format:

```
https://[your-app].app.link/[unique-identifier]?[parameters]
```

!INSERT IMAGE HERE: Generated link display with copy functionality!

## Step 6: Test Your Integration

### Pre-Testing Checklist

Before beginning tests, verify:

* [ ] CJ Enterprise ID is correctly entered
* [ ] All required Action IDs are configured
* [ ] Attribution links are generated and accessible
* [ ] Branch SDK is properly implemented in your app

### Testing Process

Perform comprehensive testing for both iOS and Android platforms:

#### Install Testing

1. **Fresh Install Test**:
   * Use the CJ-provided test link
   * Perform a clean app installation
   * Verify postback delivery with your CIE

2. **Attribution Verification**:
   * Confirm proper attribution to CJ partner
   * Check install event fires correctly
   * Validate revenue attribution (if applicable)

### Testing Documentation

Document your test results:```
Test Results Template:
```

* Device: \[iOS/Android version]
  * Test Link: \[CJ test URL used]
    * Events Tested: \[list of events]
      * Results: \[success/failure for each]
        * Timestamps: \[when tests occurred]
          * Issues: \[any problems encountered]```
            ```

### Validation with CJ



1. **Share Test Results**: Send documentation to your CIE
   2. **Confirm Postback Receipt**: CIE verifies successful data transmission
      3. **Address Issues**: Work with CIE to resolve any tracking problems
         4. **Production Approval**: Receive CIE confirmation before going live

## Step 7: Go Live and Monitor



### Launch Checklist

Before launching your integration:

* [ ] All tests passed successfully
  * [ ] CIE confirmed postback receipt
    * [ ] Production links are configured
      * [ ] Monitoring systems are in place
        * [ ] Team training completed

### Ongoing Monitoring

Monitor these key metrics post-launch:&#x20;&#x20;

\| Metric | Monitoring Frequency | Alert Threshold |
\|--------|---------------------|-----------------|
\| \*\*Postback Delivery Rate\*\* | Daily | \<95% delivery |
\| \*\*Attribution Accuracy\*\* | Weekly | Variance >5% |
\| \*\*Revenue Tracking\*\* | Daily | Missing revenue data |
\| \*\*Link Performance\*\* | Daily | Broken or slow links |


## Troubleshooting



### Common Issues and Solutions

\| Issue | Symptoms | Solution |&#x20;&#x20;
\|-------|----------|----------|
\| \*\*No Postbacks Received\*\* | CJ reports no data | • Verify Enterprise ID accuracy\<br>• Check Action IDs match CIE specs\<br>• Confirm Branch SDK implementation |
\| \*\*Incorrect Attribution\*\* | Events attributed to wrong source | • Verify link configuration\<br>• Check attribution window settings\<br>• Review SDK integration |
\| \*\*Missing Revenue Data\*\* | Events fire without revenue | • Confirm revenue parameter passing\<br>• Verify Branch event structure\<br>• Check data mapping configuration |
\| \*\*Link Errors\*\* | Links don't redirect properly | • Test link functionality\<br>• Verify app store configurations\<br>• Check deep link handling |
\| \*\*Template Reset Issues\*\* | Lost custom configurations | • Contact CIE immediately\<br>• Provide pre-reset configuration backup\<br>• May require custom integration rebuild |


### Debug Mode Testing

Enable Branch debug mode for detailed troubleshooting:```javascript
// iOS Debug Mode
[Branch setDebug];

// Android Debug Mode
Branch.enableDebugMode();
```

### CIE Escalation Process

When to contact your CJ Integration Engineer:

1. **Immediate Contact**: No postbacks received after 24 hours
   2. **Priority Contact**: Revenue tracking discrepancies >10%
      3. **Standard Contact**: General configuration questions
         4. **Scheduled Contact**: Monthly performance reviews

## Best Practices



### Integration Optimization



1. **Event Prioritization**: Focus on high-value conversion events first
   2. **Attribution Windows**: Align Branch and CJ attribution periods
      3. **Link Management**: Use descriptive naming conventions for easy tracking
         4. **Documentation**: Maintain detailed records of all configurations

### Performance Optimization



1. **Regular Testing**: Monthly validation tests ensure continued accuracy
   2. **Data Quality**: Monitor for unusual attribution patterns
      3. **SDK Updates**: Keep Branch SDK updated to latest stable version
         4. **Link Performance**: Regular link testing prevents broken user experiences

### Security Considerations



1. **Enterprise ID Protection**: Treat Enterprise ID as confidential
   2. **Link Security**: Monitor for unauthorized link usage
      3. **Data Privacy**: Ensure compliance with GDPR, CCPA requirements
         4. **Access Control**: Limit Branch dashboard access to necessary team members

## Advanced Configuration



### Custom Event Mapping

For complex event structures, work with your CIE to configure:

* Custom parameter mapping
  * Event data transformation
    * Advanced attribution logic
      * Multi-touch attribution models

### Integration with Other Platforms

Branch-CJ integration works alongside:

* **Google Analytics**: Enhanced attribution reporting
  * **Facebook Ads**: Cross-platform attribution
    * **Internal Analytics**: Custom event forwarding
      * **CRM Systems**: Lead attribution and revenue tracking

## Additional Resources



### Branch Documentation



* [Branch Universal Links Guide](https://help.branch.io/developers-hub/docs/ios-universal-links)
  * [Branch Attribution Methods](https://help.branch.io/developers-hub/docs/attribution-methods)
    * [Branch Postback Configuration](https://help.branch.io/developers-hub/docs/postback-configuration)

### CJ Resources



* [CJ Integration Support](https://support.cj.com/)
  * [CJ Technical Documentation](https://developers.cj.com/)
    * [CJ Network Publisher Guidelines](https://www.cj.com/publisher-guidelines)

### Testing Tools



* [Branch Dashboard Testing Suite](https://dashboard.branch.io/)
  * [Branch Link Validator](https://branch.io/resources/tools/link-validator)
    * [CJ Test Environment Access](https://support.cj.com/testing)

## FAQ



### General Questions

**Q: How long does the integration take?**
A: Typical integration takes 2-3 business days including testing and validation.**Q: Can I track both new and existing users?**
A: Yes, but attribution rules depend on your CJ program terms and Branch configuration.**Q: What happens if I need to change Action IDs?**
A: Contact your CIE to update Action IDs. Changes may require re-testing.

### Technical Questions

**Q: Does Branch-CJ integration support deep linking?**
A: Yes, Branch's deep linking works seamlessly with CJ attribution.**Q: Can I use custom domains with CJ links?**
A: Yes, configure custom domains in Branch settings before generating CJ links.**Q: How accurate is the attribution?**
A: Branch provides industry-leading attribution accuracy with proper SDK implementation.

## Support and Contact



### Branch Support



* **Branch Help Center**: [help.branch.io](https://help.branch.io)
  * **Developer Documentation**: [developers.branch.io](https://developers.branch.io)
    * **Community Forum**: [community.branch.io](https://community.branch.io)

### CJ Support



* **CJ Support Center**: [support.cj.com](https://support.cj.com)
  * **Integration Team**: Contact your assigned CIE
    * **Technical Documentation**: [developers.cj.com](https://developers.cj.com)