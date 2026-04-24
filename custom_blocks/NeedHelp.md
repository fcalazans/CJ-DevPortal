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
        border: 1px solid #dddddd !important;
        border-left: 3px solid #1966da !important;
        border-radius: 10px;
        padding: 10px 16px !important;
        display: flex !important;
        align-items: center !important;
        justify-content: space-between !important;
        gap: 16px;
        flex-wrap: wrap;
        margin-bottom: 24px;
        margin-top: 0 !important;
        box-sizing: border-box;
      }
      html[data-color-mode="dark"] .nh-card {
        background: #1e293b !important;
        border-color: rgba(187, 187, 187, 0.2) !important;
        border-left-color: #1966da !important;
      }
      .nh-left {
        display: flex !important;
        align-items: center !important;
        gap: 10px;
        margin: 0 !important;
        padding: 0 !important;
      }
      .nh-avatar {
        width: 32px !important;
        height: 32px !important;
        min-width: 32px;
        border-radius: 50% !important;
        background: #f4f8ff !important;
        border: 1px solid #dddddd !important;
        display: flex !important;
        align-items: center !important;
        justify-content: center !important;
        flex-shrink: 0;
        margin: 0 !important;
        padding: 0 !important;
      }
      html[data-color-mode="dark"] .nh-avatar {
        background: rgba(25, 102, 218, 0.15) !important;
        border-color: rgba(187, 187, 187, 0.2) !important;
      }
      .nh-title {
        margin: 0 !important;
        padding: 0 !important;
        font-size: 14px !important;
        font-weight: 600 !important;
        color: #222222 !important;
        font-family: DM Sans, sans-serif !important;
        line-height: 1.3 !important;
        border: none !important;
      }
      html[data-color-mode="dark"] .nh-title {
        color: #f6f6f6 !important;
      }
      .nh-text {
        margin: 0 !important;
        padding: 0 !important;
        font-size: 13px !important;
        color: #656565 !important;
        font-family: DM Sans, sans-serif !important;
        line-height: 1.3 !important;
      }
      html[data-color-mode="dark"] .nh-text {
        color: #bbbbbb !important;
      }
      .nh-btn {
        background: #1966da !important;
        color: #ffffff !important;
        border: none !important;
        border-radius: 6px !important;
        padding: 8px 16px !important;
        font-size: 13px !important;
        font-weight: 500 !important;
        text-decoration: none !important;
        white-space: nowrap;
        display: inline-block !important;
        font-family: DM Sans, sans-serif !important;
        line-height: 1.4 !important;
        transition: opacity 0.15s ease;
        margin: 0 !important;
      }
      .nh-btn:hover {
        opacity: 0.88;
        text-decoration: none !important;
        color: #ffffff !important;
      }
    `}</style>

    <div className="nh-card">
      <div className="nh-left">
        <div className="nh-avatar">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#1966da" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
            <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
          </svg>
        </div>
        <div style={{ margin: 0, padding: 0, display: "flex", flexDirection: "column", gap: "2px" }}>
          <p className="nh-title">Need help?</p>
          <p className="nh-text">Submit a support ticket for account-specific support.</p>
        </div>
      </div>
      <a className="nh-btn" href={ticketUrl}>How to submit a ticket →</a>
    </div>
  </>
);

<NeedHelp />
