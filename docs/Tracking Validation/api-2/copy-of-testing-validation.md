---
title: Copy of Testing & Validation - Dasha
deprecated: false
hidden: true
icon: far fa-cart-circle-check
metadata:
  robots: index
---
# Troubleshooting & Common Errors: CJ Tracking API

This guide helps developers troubleshoot CJ Tracking API integrations across three sections:

- **New Orders**
- **Restatements**
- **Cancellations**

---

<PreflightNote
  items={[
    "Ensure you have a valid Personal Access Token from the CJ Developer Portal.",
    "Confirm you are using the correct endpoint for test mode or production.",
    "Verify your token is authorized for the advertiser account.",
    "Ensure attribution data is included. cjEvent is preferred. AID and PID may be used as fallback values.",
  ]}
/>

## Error Validation Order

CJ's Tracking API processes errors in a specific hierarchy. Resolve errors in this order:

1. Authentication errors
2. Schema errors
3. Authorization errors
4. Field-level validation errors
5. Processing errors

You will only see the next error level after fixing the current one.

---

# Authentication Errors

## Error #1: Unauthorized or 401

<ExpandableParamTable
  params={[
    {
      name: "Unauthorized or 401",
      description: "The request is rejected before processing begins.",
      required: "Authentication",
      expandable: true,
      details: {
        type: "HTTP 401",
        examples: [
          { value: "HTTP/1.1 401 Unauthorized" }
        ],
        note: "Common causes include a missing or expired Personal Access Token, an incorrect Authorization header format, or a token that is not associated with the advertiser account. Verify that the request uses the Authorization header in the format Bearer YOUR_TOKEN_HERE. After fixing the issue, the API should return a GraphQL response with HTTP 200."
      },
    },
  ]}
/>

<DynamicCodeBlock
  label="Authorization Header Example"
  language="bash"
  snippet={`curl -H "Authorization: Bearer YOUR_TOKEN_HERE" \\
  -XPOST https://tracking.api.cj.com/graphql`}
/>

---