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
        max-width: 640px;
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

      .cs-params {
        display: flex;
        flex-direction: column;
        gap: 0;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        overflow: hidden;
        margin: 0 0 24px;
      }
      .cs-param {
        display: grid;
        grid-template-columns: 160px 1fr;
        border-bottom: 1px solid #e2e8f0;
      }
      .cs-param:last-child { border-bottom: none; }
      .cs-param-key {
        padding: 14px 16px;
        background: #f8fafc;
        border-right: 1px solid #e2e8f0;
        display: flex;
        flex-direction: column;
        gap: 6px;
      }
      .cs-param-name {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 12px;
        font-weight: 500;
        color: #025450;
      }
      .cs-param-badge {
        display: inline-block;
        font-size: 10px;
        font-weight: 600;
        padding: 2px 7px;
        border-radius: 4px;
        letter-spacing: 0.04em;
        width: fit-content;
      }
      .cs-param-badge-req {
        background: #dcfce7;
        color: #166534;
        border: 1px solid #86efac;
      }
      .cs-param-badge-opt {
        background: #f1f5f9;
        color: #475569;
        border: 1px solid #cbd5e1;
      }
      .cs-param-body {
        padding: 14px 18px;
        display: flex;
        flex-direction: column;
        gap: 8px;
      }
      .cs-param-desc {
        font-size: 13px;
        color: #475569;
        line-height: 1.6;
        margin: 0;
      }
      .cs-param-rules {
        display: flex;
        flex-direction: column;
        gap: 4px;
      }
      .cs-param-rule {
        font-size: 11px;
        color: #64748b;
        line-height: 1.5;
        display: flex;
        align-items: flex-start;
        gap: 6px;
      }
      .cs-param-rule-dot {
        width: 4px; height: 4px;
        border-radius: 50%;
        background: #b2d8d6;
        flex-shrink: 0;
        margin-top: 5px;
      }
      .cs-param-example {
        display: flex;
        align-items: center;
        gap: 6px;
        margin-top: 2px;
      }
      .cs-param-example-label {
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.06em;
        text-transform: uppercase;
        color: #94a3b8;
      }
      .cs-code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        font-weight: 500;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 2px 7px;
        border-radius: 4px;
      }

      .cs-formula-box {
        background: #0f172a;
        border: 1px solid rgba(51,65,85,0.5);
        border-radius: 12px;
        padding: 18px 20px;
        margin: 0 0 24px;
      }
      .cs-formula-label {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #64748b;
        font-family: 'IBM Plex Mono', monospace;
        margin-bottom: 12px;
      }
      .cs-formula {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 13px;
        color: #e2e8f0;
        line-height: 1.8;
      }
      .cs-formula-highlight { color: #34d399; }
      .cs-formula-op { color: #94a3b8; }
      .cs-formula-var { color: #7dd3fc; }
      .cs-formula-note {
        font-size: 11px;
        color: #64748b;
        margin-top: 10px;
        line-height: 1.5;
        font-family: 'IBM Plex Mono', monospace;
      }

      .cs-example-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 12px;
        margin: 0 0 24px;
      }
      @media (max-width: 580px) {
        .cs-example-grid { grid-template-columns: 1fr; }
        .cs-param { grid-template-columns: 1fr; }
        .cs-param-key { border-right: none; border-bottom: 1px solid #e2e8f0; }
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
        margin-bottom: 10px;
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
      .cs-example-key { color: #64748b; font-family: 'IBM Plex Mono', monospace; }
      .cs-example-val { color: #0f172a; font-weight: 500; font-family: 'IBM Plex Mono', monospace; }
      .cs-example-total {
        display: flex;
        justify-content: space-between;
        align-items: center;
        font-size: 12px;
        padding: 8px 0 0;
        margin-top: 4px;
        border-top: 2px solid #025450;
      }
      .cs-example-total-key { color: #025450; font-weight: 600; }
      .cs-example-total-val { color: #025450; font-weight: 600; font-family: 'IBM Plex Mono', monospace; }

      .cs-warning {
        display: flex;
        align-items: flex-start;
        gap: 10px;
        background: #fffbeb;
        border: 1px solid #fcd34d;
        border-radius: 10px;
        padding: 12px 14px;
        font-size: 12px;
        color: #78350f;
        line-height: 1.6;
      }
      .cs-warning code {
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
      The final commissionable subtotal is derived from four item-level parameters. Each parameter plays a specific role in the calculation. Taxes and shipping costs must not be included.
    </p>

    {/* Parameters */}
    <p className="cs-section-label">Item parameters</p>
    <div className="cs-params">

      <div className="cs-param">
        <div className="cs-param-key">
          <span className="cs-param-name">itemId</span>
          <span className="cs-param-badge cs-param-badge-req">Required</span>
        </div>
        <div className="cs-param-body">
          <p className="cs-param-desc">Identifier for the item purchased. Used to match items in the transaction.</p>
          <div className="cs-param-rules">
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Alphanumeric string — dashes and underscores only. No spaces or special characters.</div>
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Maximum 100 characters per SKU value.</div>
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Maximum 100 item sets per order.</div>
          </div>
          <div className="cs-param-example">
            <span className="cs-param-example-label">Example</span>
            <span className="cs-code">item.product.itemId=3214Sku</span>
          </div>
        </div>
      </div>

      <div className="cs-param">
        <div className="cs-param-key">
          <span className="cs-param-name">unitPrice</span>
          <span className="cs-param-badge cs-param-badge-req">Required</span>
        </div>
        <div className="cs-param-body">
          <p className="cs-param-desc">The price of a single unit of the item. Do not multiply by quantity — pass the per-unit price only.</p>
          <div className="cs-param-rules">
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Numbers and decimal point only. No <span className="cs-code">$</span> signs or commas.</div>
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Defaults to advertiser's functional currency if <span className="cs-code">currency</span> is omitted. Non-functional currencies are converted at current rates.</div>
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Maximum 100 item sets per order.</div>
          </div>
          <div className="cs-param-example">
            <span className="cs-param-example-label">Example</span>
            <span className="cs-code">item.unitPrice=13.49</span>
          </div>
        </div>
      </div>

      <div className="cs-param">
        <div className="cs-param-key">
          <span className="cs-param-name">quantity</span>
          <span className="cs-param-badge cs-param-badge-req">Required</span>
        </div>
        <div className="cs-param-body">
          <p className="cs-param-desc">Number of units purchased. Multiplied by <span className="cs-code">unitPrice</span> to produce the item subtotal.</p>
          <div className="cs-param-rules">
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Integers only — decimals are not recognized. <span className="cs-code">quantity=1.0</span> is read as <span className="cs-code">10</span>.</div>
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Maximum 100 item sets per order.</div>
          </div>
          <div className="cs-param-example">
            <span className="cs-param-example-label">Example</span>
            <span className="cs-code">item.quantity=2</span>
          </div>
        </div>
      </div>

      <div className="cs-param">
        <div className="cs-param-key">
          <span className="cs-param-name">discount</span>
          <span className="cs-param-badge cs-param-badge-opt">Optional</span>
        </div>
        <div className="cs-param-body">
          <p className="cs-param-desc">Total discount applied to the item line. Spread evenly across all units before the subtotal is calculated.</p>
          <div className="cs-param-rules">
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Applied at the item level, not the order level.</div>
            <div className="cs-param-rule"><span className="cs-param-rule-dot"></span>Discount is divided by quantity first, then subtracted from the unit price.</div>
          </div>
        </div>
      </div>

    </div>

    {/* Formula */}
    <p className="cs-section-label">Calculation formula</p>
    <div className="cs-formula-box">
      <div className="cs-formula-label">Without discount</div>
      <div className="cs-formula">
        <span className="cs-formula-highlight">subtotal</span>
        <span className="cs-formula-op"> = </span>
        <span className="cs-formula-var">unitPrice</span>
        <span className="cs-formula-op"> × </span>
        <span className="cs-formula-var">quantity</span>
      </div>
      <div className="cs-formula-label" style={{ marginTop: "16px" }}>With discount</div>
      <div className="cs-formula">
        <span className="cs-formula-highlight">subtotal</span>
        <span className="cs-formula-op"> = ( </span>
        <span className="cs-formula-var">unitPrice</span>
        <span className="cs-formula-op"> − ( </span>
        <span className="cs-formula-var">discount</span>
        <span className="cs-formula-op"> / </span>
        <span className="cs-formula-var">quantity</span>
        <span className="cs-formula-op"> ) ) × </span>
        <span className="cs-formula-var">quantity</span>
      </div>
      <div className="cs-formula-note">The discount is spread per unit first, then the adjusted unit price is multiplied by quantity.</div>
    </div>

    {/* Worked examples */}
    <p className="cs-section-label">Worked examples</p>
    <div className="cs-example-grid">

      <div className="cs-example-card">
        <div className="cs-example-title">No discount</div>
        <div className="cs-example-row">
          <span className="cs-example-key">unitPrice</span>
          <span className="cs-example-val">$3.00</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">quantity</span>
          <span className="cs-example-val">2</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">discount</span>
          <span className="cs-example-val">—</span>
        </div>
        <div className="cs-example-total">
          <span className="cs-example-total-key">Subtotal</span>
          <span className="cs-example-total-val">$6.00</span>
        </div>
      </div>

      <div className="cs-example-card">
        <div className="cs-example-title">With discount</div>
        <div className="cs-example-row">
          <span className="cs-example-key">unitPrice</span>
          <span className="cs-example-val">$10.00</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">quantity</span>
          <span className="cs-example-val">2</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">discount</span>
          <span className="cs-example-val">$5.00</span>
        </div>
        <div className="cs-example-row">
          <span className="cs-example-key">per unit</span>
          <span className="cs-example-val">$10.00 − $2.50 = $7.50</span>
        </div>
        <div className="cs-example-total">
          <span className="cs-example-total-key">Subtotal</span>
          <span className="cs-example-total-val">$15.00</span>
        </div>
      </div>

    </div>

    {/* Warning */}
    <div className="cs-warning">
      <svg style={{ flexShrink: 0, marginTop: "1px" }} width="16" height="16" viewBox="0 0 16 16" fill="none">
        <circle cx="8" cy="8" r="7" stroke="#d97706" strokeWidth="1.4" />
        <path d="M8 5v4M8 10.5v.5" stroke="#d97706" strokeWidth="1.5" strokeLinecap="round" />
      </svg>
      <span>
        Do not include taxes or shipping costs in any item parameter. Pass <code>unitPrice</code> as the per-unit amount only — do not pre-multiply by quantity before submitting.
      </span>
    </div>
  </div>
);

<CommissionableSubtotal />

<br />
