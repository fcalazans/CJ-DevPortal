---
title: Finance
deprecated: false
hidden: true
icon: far fa-rectangle-history
metadata:
  robots: index
---
Finance implementations typically track lead events rather than purchases. The conversion tag fires when a user completes a defined milestone — such as submitting an application or receiving an approval decision.

### Scenario 1: Application Submitted

Fire the conversion tag when the user submits their application form. The `amount` field is typically `"0.00"` for lead-based action trackers.

```javascript Universal Tag Example
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_LEAD_ACTION_TRACKER_ID',
  orderId: 'TEST-APP-001',
  currency: 'USD',
  amount: '0.00',
  applicationStatus: "Pending",
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje')
};
```
```Text API Example !!
```
```Text S2S Example !!
```
```Text Data File Example !!
```

**Verify:**

* The tag fires on the post-submission confirmation page (not on click of the submit button)
* `orderId` is unique per application — do not reuse the same ID across test submissions
* `cjeventOrder` is populated from the cookie set by your test link
* `applicationStatus` notes the status of the application.

***

### Scenario 2: Account Approved / Account Declined

If your program tracks account decisions as separate events, you need an action tracker per outcome. Typically, this is handled via a back-end tracking solution since it requires an offline action.

**Account Approved** — fire on the approval confirmation page:

```javascript New Orders Data File !!
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_APPROVED_ACTION_TRACKER_ID',
  orderId: 'TEST-APP-002',
  currency: 'USD',
  amount: '0.00',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje')
};
```
```Text API Example !!
```
```Text S2S Example !!
```

**Account Declined** — fire on the declined confirmation page (if your program commissions declined leads):

```javascript New Orders Data File !!
cj.order = {
  enterpriseId: 'YOUR_ENTERPRISE_ID',
  actionTrackerId: 'YOUR_DECLINED_ACTION_TRACKER_ID',
  orderId: 'TEST-APP-003',
  currency: 'USD',
  amount: '0.00',
  pageType: 'conversionConfirmation',
  cjeventOrder: getCookieValue('cje')
};
```
```Text API Example !!
```
```Text S2S Example !!
```

**Verify:**

* Each decision state uses the correct `actionTrackerId` for that outcome
* The `orderId` is unique per decision event
* If declined leads are not commissionable in your program, confirm with your CJ Integration Engineer whether a tag should fire at all for that state
