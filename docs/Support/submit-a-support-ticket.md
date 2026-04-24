---
title: Submit a Support Ticket
deprecated: false
hidden: true
icon: far fa-money-check-pen
metadata:
  robots: index
---
If your issue isn't covered by the documentation, submit a support request through CJ Account Manager. If you have a dedicated CJ contact or agency, you can also reach out to them directly.

<PreflightNote
  items={[
    "You need an active CJ Account Manager login to access the support center.",
    "Screenshots or error messages are optional but help our team resolve your case faster.",
    "Note your case number after submitting — you will need it to track progress."
  ]}
/>

# How to Submit

<IntegrationSteps title="Support Ticket Submission">
  <Step number="01" title="Open the Support Center" description="Log into CJ Account Manager. Click the help icon (?) in the top-right navigation bar, then select Contact Support from the dropdown." badge="Required" />
  <Step number="02" title="Complete the Support Form" description="Fill in your subject line, a detailed description of the issue, and select the Case Reason that best matches your situation." badge="Required" />
  <Step number="03" title="Attach Supporting Materials" description="Upload screenshots, error logs, or relevant documents. Supported types: PNG, JPG, PDF, TXT — 10MB max per file." badge="Optional" />
  <Step number="04" title="Submit and Record Your Case Number" description="Review your information, click Submit, and save your case number. You will need it to track progress in My Cases." badge="Required" />
</IntegrationSteps>

# Writing a Good Support Request

A well-written request gets resolved faster. Use the guidance below for each field.

<ExpandableParamTable
  params={[
    {
      name: "Subject Line",
      description: "A concise, specific description of your issue. Avoid generic phrases.",
      required: "Required",
      expandable: true,
      details: {
        examples: [
          { value: "API authentication error on campaign creation" },
          { value: "Conversion tag not firing on checkout confirmation page" },
          { value: "Commission report showing incorrect order values" },
        ],
        note: "Avoid subject lines like 'Help needed' or 'Issue with CJ' — these slow down routing to the right team.",
      },
    },
    {
      name: "Description",
      description: "A full account of the issue including what you were trying to do, what happened, and any error messages.",
      required: "Required",
      expandable: true,
      details: {
        note: "Include: what you were trying to accomplish, the steps you took before the issue occurred, any error messages or unexpected behavior, and your browser or system information if relevant.",
      },
    },
    {
      name: "Case Reason",
      description: "The category that best describes your issue, selected from the dropdown in the support form.",
      required: "Required",
      expandable: false,
    },
    {
      name: "Email Address(es) to CC",
      description: "Additional stakeholders who should receive updates on your case.",
      required: "Optional",
      expandable: false,
    },
  ]}
/>

# After You Submit

<FeatureGrid>
  <FeatureWhite
    icon={<i className="fa-regular fa-folder-open" style={{fontSize:"26px", color:"#656565"}} />}
    title="Track Your Case"
    description="Access My Cases in the CJ Support Center at any time to check the status of your open and resolved requests."
  />
  <FeatureWhite
    icon={<i className="fa-regular fa-envelope" style={{fontSize:"26px", color:"#656565"}} />}
    title="Email Notifications"
    description="You will receive email updates when your case status changes or when the support team responds."
  />
  <FeatureWhite
    icon={<i className="fa-regular fa-clock" style={{fontSize:"26px", color:"#656565"}} />}
    title="Response Times"
    description="Response times vary based on case priority and complexity. Including detailed information and attachments upfront reduces back-and-forth."
  />
</FeatureGrid>
