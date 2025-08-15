---
title: AppsFlyer
deprecated: false
hidden: false
metadata:
  robots: index
---
# AppsFlyer-CJ Integration Guide

&#x20;&#x20;

## Overview

This guide walks through integrating CJ tracking with AppsFlyer's mobile measurement platform (MMP). After completing this integration, you'll be able to track customer app installs and in-app events through CJ's affiliate network.

## Prerequisites

Before starting the integration:

* **AppsFlyer Account**: Ensure you have admin access to your AppsFlyer dashboard
* **CJ Network Account**: Active CJ advertiser account
* **Mobile App**: iOS and/or Android app with AppsFlyer SDK installed
* **Commission Structure**: Defined commission rates for installs and in-app events

## Step 1: Request Integration IDs from CJ

Contact CJ Support Center with the following information:

**Events for Commission**

* App installs
* Specific in-app events (e.g., purchases, registrations, subscriptions)

**Attribution Confirmation**

* Confirm you'll pay commissions for events from users with existing app installations
* Note: AppsFlyer defaults to new customer acquisition only unless `is_retargeting=true` is included

CJ will provide:

* CID (Company ID)
* Signature (Optional)
* Action IDs for each event type

## Step 2: Enable CJ Integration in AppsFlyer

&#x20;&#x20;

### Access Partner Marketplace

<br />

1. Navigate to **Collaboration > Partner Marketplace** in AppsFlyer
2. Search using CJ's PID: `cj_int`
3. Select the CJ integration

### Activate the Integration

For each app (iOS and Android):

1. Go to the **Integration** tab
2. Toggle **Activate partner** to ON
3. Navigate to **Active Integrations** and find CJ
4. Under **Permissions** tab, toggle **Ad network permissions** to ON

