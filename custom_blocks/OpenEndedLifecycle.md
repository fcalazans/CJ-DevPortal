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

  const nodeData = {
    booking: {
      title: 'Initial Booking Purchase',
      detail: 'A customer clicks a publisher affiliate link and completes a travel reservation — hotel, flight, vacation package, car rental, or cruise. This triggers the CJ conversion tag and starts the open-ended locked action lifecycle.',
      href: overviewHref,
    },
    pending: {
      title: 'Transaction Remains in Status=Pending',
      detail: 'CJ records the booking as a "New" (Pending) open-ended locked action. Required vertical parameters — Start Date and End Date in ISO 8601 format — must be passed at tracking time. The action stays pending until the advertiser\'s automated system acts on it, which can take months or over a year.',
      href: apiHref,
    },
    accepted: {
      title: 'Restatement — Status=Accepted',
      detail: 'The reservation is confirmed or completed. The advertiser\'s automated system submits a restatement with Status=Accepted, locking the commission. Final order value adjustments can be applied here. The commission is paid out to the publisher on the next billing cycle.',
      href: lockHref,
    },
    declined: {
      title: 'Cancellation — Status=Declined',
      detail: 'The reservation was cancelled before the service date. The advertiser sends a cancellation with Status=Declined. This prevents incorrect commission payouts for bookings that never completed. The publisher does not receive a commission.',
      href: overviewHref,
    },
  };

  const active = activeId ? nodeData[activeId] : null;

  return (
    <>
      <style>{`
        /* ── Wrapper ── */
        .oel-wrap {
          font-family: DM Sans, sans-serif;
          background: #ffffff;
          border: 1px solid #D4D4D4;
          border-radius: 10px;
          padding: 24px 20px 16px;
          overflow-x: auto;
        }
        html[data-color-mode="dark"] .oel-wrap {
          background: #1e293b;
          border-color: rgba(51,65,85,0.6);
        }

        /* ── Diagram row ── */
        .oel-diagram {
          display: flex;
          align-items: center;
          gap: 0;
          min-width: 560px;
        }

        /* ── Entry column: CJ label + booking box ── */
        .oel-entry-col {
          display: flex;
          flex-direction: column;
          align-items: center;
          gap: 0;
          flex-shrink: 0;
        }

        .oel-cj-label {
          display: flex;
          flex-direction: column;
          align-items: center;
          font-size: 11px;
          font-weight: 600;
          color: #5C5C5C;
          font-family: DM Sans, sans-serif;
          line-height: 1.3;
          margin-bottom: 2px;
        }
        html[data-color-mode="dark"] .oel-cj-label { color: #94a3b8; }

        .oel-cj-arrow {
          font-size: 14px;
          color: #5C5C5C;
          line-height: 1;
        }
        html[data-color-mode="dark"] .oel-cj-arrow { color: #94a3b8; }

        /* ── Boxes (rectangles) ── */
        .oel-box {
          background: #ffffff;
          border: 1.5px solid #D4D4D4;
          border-radius: 6px;
          padding: 12px 14px;
          font-family: DM Sans, sans-serif;
          font-size: 12px;
          font-weight: 500;
          color: #141414;
          text-align: center;
          cursor: pointer;
          transition: border-color 0.15s ease, box-shadow 0.15s ease, background 0.15s ease;
          outline: none;
          flex-shrink: 0;
          min-width: 120px;
          max-width: 150px;
          line-height: 1.45;
        }
        .oel-box:hover {
          border-color: #646464;
          background: #F2F2F2;
        }
        .oel-box-active {
          border-color: #141414;
          background: #F2F2F2;
          box-shadow: 0 0 0 3px rgba(20,20,20,0.08);
        }
        html[data-color-mode="dark"] .oel-box {
          background: #0f172a;
          border-color: rgba(51,65,85,0.6);
          color: #f1f5f9;
        }
        html[data-color-mode="dark"] .oel-box:hover {
          background: #1e293b;
          border-color: #94a3b8;
        }
        html[data-color-mode="dark"] .oel-box-active {
          border-color: #f1f5f9;
          background: #1e293b;
          box-shadow: 0 0 0 3px rgba(241,245,249,0.08);
        }

        .oel-box-pending {
          border-style: dashed;
        }
        .oel-box-pending-active {
          border-style: solid;
          border-color: #F0A800;
          box-shadow: 0 0 0 3px rgba(240,168,0,0.12);
        }
        html[data-color-mode="dark"] .oel-box-pending-active {
          border-color: #fbbf24;
          box-shadow: 0 0 0 3px rgba(251,191,36,0.12);
        }

        /* ── Labeled arrow (Data Sent To CJ) ── */
        .oel-labeled-arrow {
          display: flex;
          flex-direction: column;
          align-items: center;
          gap: 3px;
          flex-shrink: 0;
          padding: 0 6px;
        }

        .oel-labeled-arrow-text {
          font-size: 10px;
          color: #5C5C5C;
          white-space: nowrap;
          font-family: DM Sans, sans-serif;
          font-weight: 500;
        }
        html[data-color-mode="dark"] .oel-labeled-arrow-text { color: #94a3b8; }

        .oel-labeled-arrow-line {
          display: flex;
          align-items: center;
          width: 64px;
        }

        /* ── Simple arrow ── */
        .oel-simple-arrow {
          display: flex;
          align-items: center;
          flex-shrink: 0;
          padding: 0 4px;
          width: 40px;
        }

        .oel-line {
          flex: 1;
          height: 2px;
          background: #D4D4D4;
        }
        html[data-color-mode="dark"] .oel-line { background: #475569; }

        .oel-arrowhead {
          color: #D4D4D4;
          font-size: 10px;
          margin-left: -2px;
          line-height: 1;
        }
        html[data-color-mode="dark"] .oel-arrowhead { color: #475569; }

        /* ── Fork + outcomes ── */
        .oel-fork-outcomes {
          position: relative;
          display: flex;
          flex-direction: column;
          gap: 16px;
          padding-left: 28px;
          flex-shrink: 0;
        }

        /* Vertical fork bar */
        .oel-fork-outcomes::before {
          content: '';
          position: absolute;
          left: 0;
          top: 36px;
          height: 88px;
          width: 2px;
          background: #D4D4D4;
        }
        html[data-color-mode="dark"] .oel-fork-outcomes::before {
          background: #475569;
        }

        /* ── Outcome rows ── */
        .oel-outcome-row {
          position: relative;
          display: flex;
          align-items: center;
          gap: 6px;
          min-height: 72px;
        }

        /* Horizontal arm from vertical bar */
        .oel-outcome-row::before {
          content: '';
          position: absolute;
          left: -28px;
          top: 50%;
          height: 2px;
          width: 28px;
          background: #D4D4D4;
          transform: translateY(-1px);
        }
        html[data-color-mode="dark"] .oel-outcome-row::before {
          background: #475569;
        }

        .oel-fork-label {
          font-size: 10px;
          font-weight: 600;
          color: #5C5C5C;
          white-space: nowrap;
          font-family: DM Sans, sans-serif;
          flex-shrink: 0;
        }
        html[data-color-mode="dark"] .oel-fork-label { color: #94a3b8; }

        .oel-fork-mini-arrow {
          font-size: 12px;
          color: #D4D4D4;
          flex-shrink: 0;
          line-height: 1;
        }
        html[data-color-mode="dark"] .oel-fork-mini-arrow { color: #475569; }

        /* ── Ovals ── */
        .oel-oval {
          border-radius: 40px;
          padding: 12px 18px;
          font-family: DM Sans, sans-serif;
          font-size: 11.5px;
          text-align: center;
          cursor: pointer;
          transition: box-shadow 0.15s ease, background 0.15s ease;
          outline: none;
          border-width: 1.5px;
          border-style: solid;
          min-width: 180px;
          max-width: 230px;
          line-height: 1.5;
          flex-shrink: 0;
        }

        .oel-oval-accepted {
          background: #E6F4EC;
          border-color: #1E7A3C;
          color: #141414;
        }
        .oel-oval-accepted:hover,
        .oel-oval-accepted-active {
          background: #D0EAD8;
          box-shadow: 0 0 0 3px rgba(30,122,60,0.15);
        }
        html[data-color-mode="dark"] .oel-oval-accepted {
          background: rgba(30,122,60,0.15);
          border-color: #4ade80;
          color: #f1f5f9;
        }
        html[data-color-mode="dark"] .oel-oval-accepted:hover,
        html[data-color-mode="dark"] .oel-oval-accepted-active {
          background: rgba(30,122,60,0.25);
          box-shadow: 0 0 0 3px rgba(74,222,128,0.12);
        }

        .oel-oval-declined {
          background: #FDEAEA;
          border-color: #C42222;
          color: #141414;
        }
        .oel-oval-declined:hover,
        .oel-oval-declined-active {
          background: #F8D4D4;
          box-shadow: 0 0 0 3px rgba(196,34,34,0.15);
        }
        html[data-color-mode="dark"] .oel-oval-declined {
          background: rgba(196,34,34,0.15);
          border-color: #f87171;
          color: #f1f5f9;
        }
        html[data-color-mode="dark"] .oel-oval-declined:hover,
        html[data-color-mode="dark"] .oel-oval-declined-active {
          background: rgba(196,34,34,0.25);
          box-shadow: 0 0 0 3px rgba(248,113,113,0.12);
        }

        /* ── Detail panel ── */
        .oel-detail {
          display: flex;
          align-items: flex-start;
          gap: 14px;
          background: #F2F2F2;
          border: 1px solid #D4D4D4;
          border-radius: 8px;
          padding: 12px 16px;
          margin-top: 16px;
          animation: oel-in 0.15s ease;
        }
        html[data-color-mode="dark"] .oel-detail {
          background: #0f172a;
          border-color: rgba(51,65,85,0.5);
        }
        @keyframes oel-in {
          from { opacity: 0; transform: translateY(4px); }
          to   { opacity: 1; transform: translateY(0); }
        }

        .oel-detail-body { flex: 1; min-width: 0; }

        .oel-detail-title {
          font-size: 12px;
          font-weight: 600;
          color: #141414;
          margin-bottom: 4px;
          font-family: DM Sans, sans-serif;
        }
        html[data-color-mode="dark"] .oel-detail-title { color: #f1f5f9; }

        .oel-detail-text {
          font-size: 12px;
          color: #5C5C5C;
          line-height: 1.6;
          font-family: DM Sans, sans-serif;
        }
        html[data-color-mode="dark"] .oel-detail-text { color: #94a3b8; }

        .oel-detail-cta {
          display: inline-flex;
          align-items: center;
          font-size: 12px;
          font-weight: 500;
          color: #141414;
          text-decoration: none !important;
          white-space: nowrap;
          padding: 6px 14px;
          background: #ffffff;
          border: 1px solid #D4D4D4;
          border-radius: 6px;
          transition: border-color 0.15s ease, background 0.15s ease;
          flex-shrink: 0;
          align-self: center;
        }
        .oel-detail-cta:hover {
          background: #F2F2F2;
          border-color: #646464;
          text-decoration: none !important;
        }
        html[data-color-mode="dark"] .oel-detail-cta {
          color: #f1f5f9;
          background: #1e293b;
          border-color: rgba(51,65,85,0.6);
        }
        html[data-color-mode="dark"] .oel-detail-cta:hover {
          background: #334155;
          border-color: #94a3b8;
        }

        /* ── Footer ── */
        .oel-footer {
          margin-top: 14px;
          padding-top: 12px;
          border-top: 1px solid #F2F2F2;
          display: flex;
          justify-content: center;
        }
        html[data-color-mode="dark"] .oel-footer {
          border-top-color: rgba(51,65,85,0.4);
        }

        .oel-footer-link {
          font-size: 11.5px;
          font-weight: 500;
          color: #5C5C5C;
          text-decoration: none !important;
        }
        .oel-footer-link:hover {
          color: #141414;
          text-decoration: underline !important;
          text-underline-offset: 2px;
        }
        html[data-color-mode="dark"] .oel-footer-link { color: #94a3b8; }
        html[data-color-mode="dark"] .oel-footer-link:hover { color: #f1f5f9; }
      `}</style>

      <div className="oel-wrap">

        {/* ── Diagram ── */}
        <div className="oel-diagram">

          {/* Left: CJ entry + Initial Booking box */}
          <div className="oel-entry-col">
            <div className="oel-cj-label">
              CJ Link Click
              <span className="oel-cj-arrow">↓</span>
            </div>
            <button
              type="button"
              className={`oel-box${activeId === 'booking' ? ' oel-box-active' : ''}`}
              onClick={() => toggle('booking')}
            >
              Initial Booking<br />Purchase.
            </button>
          </div>

          {/* Labeled arrow: Data Sent To CJ */}
          <div className="oel-labeled-arrow">
            <span className="oel-labeled-arrow-text">Data Sent To CJ</span>
            <div className="oel-labeled-arrow-line">
              <div className="oel-line" />
              <span className="oel-arrowhead">▶</span>
            </div>
          </div>

          {/* Center: Status=Pending box */}
          <button
            type="button"
            className={`oel-box oel-box-pending${activeId === 'pending' ? ' oel-box-active oel-box-pending-active' : ''}`}
            onClick={() => toggle('pending')}
          >
            Transaction remains in<br />Status=Pending.
          </button>

          {/* Simple arrow to fork */}
          <div className="oel-simple-arrow">
            <div className="oel-line" />
            <span className="oel-arrowhead">▶</span>
          </div>

          {/* Fork + Outcomes */}
          <div className="oel-fork-outcomes">

            {/* Row 1: Restatements → Accepted */}
            <div className="oel-outcome-row">
              <span className="oel-fork-label">Restatements</span>
              <span className="oel-fork-mini-arrow">→</span>
              <button
                type="button"
                className={`oel-oval oel-oval-accepted${activeId === 'accepted' ? ' oel-oval-accepted-active' : ''}`}
                onClick={() => toggle('accepted')}
              >
                When the reservation is confirmed/completed, send restatement with Status=accepted.
                Commission is paid out.
              </button>
            </div>

            {/* Row 2: Cancellations → Declined */}
            <div className="oel-outcome-row">
              <span className="oel-fork-label">Cancellations</span>
              <span className="oel-fork-mini-arrow">→</span>
              <button
                type="button"
                className={`oel-oval oel-oval-declined${activeId === 'declined' ? ' oel-oval-declined-active' : ''}`}
                onClick={() => toggle('declined')}
              >
                When the reservation is cancelled, send a cancellation with Status=Declined.
                Commission is not paid out.
              </button>
            </div>

          </div>
        </div>

        {/* ── Detail panel ── */}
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

        {/* ── Footer ── */}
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
