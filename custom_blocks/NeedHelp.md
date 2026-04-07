---
name: NeedHelp
---
<br />

NeedHelp

import React from 'react';

export const NeedHelp = ({ ticketUrl = "/docs/submit-a-support-ticket" }) => (
  <>
    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&family=DM+Mono:wght@400;500&display=swap');

      .nh-card {
        font-family: DM Sans, sans-serif;
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-left: 3px solid #025450;
        border-radius: 8px;
        padding: 18px 20px;
        margin: 24px 0;
      }
      html[data-color-mode="dark"] .nh-card {
        background: #1e293b;
        border-color: rgba(51, 65, 85, 0.6);
        border-left-color: #2dd4bf;
      }

      .nh-header {
        display: flex;
        align-items: center;
        gap: 8px;
        margin-bottom: 10px;
      }
      .nh-icon {
        width: 20px;
        height: 20px;
        flex-shrink: 0;
      }
      .nh-title {
        font-size: 14px;
        font-weight: 600;
        color: #0f172a;
        margin: 0;
      }
      html[data-color-mode="dark"] .nh-title {
        color: #e2e8f0;
      }

      .nh-intro {
        font-size: 13px;
        color: #475569;
        line-height: 1.6;
        margin: 0 0 10px;
      }
      html[data-color-mode="dark"] .nh-intro {
        color: #94a3b8;
      }

      .nh-list {
        list-style: none;
        margin: 0 0 14px;
        padding: 0;
        display: flex;
        flex-direction: column;
        gap: 6px;
      }
      .nh-list li {
        font-size: 13px;
        color: #475569;
        line-height: 1.5;
        display: flex;
        align-items: flex-start;
        gap: 8px;
      }
      html[data-color-mode="dark"] .nh-list li {
        color: #94a3b8;
      }
      .nh-list li::before {
        content: "";
        display: inline-block;
        width: 5px;
        height: 5px;
        background: #025450;
        border-radius: 50%;
        flex-shrink: 0;
        margin-top: 7px;
      }
      html[data-color-mode="dark"] .nh-list li::before {
        background: #2dd4bf;
      }

      .nh-btn {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        font-family: DM Sans, sans-serif;
        font-size: 12px;
        font-weight: 600;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 8px 14px;
        border-radius: 6px;
        text-decoration: none;
        transition: background 0.15s ease, border-color 0.15s ease;
      }
      .nh-btn:hover {
        background: #d1ece9;
        border-color: #025450;
        color: #025450;
      }
      html[data-color-mode="dark"] .nh-btn {
        background: rgba(45, 212, 191, 0.1);
        border-color: rgba(45, 212, 191, 0.3);
        color: #2dd4bf;
      }
      html[data-color-mode="dark"] .nh-btn:hover {
        background: rgba(45, 212, 191, 0.2);
        border-color: #2dd4bf;
      }
    `}</style>

    <div className="nh-card">
      <div className="nh-header">
        <svg className="nh-icon" viewBox="0 0 20 20" fill="none">
          <circle cx="10" cy="10" r="8.5" stroke="#025450" strokeWidth="1.3"/>
          <path d="M7.5 8a2.5 2.5 0 1 1 3.5 2.3V11" stroke="#025450" strokeWidth="1.3" strokeLinecap="round"/>
          <circle cx="10" cy="13.5" r="0.75" fill="#025450"/>
        </svg>
        <h4 className="nh-title">Need Help?</h4>
      </div>
      <p className="nh-intro">Contact your CJ Integration Engineer (CIE) for:</p>
      <ul className="nh-list">
        <li>Account-specific Enterprise IDs</li>
        <li>Test links for your account</li>
        <li>Additional troubleshooting support</li>
      </ul>
      <a className="nh-btn" href={ticketUrl} target="_blank" rel="noopener noreferrer">
        Submit a Support Ticket
        <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
          <path d="M2.5 6h7M6.5 3l3 3-3 3" stroke="currentColor" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
        </svg>
      </a>
    </div>
  </>
);

<NeedHelp />
