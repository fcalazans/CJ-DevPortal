---
name: Cjevent
---
export const CJEventOverview = () => (
  <div className="cje-root">

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap');

      .cje-root {
        font-family: 'IBM Plex Sans', sans-serif;
        color: #1e293b;
        padding: 0.5rem 0 2rem;
      }
      .cje-badge {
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
      .cje-badge-dot {
        width: 6px;
        height: 6px;
        border-radius: 50%;
        background: #025450;
        display: inline-block;
      }
      .cje-headline {
        font-size: 26px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 10px;
        line-height: 1.25;
        letter-spacing: -0.01em;
      }
      .cje-headline code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 22px;
        background: #e8f4f3;
        color: #025450;
        padding: 2px 10px;
        border-radius: 5px;
      }
      .cje-sub {
        font-size: 15px;
        color: #475569;
        line-height: 1.7;
        margin: 0 0 28px;
        max-width: 680px;
      }
      .cje-sub code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 13px;
        background: #f1f5f9;
        color: #0f172a;
        padding: 1px 6px;
        border-radius: 4px;
        border: 1px solid #e2e8f0;
      }
      .cje-anatomy {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        padding: 18px 20px;
        margin: 0 0 28px;
      }
      .cje-anatomy-label {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #94a3b8;
        margin-bottom: 12px;
      }
      .cje-url-row {
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 2px;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 13px;
        line-height: 2;
      }
      .cje-url-base { color: #94a3b8; }
      .cje-url-key {
        background: #e8f4f3;
        color: #025450;
        border-radius: 4px;
        padding: 1px 6px;
        font-weight: 500;
      }
      .cje-url-eq { color: #94a3b8; }
      .cje-url-val {
        background: #ffffff;
        border: 1px solid #e2e8f0;
        color: #0f172a;
        border-radius: 4px;
        padding: 1px 6px;
        font-weight: 500;
      }
      .cje-url-sep { color: #94a3b8; margin: 0 1px; }
      .cje-section-heading {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #94a3b8;
        margin: 0 0 14px;
      }
      .cje-cards {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 12px;
        margin: 0 0 32px;
      }
      .cje-card {
        background: #ffffff;
        border: 1px solid #e2e8f0;
        border-top: 2px solid #025450;
        border-radius: 12px;
        padding: 16px;
        transition: box-shadow 0.15s ease, border-color 0.15s ease;
      }
      .cje-card:hover {
        box-shadow: 0 4px 12px rgba(2, 84, 80, 0.08);
        border-color: #b2d8d6;
      }
      .cje-card-icon {
        width: 32px;
        height: 32px;
        background: #e8f4f3;
        border-radius: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-bottom: 10px;
      }
      .cje-card-title {
        font-size: 13px;
        font-weight: 600;
        color: #0f172a;
        margin-bottom: 4px;
      }
      .cje-card-desc {
        font-size: 12px;
        color: #64748b;
        line-height: 1.6;
      }
      .cje-flow-wrap { margin: 0 0 28px; }
      .cje-flow {
        display: flex;
        align-items: flex-start;
        gap: 0;
        overflow-x: auto;
        padding-bottom: 4px;
      }
      .cje-flow-step {
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
        gap: 8px;
        flex: 1;
        min-width: 100px;
      }
      .cje-flow-bubble {
        width: 40px;
        height: 40px;
        border-radius: 50%;
        background: #025450;
        color: #fff;
        display: flex;
        align-items: center;
        justify-content: center;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 13px;
        font-weight: 600;
        flex-shrink: 0;
      }
      .cje-flow-label {
        font-size: 12px;
        font-weight: 600;
        color: #0f172a;
        line-height: 1.4;
      }
      .cje-flow-sublabel {
        font-size: 11px;
        color: #64748b;
        line-height: 1.4;
      }
      .cje-flow-arrow {
        flex-shrink: 0;
        color: #cbd5e1;
        font-size: 20px;
        padding: 0 4px;
        margin-top: 10px;
        line-height: 1;
      }
      .cje-note {
        display: flex;
        align-items: flex-start;
        gap: 10px;
        background: #fffbeb;
        border: 1px solid #fcd34d;
        border-radius: 10px;
        padding: 14px 16px;
        font-size: 13px;
        color: #78350f;
        line-height: 1.65;
        margin: 0 0 28px;
      }
      .cje-note code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 12px;
        background: rgba(120, 53, 15, 0.08);
        padding: 1px 5px;
        border-radius: 3px;
      }
      .cje-note-icon { flex-shrink: 0; margin-top: 1px; }
      .cje-next {
        display: flex;
        flex-direction: column;
        gap: 8px;
      }
      .cje-next-link {
        display: flex;
        align-items: center;
        gap: 10px;
        padding: 12px 16px;
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 10px;
        text-decoration: none;
        color: #0f172a;
        font-size: 13px;
        font-weight: 500;
        transition: background 0.15s ease, border-color 0.15s ease;
      }
      .cje-next-link:hover {
        background: #e8f4f3;
        border-color: #b2d8d6;
        color: #025450;
      }
      .cje-next-link-arrow {
        margin-left: auto;
        color: #94a3b8;
        font-size: 16px;
      }
      .cje-next-link:hover .cje-next-link-arrow { color: #025450; }
      .cje-divider {
        border: none;
        border-top: 1px solid #e2e8f0;
        margin: 28px 0;
      }
    `}</style>

    {/* Badge */}
    <div className="cje-badge">
      <span className="cje-badge-dot"></span>
      Core Concept
    </div>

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
        <span className="cje-url-key">utm_source</span>
        <span className="cje-url-eq">=</span>
        <span className="cje-url-val">cj</span>
        <span className="cje-url-sep">&amp;</span>
        <span className="cje-url-key">cjevent</span>
        <span className="cje-url-eq">=</span>
        <span className="cje-url-val">a1b2c3d4e5f6...</span>
      </div>
    </div>

    {/* Why it matters */}
    <p className="cje-section-heading">Why it matters</p>
    <div className="cje-cards">

      <div className="cje-card">
        <div className="cje-card-icon">
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
            <path d="M2 8h12M8 2l6 6-6 6" stroke="#025450" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round" />
          </svg>
        </div>
        <div className="cje-card-title">Attribution</div>
        <div className="cje-card-desc">Links every sale or lead back to the specific publisher and click that drove it.</div>
      </div>

      <div className="cje-card">
        <div className="cje-card-icon">
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
            <circle cx="8" cy="8" r="5.5" stroke="#025450" strokeWidth="1.5" />
            <path d="M8 5v3l2 2" stroke="#025450" strokeWidth="1.5" strokeLinecap="round" />
          </svg>
        </div>
        <div className="cje-card-title">Session durability</div>
        <div className="cje-card-desc">Persists across the customer journey via a server-side cookie, surviving browser restrictions.</div>
      </div>

      <div className="cje-card">
        <div className="cje-card-icon">
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
            <rect x="2" y="4" width="12" height="9" rx="2" stroke="#025450" strokeWidth="1.5" />
            <path d="M5 4V3a2 2 0 014 0v1" stroke="#025450" strokeWidth="1.5" />
          </svg>
        </div>
        <div className="cje-card-title">Commission accuracy</div>
        <div className="cje-card-desc">Passed at checkout so publishers receive credit for the conversions they drove.</div>
      </div>

      <div className="cje-card">
        <div className="cje-card-icon">
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
            <path d="M3 11V5a1 1 0 011-1h8a1 1 0 011 1v6" stroke="#025450" strokeWidth="1.5" strokeLinecap="round" />
            <path d="M1 11h14" stroke="#025450" strokeWidth="1.5" strokeLinecap="round" />
          </svg>
        </div>
        <div className="cje-card-title">Cross-channel support</div>
        <div className="cje-card-desc">Foundation for Cross-Channel Journey tracking, connecting clicks across devices and sessions.</div>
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

    <hr className="cje-divider" />

    {/* Implementation note */}
    <div className="cje-note">
      <svg className="cje-note-icon" width="16" height="16" viewBox="0 0 16 16" fill="none">
        <circle cx="8" cy="8" r="7" stroke="#d97706" strokeWidth="1.4" />
        <path d="M8 5v4M8 10.5v.5" stroke="#d97706" strokeWidth="1.5" strokeLinecap="round" />
      </svg>
      <span>
        <strong>Implementation note:</strong> You must capture <code>cjevent</code> from the landing page URL and store it as a server-side cookie named <code>cje</code> — not a client-side cookie — to ensure it survives browser-level cookie restrictions and ITP (Intelligent Tracking Prevention).
      </span>
    </div>

    {/* Next steps */}
    <p className="cje-section-heading">Next steps</p>
    <div className="cje-next">

      <a className="cje-next-link" href="/docs/server-side-cookie">
        <span>Server-Side Cookie — How to capture and store <code>cjevent</code> correctly</span>
        <span className="cje-next-link-arrow">→</span>
      </a>

      <a className="cje-next-link" href="/docs/page-visit-tags">
        <span>Page Visit Tags — Tracking browsing activity across your site</span>
        <span className="cje-next-link-arrow">→</span>
      </a>

      <a className="cje-next-link" href="/docs/conversion-tag">
        <span>Conversion Tag — Passing <code>cjevent</code> at checkout to report transactions</span>
        <span className="cje-next-link-arrow">→</span>
      </a>

    </div>

  </div>
);

<CJEventOverview />

<br />
