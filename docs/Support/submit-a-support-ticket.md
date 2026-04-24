---
title: Submit a Support Ticket
deprecated: false
hidden: true
icon: far fa-money-check-pen
metadata:
  robots: index
---
---
title: Submit a Support Ticket
deprecated: false
hidden: true
icon: far fa-money-check-pen
metadata:
  robots: index
---

import React from 'react';

export const AfterSubmit = ({ items }) => (
  <>
    <style>{`
      .as-wrap {
        font-family: DM Sans, sans-serif;
        display: grid;
        grid-template-columns: 1fr 1fr 1fr;
        border: 1px solid #dddddd;
        border-radius: 10px;
        overflow: hidden;
        margin-bottom: 24px;
      }
      html[data-color-mode="dark"] .as-wrap {
        border-color: rgba(187,187,187,0.2);
      }
      .as-item {
        padding: 18px 20px;
        background: #ffffff;
        border-right: 1px solid #dddddd;
      }
      .as-item:last-child { border-right: none; }
      html[data-color-mode="dark"] .as-item {
        background: #1e293b;
        border-right-color: rgba(187,187,187,0.15);
      }
      .as-icon {
        font-size: 20px;
        color: #656565;
        margin-bottom: 10px !important;
        display: block;
      }
      html[data-color-mode="dark"] .as-icon { color: #bbbbbb; }
      .as-title {
        font-size: 13px !important;
        font-weight: 600 !important;
        color: #222222 !important;
        margin: 0 0 5px !important;
        padding: 0 !important;
      }
      html[data-color-mode="dark"] .as-title { color: #f6f6f6 !important; }
      .as-desc {
        font-size: 12px !important;
        color: #656565 !important;
        line-height: 1.6 !important;
        margin: 0 !important;
        padding: 0 !important;
      }
      html[data-color-mode="dark"] .as-desc { color: #bbbbbb !important; }
    `}</style>

    <div className="as-wrap">
      {items.map((item, i) => (
        <div key={i} className="as-item">
          <i className={`${item.icon} as-icon`} />
          <p className="as-title">{item.title}</p>
          <p className="as-desc">{item.description}</p>
        </div>
      ))}
    </div>
  </>
);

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

A well-written request gets resolved faster. Fill in each field as follows:

- **Subject Line** — Write a specific, one-line description of the issue. Good examples: *"API authentication error on campaign creation"* or *"Conversion tag not firing on checkout confirmation page."* Avoid vague phrases like "Help needed" — these slow down routing to the right team.
- **Description** — Describe what you were trying to accomplish, the steps you took before the issue occurred, any error messages or unexpected behavior you saw, and your browser or system information if relevant.
- **Case Reason** — Select the category from the dropdown that best matches your issue. This routes your case to the correct support team.
- **Email Address(es) to CC** — Add any additional stakeholders who should receive updates. This field is optional.

# After You Submit

<AfterSubmit
  items={[
    {
      icon: "fa-regular fa-folder-open",
      title: "Track your case",
      description: "Access My Cases in the CJ Support Center at any time to check the status of your open and resolved requests.",
    },
    {
      icon: "fa-regular fa-envelope",
      title: "Email notifications",
      description: "You will receive email updates when your case status changes or when the support team responds.",
    },
    {
      icon: "fa-regular fa-clock",
      title: "Response times",
      description: "Response times vary by case priority and complexity. Detailed descriptions and attachments reduce back-and-forth.",
    },
  ]}
/>
