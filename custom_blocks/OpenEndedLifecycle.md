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

  const mainSteps = [
    {
      id: "booking",
      num: "01",
      icon: "🏨",
      title: "Booking Created",
      label: "Customer Action",
      badge: null,
      detail: "A customer completes a travel reservation through a publisher affiliate link — hotel, flight, vacation package, car rental, or cruise booking. This generates a trackable event that CJ will record as an open-ended locked action.",
      href: overviewHref,
    },
    {
      id: "tracked",
      num: "02",
      icon: "📡",
      title: "Action Tracked",
      label: "Status: New",
      badge: { text: "New", fg: "#1d4ed8", bg: "#dbeafe" },
      detail: "The CJ conversion tag fires and records the booking as a \"New\" open-ended locked action. Two required vertical parameters — Start Date and End Date in ISO 8601 format — must be passed at this point to set clear payment expectations with publishers.",
      href: trackingHref,
    },
    {
      id: "pending",
      num: "03",
      icon: "⏳",
      title: "Pending Window",
      label: "Up to 1+ Year",
      badge: { text: "Open", fg: "#92400e", bg: "#fef3c7" },
      detail: "The action remains in \"New\" status while the travel booking awaits confirmation. This window can extend for months — or over a year for some products. Advertisers must query the CJ Commission Detail API (not internal CRM systems alone) to comprehensively track all pending actions.",
      href: apiHref,
    },
    {
      id: "review",
      num: "04",
      icon: "🔍",
      title: "Automated Review",
      label: "API-Driven Decision",
      badge: null,
      detail: "The advertiser's automated scheduled job queries the CJ Commission Detail API to identify all pending bookings. For each booking it determines whether to lock or cancel based on current status. Manual file processing is not permitted — the system must be fully automated.",
      href: apiHref,
    },
  ];

  const lockOutcome = {
    id: "locked",
    icon: "✅",
    title: "Lock Action",
    label: "Booking Confirmed",
    badge: { text: "Accepted", fg: "#166534", bg: "#dcfce7" },
    detail: "The booking is confirmed and the advertiser submits a restatement marking the action as \"Accepted\". The commission locks at the confirmed booking value. Final order value adjustments can be submitted here to reflect any changes to the booking amount.",
    href: lockHref,
  };

  const cancelOutcome = {
    id: "cancelled",
    icon: "🚫",
    title: "Cancel Action",
    label: "Booking Cancelled",
    badge: { text: "Declined", fg: "#991b1b", bg: "#fee2e2" },
    detail: "The booking was cancelled before the service date. The advertiser submits a restatement marking the action as \"Declined\", preventing incorrect commission payouts to publishers for non-completed bookings. This is critical to maintaining accurate financial reporting.",
    href: overviewHref,
  };

  const billing = {
    id: "billing",
    icon: "💳",
    title: "Monthly Billing",
    label: "Invoiced on Lock Date",
    badge: { text: "Locked", fg: "#065f46", bg: "#d1fae5" },
    detail: "Advertisers receive monthly invoices for all actions that transitioned to \"Locked\" status during the billing period — including associated commissions and platform fees. Billing is tied to the lock date, not the original tracking date, ensuring payments align with actual confirmed booking outcomes.",
    href: billingHref,
  };

  const allNodes = [...mainSteps, lockOutcome, cancelOutcome, billing];
  const active = activeId ? allNodes.find(n => n.id === activeId) : null;
  const toggle = (id) => setActiveId(prev => prev === id ? null : id);

  return (
    <>
      <style>{`
        .oel-wrap {
          font-family: DM Sans, sans-serif;
          background: #ffffff;
          border: 1px solid #e2e8f0;
          border-radius: 12px;
          padding: 20px;
          box-shadow: 0 1px 4px rgba(0,0,0,0.05);
        }
        html[data-color-mode="dark"] .oel-wrap {
          background: #1e293b;
          border-color: rgba(51,65,85,0.6);
          box-shadow: 0 1px 4px rgba(0,0,0,0.2);
        }

        .oel-head {
          display: flex;
          align-items: center;
          gap: 10px;
          padding-bottom: 16px;
          border-bottom: 1px solid #f1f5f9;
          margin-bottom: 20px;
        }
        html[data-color-mode="dark"] .oel-head {
          border-bottom-color: rgba(51,65,85,0.5);
        }

        .oel-head-icon { font-size: 17px; }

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
          white-space: nowrap;
        }

        /* MAIN STEPS */
        .oel-main-row {
          display: flex;
          align-items: stretch;
          gap: 0;
        }

        .oel-step-btn {
          flex: 1;
          display: flex;
          flex-direction: column;
          align-items: center;
          text-align: center;
          gap: 5px;
          padding: 14px 8px;
          background: #f8fafc;
          border: 1px solid #e2e8f0;
          border-radius: 10px;
          cursor: pointer;
          transition: all 0.15s ease;
          font-family: DM Sans, sans-serif;
          min-width: 0;
          outline: none;
        }
        .oel-step-btn:hover {
          background: #f0f7f6;
          border-color: #025450;
        }
        .oel-step-btn.oel-active {
          background: #f0f7f6;
          border-color: #025450;
          box-shadow: 0 0 0 3px rgba(2,84,80,0.12);
        }
        html[data-color-mode="dark"] .oel-step-btn {
          background: #0f172a;
          border-color: rgba(51,65,85,0.5);
        }
        html[data-color-mode="dark"] .oel-step-btn:hover,
        html[data-color-mode="dark"] .oel-step-btn.oel-active {
          background: rgba(94,234,212,0.05);
          border-color: #5eead4;
          box-shadow: 0 0 0 3px rgba(94,234,212,0.1);
        }

        .oel-step-num {
          font-size: 10px;
          font-family: DM Mono, monospace;
          color: #94a3b8;
          font-weight: 600;
        }
        .oel-step-btn.oel-active .oel-step-num { color: #025450; }
        html[data-color-mode="dark"] .oel-step-btn.oel-active .oel-step-num { color: #5eead4; }

        .oel-step-icon { font-size: 20px; }

        .oel-step-title {
          font-size: 12px;
          font-weight: 600;
          color: #0f172a;
          line-height: 1.3;
        }
        html[data-color-mode="dark"] .oel-step-title { color: #f1f5f9; }

        .oel-step-label {
          font-size: 11px;
          color: #64748b;
          line-height: 1.3;
        }
        html[data-color-mode="dark"] .oel-step-label { color: #94a3b8; }

        .oel-arrow {
          display: flex;
          align-items: center;
          padding: 0 5px;
          color: #cbd5e1;
          font-size: 18px;
          flex-shrink: 0;
          align-self: center;
          line-height: 1;
        }
        html[data-color-mode="dark"] .oel-arrow { color: #475569; }

        /* CONNECTOR */
        .oel-connector {
          display: flex;
          flex-direction: column;
          align-items: center;
          padding: 6px 0;
          gap: 1px;
        }
        .oel-connector-line {
          width: 2px;
          height: 12px;
          background: #cbd5e1;
          border-radius: 1px;
        }
        html[data-color-mode="dark"] .oel-connector-line { background: #475569; }
        .oel-connector-arrow {
          color: #94a3b8;
          font-size: 13px;
          line-height: 1;
        }
        .oel-connector-label {
          font-size: 10px;
          color: #94a3b8;
          font-family: DM Mono, monospace;
          text-transform: uppercase;
          letter-spacing: 0.06em;
          margin-top: 2px;
        }

        /* OUTCOMES GRID */
        .oel-outcomes-grid {
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: 10px;
        }

        .oel-outcome-col {
          display: flex;
          flex-direction: column;
          gap: 0;
        }

        .oel-outcome-btn {
          display: flex;
          flex-direction: column;
          align-items: center;
          text-align: center;
          gap: 5px;
          padding: 14px 10px;
          border-radius: 10px;
          cursor: pointer;
          transition: all 0.15s ease;
          font-family: DM Sans, sans-serif;
          border-width: 1px;
          border-style: solid;
          outline: none;
          width: 100%;
        }

        .oel-outcome-lock {
          background: rgba(22,163,74,0.06);
          border-color: rgba(22,163,74,0.3);
        }
        .oel-outcome-lock:hover,
        .oel-outcome-lock.oel-active {
          background: rgba(22,163,74,0.12);
          border-color: #16a34a;
          box-shadow: 0 0 0 3px rgba(22,163,74,0.12);
        }
        html[data-color-mode="dark"] .oel-outcome-lock {
          background: rgba(22,163,74,0.07);
          border-color: rgba(22,163,74,0.25);
        }
        html[data-color-mode="dark"] .oel-outcome-lock:hover,
        html[data-color-mode="dark"] .oel-outcome-lock.oel-active {
          background: rgba(22,163,74,0.14);
          border-color: #4ade80;
          box-shadow: 0 0 0 3px rgba(74,222,128,0.1);
        }

        .oel-outcome-cancel {
          background: rgba(220,38,38,0.06);
          border-color: rgba(220,38,38,0.3);
        }
        .oel-outcome-cancel:hover,
        .oel-outcome-cancel.oel-active {
          background: rgba(220,38,38,0.12);
          border-color: #dc2626;
          box-shadow: 0 0 0 3px rgba(220,38,38,0.12);
        }
        html[data-color-mode="dark"] .oel-outcome-cancel {
          background: rgba(220,38,38,0.07);
          border-color: rgba(220,38,38,0.25);
        }
        html[data-color-mode="dark"] .oel-outcome-cancel:hover,
        html[data-color-mode="dark"] .oel-outcome-cancel.oel-active {
          background: rgba(220,38,38,0.14);
          border-color: #f87171;
          box-shadow: 0 0 0 3px rgba(248,113,113,0.1);
        }

        .oel-outcome-icon { font-size: 18px; }

        .oel-outcome-title {
          font-size: 12px;
          font-weight: 600;
          color: #0f172a;
          line-height: 1.3;
        }
        html[data-color-mode="dark"] .oel-outcome-title { color: #f1f5f9; }

        .oel-outcome-label {
          font-size: 11px;
          color: #64748b;
          line-height: 1.3;
        }
        html[data-color-mode="dark"] .oel-outcome-label { color: #94a3b8; }

        /* BILLING */
        .oel-billing-btn {
          display: flex;
          flex-direction: column;
          align-items: center;
          text-align: center;
          gap: 5px;
          padding: 14px 10px;
          background: rgba(2,84,80,0.06);
          border: 1px solid rgba(2,84,80,0.3);
          border-radius: 10px;
          cursor: pointer;
          transition: all 0.15s ease;
          font-family: DM Sans, sans-serif;
          outline: none;
          width: 100%;
        }
        .oel-billing-btn:hover,
        .oel-billing-btn.oel-active {
          background: rgba(2,84,80,0.12);
          border-color: #025450;
          box-shadow: 0 0 0 3px rgba(2,84,80,0.12);
        }
        html[data-color-mode="dark"] .oel-billing-btn {
          background: rgba(94,234,212,0.05);
          border-color: rgba(94,234,212,0.22);
        }
        html[data-color-mode="dark"] .oel-billing-btn:hover,
        html[data-color-mode="dark"] .oel-billing-btn.oel-active {
          background: rgba(94,234,212,0.1);
          border-color: #5eead4;
          box-shadow: 0 0 0 3px rgba(94,234,212,0.1);
        }

        /* BADGE */
        .oel-badge {
          font-size: 10px;
          font-weight: 600;
          padding: 2px 8px;
          border-radius: 20px;
          font-family: DM Mono, monospace;
          text-transform: uppercase;
          letter-spacing: 0.04em;
          white-space: nowrap;
        }

        /* DETAIL PANEL */
        .oel-detail {
          display: flex;
          align-items: flex-start;
          gap: 14px;
          background: #f8fafc;
          border: 1px solid #e2e8f0;
          border-radius: 10px;
          padding: 14px 16px;
          margin-top: 16px;
          animation: oel-fadein 0.15s ease;
        }
        html[data-color-mode="dark"] .oel-detail {
          background: #0f172a;
          border-color: rgba(51,65,85,0.5);
        }
        @keyframes oel-fadein {
          from { opacity: 0; transform: translateY(4px); }
          to   { opacity: 1; transform: translateY(0); }
        }

        .oel-detail-icon {
          font-size: 22px;
          flex-shrink: 0;
          margin-top: 1px;
        }

        .oel-detail-body {
          flex: 1;
          min-width: 0;
        }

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
          gap: 4px;
          font-size: 12px;
          font-weight: 500;
          color: #025450;
          text-decoration: none !important;
          white-space: nowrap;
          padding: 7px 14px;
          background: #f0f7f6;
          border: 1px solid #cde8e5;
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

        /* FOOTER */
        .oel-footer {
          margin-top: 14px;
          padding-top: 12px;
          border-top: 1px solid #f1f5f9;
          display: flex;
          justify-content: center;
        }
        html[data-color-mode="dark"] .oel-footer {
          border-top-color: rgba(51,65,85,0.4);
        }

        .oel-footer-link {
          font-size: 12px;
          font-weight: 500;
          color: #025450;
          text-decoration: none !important;
          display: inline-flex;
          align-items: center;
          gap: 4px;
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
          <span className="oel-head-icon">🔄</span>
          <span className="oel-head-title">Open-Ended Locked Actions — Full Lifecycle</span>
          <span className="oel-head-hint">click any stage for details</span>
        </div>

        {/* Main Steps Row */}
        <div className="oel-main-row">
          {mainSteps.flatMap((step, i) => {
            const nodes = [
              <button
                key={step.id}
                type="button"
                className={`oel-step-btn${activeId === step.id ? ' oel-active' : ''}`}
                onClick={() => toggle(step.id)}
              >
                <span className="oel-step-num">{step.num}</span>
                <span className="oel-step-icon">{step.icon}</span>
                <span className="oel-step-title">{step.title}</span>
                <span className="oel-step-label">{step.label}</span>
                {step.badge && (
                  <span className="oel-badge" style={{ color: step.badge.fg, background: step.badge.bg }}>
                    {step.badge.text}
                  </span>
                )}
              </button>
            ];
            if (i < mainSteps.length - 1) {
              nodes.push(<div key={`arrow-${i}`} className="oel-arrow">›</div>);
            }
            return nodes;
          })}
        </div>

        {/* Connector to decision */}
        <div className="oel-connector">
          <div className="oel-connector-line" />
          <span className="oel-connector-arrow">↓</span>
          <span className="oel-connector-label">advertiser decides</span>
        </div>

        {/* Outcomes Grid */}
        <div className="oel-outcomes-grid">

          {/* Left: Lock → Billing */}
          <div className="oel-outcome-col">
            <button
              type="button"
              className={`oel-outcome-btn oel-outcome-lock${activeId === lockOutcome.id ? ' oel-active' : ''}`}
              onClick={() => toggle(lockOutcome.id)}
            >
              <span className="oel-outcome-icon">{lockOutcome.icon}</span>
              <span className="oel-outcome-title">{lockOutcome.title}</span>
              <span className="oel-outcome-label">{lockOutcome.label}</span>
              <span className="oel-badge" style={{ color: lockOutcome.badge.fg, background: lockOutcome.badge.bg }}>
                {lockOutcome.badge.text}
              </span>
            </button>
            <div className="oel-connector" style={{ paddingTop: '4px', paddingBottom: '4px' }}>
              <div className="oel-connector-line" />
              <span className="oel-connector-arrow">↓</span>
            </div>
            <button
              type="button"
              className={`oel-billing-btn${activeId === billing.id ? ' oel-active' : ''}`}
              onClick={() => toggle(billing.id)}
            >
              <span className="oel-outcome-icon">{billing.icon}</span>
              <span className="oel-outcome-title">{billing.title}</span>
              <span className="oel-outcome-label">{billing.label}</span>
              <span className="oel-badge" style={{ color: billing.badge.fg, background: billing.badge.bg }}>
                {billing.badge.text}
              </span>
            </button>
          </div>

          {/* Right: Cancel */}
          <div className="oel-outcome-col">
            <button
              type="button"
              className={`oel-outcome-btn oel-outcome-cancel${activeId === cancelOutcome.id ? ' oel-active' : ''}`}
              onClick={() => toggle(cancelOutcome.id)}
            >
              <span className="oel-outcome-icon">{cancelOutcome.icon}</span>
              <span className="oel-outcome-title">{cancelOutcome.title}</span>
              <span className="oel-outcome-label">{cancelOutcome.label}</span>
              <span className="oel-badge" style={{ color: cancelOutcome.badge.fg, background: cancelOutcome.badge.bg }}>
                {cancelOutcome.badge.text}
              </span>
            </button>
          </div>

        </div>

        {/* Detail Panel */}
        {active && (
          <div className="oel-detail">
            <span className="oel-detail-icon">{active.icon}</span>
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
            View full Open-Ended Locked Actions documentation →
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
