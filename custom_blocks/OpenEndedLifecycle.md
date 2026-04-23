---
name: OpenEndedLifecycle
---
import React from 'react';

export const OpenEndedLifecycle = ({ href = "/docs/open-ended-locking-pending-action" }) => (
  <>
    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&family=DM+Mono:wght@400;500&display=swap');

      /* ─── Root ──────────────────────────────────────────── */
      .oel-root {
        font-family: DM Sans, sans-serif;
        padding: 0 0 1rem;
      }

      /* ─── Header ────────────────────────────────────────── */
      .oel-header {
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        gap: 16px;
        margin-bottom: 24px;
      }
      .oel-header-title {
        font-size: 14px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 3px;
        letter-spacing: -0.01em;
      }
      .oel-header-sub {
        font-size: 12px;
        color: #64748b;
        margin: 0;
        line-height: 1.5;
      }
      .oel-link {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        font-size: 11px;
        font-weight: 600;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 5px 10px;
        border-radius: 5px;
        text-decoration: none !important;
        white-space: nowrap;
        flex-shrink: 0;
        margin-top: 2px;
        transition: background 0.15s, border-color 0.15s;
      }
      .oel-link:hover { background: #d1ece9; border-color: #025450; color: #025450; }

      /* ─── Linear flow ───────────────────────────────────── */
      .oel-flow {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        gap: 0;
      }
      .oel-node {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 8px;
        flex: 1;
        min-width: 0;
      }
      .oel-icon-ring {
        width: 44px;
        height: 44px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
      }
      .oel-node-label {
        font-size: 11px;
        font-weight: 500;
        color: #0f172a;
        text-align: center;
        line-height: 1.4;
        margin: 0;
      }
      .oel-node-sub {
        font-family: DM Mono, monospace;
        font-size: 10px;
        color: #94a3b8;
        text-align: center;
        margin: 0;
      }
      .oel-arrow {
        display: flex;
        align-items: flex-start;
        padding-top: 16px;
        flex-shrink: 0;
        width: 28px;
        justify-content: center;
        color: #cbd5e1;
      }
      .oel-pended-badge {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        color: #92400e;
        background: #fef3c7;
        border: 1px solid #fcd34d;
        padding: 2px 8px;
        border-radius: 100px;
      }

      /* ─── Fork connector ────────────────────────────────── */
      .oel-fork-wrap {
        display: flex;
        flex-direction: column;
        align-items: center;
        margin: 8px 0 0;
        gap: 0;
      }
      .oel-fork-vline {
        width: 1px;
        height: 18px;
        background: #cbd5e1;
      }
      .oel-fork-pill {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.07em;
        text-transform: uppercase;
        color: #94a3b8;
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        padding: 3px 10px;
        border-radius: 100px;
        margin: 6px 0;
        white-space: nowrap;
      }
      .oel-fork-tbar {
        position: relative;
        width: 100%;
        height: 24px;
      }
      .oel-fork-tbar-vdrop {
        position: absolute;
        top: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 1px;
        height: 100%;
        background: #cbd5e1;
      }
      .oel-fork-tbar-hline {
        position: absolute;
        bottom: 0;
        left: 25%;
        right: 25%;
        height: 1px;
        background: #cbd5e1;
      }

      /* ─── Branch cards ──────────────────────────────────── */
      .oel-branches {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 10px;
        margin-top: 0;
      }
      .oel-branch {
        border-radius: 10px;
        overflow: hidden;
      }
      .oel-branch.ok  { border: 1px solid #bbf7d0; }
      .oel-branch.no  { border: 1px solid #fecaca; }

      .oel-branch-head {
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 10px 14px;
      }
      .oel-branch.ok .oel-branch-head { background: #f0fdf4; border-bottom: 1px solid #bbf7d0; }
      .oel-branch.no .oel-branch-head { background: #fef2f2; border-bottom: 1px solid #fecaca; }

      .oel-branch-icon {
        width: 22px;
        height: 22px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 11px;
        font-weight: 700;
        flex-shrink: 0;
        line-height: 1;
      }
      .oel-branch.ok .oel-branch-icon { background: #dcfce7; color: #166534; }
      .oel-branch.no .oel-branch-icon { background: #fee2e2; color: #991b1b; }

      .oel-branch-title {
        font-size: 12px;
        font-weight: 600;
        margin: 0;
      }
      .oel-branch.ok .oel-branch-title { color: #166534; }
      .oel-branch.no .oel-branch-title { color: #991b1b; }

      .oel-branch-body {
        padding: 12px 14px;
        background: #ffffff;
        display: flex;
        flex-direction: column;
        gap: 10px;
      }
      .oel-branch-row { display: flex; flex-direction: column; gap: 3px; }
      .oel-row-label {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.07em;
        text-transform: uppercase;
        color: #94a3b8;
      }
      .oel-row-content {
        font-size: 12px;
        color: #475569;
        line-height: 1.5;
        display: flex;
        align-items: center;
        gap: 6px;
        flex-wrap: wrap;
      }
      .oel-status-chip {
        font-family: DM Mono, monospace;
        font-size: 11px;
        font-weight: 600;
        padding: 2px 8px;
        border-radius: 4px;
        white-space: nowrap;
      }
      .oel-branch.ok .oel-status-chip { background: #dcfce7; color: #166534; border: 1px solid #bbf7d0; }
      .oel-branch.no .oel-status-chip { background: #fee2e2; color: #991b1b; border: 1px solid #fecaca; }

      .oel-outcome {
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 8px 10px;
        border-radius: 6px;
        font-size: 12px;
        font-weight: 500;
      }
      .oel-branch.ok .oel-outcome { background: #f0fdf4; color: #166534; }
      .oel-branch.no .oel-outcome { background: #fef2f2; color: #991b1b; }

      /* ─── Dark mode ─────────────────────────────────────── */
      html[data-color-mode="dark"] .oel-header-title  { color: #f1f5f9; }
      html[data-color-mode="dark"] .oel-header-sub    { color: #94a3b8; }
      html[data-color-mode="dark"] .oel-link          { background: rgba(2,84,80,0.2); border-color: rgba(45,212,191,0.3); color: #2dd4bf; }
      html[data-color-mode="dark"] .oel-link:hover    { background: rgba(2,84,80,0.35); border-color: #2dd4bf; color: #2dd4bf; }
      html[data-color-mode="dark"] .oel-node-label    { color: #e2e8f0; }
      html[data-color-mode="dark"] .oel-pended-badge  { background: rgba(146,64,14,0.15); border-color: rgba(202,138,4,0.3); color: #fbbf24; }
      html[data-color-mode="dark"] .oel-fork-vline    { background: #334155; }
      html[data-color-mode="dark"] .oel-fork-pill     { background: #0f172a; border-color: rgba(51,65,85,0.6); color: #64748b; }
      html[data-color-mode="dark"] .oel-fork-tbar-vdrop { background: #334155; }
      html[data-color-mode="dark"] .oel-fork-tbar-hline { background: #334155; }
      html[data-color-mode="dark"] .oel-branch.ok     { border-color: rgba(22,101,52,0.3); }
      html[data-color-mode="dark"] .oel-branch.no     { border-color: rgba(153,27,27,0.3); }
      html[data-color-mode="dark"] .oel-branch.ok .oel-branch-head  { background: rgba(22,101,52,0.12); border-bottom-color: rgba(22,101,52,0.2); }
      html[data-color-mode="dark"] .oel-branch.no .oel-branch-head  { background: rgba(153,27,27,0.12); border-bottom-color: rgba(153,27,27,0.2); }
      html[data-color-mode="dark"] .oel-branch.ok .oel-branch-title { color: #4ade80; }
      html[data-color-mode="dark"] .oel-branch.no .oel-branch-title { color: #f87171; }
      html[data-color-mode="dark"] .oel-branch.ok .oel-branch-icon  { background: rgba(22,101,52,0.2); color: #4ade80; }
      html[data-color-mode="dark"] .oel-branch.no .oel-branch-icon  { background: rgba(153,27,27,0.2); color: #f87171; }
      html[data-color-mode="dark"] .oel-branch-body   { background: #1e293b; }
      html[data-color-mode="dark"] .oel-row-content   { color: #94a3b8; }
      html[data-color-mode="dark"] .oel-branch.ok .oel-status-chip  { background: rgba(22,101,52,0.2); color: #4ade80; border-color: rgba(22,101,52,0.3); }
      html[data-color-mode="dark"] .oel-branch.no .oel-status-chip  { background: rgba(153,27,27,0.2); color: #f87171; border-color: rgba(153,27,27,0.3); }
      html[data-color-mode="dark"] .oel-branch.ok .oel-outcome       { background: rgba(22,101,52,0.12); color: #4ade80; }
      html[data-color-mode="dark"] .oel-branch.no .oel-outcome       { background: rgba(153,27,27,0.12); color: #f87171; }
    `}</style>

    <div className="oel-root">

      {/* Header */}
      <div className="oel-header">
        <div>
          <p className="oel-header-title">Open Ended Lifecycle</p>
          <p className="oel-header-sub">For travel and extended booking programs — track reservations that confirm over weeks or months</p>
        </div>
        <a className="oel-link" href={href} target="_blank" rel="noopener noreferrer">
          Full documentation →
        </a>
      </div>

      {/* ── Linear flow: 3 steps ── */}
      <div className="oel-flow">

        {/* Step 1: Link clicked */}
        <div className="oel-node">
          <div className="oel-icon-ring" style={{ background: "#e8f4f3", border: "1.5px solid #b2d8d6" }}>
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
              <path d="M7 4 L4 10 L9 9 L8 16 L14 8 L9 9 Z" stroke="#025450" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round" fill="none"/>
            </svg>
          </div>
          <p className="oel-node-label">CJ affiliate link<br />is clicked</p>
          <p className="oel-node-sub">via publisher</p>
        </div>

        <div className="oel-arrow">
          <svg width="20" height="10" viewBox="0 0 20 10" fill="none">
            <path d="M0 5h16" stroke="#cbd5e1" strokeWidth="1.3" strokeLinecap="round"/>
            <path d="M13 2l3 3-3 3" stroke="#cbd5e1" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
          </svg>
        </div>

        {/* Step 2: Reservation */}
        <div className="oel-node">
          <div className="oel-icon-ring" style={{ background: "#f0f9ff", border: "1.5px solid #bae6fd" }}>
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
              <rect x="3" y="6" width="14" height="11" rx="2" stroke="#0284c7" strokeWidth="1.3"/>
              <path d="M7 6V4.5A1.5 1.5 0 0 1 8.5 3h3A1.5 1.5 0 0 1 13 4.5V6" stroke="#0284c7" strokeWidth="1.3"/>
              <path d="M7 10.5h6M7 13.5h4" stroke="#0284c7" strokeWidth="1.2" strokeLinecap="round"/>
            </svg>
          </div>
          <p className="oel-node-label">Customer makes<br />a reservation</p>
          <p className="oel-node-sub">hotel, flight, tour…</p>
        </div>

        <div className="oel-arrow">
          <svg width="20" height="10" viewBox="0 0 20 10" fill="none">
            <path d="M0 5h16" stroke="#cbd5e1" strokeWidth="1.3" strokeLinecap="round"/>
            <path d="M13 2l3 3-3 3" stroke="#cbd5e1" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
          </svg>
        </div>

        {/* Step 3: Pended */}
        <div className="oel-node">
          <div className="oel-icon-ring" style={{ background: "#fffbeb", border: "1.5px solid #fcd34d" }}>
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
              <circle cx="10" cy="10" r="7.5" stroke="#d97706" strokeWidth="1.3"/>
              <path d="M10 6.5v4l3 1.5" stroke="#d97706" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
            </svg>
          </div>
          <p className="oel-node-label">Data sent to CJ</p>
          <span className="oel-pended-badge">status = pended</span>
        </div>

      </div>

      {/* ── Fork connector ── */}
      <div className="oel-fork-wrap">
        <div className="oel-fork-vline" />
        <span className="oel-fork-pill">customer action determines outcome</span>
        <div className="oel-fork-tbar">
          <div className="oel-fork-tbar-vdrop" />
          <div className="oel-fork-tbar-hline" />
        </div>
      </div>

      {/* ── Branch cards ── */}
      <div className="oel-branches">

        {/* ── Completed / Accepted ── */}
        <div className="oel-branch ok">
          <div className="oel-branch-head">
            <div className="oel-branch-icon">✓</div>
            <p className="oel-branch-title">Reservation Completed</p>
          </div>
          <div className="oel-branch-body">

            <div className="oel-branch-row">
              <span className="oel-row-label">Trigger</span>
              <p className="oel-row-content">Customer completes their stay, trip, or booking period</p>
            </div>

            <div className="oel-branch-row">
              <span className="oel-row-label">Action</span>
              <div className="oel-row-content">
                Send an update with
                <span className="oel-status-chip">status = Accepted</span>
              </div>
            </div>

            <div className="oel-branch-row">
              <span className="oel-row-label">Result</span>
              <div className="oel-outcome">
                <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
                  <circle cx="7" cy="7" r="6" stroke="currentColor" strokeWidth="1.2"/>
                  <path d="M4.5 7l2 2 3-3" stroke="currentColor" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
                </svg>
                Commission is paid out to publisher
              </div>
            </div>

          </div>
        </div>

        {/* ── Cancelled / Declined ── */}
        <div className="oel-branch no">
          <div className="oel-branch-head">
            <div className="oel-branch-icon">✕</div>
            <p className="oel-branch-title">Reservation Cancelled</p>
          </div>
          <div className="oel-branch-body">

            <div className="oel-branch-row">
              <span className="oel-row-label">Trigger</span>
              <p className="oel-row-content">Customer cancels before or during the booking period</p>
            </div>

            <div className="oel-branch-row">
              <span className="oel-row-label">Action</span>
              <div className="oel-row-content">
                Send an update with
                <span className="oel-status-chip">status = Declined</span>
              </div>
            </div>

            <div className="oel-branch-row">
              <span className="oel-row-label">Result</span>
              <div className="oel-outcome">
                <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
                  <circle cx="7" cy="7" r="6" stroke="currentColor" strokeWidth="1.2"/>
                  <path d="M5 5l4 4M9 5l-4 4" stroke="currentColor" strokeWidth="1.3" strokeLinecap="round"/>
                </svg>
                No commission paid — order is declined
              </div>
            </div>

          </div>
        </div>

      </div>

    </div>
  </>
);

/*
 * Usage:
 *
 * <OpenEndedLifecycle />
 *
 * Override the documentation link:
 * <OpenEndedLifecycle href="/docs/your-open-ended-page" />
 */
