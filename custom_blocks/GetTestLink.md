---
name: GetTestLink
---
export const GetTestLink = ({
  note,
}) => (
  <div style={{ fontFamily: "'IBM Plex Sans', sans-serif", color: "#1e293b", padding: "0.5rem 0 2rem" }}>

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap');

      .gtl-badge {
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
      .gtl-badge-dot {
        width: 6px; height: 6px;
        border-radius: 50%;
        background: #025450;
        display: inline-block;
      }
      .gtl-headline {
        font-size: 22px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 6px;
        line-height: 1.25;
        letter-spacing: -0.01em;
      }
      .gtl-sub {
        font-size: 14px;
        color: #475569;
        line-height: 1.7;
        margin: 0 0 24px;
        max-width: 620px;
      }

      .gtl-steps {
        display: flex;
        flex-direction: column;
        gap: 0;
        margin: 0 0 28px;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        overflow: hidden;
      }
      .gtl-step {
        display: grid;
        grid-template-columns: 44px 1fr;
        align-items: stretch;
        border-bottom: 1px solid #e2e8f0;
        background: #ffffff;
        transition: background 0.15s ease;
      }
      .gtl-step:last-child { border-bottom: none; }
      .gtl-step:hover { background: #f8fafc; }

      .gtl-step-num-col {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding: 16px 0 0;
        background: #f8fafc;
        border-right: 1px solid #e2e8f0;
      }
      .gtl-step-num {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        font-weight: 600;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        border-radius: 4px;
        padding: 2px 6px;
        line-height: 1;
      }

      .gtl-step-content {
        padding: 14px 18px;
        display: flex;
        flex-direction: column;
        gap: 4px;
      }
      .gtl-step-title {
        font-size: 13px;
        font-weight: 600;
        color: #0f172a;
        line-height: 1.4;
      }
      .gtl-step-desc {
        font-size: 12px;
        color: #64748b;
        line-height: 1.6;
        margin: 0;
      }
      .gtl-step-tag {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        margin-top: 6px;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        font-weight: 500;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 3px 8px;
        border-radius: 4px;
        width: fit-content;
      }
      .gtl-step-warning {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        margin-top: 6px;
        font-size: 11px;
        font-weight: 500;
        color: #92400e;
        background: #fffbeb;
        border: 1px solid #fcd34d;
        padding: 3px 8px;
        border-radius: 4px;
        width: fit-content;
      }
      .gtl-step-tip {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        margin-top: 6px;
        font-size: 11px;
        font-weight: 500;
        color: #1e40af;
        background: #eff6ff;
        border: 1px solid #bfdbfe;
        padding: 3px 8px;
        border-radius: 4px;
        width: fit-content;
      }

      .gtl-result-box {
        background: #0f172a;
        border: 1px solid rgba(51,65,85,0.5);
        border-radius: 10px;
        padding: 16px 18px;
        margin: 0 0 28px;
      }
      .gtl-result-label {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #64748b;
        margin-bottom: 10px;
        font-family: 'IBM Plex Mono', monospace;
      }
      .gtl-result-url {
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 2px;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 12px;
        line-height: 2;
      }
      .gtl-url-base { color: #94a3b8; }
      .gtl-url-key {
        background: #e8f4f318;
        color: #34d399;
        border-radius: 4px;
        padding: 1px 6px;
        font-weight: 500;
        border: 1px solid #34d39930;
      }
      .gtl-url-eq { color: #475569; }
      .gtl-url-val {
        color: #e2e8f0;
        border-radius: 4px;
        padding: 1px 6px;
        font-weight: 500;
        background: rgba(255,255,255,0.05);
        border: 1px solid rgba(255,255,255,0.08);
      }
      .gtl-url-sep { color: #475569; margin: 0 1px; }

      .gtl-note {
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
      }
      .gtl-note code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 12px;
        background: rgba(120,53,15,0.08);
        padding: 1px 5px;
        border-radius: 3px;
      }
    `}</style>

    {/* Badge + Headline */}
    <div className="gtl-badge">
      <span className="gtl-badge-dot"></span>
      Testing
    </div>
    <h3 className="gtl-headline">Get a CJ test link</h3>
    <p className="gtl-sub">
      A CJ test link simulates an affiliate click, appending a live <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "12px", background: "#f1f5f9", color: "#0f172a", padding: "1px 5px", borderRadius: "3px", border: "1px solid #e2e8f0" }}>cjevent</code> to your destination URL so you can validate your tag implementation end-to-end.
    </p>

    {/* Steps */}
    <div className="gtl-steps">

      <div className="gtl-step">
        <div className="gtl-step-num-col">
          <span className="gtl-step-num">01</span>
        </div>
        <div className="gtl-step-content">
          <div className="gtl-step-title">Log into CJ Account Manager</div>
          <p className="gtl-step-desc">Sign in at <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "#f1f5f9", color: "#0f172a", padding: "1px 5px", borderRadius: "3px", border: "1px solid #e2e8f0" }}>members.cj.com</code> with your advertiser credentials.</p>
        </div>
      </div>

      <div className="gtl-step">
        <div className="gtl-step-num-col">
          <span className="gtl-step-num">02</span>
        </div>
        <div className="gtl-step-content">
          <div className="gtl-step-title">Navigate to Tag Testing</div>
          <p className="gtl-step-desc">In the navigation panel, go to <strong>Account → Tag Testing</strong>.</p>
        </div>
      </div>

      <div className="gtl-step">
        <div className="gtl-step-num-col">
          <span className="gtl-step-num">03</span>
        </div>
        <div className="gtl-step-content">
          <div className="gtl-step-title">Find or create a test link</div>
          <p className="gtl-step-desc">If a test link already exists for the site you want to test, use that. Otherwise, click <strong>Create Test Link</strong>.</p>
          <span className="gtl-step-tip">💡 Reuse an existing test link when possible to keep your Tag Testing list tidy.</span>
        </div>
      </div>

      <div className="gtl-step">
        <div className="gtl-step-num-col">
          <span className="gtl-step-num">04</span>
        </div>
        <div className="gtl-step-content">
          <div className="gtl-step-title">Name the test link</div>
          <p className="gtl-step-desc">Enter a descriptive name so you can identify this test link later.</p>
        </div>
      </div>

      <div className="gtl-step">
        <div className="gtl-step-num-col">
          <span className="gtl-step-num">05</span>
        </div>
        <div className="gtl-step-content">
          <div className="gtl-step-title">Enter the destination URL</div>
          <p className="gtl-step-desc">Input the page URL you want to land on after the simulated click.</p>
          <span className="gtl-step-warning">⚠ URL must begin with <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "rgba(120,53,15,0.08)", padding: "1px 4px", borderRadius: "3px" }}>https://</code></span>
        </div>
      </div>

      <div className="gtl-step">
        <div className="gtl-step-num-col">
          <span className="gtl-step-num">06</span>
        </div>
        <div className="gtl-step-content">
          <div className="gtl-step-title">Save the test link</div>
          <p className="gtl-step-desc">Click <strong>Save</strong> to create the test link.</p>
        </div>
      </div>

      <div className="gtl-step">
        <div className="gtl-step-num-col">
          <span className="gtl-step-num">07</span>
        </div>
        <div className="gtl-step-content">
          <div className="gtl-step-title">Place a test order</div>
          <p className="gtl-step-desc">Click <strong>Place Test Order</strong>. A new window opens and redirects to your destination URL with a unique <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "#f1f5f9", color: "#0f172a", padding: "1px 5px", borderRadius: "3px", border: "1px solid #e2e8f0" }}>cjevent</code> appended. Each click generates a fresh value.</p>
          <span className="gtl-step-tag">↻ Each click produces a new cjevent value</span>
        </div>
      </div>

    </div>

    {/* Result preview */}
    <div className="gtl-result-box">
      <div className="gtl-result-label">What your URL will look like</div>
      <div className="gtl-result-url">
        <span className="gtl-url-base">https://yourstore.com/</span>
        <span className="gtl-url-sep">?</span>
        <span className="gtl-url-key">cjevent</span>
        <span className="gtl-url-eq">=</span>
        <span className="gtl-url-val">a1b2c3d4e5f6789...</span>
      </div>
    </div>

    {/* Note */}
    {note && (
      <div className="gtl-note">
        <svg style={{ flexShrink: 0, marginTop: "1px" }} width="16" height="16" viewBox="0 0 16 16" fill="none">
          <circle cx="8" cy="8" r="7" stroke="#d97706" strokeWidth="1.4" />
          <path d="M8 5v4M8 10.5v.5" stroke="#d97706" strokeWidth="1.5" strokeLinecap="round" />
        </svg>
        <span>{note}</span>
      </div>
    )}

  </div>
);

<GetTestLink />
