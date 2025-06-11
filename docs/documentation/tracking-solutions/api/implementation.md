---
title: Implementation
deprecated: false
hidden: false
metadata:
  robots: index
---
## Step 1: Choose Your Environment

### Test Mode (Development)

**Endpoint:** `https://tracking.api.cj.com/graphqltest`

Use Test Mode to:

* Validate your integration without affecting live data
* Test API requests during development
* Verify request formatting and structure

**What Test Mode does:**✅ Validates your request structure
✅ Processes orders through the system
❌ Does NOT post to production reports
❌ Does NOT validate order lock status

### Live Mode (Production)

**Endpoint:** `https://tracking.api.cj.com/graphql`

Switch to Live Mode when:

* Your integration is fully tested OR your account is currently in the onboarding/setup process
* You're ready to process real orders
* You want data to appear in Commission Detail reporting

***