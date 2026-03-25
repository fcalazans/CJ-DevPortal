---
name: ApiSetup
---
export const APISetup = () => (
  <div style={{ fontFamily: "'IBM Plex Sans', sans-serif", color: "#1e293b", padding: "0 0 2rem" }}>

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap');

      .api-badge {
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
      .api-badge-dot {
        width: 6px; height: 6px;
        border-radius: 50%;
        background: #025450;
        display: inline-block;
      }
      .api-headline {
        font-size: 22px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 8px;
        line-height: 1.25;
        letter-spacing: -0.01em;
      }
      .api-sub {
        font-size: 14px;
        color: #475569;
        line-height: 1.7;
        margin: 0 0 24px;
        max-width: 640px;
      }
      .api-section-label {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #94a3b8;
        margin: 0 0 12px;
      }
      .api-divider {
        border: none;
        border-top: 1px solid rgba(51,65,85,0.4);
        margin: 0;
      }

      .api-steps {
        display: flex;
        flex-direction: column;
        border: 1px solid rgba(51,65,85,0.4);
        border-radius: 12px;
        overflow: hidden;
        background: #0f172a;
      }
      .api-step {
        display: grid;
        grid-template-columns: 44px 1fr;
        border-bottom: 1px solid rgba(51,65,85,0.4);
        transition: background 0.15s ease;
      }
      .api-step:last-child { border-bottom: none; }
      .api-step:hover { background: rgba(30,41,59,0.6); }
      .api-step-num-col {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding: 15px 0 0;
        background: rgba(255,255,255,0.03);
        border-right: 1px solid rgba(51,65,85,0.4);
      }
      .api-step-num {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        font-weight: 600;
        color: #34d399;
        background: rgba(52,211,153,0.1);
        border: 1px solid rgba(52,211,153,0.25);
        border-radius: 4px;
        padding: 2px 6px;
        line-height: 1;
      }
      .api-step-content {
        padding: 14px 18px;
        display: flex;
        flex-direction: column;
        gap: 6px;
      }
      .api-step-title {
        font-size: 13px;
        font-weight: 600;
        color: #e2e8f0;
        line-height: 1.4;
      }
      .api-step-desc {
        font-size: 12px;
        color: #94a3b8;
        line-height: 1.6;
        margin: 0;
      }

      .api-primary-link {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        font-size: 11px;
        font-weight: 600;
        color: #34d399;
        background: rgba(52,211,153,0.08);
        border: 1px solid rgba(52,211,153,0.25);
        padding: 5px 10px;
        border-radius: 5px;
        text-decoration: none !important;
        width: fit-content;
        transition: background 0.15s ease, border-color 0.15s ease;
      }
      .api-primary-link:hover {
        background: rgba(52,211,153,0.15);
        border-color: rgba(52,211,153,0.4);
        color: #34d399;
      }
      .api-secondary-link {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        font-size: 11px;
        font-weight: 500;
        color: #7dd3fc;
        background: rgba(125,211,252,0.08);
        border: 1px solid rgba(125,211,252,0.2);
        padding: 5px 10px;
        border-radius: 5px;
        text-decoration: none !important;
        width: fit-content;
        transition: background 0.15s ease, border-color 0.15s ease;
      }
      .api-secondary-link:hover {
        background: rgba(125,211,252,0.15);
        border-color: rgba(125,211,252,0.35);
        color: #7dd3fc;
      }

      .api-auth-box {
        background: rgba(255,255,255,0.03);
        border: 1px solid rgba(51,65,85,0.5);
        border-radius: 8px;
        padding: 14px 16px;
        display: flex;
        flex-direction: column;
        gap: 10px;
        margin-top: 4px;
      }
      .api-auth-desc {
        font-size: 12px;
        color: #94a3b8;
        line-height: 1.65;
        margin: 0;
      }
      .api-auth-desc code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        color: #34d399;
        background: rgba(52,211,153,0.08);
        border: 1px solid rgba(52,211,153,0.2);
        padding: 1px 5px;
        border-radius: 3px;
      }
      .api-code-block {
        background: #020617;
        border: 1px solid rgba(51,65,85,0.6);
        border-radius: 6px;
        overflow: hidden;
      }
      .api-code-header {
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 6px 12px;
        background: rgba(255,255,255,0.03);
        border-bottom: 1px solid rgba(51,65,85,0.5);
      }
      .api-code-dot {
        width: 8px; height: 8px;
        border-radius: 50%;
        background: #025450;
      }
      .api-code-lang {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #475569;
      }
      .api-code-body {
        padding: 12px 14px;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 12px;
        line-height: 1.7;
        margin: 0;
        white-space: pre;
      }
      .api-code-key { color: #7dd3fc; }
      .api-code-val { color: #34d399; }
      .api-code-muted { color: #475569; }

      .api-warning {
        display: flex;
        align-items: flex-start;
        gap: 8px;
        background: rgba(251,191,36,0.06);
        border: 1px solid rgba(251,191,36,0.2);
        border-radius: 6px;
        padding: 10px 12px;
        font-size: 11px;
        color: #fbbf24;
        line-height: 1.6;
      }

      .api-features {
        display: flex;
        flex-wrap: wrap;
        gap: 6px;
        margin-top: 4px;
      }
      .api-feature-pill {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        font-weight: 500;
        color: #7dd3fc;
        background: rgba(125,211,252,0.08);
        border: 1px solid rgba(125,211,252,0.2);
        padding: 3px 9px;
        border-radius: 4px;
      }
    `}</style>

    {/* Badge + Headline */}
    <div className="api-badge">
      <span className="api-badge-dot"></span>
      API Setup
    </div>
    <h3 className="api-headline">Getting started with the CJ API</h3>
    <p className="api-sub">
      Follow the steps below to authenticate and start making API requests. You will need a Personal Access Token before you can access any CJ API endpoints.
    </p>

    <div className="api-steps">

      {/* Step 01 */}
      <div className="api-step">
        <div className="api-step-num-col"><span className="api-step-num">01</span></div>
        <div className="api-step-content">
          <div className="api-step-title">Create a Personal Access Token</div>
          <p className="api-step-desc">Log in with your CJ credentials and generate a token from the Personal Access Tokens page. If you don't know your login credentials, submit a support ticket.</p>
          <div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginTop: "2px" }}>
            <a
              className="api-primary-link"
              href="https://developers.cj.com/account/personal-access-tokens"
              target="_blank"
              rel="noopener noreferrer"
            >
              Create a token →
            </a>
            <a
              className="api-secondary-link"
              href="https://docs.cj.com/docs/submit-a-support-ticket"
              target="_blank"
              rel="noopener noreferrer"
            >
              Submit a support ticket →
            </a>
          </div>
        </div>
      </div>

      <div className="api-divider" />

      {/* Step 02 */}
      <div className="api-step">
        <div className="api-step-num-col"><span className="api-step-num">02</span></div>
        <div className="api-step-content">
          <div className="api-step-title">Authenticate your requests</div>
          <p className="api-step-desc">All API requests must include an <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", color: "#34d399", background: "rgba(52,211,153,0.08)", border: "1px solid rgba(52,211,153,0.2)", padding: "1px 5px", borderRadius: "3px" }}>Authorization</code> header using the <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", color: "#34d399", background: "rgba(52,211,153,0.08)", border: "1px solid rgba(52,211,153,0.2)", padding: "1px 5px", borderRadius: "3px" }}>Bearer</code> token type followed by your Personal Access Token.</p>

          <div className="api-auth-box">
            <div className="api-code-block">
              <div className="api-code-header">
                <span className="api-code-dot"></span>
                <span className="api-code-lang">HTTP</span>
              </div>
              <pre className="api-code-body"><span className="api-code-key">Authorization</span><span className="api-code-muted">: </span><span className="api-code-val">Bearer eyJhbGciOiJIUzI1NiIXVCJ9</span></pre>
            </div>

            <div className="api-warning">
              <svg style={{ flexShrink: 0, marginTop: "1px" }} width="14" height="14" viewBox="0 0 16 16" fill="none">
                <circle cx="8" cy="8" r="7" stroke="#fbbf24" strokeWidth="1.4" />
                <path d="M8 5v4M8 10.5v.5" stroke="#fbbf24" strokeWidth="1.5" strokeLinecap="round" />
              </svg>
              <span>Keep your token secure and private. Never expose it in client-side code or public repositories.</span>
            </div>
          </div>
        </div>
      </div>

      <div className="api-divider" />

      {/* Step 03 */}
      <div className="api-step">
        <div className="api-step-num-col"><span className="api-step-num">03</span></div>
        <div className="api-step-content">
          <div className="api-step-title">Start making API requests</div>
          <p className="api-step-desc">With your token in place, you can access the full range of CJ API features.</p>
          <div className="api-features">
            {["New Orders", "Restatements", "Cancellations", "Product Feed"].map((f) => (
              <span key={f} className="api-feature-pill">{f}</span>
            ))}
          </div>
        </div>
      </div>

    </div>

  </div>
);

<APISetup/>
