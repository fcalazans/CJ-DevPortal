---
name: NeedHelp
---
import React from 'react';

export const NeedHelp = ({ ticketUrl = "/docs/submit-a-support-ticket" }) => (
  <>
    <style>{`
      .nh-card {
        font-family: DM Sans, sans-serif;
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 8px;
        padding: 14px 16px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 16px;
        flex-wrap: wrap;
      }
      html[data-color-mode="dark"] .nh-card {
        background: #1e293b;
        border-color: rgba(51, 65, 85, 0.6);
      }
      .nh-text {
        font-size: 13px;
        color: #475569;
        margin: 0;
      }
      html[data-color-mode="dark"] .nh-text {
        color: #94a3b8;
      }
      .nh-btn {
        font-family: DM Sans, sans-serif;
        font-size: 12px;
        font-weight: 500;
        color: #1966da;
        text-decoration: none;
        white-space: nowrap;
      }
      .nh-btn:hover {
        text-decoration: underline;
      }
      html[data-color-mode="dark"] .nh-btn {
        color: #6b9ff5;
      }
    `}</style>

    <div className="nh-card">
      <p className="nh-text">Need help? Contact your CJ Integration Engineer for account-specific support.</p>
      <a className="nh-btn" href={ticketUrl}>Submit a support ticket →</a>
    </div>
  </>
);

<NeedHelp />
