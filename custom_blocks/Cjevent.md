---
name: Cjevent
---
export const CJEventOverview = () => (
  <div className="cje-root">

    {/* Headline */}
    <h2 className="cje-headline">What is <code>cjevent</code>?</h2>

    {/* Intro */}
    <p className="cje-sub">
      When a customer clicks an affiliate link, CJ appends a unique identifier — <code>cjevent</code> — to the destination URL. This value is the click ID: a compact token that ties a specific publisher click to a specific customer session. Everything downstream — conversions, commissions, and attribution — traces back to this ID.
    </p>

    {/* URL Anatomy */}
    <div className="cje-anatomy">
      <div className="cje-anatomy-label">What it looks like in a URL</div>
      <div className="cje-url-row">
        <span className="cje-url-base">https://yourstore.com/products/</span>
        <span className="cje-url-sep">?</span>
        <span className="cje-url-key">cjevent</span>
        <span className="cje-url-eq">=</span>
        <span className="cje-url-val">656e8fa049ec11ea8237023d0a240612</span>
      </div>
    </div>

    <hr className="cje-divider" />

    {/* Flow */}
    <p className="cje-section-heading">How it flows through your integration</p>
    <div className="cje-flow-wrap">
      <div className="cje-flow">

        <div className="cje-flow-step">
          <div className="cje-flow-bubble">01</div>
          <div className="cje-flow-label">Publisher<br />click</div>
          <div className="cje-flow-sublabel">Affiliate link<br />is clicked</div>
        </div>

        <div className="cje-flow-arrow">→</div>

        <div className="cje-flow-step">
          <div className="cje-flow-bubble">02</div>
          <div className="cje-flow-label">URL lands<br />on your site</div>
          <div className="cje-flow-sublabel">cjevent param<br />in query string</div>
        </div>

        <div className="cje-flow-arrow">→</div>

        <div className="cje-flow-step">
          <div className="cje-flow-bubble">03</div>
          <div className="cje-flow-label">Cookie<br />set</div>
          <div className="cje-flow-sublabel">Server-side cje<br />cookie, 13 months</div>
        </div>

        <div className="cje-flow-arrow">→</div>

        <div className="cje-flow-step">
          <div className="cje-flow-bubble">04</div>
          <div className="cje-flow-label">Conversion<br />fires</div>
          <div className="cje-flow-sublabel">cjevent passed<br />with order data</div>
        </div>

        <div className="cje-flow-arrow">→</div>

        <div className="cje-flow-step">
          <div className="cje-flow-bubble">05</div>
          <div className="cje-flow-label">CJ attributes<br />the sale</div>
          <div className="cje-flow-sublabel">Publisher earns<br />commission</div>
        </div>

      </div>
    </div>
  </div>
);

<CJEventOverview />
