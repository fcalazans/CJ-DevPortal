---
title: Submit a Support Ticket
deprecated: false
hidden: true
icon: far fa-money-check-pen
metadata:
  robots: index
---
import React from 'react';

export const FieldGuide = ({ fields }) => (
  <>
    <style>{`
      .fg-wrap {
        font-family: DM Sans, sans-serif;
        border: 1px solid #dddddd;
        border-radius: 10px;
        overflow: hidden;
        margin-bottom: 24px;
      }
      .fg-field {
        padding: 16px 20px;
        background: #ffffff;
        border-bottom: 1px solid #dddddd;
      }
      .fg-field:last-child { border-bottom: none; }
      html[data-color-mode="dark"] .fg-field {
        background: #1e293b;
        border-bottom-color: rgba(187,187,187,0.15);
      }
      html[data-color-mode="dark"] .fg-wrap {
        border-color: rgba(187,187,187,0.2);
      }

      .fg-top {
        display: flex !important;
        align-items: center !important;
        gap: 10px;
        margin-bottom: 6px !important;
      }
      .fg-name {
        font-family: DM Mono, monospace;
        font-size: 13px;
        font-weight: 500;
        color: #222222;
        background: #f6f6f6;
        border: 1px solid #dddddd;
        padding: 2px 8px;
        border-radius: 4px;
      }
      html[data-color-mode="dark"] .fg-name {
        color: #f6f6f6;
        background: rgba(187,187,187,0.1);
        border-color: rgba(187,187,187,0.2);
      }
      .fg-badge-req {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        color: #007e4d;
        background: #f2fffa;
        border: 1px solid #007e4d;
        padding: 2px 8px;
        border-radius: 20px;
      }
      .fg-badge-opt {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        color: #656565;
        background: #f6f6f6;
        border: 1px solid #dddddd;
        padding: 2px 8px;
        border-radius: 20px;
      }

      .fg-desc {
        font-size: 13px !important;
        color: #656565 !important;
        line-height: 1.6 !important;
        margin: 0 0 10px !important;
        padding: 0 !important;
      }
      html[data-color-mode="dark"] .fg-desc { color: #bbbbbb !important; }

      .fg-examples-label {
        font-size: 10px;
        font-weight: 700;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #bbbbbb;
        margin-bottom: 6px;
        font-family: DM Mono, monospace;
      }
      .fg-examples {
        display: flex;
        flex-direction: column;
        gap: 4px;
        margin-bottom: 10px;
      }
      .fg-example {
        font-family: DM Mono, monospace;
        font-size: 12px;
        color: #222222;
        background: #f6f6f6;
        border: 1px solid #dddddd;
        border-left: 3px solid #1966da;
        padding: 5px 10px;
        border-radius: 4px;
      }
      html[data-color-mode="dark"] .fg-example {
        background: #1a1a2e;
        border-color: rgba(187,187,187,0.15);
        border-left-color: #1966da;
        color: #f6f6f6;
      }

      .fg-note {
        font-size: 12px !important;
        color: #735400 !important;
        background: #fff8e6;
        border: 1px solid #ffb121;
        border-radius: 6px;
        padding: 8px 12px;
        line-height: 1.6;
        margin: 0 !important;
      }
      html[data-color-mode="dark"] .fg-note {
        background: rgba(255,177,33,0.08);
        border-color: rgba(255,177,33,0.3);
        color: #ffb121 !important;
      }
    `}</style>

    <div className="fg-wrap">
      {fields.map((field, i) => (
        <div key={i} className="fg-field">
          <div className="fg-top">
            <span className="fg-name">{field.name}</span>
            <span className={field.required === 'Required' ? 'fg-badge-req' : 'fg-badge-opt'}>
              {field.required}
            </span>
          </div>
          <p className="fg-desc">{field.description}</p>
          {field.examples && field.examples.length > 0 && (
            <div>
              <div className="fg-examples-label">Examples</div>
              <div className="fg-examples">
                {field.examples.map((ex, j) => (
                  <div key={j} className="fg-example">{ex}</div>
                ))}
              </div>
            </div>
          )}
          {field.note && (
            <p className="fg-note">{field.note}</p>
          )}
        </div>
      ))}
    </div>
  </>
);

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

A well-written request gets resolved faster. Use the guidance below for each field.

<FieldGuide
  fields={[
    {
      name: "Subject Line",
      required: "Required",
      description: "A concise, specific description of your issue. Avoid generic phrases — vague subject lines slow down routing to the right team.",
      examples: [
        "API authentication error on campaign creation",
        "Conversion tag not firing on checkout confirmation page",
        "Commission report showing incorrect order values",
      ],
      note: "Avoid subject lines like 'Help needed' or 'Issue with CJ' — these delay resolution.",
    },
    {
      name: "Description",
      required: "Required",
      description: "A full account of the issue. Include what you were trying to accomplish, the steps you took before the issue occurred, any error messages or unexpected behavior, and your browser or system information if relevant.",
    },
    {
      name: "Case Reason",
      required: "Required",
      description: "Select the category from the dropdown that best describes your issue. This routes your case to the correct support team.",
    },
    {
      name: "Email Address(es) to CC",
      required: "Optional",
      description: "Add any additional stakeholders who should receive updates on your case.",
    },
  ]}
/>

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
