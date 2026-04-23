---
name: OpenEndedLifecycle
---
import { useState } from 'react';

export const OpenEndedLifecycle = ({
  overviewHref = "#",
  trackingHref = "#",
  apiHref = "#",
  lockHref = "#",
  billingHref = "#",
}) => {
  const [activeId, setActiveId] = useState(null);
  const toggle = (id) => setActiveId(prev => prev === id ? null : id);

  const steps = [
    {
      id: 'booking',
      num: '01',
      icon: (
        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round">
          <path d="M5 3h10a1 1 0 0 1 1 1v12l-2-1.5L12 16l-2-1.5L8 16l-2-1.5L4 16V4a1 1 0 0 1 1-1z"/>
          <path d="M8 8h4M8 11h3"/>
        </svg>
      ),
      title: 'Initial Booking Purchase',
      sub: 'CJ Affiliate Click',
      badge: null,
      detail: 'A customer clicks a publisher affiliate link and completes a travel reservation — hotel, flight, vacation package, car rental, or cruise. This triggers the CJ conversion tag and begins the open-ended locked action lifecycle.',
      href: overviewHref,
    },
    {
      id: 'tracked',
      num: '02',
      icon: (
        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round">
          <circle cx="10" cy="12.5" r="1.5" fill="currentColor" stroke="none"/>
          <path d="M7 9.5a4.24 4.24 0 0 1 6 0"/>
          <path d="M4.5 7a8 8 0 0 1 11 0"/>
        </svg>
      ),
      title: 'Action Tracked by CJ',
      sub: 'Data Sent to CJ',
      badge: { text: 'Status · New', fg: '#1d4ed8', bg: '#dbeafe' },
      detail: 'The CJ conversion tag fires and records a "New" open-ended locked action. Required vertical parameters — Start Date and End Date in ISO 8601 format — must be captured at this point to set publisher payment expectations.',
      href: trackingHref,
    },
    {
      id: 'pending',
      num: '03',
      icon: (
        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round">
          <circle cx="10" cy="10" r="7"/>
          <path d="M10 6.5v3.75l2.5 1.5"/>
        </svg>
      ),
      title: 'Pending Confirmation',
      sub: 'Up to 1+ Year',
      badge: { text: 'Status · Pending', fg: '#92400e', bg: '#fef3c7' },
      detail: 'The action stays in "New" (Pending) status while the booking awaits confirmation. This window can extend for months or over a year. Advertisers must query the CJ Commission Detail API — not internal CRM systems alone — to track all pending actions and trigger the next step.',
      href: apiHref,
    },
  ];

  const outcomes = [
    {
      id: 'accepted',
      icon: (
        <svg width="12" height="12" viewBox="0 0 12 12" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
          <path d="M2 6.5l3 3 5-5.5"/>
        </svg>
      ),
      statusText: 'Status=Accepted',
      title: 'Restatement Submitted',
      body: 'When the reservation is confirmed/completed, send a restatement with Status=Accepted. Final order value adjustments can be applied here.',
      footer: 'Commission is paid out.',
      detail: 'The reservation is confirmed or completed. The advertiser\'s automated system submits a restatement with Status=Accepted, locking the commission at the confirmed booking value. Order value adjustments can be submitted alongside the restatement. The publisher receives commission on the next monthly billing cycle.',
      href: lockHref,
      variant: 'accepted',
    },
    {
      id: 'declined',
      icon: (
        <svg width="12" height="12" viewBox="0 0 12 12" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
          <path d="M3 3l6 6M9 3l-6 6"/>
        </svg>
      ),
      statusText: 'Status=Declined',
      title: 'Cancellation Submitted',
      body: 'When the reservation is cancelled before the service date, send a cancellation with Status=Declined.',
      footer: 'Commission is not paid out.',
      detail: 'The reservation was cancelled before the service date. The advertiser\'s automated system sends a cancellation with Status=Declined, preventing incorrect commission payouts for bookings that never completed. The publisher does not receive a commission for this action.',
      href: overviewHref,
      variant: 'declined',
    },
  ];

  const allNodes = [...steps, ...outcomes];
  const active = activeId ? allNodes.find(n => n.id === activeId) : null;

  return (
    <>
      <style>{`
        /* ── Wrapper ── */
        .oel-wrap {
          font-family: DM Sans, sans-serif;
          background: #ffffff;
          border: 1px solid #e2e8f0;
          border-radius: 12px;
          padding: 20px;
          box-shadow: 0 1px 3px rgba(0,0,0,0.04);
        }
        html[data-color-mode="dark"] .oel-wrap {
          background: #1e293b;
          border-color: rgba(51,65,85,0.6);
        }

        /* ── Header ── */
        .oel-head {
          display: flex;
          align-items: center;
          gap: 10px;
          margin-bottom: 18px;
        }
        .oel-head-title {
          font-size: 13px;
          font-weight: 600;
          color: #0f172a;
          letter-spacing: -0.01em;
          flex: 1;
        }
        html[data-color-mode="dark"] .oel-head-title { color: #f1f5f9; }
        .oel-head-hint {
          font-size: 10px;
          color: #94a3b8;
          font-family: DM Mono, monospace;
        }

        /* ── Step flow row ── */
        .oel-steps {
          display: flex;
          align-items: stretch;
          gap: 0;
          margin-bottom: 20px;
        }

        /* ── Step card (button) ── */
        .oel-step {
          flex: 1;
          min-width: 0;
          display: flex;
          flex-direction: column;
          gap: 8px;
          padding: 16px 14px;
          background: #ffffff;
          border: 1px solid #e2e8f0;
          border-top: 3px solid #025450;
          border-radius: 10px;
          cursor: pointer;
          transition: box-shadow 0.15s ease, border-color 0.15s ease;
          outline: none;
          text-align: left;
          position: relative;
        }
        .oel-step:hover {
          border-color: #025450;
          box-shadow: 0 4px 16px rgba(2,84,80,0.08);
        }
        .oel-step.oel-step-active {
          border-color: #025450;
          box-shadow: 0 0 0 3px rgba(2,84,80,0.12);
        }
        html[data-color-mode="dark"] .oel-step {
          background: #0f172a;
          border-color: rgba(51,65,85,0.5);
          border-top-color: #5eead4;
        }
        html[data-color-mode="dark"] .oel-step:hover,
        html[data-color-mode="dark"] .oel-step.oel-step-active {
          border-color: rgba(94,234,212,0.5);
          box-shadow: 0 4px 16px rgba(94,234,212,0.08);
        }

        /* Step number */
        .oel-step-num {
          position: absolute;
          top: 10px;
          right: 12px;
          font-size: 10px;
          font-family: DM Mono, monospace;
          font-weight: 600;
          color: #cbd5e1;
        }
        html[data-color-mode="dark"] .oel-step-num { color: rgba(51,65,85,0.8); }
        .oel-step.oel-step-active .oel-step-num { color: #025450; }
        html[data-color-mode="dark"] .oel-step.oel-step-active .oel-step-num { color: #5eead4; }

        .oel-step-icon {
          width: 20px;
          height: 20px;
          color: #94a3b8;
          flex-shrink: 0;
        }
        .oel-step:hover .oel-step-icon,
        .oel-step.oel-step-active .oel-step-icon { color: #025450; }
        html[data-color-mode="dark"] .oel-step-icon { color: #475569; }
        html[data-color-mode="dark"] .oel-step:hover .oel-step-icon,
        html[data-color-mode="dark"] .oel-step.oel-step-active .oel-step-icon { color: #5eead4; }

        .oel-step-title {
          font-size: 13px;
          font-weight: 600;
          color: #0f172a;
          line-height: 1.35;
        }
        html[data-color-mode="dark"] .oel-step-title { color: #f1f5f9; }

        .oel-step-sub {
          font-size: 11px;
          color: #64748b;
        }
        html[data-color-mode="dark"] .oel-step-sub { color: #94a3b8; }

        /* ── Inline status badge ── */
        .oel-badge {
          display: inline-flex;
          align-items: center;
          font-size: 10px;
          font-weight: 600;
          font-family: DM Mono, monospace;
          padding: 2px 8px;
          border-radius: 20px;
          white-space: nowrap;
          letter-spacing: 0.03em;
          align-self: flex-start;
          margin-top: auto;
        }

        /* ── Arrow between steps ── */
        .oel-step-arrow {
          display: flex;
          align-items: center;
          flex-shrink: 0;
          padding: 0 2px;
          width: 32px;
          align-self: center;
          margin-bottom: 3px;
        }
        .oel-step-arrow-line {
          flex: 1;
          height: 2px;
          background: linear-gradient(to right, #e2e8f0, #cbd5e1);
        }
        html[data-color-mode="dark"] .oel-step-arrow-line {
          background: linear-gradient(to right, rgba(51,65,85,0.4), rgba(71,85,105,0.6));
        }
        .oel-step-arrow-head {
          color: #94a3b8;
          font-size: 14px;
          line-height: 1;
          margin-left: -1px;
        }
        html[data-color-mode="dark"] .oel-step-arrow-head { color: #475569; }

        /* ── Decision divider ── */
        .oel-divider {
          display: flex;
          align-items: center;
          gap: 12px;
          margin-bottom: 14px;
        }
        .oel-divider-line {
          flex: 1;
          height: 1px;
          background: #e2e8f0;
        }
        html[data-color-mode="dark"] .oel-divider-line { background: rgba(51,65,85,0.5); }
        .oel-divider-label {
          display: flex;
          align-items: center;
          gap: 6px;
          font-size: 10px;
          font-weight: 600;
          font-family: DM Mono, monospace;
          color: #94a3b8;
          text-transform: uppercase;
          letter-spacing: 0.06em;
          white-space: nowrap;
        }
        .oel-divider-dot {
          width: 6px;
          height: 6px;
          border-radius: 50%;
          background: #cbd5e1;
          flex-shrink: 0;
        }
        html[data-color-mode="dark"] .oel-divider-dot { background: #475569; }

        /* ── Outcomes grid ── */
        .oel-outcomes {
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: 12px;
          margin-bottom: 0;
        }

        /* ── Outcome card (button) ── */
        .oel-outcome {
          display: flex;
          flex-direction: column;
          gap: 10px;
          padding: 16px;
          border-radius: 10px;
          border-width: 1px;
          border-style: solid;
          border-top-width: 3px;
          cursor: pointer;
          transition: box-shadow 0.15s ease, border-color 0.15s ease;
          outline: none;
          text-align: left;
        }

        .oel-outcome-accepted {
          background: #f0fdf4;
          border-color: #bbf7d0;
          border-top-color: #16a34a;
        }
        .oel-outcome-accepted:hover {
          border-color: #86efac;
          border-top-color: #16a34a;
          box-shadow: 0 4px 16px rgba(22,163,74,0.08);
        }
        .oel-outcome-accepted.oel-outcome-active {
          box-shadow: 0 0 0 3px rgba(22,163,74,0.15);
        }
        html[data-color-mode="dark"] .oel-outcome-accepted {
          background: rgba(22,163,74,0.07);
          border-color: rgba(22,163,74,0.2);
          border-top-color: #4ade80;
        }
        html[data-color-mode="dark"] .oel-outcome-accepted:hover,
        html[data-color-mode="dark"] .oel-outcome-accepted.oel-outcome-active {
          border-color: rgba(74,222,128,0.35);
          box-shadow: 0 4px 16px rgba(74,222,128,0.08);
        }

        .oel-outcome-declined {
          background: #fff1f2;
          border-color: #fecdd3;
          border-top-color: #dc2626;
        }
        .oel-outcome-declined:hover {
          border-color: #fda4af;
          border-top-color: #dc2626;
          box-shadow: 0 4px 16px rgba(220,38,38,0.08);
        }
        .oel-outcome-declined.oel-outcome-active {
          box-shadow: 0 0 0 3px rgba(220,38,38,0.15);
        }
        html[data-color-mode="dark"] .oel-outcome-declined {
          background: rgba(220,38,38,0.07);
          border-color: rgba(220,38,38,0.2);
          border-top-color: #f87171;
        }
        html[data-color-mode="dark"] .oel-outcome-declined:hover,
        html[data-color-mode="dark"] .oel-outcome-declined.oel-outcome-active {
          border-color: rgba(248,113,113,0.35);
          box-shadow: 0 4px 16px rgba(248,113,113,0.08);
        }

        /* Outcome header row */
        .oel-outcome-header {
          display: flex;
          align-items: center;
          gap: 8px;
        }

        .oel-outcome-icon-wrap {
          width: 28px;
          height: 28px;
          border-radius: 50%;
          display: flex;
          align-items: center;
          justify-content: center;
          flex-shrink: 0;
        }
        .oel-outcome-icon-accepted {
          background: #dcfce7;
          color: #166534;
        }
        .oel-outcome-icon-declined {
          background: #fee2e2;
          color: #991b1b;
        }
        html[data-color-mode="dark"] .oel-outcome-icon-accepted {
          background: rgba(22,163,74,0.2);
          color: #4ade80;
        }
        html[data-color-mode="dark"] .oel-outcome-icon-declined {
          background: rgba(220,38,38,0.2);
          color: #f87171;
        }

        .oel-outcome-status {
          font-size: 10px;
          font-weight: 600;
          font-family: DM Mono, monospace;
          letter-spacing: 0.03em;
        }
        .oel-outcome-status-accepted { color: #166534; }
        .oel-outcome-status-declined { color: #991b1b; }
        html[data-color-mode="dark"] .oel-outcome-status-accepted { color: #4ade80; }
        html[data-color-mode="dark"] .oel-outcome-status-declined { color: #f87171; }

        .oel-outcome-divider {
          height: 1px;
          background: rgba(0,0,0,0.06);
        }
        html[data-color-mode="dark"] .oel-outcome-divider { background: rgba(255,255,255,0.06); }

        .oel-outcome-title {
          font-size: 13px;
          font-weight: 600;
          color: #0f172a;
          line-height: 1.35;
        }
        html[data-color-mode="dark"] .oel-outcome-title { color: #f1f5f9; }

        .oel-outcome-body {
          font-size: 12px;
          color: #475569;
          line-height: 1.6;
        }
        html[data-color-mode="dark"] .oel-outcome-body { color: #94a3b8; }

        .oel-outcome-footer {
          font-size: 11.5px;
          font-weight: 600;
          margin-top: auto;
        }
        .oel-outcome-footer-accepted { color: #166534; }
        .oel-outcome-footer-declined { color: #991b1b; }
        html[data-color-mode="dark"] .oel-outcome-footer-accepted { color: #4ade80; }
        html[data-color-mode="dark"] .oel-outcome-footer-declined { color: #f87171; }

        .oel-outcome-cta {
          font-size: 12px;
          font-weight: 500;
          color: #025450;
        }
        html[data-color-mode="dark"] .oel-outcome-cta { color: #5eead4; }

        /* ── Detail panel ── */
        .oel-detail {
          display: flex;
          align-items: flex-start;
          gap: 14px;
          background: #f8fafc;
          border: 1px solid #e2e8f0;
          border-radius: 10px;
          padding: 14px 16px;
          margin-top: 14px;
          animation: oel-in 0.14s ease;
        }
        html[data-color-mode="dark"] .oel-detail {
          background: #0f172a;
          border-color: rgba(51,65,85,0.5);
        }
        @keyframes oel-in {
          from { opacity: 0; transform: translateY(3px); }
          to   { opacity: 1; transform: translateY(0); }
        }

        .oel-detail-body { flex: 1; min-width: 0; }

        .oel-detail-title {
          font-size: 13px;
          font-weight: 600;
          color: #0f172a;
          margin-bottom: 5px;
        }
        html[data-color-mode="dark"] .oel-detail-title { color: #f1f5f9; }

        .oel-detail-text {
          font-size: 12px;
          color: #475569;
          line-height: 1.65;
        }
        html[data-color-mode="dark"] .oel-detail-text { color: #94a3b8; }

        .oel-detail-cta {
          display: inline-flex;
          align-items: center;
          font-size: 12px;
          font-weight: 500;
          color: #025450;
          text-decoration: none !important;
          white-space: nowrap;
          padding: 6px 14px;
          background: #f0f7f6;
          border: 1px solid #d1e8e5;
          border-radius: 6px;
          transition: all 0.15s ease;
          flex-shrink: 0;
          align-self: center;
        }
        .oel-detail-cta:hover {
          background: #dcf0ee;
          border-color: #025450;
          text-decoration: none !important;
        }
        html[data-color-mode="dark"] .oel-detail-cta {
          color: #5eead4;
          background: rgba(94,234,212,0.08);
          border-color: rgba(94,234,212,0.25);
        }
        html[data-color-mode="dark"] .oel-detail-cta:hover {
          background: rgba(94,234,212,0.15);
          border-color: #5eead4;
        }

        /* ── Footer ── */
        .oel-footer {
          margin-top: 14px;
          padding-top: 12px;
          border-top: 1px solid #f1f5f9;
          display: flex;
          justify-content: center;
        }
        html[data-color-mode="dark"] .oel-footer { border-top-color: rgba(51,65,85,0.4); }

        .oel-footer-link {
          font-size: 12px;
          font-weight: 500;
          color: #025450;
          text-decoration: none !important;
        }
        .oel-footer-link:hover {
          text-decoration: underline !important;
          text-underline-offset: 2px;
        }
        html[data-color-mode="dark"] .oel-footer-link { color: #5eead4; }
      `}</style>

      <div className="oel-wrap">

        {/* Header */}
        <div className="oel-head">
          <span className="oel-head-title">Open-Ended Locked Actions — Transaction Lifecycle</span>
          <span className="oel-head-hint">click any stage for details</span>
        </div>

        {/* Step flow */}
        <div className="oel-steps">
          {steps.flatMap((step, i) => {
            const nodes = [
              <button
                key={step.id}
                type="button"
                className={`oel-step${activeId === step.id ? ' oel-step-active' : ''}`}
                onClick={() => toggle(step.id)}
              >
                <span className="oel-step-num">{step.num}</span>
                <span className="oel-step-icon">{step.icon}</span>
                <span className="oel-step-title">{step.title}</span>
                <span className="oel-step-sub">{step.sub}</span>
                {step.badge && (
                  <span className="oel-badge" style={{ color: step.badge.fg, background: step.badge.bg }}>
                    {step.badge.text}
                  </span>
                )}
              </button>
            ];
            if (i < steps.length - 1) {
              nodes.push(
                <div key={`arrow-${i}`} className="oel-step-arrow">
                  <div className="oel-step-arrow-line" />
                  <span className="oel-step-arrow-head">›</span>
                </div>
              );
            }
            return nodes;
          })}
        </div>

        {/* Decision divider */}
        <div className="oel-divider">
          <div className="oel-divider-line" />
          <div className="oel-divider-label">
            <div className="oel-divider-dot" />
            Reservation outcome
            <div className="oel-divider-dot" />
          </div>
          <div className="oel-divider-line" />
        </div>

        {/* Outcome cards */}
        <div className="oel-outcomes">
          {outcomes.map(o => (
            <button
              key={o.id}
              type="button"
              className={`oel-outcome oel-outcome-${o.variant}${activeId === o.id ? ' oel-outcome-active' : ''}`}
              onClick={() => toggle(o.id)}
            >
              <div className="oel-outcome-header">
                <div className={`oel-outcome-icon-wrap oel-outcome-icon-${o.variant}`}>{o.icon}</div>
                <span className={`oel-outcome-status oel-outcome-status-${o.variant}`}>{o.statusText}</span>
              </div>
              <div className="oel-outcome-divider" />
              <div className="oel-outcome-title">{o.title}</div>
              <div className="oel-outcome-body">{o.body}</div>
              <div className={`oel-outcome-footer oel-outcome-footer-${o.variant}`}>{o.footer}</div>
              <div className="oel-outcome-cta">View docs →</div>
            </button>
          ))}
        </div>

        {/* Detail panel */}
        {active && (
          <div className="oel-detail">
            <div className="oel-detail-body">
              <div className="oel-detail-title">{active.title}</div>
              <div className="oel-detail-text">{active.detail}</div>
            </div>
            {active.href && active.href !== '#' && (
              <a
                href={active.href}
                className="oel-detail-cta"
                target="_blank"
                rel="noopener noreferrer"
              >
                Learn more →
              </a>
            )}
          </div>
        )}

        {/* Footer */}
        <div className="oel-footer">
          <a
            href={overviewHref}
            className="oel-footer-link"
            target="_blank"
            rel="noopener noreferrer"
          >
            View Open-Ended Locked Actions documentation →
          </a>
        </div>

      </div>
    </>
  );
};


<OpenEndedLifecycle
  overviewHref="/docs/open-ended-overview"
  trackingHref="/docs/open-ended-tracking"
  apiHref="/docs/open-ended-api"
  lockHref="/docs/open-ended-locking"
  billingHref="/docs/open-ended-billing"
/>
