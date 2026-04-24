---
name: NeedHelp
---
import React from 'react';

export const NeedHelp = ({ ticketUrl = "/docs/how-to-submit-a-support-ticket" }) => (
  <>
    <style>{`
      .nh-card {
        font-family: DM Sans, sans-serif;
        background: #ffffff;
        border: 1px solid #dddddd;
        border-left: 3px solid #1966da;
        border-radius: 10px;
        padding: 20px 24px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 24px;
        flex-wrap: wrap;
        margin-bottom: 24px;
      }
      html[data-color-mode="dark"] .nh-card {
        background: #1e293b;
        border-color: rgba(187, 187, 187, 0.2);
        border-left-color: #1966da;
      }
      .nh-left {
        display: flex;
        align-items: center;
        gap: 14px;
      }
      .nh-avatar {
        width: 36px;
        height: 36px;
        border-radius: 50%;
        background: #f4f8ff;
        border: 1px solid #dddddd;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
      }
      html[data-color-mode="dark"] .nh-avatar {
        background: rgba(25, 102, 218, 0.15);
        border-color: rgba(187, 187, 187, 0.2);
      }
      .nh-title {
        margin: 0 0 2px;
        font-size: 14px;
        font-weight: 600;
        color: #222222;
        font-family: DM Sans, sans-serif;
      }
      html[data-color-mode="dark"] .nh-title {
        color: #f6f6f6;
      }
      .nh-text {
        margin: 0;
        font-size: 13px;
        color: #656565;
        font-family: DM Sans, sans-serif;
      }
      html[data-color-mode="dark"] .nh-text {
        color: #bbbbbb;
      }
      .nh-btn {
        background: #1966da;
        color: #ffffff;
        border: none;
        border-radius: 8px;
        padding: 9px 18px;
        font-size: 13px;
        font-weight: 500;
        text-decoration: none;
        white-space: nowrap;
        display: inline-block;
        font-family: DM Sans, sans-serif;
        transition: opacity 0.15s ease;
      }
      .nh-btn:hover {
        opacity: 0.88;
        text-decoration: none;
      }
      html[data-color-mode="dark"] .nh-btn {
        background: #1966da;
        color: #ffffff;
      }
    `}</style>

    <div className="nh-card">
      <div className="nh-left">
        <div className="nh-avatar">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#1966da" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
            <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
          </svg>
        </div>
        <div>
          <p className="nh-title">Need help?</p>
          <p className="nh-text">Submit a support ticket for account-specific support.</p>
        </div>
      </div>
      <a className="nh-btn" href={ticketUrl}>How to submit a ticket →</a>
    </div>
  </>
);

<NeedHelp />
