---
name: CommissionableSubtotal
---
export const CommissionableSubtotal = () => (
  <div style={{ fontFamily: "DM Sans, sans-serif", color: "#1e293b", padding: "0 0 2rem" }}>


    {/* Badge + Headline */}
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

<CommissionableSubtotal />

<br />
