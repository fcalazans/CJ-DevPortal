---
name: RestatementOptions
---
import React from 'react';

export const RestatementsOptions = ({
  apiHref = "/docs/restatements-api",
  fileHref = "/docs/restatements-data-file",
}) => (
  <>
    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&family=DM+Mono:wght@400;500&display=swap');

      /* ─── Root ──────────────────────────────────────────── */
      .ro-root {
        font-family: DM Sans, sans-serif;
        padding: 0 0 1rem;
      }

      /* ─── Header ────────────────────────────────────────── */
      .ro-header {
        margin-bottom: 20px;
      }
      .ro-header-title {
        font-size: 14px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 3px;
        letter-spacing: -0.01em;
      }
      .ro-header-sub {
        font-size: 12px;
        color: #64748b;
        margin: 0;
        line-height: 1.5;
      }

      /* ─── Grid ──────────────────────────────────────────── */
      .ro-grid {
        display: grid;
        grid-template-columns: 1fr auto 1fr;
        gap: 0;
        align-items: center;
      }

      /* ─── OR divider ────────────────────────────────────── */
      .ro-or-wrap {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 8px;
        padding: 0 16px;
      }
      .ro-or-vline {
        width: 1px;
        height: 40px;
        background: #e2e8f0;
      }
      .ro-or-badge {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.07em;
        text-transform: uppercase;
        color: #94a3b8;
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        padding: 3px 8px;
        border-radius: 100px;
      }

      /* ─── Card ──────────────────────────────────────────── */
      .ro-card {
        display: block;
        text-decoration: none !important;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        padding: 20px;
        background: #ffffff;
        transition: border-color 0.18s ease, box-shadow 0.18s ease, background 0.18s ease;
        cursor: pointer;
        align-self: stretch;
      }
      .ro-card:hover {
        border-color: #b2d8d6;
        background: #f8fafc;
        box-shadow: 0 4px 16px rgba(2, 84, 80, 0.07);
        text-decoration: none !important;
      }

      /* ─── Card top row ──────────────────────────────────── */
      .ro-card-top {
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        gap: 10px;
        margin-bottom: 14px;
      }
      .ro-icon-ring {
        width: 40px;
        height: 40px;
        border-radius: 10px;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
      }
      .ro-arrow {
        color: #cbd5e1;
        transition: color 0.15s ease, transform 0.15s ease;
        margin-top: 2px;
        flex-shrink: 0;
      }
      .ro-card:hover .ro-arrow {
        color: #025450;
        transform: translateX(2px);
      }

      /* ─── Card body ─────────────────────────────────────── */
      .ro-option-num {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #94a3b8;
        margin: 0 0 4px;
      }
      .ro-card-title {
        font-size: 14px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 8px;
        letter-spacing: -0.01em;
        line-height: 1.3;
      }
      .ro-card-desc {
        font-size: 12px;
        color: #475569;
        line-height: 1.6;
        margin: 0 0 14px;
      }

      /* ─── Tag pills ─────────────────────────────────────── */
      .ro-tags {
        display: flex;
        flex-wrap: wrap;
        gap: 5px;
      }
      .ro-tag {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 500;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 2px 8px;
        border-radius: 4px;
        white-space: nowrap;
      }

      /* ─── Dark mode ─────────────────────────────────────── */
      html[data-color-mode="dark"] .ro-header-title  { color: #f1f5f9; }
      html[data-color-mode="dark"] .ro-header-sub    { color: #94a3b8; }
      html[data-color-mode="dark"] .ro-or-vline      { background: rgba(51, 65, 85, 0.5); }
      html[data-color-mode="dark"] .ro-or-badge      { background: #0f172a; border-color: rgba(51, 65, 85, 0.6); color: #64748b; }
      html[data-color-mode="dark"] .ro-card          { background: #1e293b; border-color: rgba(51, 65, 85, 0.6); }
      html[data-color-mode="dark"] .ro-card:hover    { background: #273548; border-color: #b2d8d6; box-shadow: 0 4px 16px rgba(0, 0, 0, 0.3); }
      html[data-color-mode="dark"] .ro-icon-ring     { background: rgba(2, 84, 80, 0.2); border-color: rgba(2, 84, 80, 0.4); }
      html[data-color-mode="dark"] .ro-option-num    { color: #64748b; }
      html[data-color-mode="dark"] .ro-card-title    { color: #e2e8f0; }
      html[data-color-mode="dark"] .ro-card-desc     { color: #94a3b8; }
      html[data-color-mode="dark"] .ro-tag           { background: rgba(2, 84, 80, 0.2); border-color: rgba(2, 84, 80, 0.35); color: #2dd4bf; }
      html[data-color-mode="dark"] .ro-arrow         { color: rgba(51, 65, 85, 0.7); }
      html[data-color-mode="dark"] .ro-card:hover .ro-arrow { color: #2dd4bf; }
    `}</style>

    <div className="ro-root">

      {/* Header */}
      <div className="ro-header">
        <p className="ro-header-title">How would you like to send restatements?</p>
        <p className="ro-header-sub">Choose the method that fits your existing infrastructure. Both options support order value updates and cancellations.</p>
      </div>

      {/* Cards + OR divider */}
      <div className="ro-grid">

        {/* ── Option 1: API ── */}
        <a className="ro-card" href={apiHref} target="_blank" rel="noopener noreferrer">
          <div className="ro-card-top">
            <div className="ro-icon-ring">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <rect x="2" y="4" width="16" height="12" rx="2" stroke="#025450" strokeWidth="1.3"/>
                <path d="M7 8 L5 10 L7 12" stroke="#025450" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
                <path d="M13 8 L15 10 L13 12" stroke="#025450" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
                <path d="M11 7 L9 13" stroke="#025450" strokeWidth="1.3" strokeLinecap="round"/>
              </svg>
            </div>
            <svg className="ro-arrow" width="16" height="16" viewBox="0 0 16 16" fill="none">
              <path d="M3 8 H13 M9 4 L13 8 L9 12" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round"/>
            </svg>
          </div>
          <p className="ro-option-num">Option 1</p>
          <p className="ro-card-title">Restatements API</p>
          <p className="ro-card-desc">Send order updates in real time using CJ's GraphQL API. Ideal for teams with a server-side integration or a CDP like Tealium EventStream.</p>
          <div className="ro-tags">
            <span className="ro-tag">GraphQL</span>
            <span className="ro-tag">Real-time</span>
            <span className="ro-tag">Server-side</span>
          </div>
        </a>

        {/* OR divider */}
        <div className="ro-or-wrap">
          <div className="ro-or-vline" />
          <span className="ro-or-badge">or</span>
          <div className="ro-or-vline" />
        </div>

        {/* ── Option 2: Data File ── */}
        <a className="ro-card" href={fileHref} target="_blank" rel="noopener noreferrer">
          <div className="ro-card-top">
            <div className="ro-icon-ring">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M5 3 H12 L16 7 V17 A1 1 0 0 1 15 18 H5 A1 1 0 0 1 4 17 V4 A1 1 0 0 1 5 3 Z" stroke="#025450" strokeWidth="1.3" strokeLinejoin="round"/>
                <path d="M12 3 V7 H16" stroke="#025450" strokeWidth="1.3" strokeLinejoin="round"/>
                <path d="M7 11 H13 M7 14 H11" stroke="#025450" strokeWidth="1.2" strokeLinecap="round"/>
              </svg>
            </div>
            <svg className="ro-arrow" width="16" height="16" viewBox="0 0 16 16" fill="none">
              <path d="M3 8 H13 M9 4 L13 8 L9 12" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round"/>
            </svg>
          </div>
          <p className="ro-option-num">Option 2</p>
          <p className="ro-card-title">Restatements Data File</p>
          <p className="ro-card-desc">Submit order corrections in bulk via SFTP or manual upload. Best for teams that already use batch data exports or scheduled file transfers.</p>
          <div className="ro-tags">
            <span className="ro-tag">Batch</span>
            <span className="ro-tag">SFTP</span>
            <span className="ro-tag">Scheduled</span>
          </div>
        </a>

      </div>

    </div>
  </>
);

<RestatementsOptions
  apiHref="/docs/restatements-api"
fileHref="/docs/restatements-data-file"
 />

<br />
