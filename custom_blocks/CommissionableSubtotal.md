---
name: CommissionableSubtotal
---
export const CommissionableSubtotal = () => (
  <div style={{ fontFamily: "'IBM Plex Sans', sans-serif", color: "#1e293b", padding: "0 0 2rem" }}>

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap');

      .cs-badge {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        border-radius: 6px;
        padding: 4px 10px;
        font-size: 11px;
        font-weight: 600;
        color: #025450;
        letter-spacing: 0.06em;
        text-transform: uppercase;
        margin-bottom: 14px;
      }
      .cs-badge-dot {
        width: 6px; height: 6px;
        border-radius: 50%;
        background: #025450;
        display: inline-block;
      }
      .cs-headline {
        font-size: 22px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 8px;
        line-height: 1.25;
        letter-spacing: -0.01em;
      }
      .cs-sub {
        font-size: 14px;
        color: #475569;
        line-height: 1.7;
        margin: 0 0 24px;
        max-width: 660px;
      }
      .cs-section-label {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #94a3b8;
        margin: 0 0 12px;
      }
      .cs-divider {
        border: none;
        border-top: 1px solid #e2e8f0;
        margin: 24px 0;
      }

      .cs-formula-box {
        background: #0f172a;
        border: 1px solid rgba(51,65,85,0.5);
        border-radius: 12px;
        padding: 20px 22px;
        margin: 0 0 24px;
      }
      .cs-formula-step-label {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.1em;
        text-transform: uppercase;
        color: #475569;
        margin-bottom: 8px;
      }
      .cs-formula-line {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 13px;
        line-height: 1.8;
        margin-bottom: 4px;
      }
      .cs-formula-result { color: #34d399; font-weight: 500; }
      .cs-formula-op { color: #64748b; }
      .cs-formula-var { color: #7dd3fc; }
      .cs-formula-paren { color: #94a3b8; }
      .cs-formula-connector {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        color: #475569;
        margin: 8px 0;
        padding-left: 4px;
      }
      .cs-formula-divider {
        border: none;
        border-top: 1px solid rgba(51,65,85,0.5);
        margin: 16px 0;
      }
      .cs-formula-final-label {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.1em;
        text-transform: uppercase;
        color: #34d399;
        margin-bottom: 8px;
      }
      .cs-formula-final-line {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 14px;
        line-height: 1.8;
        font-weight: 500;
      }

      .cs-examples {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 12px;
        margin: 0 0 24px;
      }
      @media (max-width: 560px) {
        .cs-examples { grid-template-columns: 1fr; }
      }
      .cs-example-card {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 10px;
        padding: 14px 16px;
      }
      .cs-example-title {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.06em;
        text-transform: uppercase;
        color: #94a3b8;
        margin-bottom: 12px;
      }
      .cs-example-row {
        display: flex;
        justify-content: space-between;
        align-items: center;
        font-size: 12px;
        padding: 4px 0;
        border-bottom: 1px solid #e2e8f0;
      }
      .cs-example-row:last-of-type { border-bottom: none; }
      .cs-example-key {
        color: #64748b;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
      }
      .cs-example-val {
        color: #0f172a;
        font-weight: 500;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
      }
      .cs-example-calc {
        font-size: 11px;
        color: #94a3b8;
        font-family: 'IBM Plex Mono', monospace;
        padding: 6px 0 2px;
        line-height: 1.6;
      }
      .cs-example-total {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 8px 0 0;
        margin-top: 4px;
        border-top: 2px solid #025450;
      }
      .cs-example-total-key {
        font-size: 12px;
        color: #025450;
        font-weight: 600;
      }
      .cs-example-total-val {
        font-size: 12px;
        color: #025450;
        font-weight: 600;
        font-family: 'IBM Plex Mono', monospace;
      }

      .cs-approach-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 12px;
        margin: 0 0 24px;
      }
      @media (max-width: 560px) {
        .cs-approach-grid { grid-template-columns: 1fr; }
      }
      .cs-approach-card {
        background: #ffffff;
        border: 1px solid #e2e8f0;
        border-top: 2px solid #025450;
        border-radius: 10px;
        padding: 14px 16px;
      }
      .cs-approach-title {
        font-size: 13px;
        font-weight: 600;
        color: #0f172a;
        margin-bottom: 6px;
      }
      .cs-approach-desc {
        font-size: 12px;
        color: #64748b;
        line-height: 1.6;
        margin: 0;
      }

      .cs-note {
        display: flex;
        align-items: flex-start;
        gap: 10px;
        background: #fffbeb;
        border: 1px solid #fcd34d;
        border-radius: 10px;
        padding: 12px 14px;
        font-size: 12px;
        color: #78350f;
        line-height: 1.65;
      }
      .cs-note code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        background: rgba(120,53,15,0.08);
        padding: 1px 5px;
        border-radius: 3px;
      }
    `}</style>

    {/* Badge + Headline */}
    <div className="cs-badge">
      <span className="cs-badge-dot"></span>
      Conversion Tag
    </div>
    <h3 className="cs-headline">How the commissionable subtotal is calculated</h3>
    <p className="cs-sub">
      The conversion tag supports two discount parameters — one at the item level and one at the order level. Both are used when calculating the final commissionable subtotal. Taxes and shipping must never be included.
    </p>

    {/* Formula */}
    <p className="cs-section-label">The formula</p>
    <div className="cs-formula-box">

      <div className="cs-formula-step-label">Step 1 — product subtotal (repeat for each item)</div>
      <div className="cs-formula-line">
        <span className="cs-formula-paren">( </span>
        <span className="cs-formula-var">productAmt</span>
        <span className="cs-formula-op"> × </span>
        <span className="cs-formula-var">productQty</span>
        <span className="cs-formula-paren"> )</span>
        <span className="cs-formula-op"> − </span>
        <span className="cs-formula-var">productDiscount</span>
        <span className="cs-formula-op"> = </span>
        <span className="cs-formula-result">productSubtotal</span>
      </div>
      <div className="cs-formula-connector">↓ sum all product subtotals</div>

      <div className="cs-formula-divider" />

      <div className="cs-formula-step-label">Step 2 — final commissionable subtotal</div>
      <div className="cs-formula-line">
        <span className="cs-formula-var">totalProductsSubtotal</span>
        <span className="cs-formula-op"> − </span>
        <span className="cs-formula-var">orderLevelDiscount</span>
        <span className="cs-formula-op"> = </span>
        <span className="cs-formula-result">finalCommissionableSubtotal</span>
      </div>

    </div>

    {/* Worked examples */}
    <p className="cs-section-label">Worked examples</p>
    <div className="cs-examples">

      <div className="cs-example-card">
        <div className="cs-example-title">Item-level discount</div>
        <div className="cs-example-row">
          <span className="cs-example-key">productAmt</span>
          <span className="cs-example-val">$10.00</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">productQty</span>
          <span className="cs-example-val">2</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">productDiscount</span>
          <span className="cs-example-val">$5.00</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">orderLevelDiscount</span>
          <span className="cs-example-val">$0.00</span>
        </div>
        <div className="cs-example-calc">
          ($10.00 × 2) − $5.00 = $15.00<br />
          $15.00 − $0.00
        </div>
        <div className="cs-example-total">
          <span className="cs-example-total-key">Final subtotal</span>
          <span className="cs-example-total-val">$15.00</span>
        </div>
      </div>

      <div className="cs-example-card">
        <div className="cs-example-title">Order-level discount only</div>
        <div className="cs-example-row">
          <span className="cs-example-key">productAmt</span>
          <span className="cs-example-val">$10.00</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">productQty</span>
          <span className="cs-example-val">2</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">productDiscount</span>
          <span className="cs-example-val">$0.00</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">orderLevelDiscount</span>
          <span className="cs-example-val">$5.00</span>
        </div>
        <div className="cs-example-calc">
          ($10.00 × 2) − $0.00 = $20.00<br />
          $20.00 − $5.00
        </div>
        <div className="cs-example-total">
          <span className="cs-example-total-key">Final subtotal</span>
          <span className="cs-example-total-val">$15.00</span>
        </div>
      </div>

    </div>

    {/* Discount approaches */}
    <p className="cs-section-label">Two valid approaches for passing discounts</p>
    <div className="cs-approach-grid">
      <div className="cs-approach-card">
        <div className="cs-approach-title">Split discounts by item</div>
        <p className="cs-approach-desc">Pass item-level discounts through <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "#e8f4f3", color: "#025450", padding: "1px 5px", borderRadius: "3px", border: "1px solid #b2d8d6" }}>productDiscount</code> and order-level discounts through <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "#e8f4f3", color: "#025450", padding: "1px 5px", borderRadius: "3px", border: "1px solid #b2d8d6" }}>orderLevelDiscount</code>. Required if the team uses SKU-based commissioning.</p>
      </div>
      <div className="cs-approach-card">
        <div className="cs-approach-title">Consolidate at order level</div>
        <p className="cs-approach-desc">If distributing discounts to the item level is difficult, pass the total discount value through <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "#e8f4f3", color: "#025450", padding: "1px 5px", borderRadius: "3px", border: "1px solid #b2d8d6" }}>orderLevelDiscount</code> only and set <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "#e8f4f3", color: "#025450", padding: "1px 5px", borderRadius: "3px", border: "1px solid #b2d8d6" }}>productDiscount</code> to <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "#e8f4f3", color: "#025450", padding: "1px 5px", borderRadius: "3px", border: "1px solid #b2d8d6" }}>0</code>. The final commissionable subtotal will still reflect the full discount.</p>
      </div>
    </div>

    {/* Caveat note */}
    <div className="cs-note">
      <svg style={{ flexShrink: 0, marginTop: "1px" }} width="16" height="16" viewBox="0 0 16 16" fill="none">
        <circle cx="8" cy="8" r="7" stroke="#d97706" strokeWidth="1.4" />
        <path d="M8 5v4M8 10.5v.5" stroke="#d97706" strokeWidth="1.5" strokeLinecap="round" />
      </svg>
      <span>
        <strong>SKU-based commissioning caveat:</strong> If commissions differ by SKU, item-level discounts must be split correctly across each product. Consolidating everything into the order-level discount will result in inaccurate per-SKU commission calculations.
      </span>
    </div>

  </div>
);

<CommissionableSubtotal/>