![](https://files.readme.io/683570475483913fb1516ee423d1f158573cd17b628eaf6b8dc5d54643d88303-AppsFlyer_8.jpg)

<br />

!INSERT IMAGE HERE!To add permissions to a specific user, use the [integrations@cj.com](mailto:integrations@cj.com)  email.> **💡 Tip**: Enabling view permissions allows CJ to assist with troubleshooting and optimization. For more details on partner permissions, see AppsFlyer's Help Center article [Set up an integrated partner](https://support.appsflyer.com/hc/en-us/articles/4410395957521-Set-up-an-integrated-partner#permissions-tab)

<br />

## Step 3: Configure Postback Settings

&#x20;&#x20;

### Important: Disable Advanced Privacy

CJ's integration currently doesn't support Advanced Privacy for iOS 14.5+ users. Follow these instructions for disabling Advanced Privacy:

1. Locate **Advanced Privacy** settings
   2. Toggle to **OFF**
      3. To toggle Advanced Privacy off, the App Settings must have Aggregated Advanced Privacy off. Contact your AppsFlyer account administrator if you lack permissions!INSERT IMAGE HERE!> **⚠️ Warning**: With Advanced Privacy ON, user-level data and fraud reports won't be available for non-consenting iOS users. Learn more about [Aggregated Advanced Privacy framework](https://support.appsflyer.com/hc/en-us/articles/360018515798-Aggregated-Advanced-Privacy-framework#controlling-aap)
   <br />

### General Settings Configuration

| Enter the CJ-provided IDs: | Field                            | Value                                         | Description         |
| :------------------------- | :------------------------------- | :-------------------------------------------- | :------------------ |
| **CID**                    | \[CJ-provided value]             | Your unique CJ Company ID                     |                     |
| **Action ID (Type)**       | \[CJ-provided Install Action ID] | Identifies app install events, provided by CJ |                     |
| **Signature**              | \[CJ-provided value - Optional]  | Additional security parameter provided by CJ  |                     |
| **Event Name**             | Install                          | Keep as default                               |                     |
| **Sending Option**         | This partner only                | Keep as default                               | !INSERT IMAGE HERE! |

!INSERT IMAGE HERE!

### In-App Event Configuration

&#x20;&#x20;

1. **Add CJ IDs**: Enter the same CID and Signature (if applicable)
   2. **Enable Postbacks**:
   * Toggle **In-app event postback** to ON
     * Set postback window ≥ your CJ Program Terms' Action Referral Period> **Best Practice**: Use a longer window in AppsFlyer and control the actual referral period in CJ Program Terms
       3. | **Add Events**: Click **Add Event** for each in-app event: | Field                                     | Configuration |
          | :--------------------------------------------------------- | :---------------------------------------- | :------------ |
          | **AppsFlyer event**                                        | Select from dropdown (e.g., af\_purchase) |               |
          | **Mapped to partner event**                                | Enter CJ-provided Action ID               |               |
          | **For users from**                                         | This partner only                         |               |
          | **Including**                                              | Values & revenue                          |               |

          4. Click **Save Integration**!INSERT IMAGE HERE!

## Step 4: Generate Attribution Link

&#x20;&#x20;

### Create OneLink

&#x20;&#x20;

1. Navigate to the **Attribution link** tab
   2. Select **Use OneLink** under attribution link type
      3. Copy the URL from **Click attribution link** field
         4. Send this URL to your CJ Integration teamThe CJ team will:
   * Add necessary attribution parameters
     * Include retargeting parameters if needed
       * Provide test links for validation> **📱 Note**: OneLink ensures proper routing to desktop web, in-app, or app stores based on user context. For detailed information, see [Attribution link structure and parameters](https://support.appsflyer.com/hc/en-us/articles/207447163-Attribution-link-structure-and-parameters)

## Step 5: Test Your Integration

&#x20;&#x20;

### Testing Checklist

Perform these tests for both iOS and Android:

1. **Install Test**
   * Use the CJ-provided test link
     * Complete a fresh app install
       * Verify postback receipt with CJ team
         2. **In-App Event Tests**
         * Trigger each configured event
           * Confirm revenue values pass correctly
             * Validate attribution windows

### Verification Process

&#x20;&#x20;

1. Complete all test scenarios
   2. Document test results including:
   * Device types used
     * Event timestamps
       * Any error messages
         3. Notify CJ Integration team
            4. CJ confirms postback receipt from AppsFlyer> **📖 Note**: For comprehensive testing guidance, see AppsFlyer's article on [testing integrated partners](https://support.appsflyer.com/hc/en-us/articles/4410395957521-Set-up-an-integrated-partner#test-the-integration)
         <br />

## Troubleshooting

&#x20;&#x20;

### Common Issues and Solutions

&#x20;&#x20;

\| Issue | Solution ||-------|----------|
\| **No postbacks received** | • Verify Advanced Privacy is OFF\<br>• Check CID and Action IDs are correct\<br>• Confirm integration is activated |
\| **Missing revenue data** | • Ensure "Values & revenue" is selected\<br>• Verify SDK is passing revenue parameters |
\| **Attribution window errors** | • Check CJ Program Terms referral period\<br>• Ensure AppsFlyer window ≥ CJ window |
\| **iOS tracking issues** | • Confirm Advanced Privacy is disabled\<br>• Check iOS SDK implementation |
\| **Global consent permissions for iOS** | • Configure AppsFlyerConsent for DMA/GDPR compliance\<br>• Verify user consent status is properly passed to AppsFlyer SDK\<br>• Ensure ATT (App Tracking Transparency) permissions are also configured |
\| **Test device whitelisting issues** | • Register test devices in AppsFlyer to prevent repeated installs being recorded as reinstalls\<br>• Use "My IDFV by AppsFlyer" or "My Device ID by AppsFlyer" apps to get device IDs\<br>• Add device IDs to AppsFlyer's test whitelist\<br>• See [Registering test devices](\[https://support.appsflyer.com/hc/en-us/articles/207031996-Registering-test-devices]\(https://support.appsflyer.com/hc/en-us/articles/207031996-Registering-test-devices\))  for detailed instructions |

## Best Practices

&#x20;&#x20;

### Optimization Tips

&#x20;&#x20;

1. **Event Selection**: Focus on high-value events that align with your business goals
   2. **Attribution Windows**: Start with standard 30-day windows and adjust based on user behavior
      3. **Revenue Tracking**: Always include revenue data for accurate ROI calculation
         4. **Regular Testing**: Test the integration after making any updates to your app or settings to ensure everything continues working as expected

## Additional Resources

&#x20;&#x20;

* [AppsFlyer: Set up an integrated partner](https://support.appsflyer.com/hc/en-us/articles/4410395957521-Set-up-an-integrated-partner)
  * [AppsFlyer: Attribution link structure and parameters](https://support.appsflyer.com/hc/en-us/articles/207447163-Attribution-link-structure-and-parameters)
    * [AppsFlyer: Aggregated Advanced Privacy framework](https://support.appsflyer.com/hc/en-us/articles/360018515798-Aggregated-Advanced-Privacy-framework)
      * [CJ Support Center](https://support.cj.com/)

## Metadata Description

**Meta Description**: "AppsFlyer-CJ integration guide. Set up affiliate tracking, configure postbacks, test mobile app events. Step-by-step instructions included."**Keywords**: appsflyer cj integration, cj appsflyer setup, appsflyer affiliate tracking, appsflyer postback, in-app events cj, integrate cj with appsflyer, appsflyer cj not working, configure cj postbacks, test appsflyer cj, troubleshoot cj integration